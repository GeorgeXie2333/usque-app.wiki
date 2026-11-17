# 在 Usque 中登录 Proton VPN

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN) · **简体中文**

本教程适用于 Usque v0.3.5。此功能仍在验证中，能否登录和连接也取决于 Proton。建议先按[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)确认普通 WARP 可以使用。

开启后，使用 Usque 连接的应用会先经过 WARP，再尝试通过 Proton VPN 访问网络。已有的直连规则和分应用选择仍会生效。

## 1. 添加账号

1. 打开**代理 → 链式代理 → Proton VPN**。
2. 在 **Proton 账号**下选择**登录 Proton**。Windows、Linux 和 Android 还可尝试**以游客身份继续**；已有账号时先选择**添加账号**。
3. 按提示填写账号和密码；如要求身份验证器验证码，输入应用中显示的六位数字。
4. 如果要求人机验证，请本人完成。Android 会打开验证窗口；Windows 和 Linux 在出现提示时点击**完成人机验证**。
5. 等待账号和节点列表保存。此时还没有开始使用 Proton 连接。

**Mac：**可以尝试普通账号登录，但没有游客注册和内置验证窗口。如果登录要求浏览器人机验证，请取消，改用[导入 Proton 配置](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN)。

游客请求被拒不代表普通账号一定无法登录。密码错误、验证失败或请求过多时，先阅读提示，不要连续重试。

## 2. 选择并使用

1. 点击账号的**节点**，选择一个节点或**自动选择**。
2. 选用 Proton 账号，确认**启用链式代理**已经开启。
3. 点击**应用修改**；已连接时按界面提示**应用并重新连接**，已有连接可能短暂中断。
4. 如果之前没有连接，回到首页点击**连接**。
5. 回到链式代理页面，查看**当前连接**和错误提示。再从使用 Usque 的浏览器打开网站，检查是否符合预期。

仅保存账号或看到节点列表，并不表示 Proton 已连接。若提示当前连接方式不支持该出口，按页面提示关闭 L4 并应用。

## 3. 连接失败或想退出

- 先看账号和节点旁的错误；可尝试其他节点或自动选择。重新登录、刷新列表或移除正在使用的账号前，按提示断开。
- 如果希望只使用 WARP，在链式代理页面关闭**启用链式代理**并应用。
- 登录和验证可能先使用当前系统网络；网络故障时应用可能尝试改用已准备好的 WARP。不要假设账号准备过程中的每个请求都经过 WARP。
- 链式连接失败时，不要把它当作 Proton 正常工作。终止性故障不会自动改成仅使用 WARP。

更多限制见 [Proton 使用说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/PROTON_VPN.md)和[常见问题](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)。不要公开密码或验证信息。
