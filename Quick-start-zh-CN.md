# 快速开始

[Wiki 首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start) · **简体中文**

适用于 **Usque v0.3.3 正式版**的 Windows、Linux、Android 和 Android TV。
建议先确认普通 WARP 可以使用，再添加链式出口。

## 1. 安装并准备账号

1. 从 [v0.3.3 Release](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.3)下载匹配架构的安装包，
   按[安装指南](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md#verify-before-installing)
   核对 SHA-256 与签名者。Windows 手动安装使用 EXE；Linux 还需阅读
   [Linux 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN)。
2. 打开 Usque，阅读条款并注册个人版 WARP 账号，WARP License Key 为可选项。
   引导中断后，先使用页面提供的检查／继续操作核对保存结果，再考虑重新注册。
3. Android 引导只申请可选通知权限；连接需要 VPN 输出时才申请系统 VPN 授权，
   授权可能断开另一个 VPN。仅使用本地代理不申请 VPN 授权。

v0.3.3 在**账号**页管理 WARP 身份；网络设置由各账号共享，一次只能连接一个 WARP 账号。
不支持导入新的 WARP Secret，因此导出 Secret 也不能用于在 Usque 中恢复账号。

## 2. 在“代理”中选择输出

| 输出 | 控件与用途 |
| --- | --- |
| VPN／虚拟网卡 | Windows／Linux 的**代理 → 本机流量 → 虚拟网卡**，Android 为 **VPN**；系统流量仍遵循绕过与分应用规则 |
| SOCKS5 | 在 **SOCKS5 代理**分组顶部开启；应用填写 `127.0.0.1:1080` 并使用远程 DNS |
| HTTP 代理 | 在 **HTTP 代理**分组顶部开启；应用填写 `127.0.0.1:8080`，HTTPS 通过 CONNECT |
| 系统代理 | 需先启用 HTTP 输出；适用于遵循 Windows 或受支持 Linux 桌面代理设置的应用 |

VPN／虚拟网卡、SOCKS5 和 HTTP 默认开启，Windows 系统代理默认关闭。
本地监听也使用相同端口的 `[::1]`。这些输出共用一条 WARP 连接，可以同时使用。
全部关闭后 WARP 连接仍保持，但不承载应用流量；仅本地代理不能提供系统级 VPN 断网保护。

输出开关立即生效；监听地址、端口和认证的修改需要点击**应用修改**。
其他设置可能需要**应用并重新连接**，或保留到下次手动连接。请阅读应用结果：
已保存的选择不代表当前连接已经使用该设置。

Android 的**分应用代理**关闭时，所有应用都使用 VPN；开启后只有勾选的应用使用，
新安装的应用需要手动勾选。若系统同时开启**阻止未使用 VPN 的连接**，未勾选应用会被阻止联网，
而不是直接访问网络。

## 3. 连接并检查应用路径

在主页连接，等待当前连接显示已连接。使用 VPN／虚拟网卡时，用包含在 VPN 中的浏览器
发起新请求。v0.3.3 标签包含以下英文界面预览，均为未连接状态，用于辨认控件，不是实网测试证据。

<table>
  <tr>
    <td>Windows</td>
    <td>Android</td>
  </tr>
  <tr>
    <td><img src="https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/assets/screenshots/usque-windows-home.png?raw=true" alt="v0.3.3 Windows 未连接首页，含账号导航与输出控件" width="640"></td>
    <td><img src="https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/assets/screenshots/usque-android-home.png?raw=true" alt="v0.3.3 Android 未连接首页，含输出概览与底部导航" width="220"></td>
  </tr>
</table>

仅使用代理时，先配置浏览器代理；Windows 也可显式测试默认、无认证的 SOCKS5：

```powershell
curl.exe --proxy socks5h://127.0.0.1:1080 --noproxy localhost https://ip.me
```

这会向外部公网 IP 查询服务发送请求。若监听已修改，请使用实际地址；`socks5h` 使用远程 DNS，
`--noproxy localhost` 避免继承的宽泛 `NO_PROXY` 设置绕过本次测试。
不要把代理密码放进公开命令。Linux 使用相同参数的 `curl`，Android／TV 使用支持远程 DNS 的代理应用。

测试目标不能命中 DIRECT。未启用链式代理时应为 WARP 出口；启用后需结合**当前连接**核对最终出口。
单次公网 IP 查询不能证明 IPv6、DNS 或断网保护没有泄漏，WARP RTT 也只衡量 WARP 这一段。

## 4. 修改设置或添加出口

首次测试先保持端点和传输为**自动**。自动传输尝试 HTTP/3，失败后回退 HTTP/2，不会选择 L4。
可选出口见[原生 Proton（实验性）](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN-zh-CN)、
[Proton WireGuard 导入](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN)
或[链式代理参考](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/CHAIN_PROXY.md)。
设置例外见[分流与 DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS-zh-CN)。

Android 若需在 VPN 进程结束后继续阻止联网，须同时开启系统的**始终开启的 VPN**和
**阻止未使用 VPN 的连接**。可从**设置 → 连接与保护 → 打开始终开启 VPN 设置**进入。
连接或应用失败时，参见[排障与升级](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)。
