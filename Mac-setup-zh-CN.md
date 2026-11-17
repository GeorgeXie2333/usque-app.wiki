# Mac 入门

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup) · **简体中文**

Usque v0.3.5 支持 macOS 13 及更新版本。正式版提供本地代理，不提供覆盖整台 Mac 的系统 VPN。

## 1. 下载安装

1. 在 Mac 上打开苹果菜单，选择**关于本机**，查看使用的是 Apple 芯片还是 Intel 处理器。
2. 打开 [v0.3.5 下载页面](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.5)的 **Assets**，Apple 芯片下载 macos-arm64 DMG，Intel 处理器下载 macos-x86_64 DMG。
3. 按[安装说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/INSTALLATION.md#verify-before-installing)核对文件和签名；有不一致时不要打开。
4. 打开 DMG，将 Usque 拖到“应用程序”，然后从“应用程序”打开。

安装包使用项目签名，尚未经过 Apple 公证，macOS 可能要求你明确确认是否打开。先核对文件，确认来源后再决定是否继续；不要为了安装而关闭系统安全功能。

## 2. 设置并连接

1. 打开 Usque，按提示完成 WARP 账号设置。
2. 打开**代理**，开启 **SOCKS5 代理**或 **HTTP 代理**。
3. 回到**首页**，点击**连接**，等待显示**已连接**。
4. 在你想使用 Usque 的应用里打开网络或代理设置，填写对应地址：

| Usque 中开启的选项 | 应用中填写的地址 | 端口 |
| --- | --- | --- |
| SOCKS5 代理 | 127.0.0.1 | 1080 |
| HTTP 代理 | 127.0.0.1 | 8080 |

这些是默认值；如已修改，请使用 Usque **代理**页面显示的值。使用 SOCKS5 时，如果应用提供“通过代理解析域名”或类似选项，请开启。应用如果不能设置代理，以上步骤无法让它自动使用本地代理。

### 以 Firefox 为例

1. 在 Usque 中开启 **HTTP 代理**并保持连接。上面列出的 8080 是默认端口。
2. 打开桌面版 Firefox 的设置，在“隐私与安全”中找到“代理设置”，点击“配置代理”。如果找不到，参见 [Firefox 官方说明](https://support.mozilla.org/zh-CN/kb/connection-settings-firefox)。
3. 选择“手动配置代理”，在 HTTP 代理处填写 127.0.0.1，端口填写 8080，并勾选“也将此代理用于 HTTPS”。如果你修改过 Usque 的地址或端口，请填写修改后的值。
4. 保存后，在 Firefox 中打开网站。如果 Usque 关闭或断开，Firefox 可能无法联网；不再需要时，将 Firefox 的代理设置恢复为修改前的选项。

## 3. 检查结果

在已经设置代理的应用中打开一个网站。也可以访问 [ip.me](https://ip.me) 查看这次请求对外显示的地址；该网站会收到你的请求。如果网站打不开，检查 Usque 是否已连接、相应代理开关是否开启，以及地址和端口是否一致。

只使用本地代理时，没有设置代理的应用仍可能使用原来的网络；它也不提供系统级 VPN 断网保护。一次网页检查不能证明其他应用或所有网络请求都经过 Usque。

Mac 版的 Proton 账号登录仍属实验性：不提供游客注册或内置验证窗口。如果登录要求浏览器人机验证，请取消并改用[导入 Proton 配置](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN)。真实账号与网络连接仍在验证中。

遇到问题请查看[常见问题与升级](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)。
