# 原生 Proton VPN（实验性）

[Wiki 首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN) · **简体中文**

本指南以 **Usque v0.3.3 正式版**为准。在**代理 → 链式代理 → Proton VPN**准备游客／账号会话，
选择位于 WARP 之后的 WireGuard 出口。已有服务商签发的 `.conf` 时，使用另一篇
[WireGuard 导入教程](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN)。

原生 Proton VPN 为实验性功能，游客访问和可用节点由 Proton 决定。
完整设置说明见 [Proton VPN 指南](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/PROTON_VPN.md)。

## 1. 准备 Proton 账号

1. 在 **Proton 账号**下选择**以游客身份继续**或**登录 Proton**。已有账号时，使用**添加账号**。
   准备阶段不要求已有 WARP 身份，也不要求 WARP 正在连接。
2. 登录时在应用对话框填写用户名与密码，密码仅用于认证，不会保存。
   若要求二次验证，填写六位**身份验证器验证码**。支持 TOTP，其他必需验证方式会明确提示不支持。
3. 若要求人机验证，请本人完成官方拼图。Android 自动打开窗口；桌面端点击**完成人机验证**。
   结果接受后窗口关闭，设置继续。取消时使用 Android 的 **X**／返回键，或桌面的**取消**。
4. 等待账号保存并取得节点列表。准备完成不会自动选用账号、应用链式代理或启动 VPN。
   结果尚未确认时，先刷新状态，不要重复启动新的设置任务。

游客访问及可用节点由 Proton 决定。游客请求被拒不代表账号登录同样失败；遇到限流不要连续重试，
也不能将目录可见视为 VPN 授权已完成。

![在链式代理中选择 Proton VPN，添加账号后可从“节点”进入选择器。](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/proton-zh.png)

在链式代理中选择 Proton VPN，添加账号后可从“节点”进入选择器。

## 2. 选用、应用并连接

1. 点击账号的**节点**行，按名称、国家或城市搜索，或选择**自动选择**。
   账号未连接时，可用**刷新列表**更新目录。
2. 选用 Proton 账号，这会在草稿中启用链式代理。外层选用已注册的 WARP 账号，传输使用自动、
   HTTP/3 或 HTTP/2 CONNECT-IP；**L4 无法承载此 WireGuard 出口**。
3. 点击**应用修改**，或在提供时点击**应用并重新连接**。原本未连接时，应用后还需到首页主动连接。
   切换节点可能中断已有应用连接。
4. 检查**当前连接**与账号的运行状态，再通过已开启的输出发起新请求，操作见
   [连接检查](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)。

连接期间选择节点需要引擎支持。若不可用，先断开，再选用、应用节点并重新连接。
支持时，在点击应用前仍使用原连接；
取消选择器或丢弃草稿不会切换。手动节点不可用会报错，可选择其他节点或自动选择。

![按节点名称、国家或城市搜索，也可以使用“自动选择”。](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/proton-servers-zh.png)

按节点名称、国家或城市搜索，也可以使用“自动选择”。

```text
应用 → WARP / MASQUE → Proton VPN / WireGuard → 互联网
```

所有启用的输出共用最终出口，DIRECT 及平台／分应用例外仍然生效。
账号已保存、目录可见或 WireGuard 已握手，都不等于最终授权已经完成。

## 3. 理解账号设置与验证的网络路径

游客注册、登录、手动刷新目录和退出会话**首先使用系统 HTTPS 与 DNS**，遵循当前系统路由、
已有 VPN 及受支持的环境代理设置。网络故障时可能将本次任务切换到 WARP 一次；
密码错误、验证被拒和限流不会触发此切换。回退需要已注册的 WARP 账号或可用的底层连接，
不会自动注册新账号，也不会临时安装系统 VPN。

回退到 WARP 后，验证通过限定于本次任务的本地代理访问，且必须通过预检。
不支持所需路由能力时停止验证，不会悄悄改走其他路径。不要假设账号准备的全部请求都经过 WARP。

Windows 验证需要已安装的兼容 WebView2 runtime，支持服务端提供的 CAPTCHA 路径；
Linux 需要兼容的系统 WebKitGTK 4.1／4.0；Android 使用系统 WebView。缺少运行时会报错。
请人工完成拼图，不要把挑战链接或凭据复制到 Issue。

## 4. 恢复或移除

账号／会话错误请先阅读行内提示，按要求重新认证。连接失败不是链式出口成功；
链式连接最终失败后，Usque 不会悄悄退回仅 WARP 模式。若主动改回普通 WARP，关闭链式代理并应用。

刷新、登录和移除账号需要先断开该 Proton 账号。在账号菜单移除时，选择退出并移除，
会撤销本应用的会话并删除本地记录；远程撤销失败会保留本地引用，以便明确重试。
仅从本机移除不会承诺远程撤销，必要时需通过 Proton 单独撤销；这些操作不会退出其他设备的会话。

仅本地代理不能提供系统级 VPN 断网保护。Android 若需在 VPN 进程结束后继续阻止联网，
须同时开启系统的“始终开启的 VPN”和“屏蔽未使用 VPN 的所有连接”。其他说明见
[排障指南](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)
与[链式代理参考](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/CHAIN_PROXY.md)。
