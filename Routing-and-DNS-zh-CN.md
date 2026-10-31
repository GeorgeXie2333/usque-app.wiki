# 分流与 DNS

[Wiki 首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS) · **简体中文**

适用于 **Usque v0.3.3 正式版**。分流和 DNS 设置由各 WARP 账号共享。
启用链式出口不会覆盖显式直连规则或 Android 分应用排除。

## 1. 添加自定义规则

打开**设置 → 分流设置 → 自定义分流规则**，添加单条目标，或使用**粘贴规则**，
每行一个域名、IP 或 CIDR。选择单条或批次的动作，再点击**应用修改**：

| 动作 | 预期路径 | 示例 |
| --- | --- | --- |
| 直连（DIRECT） | 在隧道外使用受保护的 TCP／UDP 直连出口 | `example.com` 及其子域名绕过 WARP 与链式出口 |
| 拦截（REJECT） | 拒绝匹配目标 | `ads.example.com` 拦截该子域名 |
| 代理（PROXY） | 使用当前隧道及所选链式出口 | `service.example.com` 覆盖较宽泛的直连规则或 Ads 匹配 |

示例使用虚构目标帮助理解。目标框只填目标，动作在界面选择，
不要粘贴动作前缀、URL、路径、端口、通配符或正则表达式。

更具体的域名和更长的 IP 前缀优先，与列表顺序无关。例如 `REJECT ads.example.com`
可以与更宽泛的 `DIRECT example.com` 共存。同一个规范化目标配置不同动作会阻止保存，
请修正高亮行；相同规则会合并。即使域名例外允许访问，显式 IP REJECT 仍会阻止对应连接地址。

修改自定义规则后，请阅读应用结果和待应用提示，
按要求重新连接；保存规则不代表已经生效。国家、局域网和 DNS 设置也遵循各自的应用与重连要求。
详见 [v0.3.3 分流参考](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/ROUTING.md)。

DIRECT 表示路由偏好，不保证直连失败后绝不经过隧道。本版对适用的失败保留受保护的隧道回退，
已知物理网络不支持的地址族则在本地失败。REJECT 不会回退到其他路径。

![为每个目标选择直连、拦截或代理；更具体的规则优先。](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/routing-zh.png)

为每个目标选择直连、拦截或代理；更具体的规则优先。

## 2. 启用按国家直连或局域网访问

在**分流设置 → 国家／地区**下载所需国家的 GeoIP 数据，打开对应开关并应用。
GeoSite 国家域名分类为可选；没有域名分类时，IP 目标仍可匹配 GeoIP，但不会按国家域名匹配。
未知目标继续走隧道，仅下载数据不会自动开启直连。必需数据缺失或损坏会阻止使用，
更新失败会保留上次有效缓存。

访问本地设备时，打开**设置 → 高级网络设置 → 路由与保护 → 允许访问局域网**，
应用并按提示重连。此设置为受支持输出的局域网目标选择直连路径，
不会让其他设备自动获得本机代理访问权；进入 Usque 的流量仍优先遵循显式规则和 Ads。

## 3. 开启广告拦截或添加例外

在分流设置打开**广告与跟踪拦截**并应用，缺少的规则会自动下载、校验。
首次下载失败时，偏好可能已保存但拦截仍未生效，请查看状态并点击**重试**。
**规则详情**提供来源、时间和**立即更新**。

启用后，应用在相关启动／连接事件检查是否到期；成功后间隔七天，检查失败后一小时重试，
不会唤醒已关闭的应用。Ads 维护只更新 GeoSite，不更新国家 GeoIP。
有效的广告规则变更对新请求生效，无需重连，但不会强制中断已有流或清空应用 DNS 缓存。

误拦截时，添加自定义 **PROXY** 域名规则可让站点继续走隧道；明确希望直连时才使用 **DIRECT**。
该自定义规则仍须按 v0.3.3 的通常流程应用。域名例外无法覆盖显式 IP 拒绝；
规则库不可用也不能视为广告拦截已生效。

## 4. 按路径选择 DNS 设置

| DNS 设置 | 位置 | 控制范围 |
| --- | --- | --- |
| 直连 DNS | **设置 → 高级网络设置 → 直连 DNS** | 国家／自定义域名 DIRECT 规则的查询；默认使用当前网络 DNS，在 VPN 外发送匹配查询 |
| WARP DNS | **设置 → 高级网络设置 → WARP DNS** | WARP 隧道及链式底层连接的域名查询，可选普通 DNS、DoH、DoT |
| 最终链式出口 DNS | 所选链式配置／服务商 | 最终出口的查询；修改 WARP DNS 不会覆盖此策略 |

![WARP DNS 与直连 DNS 分别设置；选择 DoH 后填写地址，并点击“应用修改”。](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/dns-zh.png)

WARP DNS 与直连 DNS 分别设置；选择 DoH 后填写地址，并点击“应用修改”。

配置加密**直连 DNS**时，选择 DoH 或 DoT，填写服务商参数并应用。
DoH 填完整 HTTPS 地址，例如 `https://cloudflare-dns.com/dns-query`；
DoT 填证书域名，例如 `one.one.one.one`，端口为 `853`。
两者均需 1～8 个属于该解析器的引导 IP，例如 Cloudflare 的 `1.1.1.1` 与 `2606:4700:4700::1111`。
新的加密草稿预填 Cloudflare，已有值保持不变；选择并应用其他模式前，默认仍为当前网络 DNS。
加密服务商可看到所解析域名，连接失败不会回退明文。
字段说明见[直连 DNS 指南](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/encrypted-direct-dns.md)。

配置 **WARP DNS**时，选择普通 DNS、DoH 或 DoT，再点击**应用修改**；
已建立会话的 DNS 变更会重连。本地代理通常经当前出口解析，旧版保存的本地／服务器解析覆盖仍保留。
代理页已不再提供 DNS 设置，详见 [WARP DNS](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/WARP_DNS.md)。

**HTTP／SOCKS5 链式出口**默认经该代理使用校验 TLS 的 Cloudflare DoH，
显式自定义／非默认继承 DNS 保留 TCP。这是最终出口策略，不是回退到物理网络 DNS。
详见[链式 DNS 选择](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/CHAIN_PROXY.md#http-and-socks5-exits--http-与-socks5-出口)。

应用自行使用加密 DNS 时可能隐藏域名，Usque 只能按 IP 规则判断捕获的流量；这些设置不是全系统防火墙。
请用新请求检查。设置待应用或解析失败时，见[排障指南](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)。
