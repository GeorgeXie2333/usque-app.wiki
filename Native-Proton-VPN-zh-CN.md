# 在 Usque 中登录 Proton VPN

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN) · **简体中文**

在 Usque v0.4.1 中，可以登录 Proton 账号，把它用作 WARP 之后的出口。第一次设置前，先确认本机的普通 WARP 连接可以使用。[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)

使用 Usque 的应用会通过所选出口联网。已有的直连规则和 Android 分应用选择仍然生效。

## 1. 添加账号

准备账号时可能使用当前系统网络。如果网络请求失败，Usque 可能改用已准备好的 WARP 重试。

1. 打开**代理 → 链式代理 → Proton VPN**。
2. 在 **Proton 账号**下选择**登录 Proton**。Windows、Linux 和 Android 还可尝试**以游客身份继续**；已有账号时先选择**添加账号**。
3. 阅读 Proton 的服务条款和隐私政策，勾选确认框后继续登录、重新登录或游客注册。取消不会发起登录或注册请求。按提示填写账号信息，需要时输入六位身份验证器验证码。
4. 如果要求人机验证，请本人完成。Android 会打开验证窗口；Windows 和 Linux 在出现提示时点击**完成人机验证**。
5. 等待账号和节点列表保存。此时还没有开始使用 Proton 连接。

Mac 支持普通账号登录，需要时输入身份验证器验证码。游客注册和内置验证浏览器适用于 Windows、Linux 和 Android。如果 Proton 要求在 Mac 上完成网页验证，请取消登录，在 **代理 → 链式代理** 中选择对应来源，导入 Proton 的 WireGuard 或 OpenVPN 文件。[导入 Proton WireGuard 配置](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN)

游客请求被拒不代表普通账号一定无法登录。密码错误、验证失败或请求过多时，先阅读提示，不要连续重试。

## 2. 选择并使用

1. 选择账号，点击账号下方的城市，再从菜单中选择节点，也可选**自动选择**。列表较长时可按节点名、国家或城市搜索。
2. 确认**启用链式代理**已开启。在这个页面，选好节点后还需应用才会生效。
3. 点击**应用修改**；已连接时按界面提示**应用并重新连接**，已有连接可能短暂中断。
4. 如果之前没有连接，回到首页点击**连接**。
5. 回到链式代理页面，查看**当前连接**和错误提示。再从使用 Usque 的浏览器打开网站，检查是否符合预期。

用浏览器检查时，Mac 可以使用系统级 VPN，也可以为浏览器设置本地代理。Android 请确认浏览器在当前分应用模式下走 VPN。如果页面提示所选出口不支持 L4，请按提示关闭 L4 并应用。[Mac 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup-zh-CN) · [Android 分应用 VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN-zh-CN)

以后要切换时，点击**首页**的出口，进入**链式代理**，打开账号下的**节点**一行。在这里点选节点会立即应用，已连接时会重连。首页会显示所连节点的旗帜和城市。[在首页选择出口](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit-zh-CN)

## 3. 连接失败或想退出

- 先看账号和节点旁的错误；可尝试其他节点或自动选择。重新登录、刷新列表或移除正在使用的账号前，按提示断开。
- 如果希望只使用 WARP，在链式代理页面关闭**启用链式代理**并应用。
- 链式连接失败时，不要把它当作 Proton 正常工作。终止性故障不会自动改成仅使用 WARP。

更多限制见 [Proton 使用说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/PROTON_VPN.md)和[常见问题](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)。不要公开密码或验证信息。
