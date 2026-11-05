# 导入 Proton VPN WireGuard 配置，经 MASQUE 连接

[Wiki 首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE) · **简体中文**

利用 Usque 的链式代理，通过 Cloudflare WARP 连接 Proton VPN 的 WireGuard 服务器。
本教程适用于 **Usque v0.3.3 正式版的 Windows、Linux、Android 和 Android TV 版本**，根据该版本
界面编写。

本文介绍**手动导入 WireGuard 文件**。若希望在 Usque 内准备游客／账号，阅读
[原生 Proton VPN（实验性）](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN-zh-CN)。
Linux 用户请先完成 [Linux 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN)。

## 1. 理解链路并准备

```text
你的应用
    │  Usque 的 VPN、SOCKS5 或 HTTP 输出
    ▼
Cloudflare WARP / MASQUE
    │  承载加密的 WireGuard 连接
    ▼
Proton VPN / WireGuard
    │  最终出口
    ▼
互联网目标
```

Usque 先建立 WARP 连接，再在其中建立 WireGuard 连接。Proton 服务器端点和协议流量
均通过 WARP 访问。进入链路的流量最终从 Proton VPN 出口离开；显式直连规则及平台
绕过规则仍然生效。VPN、SOCKS5 和 HTTP 共用出口，但 HTTP CONNECT 仍只承载 TCP。

准备以下内容：

- 按[安装指南](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md)
  校验并安装的 [Usque 正式版](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.3)，
  以及已注册的 WARP 账号。先确认普通 WARP 可以连接。
- 能为所选服务器生成 WireGuard 配置的 Proton VPN 账号。可选服务器和功能取决于账号。
- 用于妥善保存下载文件的位置。`.conf` 中包含客户端私钥，不要公开文件、展示私钥截图
  或将其附在 Issue 中。

两段连接都由 Usque 建立，无需在独立的 Proton VPN 或 WireGuard 应用中启用配置。
使用 Usque 的 VPN 输出前，断开其他 VPN 客户端，避免多套 VPN 争用；Android 同一用户
同时只能有一个活动的 VPN 服务。

外层必须使用 **CONNECT-IP**，传输可为自动、HTTP/3 或 HTTP/2。WireGuard 需要在
隧道内传输 UDP，不能搭配 **L4（实验性）**。HTTP/2 CONNECT-IP 的外层虽然使用 TCP，
仍能承载这些 IP 数据包。

## 2. 下载 Proton VPN 配置

按 Proton 的 [WireGuard 配置官方指南](https://protonvpn.com/support/wireguard-configurations) 操作：

1. 登录 [account.protonvpn.com](https://account.protonvpn.com)。
2. 进入 **Downloads → WireGuard configuration**（下载 → WireGuard 配置）。
3. 给配置命名，选择平台和服务器，并检查账号可用的 VPN 选项。Android TV 选择 Android。
4. 点击 **Create**（创建），然后点击 **Download**（下载），保存 `.conf` 文件。

首次导入时，完整保留下载文件中的 `PrivateKey`、`PublicKey`、`Address`、`DNS`、
`Endpoint` 和 `AllowedIPs`。WireGuard 通过密钥认证，此流程不需要填写 Proton 账号密码
或 OpenVPN 用户名与密码。使用自己下载的文件，不要照搬他人的示例配置。

Proton 可能调整账号页面，下载流程以其官方指南为准。下文 Usque 操作对应 v0.3.3 界面。

## 3. 导入到 Usque

1. 打开**代理 → 链式代理**，在**出口来源**中选择 **WireGuard**。
   手机或窄窗口上，点击来源选择框展开列表。
2. 点击**导入文件**，选择一份下载的 `.conf`，Usque 会立即检查。
   也可点击**粘贴配置**，粘贴完整文本后点击**检查配置**。
   Android TV 没有文件选择器时使用粘贴方式。
3. 核对服务器、隧道地址、DNS、允许访问的目标和 MTU，填写易识别的名称，
   例如 `Proton VPN - 荷兰`，然后点击**保存配置**。

**WireGuard** 用来导入 Proton 等服务商的自定义配置。
**WARP via WireGuard** 是使用 WARP WireGuard 出口的独立来源；本教程选择 **WireGuard**。

这里的检查是离线校验，不会测试连通性。保存只会将配置加入列表，不会选用配置或开始连接。
Usque 保存导入时的内容，此后修改原文件不会更新已保存项；需要更换内容时应重新导入。

### 导入器接受的内容

| 项目 | 要求 |
| --- | --- |
| 文件 | 不超过 128 KiB 的 UTF-8 文本；一个 `[Interface]`，后接一个 `[Peer]`。 |
| 密钥 | 服务商提供的配套密钥，为非全零、32 字节的 Base64 编码值。 |
| Interface 字段 | `PrivateKey`、`Address`，以及可选的 `DNS`、`MTU`。 |
| Peer 字段 | `PublicKey`、`Endpoint`、`AllowedIPs`，以及可选的 `PresharedKey`、`PersistentKeepalive`。 |
| 地址与 DNS | 每种 IP 地址族最多一个接口地址；DNS 必须填写 IP 地址。 |
| 不支持的设置 | 多个 Peer、`PostUp`/`PostDown` 等钩子，以及 `Table` 等平台专用的 `wg-quick` 路由指令。 |

校验失败时，按字段及行号提示检查：下载的是否为 WireGuard `.conf`、来源是否正确、
文本是否完整。必要时重新下载标准配置，不要猜测替代密钥或仅为通过校验而删除不理解的设置。

![粘贴完整的 WireGuard 配置，点击“检查配置”，确认后保存。](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/wireguard-import-zh.png)

粘贴完整的 WireGuard 配置，点击“检查配置”，确认后保存。

## 4. 选用、应用并连接

1. 打开**启用链式代理**。
2. 在**已保存的配置**中选中 Proton 配置。仅切换出口来源只会改变正在浏览的列表。
3. 点击**应用修改**；已连接时按钮为**应用并重新连接**，会中断现有应用连接。
4. 如果正在使用 L4，配置会标记为**不支持 L4**。点击**关闭 L4 并应用**，
   切换到兼容的数据平面并应用出口。
5. 如果原本未连接，回到首页连接。未连接时应用设置只保存选择，不会启动连接。

打开**代理**，在**本机流量**中开启 Windows／Linux 的**虚拟网卡**或 Android 的 **VPN**。
SOCKS5 与 HTTP 在各自分组顶部提供开关，开启后需为目标应用配置代理。
仅使用本地代理时关闭虚拟网卡／VPN。所有输出均关闭时，连接不会为应用提供访问入口。
Android 弹出 VPN 授权时按提示授权；如果启用了**分应用代理**，记得勾选用于验证的应用。

等待链式代理页面的**当前连接**显示 Proton 配置已连接。首页会以
`WARP → <配置名称>` 标识链路。**已保存的选择**描述保存的设置，**当前连接**描述
正在运行的配置。WARP RTT 仅衡量 WARP 这一段，不是整条链路的延迟。

![保存后选用配置，开启链式代理并应用修改。](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/wireguard-zh.png)

保存后选用配置，开启链式代理并应用修改。

## 5. 确认最终出口

链路显示已连接后再检查。用于检查的目标不能命中直连规则，应用或重连后应发起新请求。

### 使用 VPN 输出

在经过 Usque 的浏览器中打开 [ip.me](https://ip.me)。Android 开启分应用筛选时，
必须包含此浏览器。将显示的公网 IP 与 Usque 的最终出口信息及所选 Proton 服务器地区核对。

### 仅使用 SOCKS5 输出

未配置代理的浏览器无法验证这条链路。在 Windows 上，使用默认本地监听地址且未启用
代理认证时，可运行以下命令；Linux 使用相同参数的 `curl`：

```powershell
curl.exe --proxy socks5h://127.0.0.1:1080 --noproxy localhost https://ip.me
```

如果修改过监听地址或端口，请替换为实际值。`socks5h` 将目标域名交给代理解析；
`--noproxy localhost` 避免已有 `NO_PROXY` 设置让此次检查绕过代理。
如果启用了代理认证，请使用已配置凭据的客户端，不要将凭据贴进公开命令或报告。
Android/TV 可使用支持 SOCKS5 和远程 DNS 的应用或浏览器，从已配置的应用中发起请求。

命令输出为公网 IP，可能不同于 WireGuard 的 `Endpoint` 地址。应结合链路实时状态判断，
不能仅凭 IP 数据库中的机构名或地区断定使用了哪条隧道。意外看到本地运营商或仅 Cloudflare
出口时，按下方表格排查。

一个 IPv4 查询结果不能验证 IPv6、DNS 或断网保护。请求成功是连通性检查，不能替代完整泄漏测试。

## 6. DNS、IPv6 与 MTU

- **DNS：**保留 Proton 提供的 DNS IP。Usque 通过最终隧道发送远程查询，并检查 DNS
  是否受最终地址族和 `AllowedIPs` 支持。显式指定的 DNS 不可用时，不会悄悄换成物理网络
  DNS；隧道已连接也可能没有可用 DNS。显式设置的本地/代理 DNS 和直连 DNS 各有策略，
  请检查之前是否设置了覆盖项。
- **AllowedIPs 与 IPv6：**`0.0.0.0/0` 覆盖 IPv4，`::/0` 覆盖 IPv6。IPv6 还需要已分配
  的 IPv6 隧道地址及服务器支持，仅加上 `::/0` 并不够。保留服务商当前提供的设置。
  部分范围会限制出口可访问的目标；未覆盖的代理目标会被拒绝，显式直连规则继续按其自身
  逻辑生效。旧配置缺少 IPv6 时，重新下载当前配置并检查地址与范围。
- **MTU：**首次导入先保留下载值。未指定时，Usque 的 WireGuard 接口默认使用 1280，
  显式值允许 1280–9000；链路中的 WARP 段单独使用 1280 字节 MTU。
  Usque 会为 WireGuard over H3 限制 TCP MSS，但这不证明所有路径上的 UDP 大包均可用。
  修改前先查阅[链式代理参考](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/CHAIN_PROXY.md)，
  修改原文件后需要重新导入。

按国家直连规则可能让流量绕过两段隧道，并默认使用系统 DNS。判断结果时，请同时检查
[直连 DNS](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/encrypted-direct-dns.md)
和绕过设置。

## 7. 排障与更换出口

| 现象 | 下一步 |
| --- | --- |
| 配置已保存，首页仍显示普通 WARP | 开启链式代理，选中已保存配置、应用并连接。检查“当前连接”，不能只看“已保存的选择”。 |
| WireGuard 来源不可用 | 检查是否有受支持的 Usque 正式更新；不要用 WARP via WireGuard 代替导入 Proton 配置。 |
| 导入失败 | 核对来源、UTF-8 编码、大小和字段/行号提示。使用单 Interface、单 Peer，必要时重新下载标准 `.conf`。 |
| 提示不支持 L4 | 点击“关闭 L4 并应用”。WireGuard 需要 CONNECT-IP H3/H2。 |
| WARP 已连接，随后链路失败或超时 | 查看链式页面的错误，核对配置是否仍有效、服务器是否可用；必要时下载另一台 Proton 服务器的配置并选用。WARP 连通不代表 Proton 连通。 |
| 已连接，但无法解析域名 | 检查显示的 DNS、地址族、AllowedIPs 及本地/代理 DNS 覆盖项。重新导入服务商配置恢复设置，不要仅为回退到物理网络而删除 DNS。 |
| 公网 IP 未变化或不是预期出口 | 检查请求是否使用 VPN 或显式代理、Android 是否包含该浏览器、目标是否命中绕过规则。确认实时配置后发起新请求。 |
| 部分网站或大流量传输卡住 | 在“设置 → 高级网络设置”选择 HTTP/2，应用并重新连接，再重试相同请求。参考 MTU 说明；这改变外层传输，不改变 Proton 的 WireGuard 端点。 |

需要更多信息时，可使用[网络诊断](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/network-doctor.md)。
标准检查读取本地状态，深度检查可进一步检查连通性；仍需在使用的应用中确认最终出口。

更换服务器时，导入另一份 `.conf`，选中并应用。返回普通 WARP 时，关闭**启用链式代理**
并应用；未连接时回首页连接。关闭链式代理后，流量路径将不再包含 Proton VPN。
删除配置前，需要清除或替换待应用/已保存的选择，并结束使用该配置的连接。
删除已保存项不会删除下载的原文件。

终止性链路故障会停止整条连接，并保留选择与错误；Usque 不会自动继续使用仅 WARP 模式。
这不代表 VPN 进程结束后所有应用仍被阻断。Android 如需这一阻断策略，应启用系统的
**始终开启的 VPN**和**屏蔽未使用 VPN 的所有连接**，操作见
[Android 设置](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md#android-and-android-tv)。
仅使用本地代理不能提供系统级 VPN 断网保护。

此方案不提供 Proton 官方应用的全部功能，也不承诺提速或流媒体可用性。Usque 与
Cloudflare 或 Proton 无隶属关系。疑似泄漏或凭据暴露请按
[安全策略](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/SECURITY.md) 私密报告，
不要附带私钥或完整配置。
