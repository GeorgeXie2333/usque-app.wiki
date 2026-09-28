# Usque 使用指南

[English](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **简体中文**

Usque 是面向 **Windows、Android 和 Android TV** 的非官方 Cloudflare WARP 客户端。
它以 Rust MASQUE 引擎提供系统 VPN、SOCKS5 和 HTTP 代理，并使用原生 Flutter 界面。
本 Wiki 帮助你安装 Usque、完成首次连接，以及选择可选的链式出口。

本文以 **v0.2.8** 为基线。请从
[GitHub Releases](https://github.com/GeorgeXie2333/usque-app/releases) 下载安装包，
并查阅所安装版本的发布说明。下方产品使用说明链接固定到 v0.2.8 标签；开发分支文档
可能包含较新行为。

## 从这里开始

| 设备 | 最低系统 | 安装包选择 |
| --- | --- | --- |
| Windows | Windows 10 22H2，Build 19045 | x64-v2 或 ARM64 安装程序 EXE |
| Android / Android TV | Android 8.0，API 26 | arm64-v8a、x86_64 或 armeabi-v7a APK；不清楚 ABI 时使用通用 APK |

1. 下载匹配的正式安装包，按
   [安装与卸载指南](https://github.com/GeorgeXie2333/usque-app/blob/v0.2.8/docs/INSTALLATION.md)
   核对 SHA-256 和发布说明中的签名身份，再安装。
2. 打开 Usque，完成首次启动的权限与条款步骤，注册个人版 WARP 账号。
   WARP License Key 为可选项；当前不支持导入新的 WARP Secret。
3. 在**VPN 与本地代理**中选择应用的联网方式。VPN、SOCKS5 和 HTTP 默认开启，
   Windows 系统代理默认关闭。
4. 回到主页连接。Android 首次启用 VPN 时会请求系统授权；仅使用 SOCKS5/HTTP
   时无需 VPN 授权。

| 联网方式 | 使用方法 |
| --- | --- |
| VPN | 让系统流量经过 Usque，同时遵循直连规则和 Android 分应用设置。 |
| SOCKS5 | 在支持代理的应用中填写默认地址 `127.0.0.1:1080`，使用远程 DNS。 |
| HTTP 代理 | 在支持代理的应用中填写默认地址 `127.0.0.1:8080`；HTTPS 通过 CONNECT 访问。 |
| Windows 系统代理 | 先启用 HTTP 输出，再开启 Windows 系统代理选项，供遵循系统代理设置的应用使用。 |

这些输出共用一条连接。仅开启本地代理时，只有使用该代理的应用流量受其覆盖，
不能获得系统级 VPN 断网保护。

## 通过 WARP 连接 Proton VPN

**[教程：通过 WireGuard over MASQUE 连接 Proton VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN)**

让 WARP 承载通往 Proton VPN WireGuard 服务器的连接，以 Proton VPN 作为最终出口。
教程包含配置下载、在**代理 → 链式代理 → WireGuard**中导入、应用、出口验证和排障。
整条链路由 Usque 管理。

```text
应用 → WARP / MASQUE → Proton VPN / WireGuard → 互联网
```

## 按任务查找文档

| 任务 | 阅读文档 |
| --- | --- |
| 安装、校验、更新、卸载或恢复 | [安装与卸载](https://github.com/GeorgeXie2333/usque-app/blob/v0.2.8/docs/INSTALLATION.md) |
| 选择 OpenVPN、WireGuard、WARP via WireGuard 或 VPN Gate 出口 | [链式代理](https://github.com/GeorgeXie2333/usque-app/blob/v0.2.8/docs/CHAIN_PROXY.md) |
| 生成或导入 WARP WireGuard 出口配置 | [WARP via WireGuard](https://github.com/GeorgeXie2333/usque-app/blob/v0.2.8/docs/WARP_WIREGUARD.md) |
| 设置按国家直连使用的 DNS | [直连 DNS](https://github.com/GeorgeXie2333/usque-app/blob/v0.2.8/docs/encrypted-direct-dns.md) |
| 诊断连接并理解结果 | [网络诊断](https://github.com/GeorgeXie2333/usque-app/blob/v0.2.8/docs/network-doctor.md) |
| 排查安装、服务或权限问题 | [故障处理](https://github.com/GeorgeXie2333/usque-app/blob/v0.2.8/docs/INSTALLATION.md#troubleshooting) |
| 了解实验性 L4 模式及限制 | [L4 代理](https://github.com/GeorgeXie2333/usque-app/blob/v0.2.8/docs/L4_PROXY.md) |
| 查找技术规范和开发指南 | [文档索引](https://github.com/GeorgeXie2333/usque-app/blob/main/docs/README.md) |

启用链式出口后，显式直连规则仍然生效。按国家直连默认使用系统 DNS，可选的加密解析
方式见直连 DNS 指南。在 Android 上，若需在 VPN 进程结束后继续阻止流量，必须启用
系统的**始终开启的 VPN**和**阻止未使用 VPN 的连接**，参见
[Android 设置](https://github.com/GeorgeXie2333/usque-app/blob/v0.2.8/docs/INSTALLATION.md#android-and-android-tv)。

## 帮助与贡献

- 普通问题请先搜索[现有 Issues](https://github.com/GeorgeXie2333/usque-app/issues)，
  报告时注明版本、平台、输出模式和脱敏后的错误信息。不要附带真实 VPN 配置或原始诊断包。
- 疑似凭据暴露、流量泄漏或其他漏洞，请按
  [安全策略](https://github.com/GeorgeXie2333/usque-app/blob/main/SECURITY.md) 私密报告。
- 参与代码或文档维护前，请阅读
  [贡献指南](https://github.com/GeorgeXie2333/usque-app/blob/main/CONTRIBUTING.md)。

Usque 是独立项目，与 Cloudflare 或 Proton 无隶属或背书关系。连接检查成功不等于
证明没有流量泄漏或性能有所提升。macOS 不构建或发布，iOS 不在本次发布范围内。
