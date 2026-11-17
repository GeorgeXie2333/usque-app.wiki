# Usque 使用指南

[English](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **简体中文**

Usque 可以帮助你使用 Cloudflare WARP 连接网络。本指南适用于 **Usque v0.3.5**，从下载安装到解决常见问题，按步骤操作即可。

Usque 是独立开发的软件，与 Cloudflare 和 Proton 没有隶属关系。

## 第一次使用

1. 打开 [v0.3.5 下载页面](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.5)，选择你的设备对应的安装包。
2. 按[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)安装软件、设置账号并连接。
3. 打开浏览器或其他应用，确认它确实使用了 Usque 的连接。

| 设备 | 系统要求 | 下载什么 |
| --- | --- | --- |
| Windows | Windows 10 2004 或更新版本 | 支持 x64-v2 的 64 位电脑选 Windows x64-v2 EXE；ARM 电脑选 Windows ARM64 EXE |
| Mac | macOS 13 或更新版本 | Apple 芯片选 macOS arm64 DMG；Intel 芯片选 macOS x86_64 DMG |
| Linux | Ubuntu 22.04、Debian 12 或受支持的 Fedora 及更新版本 | 参见 [Linux 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN) |
| Android 手机、平板和电视 | Android 8.0 或更新版本 | 选对应设备的 APK；不清楚时选 universal APK |

安装前请按[安装说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/INSTALLATION.md#verify-before-installing)核对文件及签名。如果结果不一致，请停止安装。

> **Mac 用户请注意：** v0.3.5 的 Mac 版不提供覆盖整台电脑的系统 VPN。你需要让想使用 Usque 的应用使用本地代理，具体见 [Mac 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup-zh-CN)。

## 想做什么？

| 我想…… | 打开 |
| --- | --- |
| 安装并建立第一次连接 | [快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN) |
| 在 Mac 上选择安装包、设置应用 | [Mac 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup-zh-CN) |
| 在 Linux 上安装和连接 | [Linux 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN) |
| 保存常用设置，一键切换 | [使用场景](https://github.com/GeorgeXie2333/usque-app/wiki/Scenes-zh-CN) |
| 让部分网站直连或拦截广告 | [分流与 DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS-zh-CN) |
| 在 WARP 之后使用 Proton VPN | [登录 Proton（实验性）](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN-zh-CN) · [导入 Proton 配置](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN) |
| 解决无法连接、更新或卸载的问题 | [常见问题与升级](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN) |

## 使用前要知道

- 显示“已连接”表示 Usque 已连接到 WARP。要让某个应用使用它，还要打开相应的 VPN 或代理，并检查该应用的设置。
- 仅使用本地代理时，只有设置了代理的应用会使用 Usque；其他应用可能继续使用原来的网络。
- 升级到 v0.3.5 后，旧版无法直接读取更新后的设置。如果可能需要退回旧版，请先阅读[升级与备份](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN#升级前先备份)。
- 发布问题时不要公开密码、私钥、完整配置或未经检查的诊断包。疑似隐私或安全问题请按照[安全说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/SECURITY.md)私下报告。

需要更多资料时，可查看 [v0.3.5 文档目录](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/README.md)。
