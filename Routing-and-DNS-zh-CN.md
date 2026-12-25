# 分流与 DNS

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS) · **简体中文**

本页适用于 Usque v0.4.1。分流就是为指定网站选择“直接访问”“拦截”或“使用 Usque 连接”。如果没有特别需要，先保持默认设置即可。

## 给网站添加一条规则

1. 打开**设置 → 分流设置 → 自定义分流规则**。
2. 添加一个网站域名，例如 `example.com`。只填写域名，省略 `https://`、路径和端口。
3. 选择需要的动作：
   - 选择 **直连** 会尝试不经过 Usque 的连接访问。
   - 选择 **拦截** 会阻止访问。
   - 选择 **代理** 会使用 Usque 当前连接访问。
4. 点击**应用修改**，阅读结果；如果页面要求重新连接，请按提示操作。
5. 在使用 Usque 的浏览器中重新打开网站，检查结果。

例如，可以为 `example.com` 设置直连，再为 `ads.example.com` 设置拦截；更具体的域名规则优先。同一个目标不能同时保存互相冲突的动作。

直连是路径选择，并不保证失败时绝不会通过 Usque 连接；拦截则不会改用其他路径。使用其他出口或场景时，已设置的直连规则仍然有效。

## 搜索规则与检查生效时间

可保存最多 **4,096 条域名规则**和 **4,096 条 IP 地址或网段规则**。所有目标规范化后的总长度上限为 384 KiB。列表超过 50 条时会出现搜索框，每次显示 100 条。

连接稳定时，应用自定义规则并收到成功提示后，新连接就会按新规则处理。例如，正在下载的文件可以继续走旧路径，而新建的连接会用新规则。如果界面提示待应用，请先按提示操作，再检查结果。在 Android 上，只有经过 Usque 的应用才会受这些规则影响。[选择哪些 Android 应用使用 VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN-zh-CN)

需要按 Windows 程序设置直连时，请看[分应用直连](https://github.com/GeorgeXie2333/usque-app/wiki/Windows-per-app-routing-zh-CN)。要更改隧道流量的 WARP 出口国家，请[在首页选择出口](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit-zh-CN)。按国家直连会让匹配的流量绕过隧道。

## 开启广告拦截

在**设置 → 分流设置**中开启**广告与跟踪拦截**并应用。首次使用需要下载规则；如果下载失败，请查看页面状态并重试，开启开关本身不代表拦截已经生效。

如果某个网站被误拦截，可以为它添加一条**代理**规则并应用，然后重新打开网站。只有确实希望该网站不使用 Usque 时才选**直连**。

Usque 支持下载压缩的分流和广告拦截规则。更新失败时，已有规则继续生效。可打开**规则详情**查看状态并重试。

## 按国家或地区直连

如果希望特定国家或地区的网站尽量直接访问，在**分流设置 → 国家／地区**下载需要的规则，打开对应开关并应用。仅下载不会自动开启；请查看页面状态，按提示重新连接。无法识别归属的目标仍会使用 Usque 连接。

## 允许访问家里的设备

如果需要访问同一网络中的打印机或其他设备，可打开**设置 → 高级网络设置 → 路由与保护 → 允许访问局域网**，应用并按提示重新连接。这个选项不会自动允许其他设备使用你的本地代理。

## DNS 是什么？需要改吗？

DNS 可以理解为将网站名称转换为地址的查询服务。新用户通常不需要更改。

直连规则默认使用当前网络的 DNS，当前网络的服务商可能看到这些网站名称。如有隐私要求，可在**设置 → 高级网络设置 → 直连 DNS**中选择加密方式，按服务商提供的信息填写并应用。更改前请查看[直连 DNS 说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/encrypted-direct-dns.md)。

**WARP DNS**控制使用 WARP 的查询，位置在**设置 → 高级网络设置 → WARP DNS**。如果还使用了其他出口，该出口可能有自己的 DNS 设置；更改 WARP DNS 不会替它修改。

规则或设置应用后，请重新发起请求。某些应用自己处理网站名称，可能不会按域名规则工作。遇到问题可先撤回刚才的修改，再查看[常见问题](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)；更多说明见[分流参考](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/ROUTING.md)。

## 让 WARP 出口仅使用 IPv4

打开**设置 → 高级网络设置 → WARP 出口 IP 版本**，选择**仅 IPv4**并点击**应用修改**。独立的 WARP 连接会重连。所有账号和场景共用此设置。请使用能通过 IPv4 访问的 DNS。仅支持 IPv6 的网站将无法通过 WARP 访问。直连规则和链式出口仍沿用各自的设置。要恢复默认，选择**双栈（IPv4 和 IPv6）**并应用。[IP 版本说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/NETWORK_SETTINGS.md)

## 访问 Zero Trust 私网

请先确认组织已配置远端网络路由，再选择 Zero Trust 账号。使用 CONNECT-IP VPN、Kill Switch、隧道 DNS 和远程代理 DNS，关闭链式代理。在**设置 → 高级网络设置 → Zero Trust 私网**中以 CIDR 格式填写获准访问的网段。另起一行填写域名后缀和私网 DNS 服务器 IP，中间用空格隔开。应用后等待重连。

这项实验性功能的规则仅保存在本机当前账号下。如果只需主动访问其他设备，请保持**允许 WARP-to-WARP 入站连接**关闭。[私网路由、DNS 与入站访问](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/ZERO_TRUST_EXPERIMENTAL.md#reach-a-private-network) · [从桌面端共享服务](https://github.com/GeorgeXie2333/usque-app/wiki/Cloudflare-Tunnel-zh-CN)
