# 让云端 AI 助手安全连接你的电脑：Tailscale + SSH 实践总结

> 一套已经跑通并日常在用的方案：让运行在云端虚拟机里的 AI 助手，跨网络安全地访问你自己的电脑（读写工作文件、跑终端命令），不开公网端口、不做端口映射、零服务器成本。

## 1. 要解决的问题

云端 AI 助手（如 Muse）运行在平台提供的虚拟机里，这类环境通常有三个限制：

- **没有独立公网 IP**，外部无法主动连进来，你也无法直接 SSH 登录它；
- **出站网络受限**，往往只有一个共享的 HTTP 代理出口；
- 平台会定期重启/替换虚拟机，但主目录（home）是持久化的。

而你的电脑在家庭/公司网络里，同样在 NAT 后面、没有公网 IP。

目标：让助手能像坐在你电脑前一样处理文件（整理文档、改 Word/Excel/PPT、批量归类），同时把安全边界握在你自己手里。

## 2. 方案总览

```
┌──────────────┐   Tailscale (WireGuard)   ┌──────────────┐
│  云端 AI 助手  │ ──────────────────────── │   你的电脑     │
│  (Linux VM)  │        SSH（密钥登录）      │ (Mac / Win)  │
└──────────────┘                           └──────────────┘
       │                                          │
       └──── 出站经平台 HTTP 代理 CONNECT 隧道 ──────┘
```

三层组合：

| 层 | 作用 |
|---|---|
| **Tailscale** | 把两台设备拉进同一个私有虚拟网络（tailnet），每台设备一个固定的 `100.x.x.x` 内网地址，WireGuard 端到端加密，两边都不需要公网 IP |
| **SSH** | 助手通过 SSH 登录你的电脑，只用 Ed25519 密钥认证，禁用密码登录 |
| **ProxyCommand 适配** | 云端 VM 不能直连 tailnet 时，用一个小脚本把 SSH 的 TCP 连接经平台的 HTTP 代理（CONNECT 方法）转发出去 |

## 3. 实现步骤

### 3.1 两端加入同一个 tailnet

1. 在你的电脑上安装 Tailscale 并登录，记下它分配的地址，如 `100.101.102.103`。
2. 云端 VM 一侧同样加入 tailnet（本方案中 VM 的出站经平台代理完成组网连接）。

**老系统兼容坑（实测）**：macOS 12 Monterey 已无法安装最新版 Tailscale（新版要求 macOS 13+）。最后一个兼容版本是 **1.102.4**（官方 pkg），装好后**务必关闭自动更新**，否则升级失败还会残留组件挡住降级安装。

### 3.2 电脑一侧：开启 SSH 密钥登录

- macOS：系统设置 → 通用 → 共享 → 打开「远程登录」。
- 在云端 VM 生成密钥对，把**公钥**追加到电脑的 `~/.ssh/authorized_keys`：

```bash
ssh-keygen -t ed25519          # 在云端 VM 执行
cat ~/.ssh/id_ed25519.pub      # 把这一行公钥加到电脑的 authorized_keys
```

私钥只留在 VM 的 `~/.ssh/` 里，永不外传。

### 3.3 云端一侧：ProxyCommand 中继脚本

VM 只有 HTTP 代理出口、不能直连对端时，SSH 需要一个"翻译"：把要连的目标 `host:port` 通过代理的 CONNECT 隧道送出去。核心是一个约 60 行的 Python 脚本，逻辑：

1. 从环境变量 `HTTPS_PROXY` 解析代理地址与凭据；
2. 向代理发 `CONNECT <目标IP>:22`，校验返回 200；
3. 之后在 stdin/stdout 与 socket 之间双向转发字节流——对 SSH 来说，它就像直连一样。

（如果平台代理有专用的隧道端口，在脚本里覆盖端口号即可。）

```python
#!/usr/bin/env python3
"""HTTP CONNECT proxy relay for use as ssh ProxyCommand.
Usage: proxy_connect.py <host> <port>
Reads proxy address/credentials from the HTTPS_PROXY env var.
"""
import os, socket, base64, urllib.parse, sys, select

def main():
    target_host, target_port = sys.argv[1], int(sys.argv[2])
    u = urllib.parse.urlparse(os.environ['HTTPS_PROXY'])
    proxy_host, proxy_port = u.hostname, u.port
    auth = base64.b64encode(f"{u.username}:{u.password}".encode()).decode()
    s = socket.create_connection((proxy_host, proxy_port), timeout=30)
    req = (f"CONNECT {target_host}:{target_port} HTTP/1.1\r\n"
           f"Host: {target_host}:{target_port}\r\n"
           f"Proxy-Authorization: Basic {auth}\r\n\r\n").encode()
    s.sendall(req)
    resp = b""
    while b"\r\n\r\n" not in resp:
        chunk = s.recv(4096)
        if not chunk:
            sys.exit("proxy closed connection during CONNECT")
        resp += chunk
    if b" 200 " not in resp.split(b"\r\n")[0]:
        sys.exit(f"CONNECT failed: {resp.splitlines()[0]!r}")
    # ... 之后用 select 在 socket 与 stdin/stdout 间双向转发，直到连接关闭
```

连接命令模板：

```bash
ssh -o IdentitiesOnly=yes \
    -o StrictHostKeyChecking=accept-new \
    -i ~/.ssh/id_ed25519 \
    -o ProxyCommand="python3 $HOME/.ssh/proxy_connect.py %h %p" \
    <你的用户名>@100.101.102.103
```

### 3.4 大文件传输的坑：分片慢速喂入

实测发现：**代理在持续大流量下会中途断开**，几十 MB 的文件直接 `scp` 几乎必挂。两个对策：

- **上传（VM → 电脑）**：分片慢速喂入——每 8 KB 写一块、停 30 ms，经 `ssh ... 'cat > 远端路径'` 落盘，传完用 MD5 双边校验。45 MB 文件约 3 分钟，稳定不翻车。
- **下载（电脑 → VM）**：反向用 `ssh ... 'cat 远端文件' > 本地文件` 流式拉取即可。

```python
# drip_put.py 核心逻辑（脱敏示意）
CHUNK, PAUSE = 8192, 0.03          # 8 KB / 30 ms
p = subprocess.Popen(ssh_cmd, stdin=subprocess.PIPE)
data = open(local, 'rb').read()
for i in range(0, len(data), CHUNK):
    p.stdin.write(data[i:i+CHUNK]); p.stdin.flush(); time.sleep(PAUSE)
p.stdin.close(); p.wait()
# 传完比对两边 md5，一致才算成功
```

## 4. 权限框架：连接通了，更要管得住

技术连通只是第一步。我们实际执行了一套三档权限约定，写进双方的"工作守则"文件，每次操作前对照：

- 🟢 **可自主**：只读查看/搜索/清点；在用户当次点名的文件上工作；只增不改的新建操作。
- 🟡 **先问再做**：改动原件（改前必须先复制备份）、移动/重命名已有文件、批量操作、在电脑上装软件或改系统设置。
- 🔴 **永不做**：彻底删除文件（经同意最多移入废纸篓）；碰钥匙串、浏览器保存的密码、聊天记录、照片图库等与任务无关的隐私；以用户账号对外发消息/邮件/付款；用 sudo；在用户没有下指令时自行连入。
- **敏感文件夹单独授权**：财务、协议类目录，必须用户当次明确点名才碰。
- **随时可撤销**：用户关掉「远程登录」、删掉公钥、或把 VM 移出 tailnet，全部权限立即归零。

另外两条工程纪律：

- **改文件前先核对最新版**：用户经常自己改稿，云端副本可能过时。动手前先确认哪个是他改完/发出的版本，以他的版本为底稿。
- **改完必须验真**：声称"改好了"之前，实际打开文件数一遍、比一遍（行数、条数、校验和），不凭印象汇报。

## 5. 这套方案的优势

1. **零公网暴露**：不开任何公网入口、不做端口映射，连接只在私有 tailnet 内发生——这正是它与"公网隧道直连"类工具（如 MuseLink 默认的 Funnel 模式）的本质区别，攻击面小得多。
2. **双层加密**：WireGuard（Tailscale）+ SSH，两层独立加密与认证。
3. **零额外成本**：Tailscale 个人免费档足够；不需要买云服务器。VM 由 AI 平台提供，电脑是你自己的。
4. **跨网络稳定**：家里、公司、出差，电脑地址不变（`100.x.x.x`），不用管宽带 IP 变化。
5. **能力完整**：不只是传文件——可以直接编辑 Office 文档的标准格式、跑脚本、批量整理目录，等于助手在你电脑上有了一个受控的"工位"。
6. **主权在你**：授权粒度细（到文件夹、到操作类型），撤销成本为零，全程有 SSH 登录痕迹可查。

## 6. 局限（实话实说）

- **看不见屏幕**：SSH 只有命令行，操作不了图形界面软件（如 WPS、Photoshop 的界面）——但可以直接改它们的文件格式，改完你打开就是成品。
- **大文件慢**：受代理稳定性所限，分片传输只有约 250 KB/s 级别，适合文档类文件，不适合视频素材。
- **链路依赖代理**：平台代理或 tailnet 任一环节抖动，连接会断；脚本要做好超时与重试，重要传输必须校验和兜底。
- **老系统版本冻结**：旧 macOS 只能停在最后一个兼容版 Tailscale，需留意后续协议兼容性。

## 7. 适用场景

- 让 AI 助手长期维护你电脑上的一个工作文件夹（资料整理、版本同步、批量改名归类）；
- 跨设备协作：人在外面，用手机跟助手对话，活干在家里/办公室的电脑上；
- 不想把文件上传到任何第三方网盘、又需要远程处理文件的场景。

---

*这套方案由用户与他的 AI 助手在 2026 年 11 月底共同搭建并验证，之后一直用于日常文件协作。本文所有 IP、用户名均为示例占位，真实凭据从未离开设备本身。*
