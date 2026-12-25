# 导入 Proton VPN 配置

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE) · **简体中文**

本教程适用于 Usque v0.4.1。它使用你从 Proton 下载的 WireGuard 配置，让使用 Usque 的应用先经过 WARP，再尝试使用 Proton VPN。已有的直连规则和 Android 分应用选择仍会生效。

## 准备

- 按[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)安装 Usque，设置 WARP 账号，并先确认普通连接可以使用。
- 准备一个能够下载 WireGuard 配置的 Proton VPN 账号。可用节点取决于账号。
- 如果下载的是 Proton 的 OpenVPN 文件，请在 **代理 → 链式代理 → OpenVPN** 中导入。下文步骤使用 WireGuard 的 `.conf` 文件。[链式代理说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/CHAIN_PROXY.md)
- 配置文件包含私钥，请妥善保管，不要发送给别人，也不要发布截图或完整文件。

## 1. 从 Proton 下载配置

1. 登录 [Proton VPN 账号页面](https://account.protonvpn.com/)。
2. 进入 **Downloads → WireGuard configuration**（下载 → WireGuard 配置），填写名称，选择设备和服务器。Android TV 可选择 Android。
3. 点击 **Create**（创建），等待生成后点击 **Download**（下载），保存 .conf 文件。Proton 可能调整页面，以其[当前下载说明](https://protonvpn.com/support/wireguard-configurations)为准。

保留文件原有内容，不要删除看不懂的项目或复制别人的配置。此方式不需要在 Usque 中填写 Proton 密码。

## 2. 导入 Usque

1. 打开**代理 → 链式代理**，在**出口来源**中选择 **WireGuard**。不要选择名称相近的 **WARP via WireGuard**。
2. 点击**导入文件**并选择下载的 .conf 文件；也可以选择**粘贴配置**，粘贴完整内容后点击**检查配置**。Android TV 没有文件选择器时可使用粘贴。
3. 查看提示，起一个容易辨认的名称，点击**保存配置**。

保存只把配置加入列表，不会自动连接。如果检查失败，请根据提示确认文件完整且来自 Proton，必要时重新下载；不要为了通过检查而随意删除内容。

## 3. 选择、应用并连接

1. 在链式代理页面开启**启用链式代理**，选中刚保存的配置。
2. 点击**应用修改**；如果已经连接，按提示选择**应用并重新连接**。这可能短暂中断正在使用网络的应用。
3. 如果提示不支持 L4，按页面提示点击**关闭 L4 并应用**。
4. 如果之前没有连接，回到首页点击**连接**。
5. 等待链式代理页面的**当前连接**显示所选配置，再从使用 Usque 的应用打开网站。

Mac 可以在安装后台服务后启用系统级 VPN，也可以为浏览器设置本地代理。Android 请确认测试用的浏览器走 VPN。如果使用 **绕过选中的应用**，请让这个浏览器保持未勾选。[Mac 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup-zh-CN) · [Android 分应用 VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN-zh-CN)

也可以在该浏览器中访问 [ip.me](https://ip.me) 查看这次请求对外显示的地址；该网站会收到请求。一次检查不能证明其他应用、DNS 或断网保护的情况。

以后要再次使用这份配置，点击首页的出口，在**链式代理**中选择已保存的 WireGuard 配置。已连接时会立即重连。如果希望按城市浏览节点，可以在 Usque 中[登录 Proton VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN-zh-CN)。

## 连接不成功怎么办？

- 仍显示普通 WARP：检查是否开启链式代理、选中保存的配置并应用，再查看**当前连接**。
- 导入失败：确认文件是 Proton 提供的 WireGuard 配置，并按提示重新下载。
- WARP 已连接但 Proton 失败：查看页面错误，检查配置和节点是否仍可用，必要时下载另一节点的配置并重新导入。
- 网站地址没有变化：确认浏览器使用了 VPN 或本地代理，并检查是否为该网站设置过直连。
- 需要回到普通 WARP：关闭**启用链式代理**并应用。

终止性链式故障不会自动切换为仅使用 WARP；遇到错误应先检查状态。此功能不承诺速度提升或特定网站可用。更多帮助见[常见问题](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)。
