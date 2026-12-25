# Mac 入门

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup) · **简体中文**

Usque v0.4.1 支持 macOS 13 及更新版本。你可以用系统级 VPN 按分流规则接管流量，也可以让遵循 macOS 代理设置的应用使用系统代理，或只给单个应用设置本地代理。

> **从 v0.4.0 或更早版本升级？** 请先[备份旧版安装、用户数据和系统保护的凭据](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN#升级前先备份)。首次启动会将配置迁移到 schema 31，旧版无法读取。仅导出 `config.json` 无法完整恢复。

## 1. 下载安装

1. 在 Mac 上打开苹果菜单，选择**关于本机**，查看使用的是 Apple 芯片还是 Intel 处理器。
2. 打开 [v0.4.1 下载页面](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.4.1)的 **Assets**，Apple 芯片下载 macos-arm64 DMG，Intel 处理器下载 macos-x86_64 DMG。
3. 按[安装说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md#verify-before-installing)核对文件和签名；有不一致时不要打开。
4. 打开 DMG，将 Usque 拖到“应用程序”，然后从“应用程序”打开。

DMG 使用项目的自签名证书，尚未经过 Apple 公证。请先核对文件和签名。如果 macOS 随后要求确认，可在系统设置中允许打开，系统安全功能保持开启即可。[核对 macOS 签名](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/CODE_SIGNING.md#configure-and-verify-macos-release-signing)

## 2. 设置并连接

### 使用系统级 VPN

1. 首次引导时，在权限页面安装 macOS 后台服务。如果当时跳过，打开 **设置 → macOS 后台服务 → 授权并安装**，按 macOS 的提示授予管理员权限。首次安装成功后，Usque 会自动重新打开。
2. 设置个人版 WARP 账号，或[导入已有账号](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer-zh-CN)。在 **代理 → 本机流量** 中开启 **虚拟网卡**。
3. 回到 **首页** 点击 **连接**。等到显示 **已连接**，用一个受分流规则管理的浏览器打开网站。如果虚拟网卡开关不可用，请到设置中查看后台服务状态。更新过服务后，请重新打开 Usque。

### 使用 macOS 系统代理

安装上述后台服务，在 **代理** 中同时开启 **HTTP 代理** 和 **系统代理**，然后连接。遵循 macOS 代理设置的应用就能使用 Usque。如果只想用系统代理，虚拟网卡可以保持关闭。

### 只给一个应用设置本地代理

跳过后台服务也能使用本地 HTTP 或 SOCKS5 代理。先设置 WARP 账号，在 **代理** 中开启需要的代理，再从首页连接。打开目标应用的代理设置，填写对应地址。

| Usque 中开启的选项 | 应用中填写的地址 | 端口 |
| --- | --- | --- |
| SOCKS5 代理 | 127.0.0.1 | 1080 |
| HTTP 代理 | 127.0.0.1 | 8080 |

这些是默认值；如已修改，请使用 Usque **代理**页面显示的值。使用 SOCKS5 时，如果应用提供“通过代理解析域名”或类似选项，请开启。应用如果不能设置代理，以上步骤无法让它自动使用本地代理。

### 以 Firefox 为例

1. 在 Usque 中开启 **HTTP 代理**并保持连接。上面列出的 8080 是默认端口。
2. 打开桌面版 Firefox 设置，搜索“代理”，进入连接设置。[Firefox 官方说明](https://support.mozilla.org/zh-CN/kb/connection-settings-firefox)
3. 选择“手动配置代理”，在 HTTP 代理处填写 127.0.0.1，端口填写 8080，并勾选“也将此代理用于 HTTPS”。如果你修改过 Usque 的地址或端口，请填写修改后的值。
4. 保存后，在 Firefox 中打开网站。如果 Usque 关闭或断开，Firefox 可能无法联网；不再需要时，将 Firefox 的代理设置恢复为修改前的选项。

## 3. 检查结果

用一个正在使用 VPN 或代理的应用打开网站。可到 [ip.me](https://ip.me) 查看这次请求的公网地址。如果地址与预期不符，先查看直连规则。使用系统代理时，检查应用是否跟随 macOS 的代理设置。使用本地代理时，检查填写的地址和端口。

只使用本地代理时，没有设置代理的应用仍可能使用原来的网络；它也不提供系统级 VPN 断网保护。一次网页检查不能证明其他应用或所有网络请求都经过 Usque。

Mac 上可使用普通 Proton 账号登录和身份验证器验证码。Mac 版没有游客注册和内置验证浏览器。如果登录要求网页验证，可改用 Proton 提供的 WireGuard 或 OpenVPN 配置。[导入 Proton WireGuard 配置](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN)

遇到问题请查看[常见问题与升级](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)。
