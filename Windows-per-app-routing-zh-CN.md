# 允许 Windows 程序直连

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Windows-per-app-routing) · **简体中文**

Usque v0.4.1 可以在本次 VPN 连接中允许指定的桌面程序走普通网络。**即使开启 Kill Switch，网站仍能看到直连程序使用的原始公网 IP。** 未列出的程序继续走 VPN。手机和电视请看 [Android 分应用 VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN-zh-CN)。

## 先检查 VPN 设置

使用双栈 CONNECT-IP 隧道，开启隧道 DNS 和 Kill Switch。Windows 必须为 IPv4 和 IPv6 都启用路由策略。Usque 只检查这两项设置，不会更改它们。

本地 HTTP 和 SOCKS5 代理、系统代理、局域网访问、链式代理、广告拦截、私网规则、Mesh 入站、域名规则和其他直连规则都需要关闭。如果仍需使用其中某项，请保留原设置，暂不开启分应用代理。

## 确认允许直连的程序

1. 打开**设置 → 分应用代理 → 直连**。选择程序、浏览到它的 `.exe` 文件，或输入完整路径后点击**添加应用**。请核对程序路径。浏览器和更新程序可能使用不同的文件。授权覆盖你启动的该程序的所有实例，包括使用不同浏览器配置打开的窗口。
2. 如需优先保护指定程序，请用**代理**模式。在**编辑**中先勾选要保护的程序，再在编辑器中切换到**直连**选择例外。此模式下，同时出现在两份名单中的程序仍走隧道。
3. 保存名单。**仅保存不会改变流量走向。** 点击**为本次连接启用**，逐项核对并确认。查看已允许直连的应用数量，重新打开相关应用以建立新连接。旧连接可能沿用原路径或断开。

## 停用与排查

- 编辑名单或更新已选程序前，先点击**停用分应用代理**。断开 VPN 后授权结束。睡眠、切换网络或重连后，请重新检查状态。
- 无法启用时，检查 VPN 条件和程序路径。优先选择安装在 Program Files 中的独立程序。每份名单最多 16 个程序，短文件名、链接和可写目录中的程序可能被拒绝。
- 如果无法确认分应用代理已停用，请断开 VPN，等待恢复完成后再试。

[Windows 使用条件、DNS 行为和路由策略检查](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/DESKTOP_PER_APP.md)
