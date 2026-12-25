# Usque 使用指南

[English](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **简体中文**

Usque 可以帮助你使用 Cloudflare WARP 连接网络。本指南适用于 **Usque v0.4.1**，从下载安装到解决常见问题，按步骤操作即可。

Usque 是独立开发的软件，与 Cloudflare 和 Proton 没有隶属关系。

> **从 v0.4.0 或更早版本升级？** 请先[备份旧版安装、用户数据和系统保护的凭据](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN#升级前先备份)。首次启动会将配置迁移到 schema 31，旧版无法读取。仅导出 `config.json` 无法完整恢复。

## 第一次使用

1. 打开 [v0.4.1 下载页面](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.4.1)，选择你的设备对应的安装包。
2. 按[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)安装软件、设置账号并连接。
3. 打开浏览器或其他应用，确认它确实使用了 Usque 的连接。

| 设备 | 系统要求 | 下载什么 |
| --- | --- | --- |
| Windows | Windows 10 2004 或更新版本 | 支持 x64-v2 的 64 位电脑选 Windows x64-v2 EXE；ARM 电脑选 Windows ARM64 EXE |
| Mac | macOS 13 或更新版本 | Apple 芯片选 macOS arm64 DMG；Intel 芯片选 macOS x86_64 DMG |
| Linux | Ubuntu 22.04、Debian 12 或受支持的 Fedora 及更新版本 | 参见 [Linux 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN) |
| Android 手机、平板和电视 | Android 8.0 或更新版本 | 选对应设备的 APK；不清楚时选 universal APK |

Windows 手动安装请选择 EXE，MSI 由应用内更新使用。安装前，请用 `SHA256SUMS` 核对文件并验证签名。[安装与验证说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md#verify-before-installing)

> **Mac 用户**可以在首次引导或设置中安装后台服务，然后使用系统级 VPN 或系统代理。只想让个别应用走代理时，可直接使用本地 HTTP 或 SOCKS5。[Mac 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup-zh-CN)

## 想做什么？

| 我想…… | 打开 |
| --- | --- |
| 安装并建立第一次连接 | [快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN) |
| 切换默认 WARP、WARP 出口地区或链式代理 | [选择出口](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit-zh-CN) |
| 仅在本次连接中允许指定 Windows 程序直连 | [Windows 分应用直连](https://github.com/GeorgeXie2333/usque-app/wiki/Windows-per-app-routing-zh-CN) |
| 从桌面端共享私网服务或网站 | [Cloudflare Tunnel](https://github.com/GeorgeXie2333/usque-app/wiki/Cloudflare-Tunnel-zh-CN) |
| 在 Mac 上开启系统级 VPN 或为单个应用设置代理 | [Mac 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup-zh-CN) |
| 在 Linux 上安装和连接 | [Linux 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN) |
| 保存常用设置，一键切换 | [使用场景](https://github.com/GeorgeXie2333/usque-app/wiki/Scenes-zh-CN) |
| 让部分网站直连或拦截广告 | [分流与 DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS-zh-CN) |
| 在设备之间迁移 WARP 账号 | [导入与导出账号](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer-zh-CN) |
| 测试 WARP 端点，在首页切换 | [端点订阅](https://github.com/GeorgeXie2333/usque-app/wiki/Endpoint-subscriptions-zh-CN) |
| 选择哪些 Android 应用走 VPN | [Android 分应用 VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN-zh-CN) |
| 按国家自动选用或手动指定志愿者服务器 | [VPN Gate](https://github.com/GeorgeXie2333/usque-app/wiki/VPN-Gate-zh-CN) |
| 在 WARP 之后使用 Proton VPN | [登录 Proton](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN-zh-CN) · [导入 Proton 配置](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN) |
| 解决无法连接、更新或卸载的问题 | [常见问题与升级](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN) |

Cloudflare Tunnel 使用的 `.utb` 连接器由应用下载。[社区 iOS 版](https://github.com/huangyebiaoke/usque-ios) 由社区独立维护，需要自行签名 IPA。

## 使用前要知道

- 显示“已连接”表示 Usque 已连接到 WARP。要让某个应用使用它，还要打开相应的 VPN 或代理，并检查该应用的设置。
- 仅使用本地代理时，只有设置了代理的应用会使用 Usque；其他应用可能继续使用原来的网络。
- 发布问题时不要公开密码、私钥、完整配置或未经检查的诊断包。疑似隐私或安全问题请按照[安全说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/SECURITY.md)私下报告。

需要更多资料时，可查看 [v0.4.1 文档目录](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/README.md)。
