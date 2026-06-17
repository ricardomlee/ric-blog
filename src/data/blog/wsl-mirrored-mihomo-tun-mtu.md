---
description: WSL mirrored 网络模式下 mihomo TUN 因 MTU 过大导致 HTTPS TLS 卡住的排查记录

pubDatetime: 2026-06-18
tags:
- Network
- WSL
- Clash
- mihomo
title: WSL mirrored + mihomo TUN 踩坑：ping 通但 curl 卡在 TLS
---

在 WSL2 的 mirrored 网络模式下使用 mihomo/Clash TUN 时，可能会遇到一个很反直觉的现象：`ping google.com` 正常返回，域名也解析到了 fake-ip 网段，但 `curl https://www.google.com` 会卡在 TLS 握手阶段。本文记录一次完整排查过程，最终根因是 WSL mirrored 网络把 Windows 侧 TUN 网卡的 jumbo MTU 镜像进了 Linux，导致 HTTPS 握手阶段的大包过不去。

## 环境

- Windows 11
- WSL2
- `.wslconfig` 使用 `networkingMode=mirrored`
- Clash Verge / mihomo TUN
- DNS 使用 fake-ip，`google.com` 会解析到 `198.18.0.0/15`

WSL 配置大致如下：

```ini
[wsl2]
networkingMode=mirrored
dnsTunneling=true
autoProxy=true
firewall=false

[experimental]
hostAddressLoopback=true
```

其中 `firewall=false` 是排障过程中为了减少 Hyper-V / Windows firewall 对 WSL mirrored 流量的影响。这个配置不是 MTU 问题的根因，但它确实让现象从“连接更早卡住”变成了“能 TCP connect，但 TLS 超时”。

## 现象

一开始在 WSL 里：

```bash
ping google.com
```

返回：

```text
PING google.com (198.18.0.25) 56(84) bytes of data.
64 bytes from 198.18.0.25: icmp_seq=1 ttl=64 time=0.443 ms
```

这说明 DNS/fake-ip 是生效的。`198.18.x.x` 不是 Google 的真实公网 IP，而是 mihomo/Clash fake-ip 常用网段。

但直接 curl 会卡：

```bash
curl -v --connect-timeout 8 https://www.google.com
```

典型输出：

```text
* Host www.google.com:443 was resolved.
* IPv4: 198.18.0.207
*   Trying 198.18.0.207:443...
* Connected to www.google.com (198.18.0.207) port 443
* ALPN: curl offers h2,http/1.1
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* TLSv1.3 (IN), TLS handshake, Server hello (2):
* SSL connection timeout
curl: (28) SSL connection timeout
```

这个细节很关键：它不是完全连不上，而是已经 TCP connected，TLS 握手中途卡住。

## 先排除代理本身

Windows 侧 `netstat -ano` 可以看到 mihomo/verge 监听了本地端口：

```text
127.0.0.1:7897 LISTENING
```

在 WSL 里显式走代理测试：

```bash
curl -v --connect-timeout 8 -x http://127.0.0.1:7897 https://www.google.com
```

如果这个能通，就说明：

- mihomo 本体没问题
- 节点没问题
- 代理端口没问题
- 问题集中在透明 TUN / WSL mirrored 这条路径

## 看到异常 MTU

在 WSL 中查看网卡：

```bash
ip a
```

关键部分：

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000
    inet 198.18.0.1/30 brd 198.18.0.3 scope global noprefixroute eth0
```

`eth0` 同时满足两个特征：

- 地址是 `198.18.0.1/30`，和 fake-ip/TUN 网段相关
- MTU 是 `9000`

这就很可疑。`9000` 是 jumbo frame MTU，对普通互联网路径并不安全。WSL mirrored 模式会把 Windows 上的网络接口镜像进 Linux，因此 Windows 侧的 `Meta` / TUN 虚拟网卡如果是 `9000`，WSL 里对应接口也可能变成 `9000`。

可以用路由确认 curl 的 fake-ip 走哪个接口：

```bash
ip route get 198.18.0.207
```

如果输出里有：

```text
dev eth0
```

那就说明应该调 `eth0`。

## 直接验证 MTU

临时把 `eth0` 改成标准 MTU：

```bash
sudo ip link set dev eth0 mtu 1500
curl -v --connect-timeout 8 https://www.google.com
```

结果 `1500` 可以工作，`1550` 就不行：

```bash
sudo ip link set dev eth0 mtu 1550
curl -v --connect-timeout 8 https://www.google.com
```

这基本坐实根因：路径有效 MTU 约等于 1500，WSL 里看到的 `9000` 过大，导致 TLS 握手阶段较大的包或分片处理出问题。

## 为什么 ping 能通，但 curl 不行

`ping` 默认包很小，而且 fake-ip 场景下 `198.18.x.x` 是本地/TUN 逻辑地址。它能通只能说明 DNS 和 TUN 的一部分链路正常。

TLS 握手不同。`curl` 连接 HTTPS 时，Server Hello、证书链等数据可能比 ICMP ping 包大得多。一旦 MTU/分片/PMTU 探测在 WSL mirrored + TUN + Windows 虚拟网卡这条路径里处理不好，就会出现：

```text
TCP connected
TLS Server Hello seen
SSL connection timeout
```

也就是“看起来通了，但真正的数据流卡住”。

## 修复方案

### 临时修复

在 WSL 里：

```bash
sudo ip link set dev eth0 mtu 1500
```

然后测试：

```bash
curl -v --connect-timeout 8 https://www.google.com
```

### 推荐持久化：修改 mihomo TUN MTU

最终采用的方案是直接修改 mihomo 配置：

```yaml
tun:
  enable: true
  mtu: 1500
```

然后重启 mihomo，再重启 WSL：

```powershell
wsl --shutdown
```

这个方案比在 WSL 里额外加 systemd service 更干净，因为问题的源头是 Windows 侧 TUN/Meta 虚拟网卡被 WSL mirrored 镜像进来。把 mihomo 的 TUN MTU 固定到实际可用的 `1500` 后，WSL 里不需要再额外维护一个改 MTU 的启动脚本。

### WSL 内持久化

如果不能改 mihomo 配置，或者需要临时兜底，WSL 使用 systemd 时也可以创建一个 service：

```bash
sudo tee /etc/systemd/system/wsl-mtu.service >/dev/null <<'EOF'
[Unit]
Description=Set WSL mirrored TUN MTU
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/ip link set dev eth0 mtu 1500

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable wsl-mtu.service
```

重启 WSL：

```powershell
wsl --shutdown
```

再进入 WSL 检查：

```bash
ip link show eth0
curl -v --connect-timeout 8 https://www.google.com
```

如果后面已经改了 mihomo 的 `tun.mtu`，这个 service 可以删掉，避免多一层隐形配置：

```bash
sudo systemctl disable --now wsl-mtu.service
sudo rm -f /etc/systemd/system/wsl-mtu.service
sudo systemctl daemon-reload
```

### Windows 网卡层修复

也可以从 Windows 侧直接改 `Meta` 网卡 MTU。需要管理员 PowerShell：

```powershell
netsh interface ipv4 show subinterfaces
netsh interface ipv4 set subinterface "Meta" mtu=1500 store=persistent
```

这个影响范围更大，建议先用 WSL 内临时修改验证，再决定是否改 Windows 网卡。

### 显式代理兜底

如果不想依赖透明 TUN，可以在 WSL 中显式使用 mihomo 的 mixed/http 端口：

```bash
export http_proxy=http://127.0.0.1:7897
export https_proxy=http://127.0.0.1:7897
export all_proxy=socks5h://127.0.0.1:7897
```

这个路径绕开透明 TUN，通常最稳。

## 关于 mihomo 的 MTU 推荐

mihomo 官方 TUN 文档中，示例配置里出现过：

```yaml
tun:
  mtu: 9000
```

但文档对 `mtu` 的正式说明只是：

> 最大传输单元，会影响极限状态下的速率，一般用户默认即可。

所以官方并没有给出一个适用于所有环境的推荐数值。`9000` 更像是示例或特定场景下的高 MTU 设置，不适合无脑套到 WSL mirrored + Windows TUN + 普通互联网出站路径里。

这次实测结论很明确：

- `1500` 可以工作
- `1550` 不工作
- `9000` 会导致 HTTPS/TLS 卡住

所以本机推荐固定：

```yaml
tun:
  enable: true
  mtu: 1500
```

如果以后还有个别网络环境不稳定，可以更保守：

```yaml
tun:
  mtu: 1492
```

或：

```yaml
tun:
  mtu: 1400
```

## 复盘

这次最容易误判的地方是看到：

```bash
ping google.com
```

能通，就以为代理已经正常了。但 fake-ip + TUN 场景下，ping 通只能说明 DNS 和很小的 ICMP 包没有问题，不能证明 HTTPS 数据流正常。

真正有用的判断点是：

```text
curl 已经 Connected，但 TLS handshake timeout
```

这类现象要优先怀疑：

- MTU 过大
- PMTU 探测失败
- 分片被丢
- TUN 栈或虚拟网卡兼容性

而不是先怀疑节点不可用。

## 参考

- [mihomo TUN 文档](https://wiki.metacubex.one/config/inbound/tun/)
- [WSL mirrored networking](https://learn.microsoft.com/en-us/windows/wsl/networking#mirrored-mode-networking)
- [WSL .wslconfig 网络配置](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)
