# Usque 使用指南

[English](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **简体中文**

Usque 是面向 **Windows、Linux、Android 和 Android TV** 的非官方 Cloudflare WARP
客户端，以 Rust MASQUE 引擎和原生 Flutter 界面提供系统 VPN／虚拟网卡、SOCKS5 与 HTTP 输出。

本 Wiki 以 **v0.3.3 正式版**为准，请从[该 Release](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.3)
下载并校验安装包。下方参考文档均对应此版本。

![首页集中显示连接状态、所选账号和常用输出开关。](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/home-zh.png)

首页集中显示连接状态、所选账号和常用输出开关。

## 从这里开始

| 设备 | 最低系统 | 安装包 |
| --- | --- | --- |
| Windows | Windows 10 2004，Build 19041；x64 需支持 x86-64-v2 的 CPU | 原生 x64-v2 或 ARM64 EXE；MSI 仅供应用内更新 |
| Linux | Ubuntu 22.04+、Debian 12+、受支持的 Fedora；systemd | 通用 amd64 或 arm64 的 AppImage、deb 或 rpm |
| Android / Android TV | Android 8.0，API 26 | arm64-v8a、x86_64 或 armeabi-v7a APK；不清楚 ABI 时使用通用 APK |

1. 选择正式安装包，安装前核对文件哈希与签名身份；Linux 还需验证签名清单。
2. 完成引导并注册个人版 WARP 账号，可选填 WARP License Key；不支持导入新的 WARP Secret。
3. 打开**代理**选择 VPN／虚拟网卡或本地代理输出，再到主页连接。
   WARP 连接已建立、输出已开启、应用确实使用该输出，是三个不同的状态。

控件位置、默认值与连接检查见[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)。
安装、升级与卸载见 [v0.3.3 安装指南](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md)。

## 选择可选的链式出口

```text
应用 → WARP / MASQUE → 所选链式出口 → 互联网
```

在**代理 → 链式代理**选择 OpenVPN、WireGuard、WARP via WireGuard、Proton VPN、
VPN Gate、HTTP 或 SOCKS5，链式代理默认关闭。保存配置或浏览来源不会建立连接，
还需选用、应用并检查**当前连接**；显式直连规则仍然生效。

使用 Proton VPN 时，按操作方式选择教程：

- [原生 Proton VPN（实验性）](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN-zh-CN)：
  在应用内准备游客／账号，完成人工验证并选择节点。
- [导入 Proton WireGuard 配置](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN)：
  下载自己的 `.conf`，在 **WireGuard** 中导入，再选用并应用。

这两种 WireGuard 方式均不支持实验性 L4。其他出口的 DNS 和流量限制见
[链式代理参考](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/CHAIN_PROXY.md)。

## 按任务查找指南

| 任务 | 指南 |
| --- | --- |
| 首次连接或使用本地代理 | [快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN) |
| Linux 安装、钥匙串和后台服务 | [Linux 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN) |
| 选择直连、拦截、代理目标并配置 DNS | [分流与 DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS-zh-CN) |
| 排查连接、升级或恢复问题 | [排障与升级](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN) |
| 生成或导入 WARP WireGuard 出口 | [WARP via WireGuard](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/WARP_WIREGUARD.md) |
| 了解实验性 L4 的 TCP 限制 | [L4 参考](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/L4_PROXY.md) |
| 查找技术参考 | [v0.3.3 文档索引](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/README.md) |

## 保护范围与求助

仅使用本地代理时，只覆盖已配置代理的应用，不能提供系统级 VPN 断网保护。
Android 若需在 VPN 进程结束后继续阻止流量，须同时开启系统的**始终开启的 VPN**和
**阻止未使用 VPN 的连接**，详见 [Android 设置](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md#android-and-android-tv)。

普通问题请先搜索 [Issues](https://github.com/GeorgeXie2333/usque-app/issues)，报告版本、平台、
输出模式和脱敏后的错误。不要公开私钥、真实 VPN 配置或原始诊断包。疑似流量泄漏、凭据暴露
或其他漏洞，请按[安全策略](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/SECURITY.md)私密报告。
贡献者请遵循[当前贡献规则](https://github.com/GeorgeXie2333/usque-app/blob/main/CONTRIBUTING.md)。

Usque 与 Cloudflare 或 Proton 无隶属或背书关系。本版不提供 macOS 或 iOS 应用。
