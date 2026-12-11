# 选择 VPN Gate 出口

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/VPN-Gate) · **简体中文**

在 Usque v0.4.0 中，可以选择由志愿者提供的 VPN Gate 服务器作为最终出口。流量先经过 WARP，再由所选服务器访问互联网。第一次使用前，先确认本机的普通 WARP 连接正常。[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)

## 找一台服务器

1. 打开 **代理 → 链式代理**，选择 **VPN Gate**，打开 **启用链式代理**。
2. 点击 **刷新列表**。在 **全部服务器** 中可按国家或地区筛选。每一行都会标出节点使用 TCP 还是 UDP。
3. 打开 **排序**。默认的 **实测状态** 会把通过连接测试的节点排在前面。**实测延迟** 会按测试请求的耗时排列已测通的节点。这些结果来自列表提供方，可作为选节点的参考。选好后仍需在自己的网络上连接确认。
4. 点击要使用的服务器。**L4 模式不支持 UDP 节点。** 开着 L4 时，如果某个 UDP 节点无法选择，可以选一个 TCP 节点。常用服务器可以加入 **收藏**。

## 应用并确认出口

1. 等待 Usque 准备好所选服务器，点击 **应用修改**。如果已经连接，点击 **应用并重新连接**。点选节点只是暂时选中它，应用后才会切换出口。
2. 如果之前尚未连接，回到 **首页** 点击 **连接**。再打开 **代理 → 链式代理**，确认 **当前连接** 显示刚才选择的 VPN Gate 服务器。
3. 在一个经过 Usque 的浏览器中打开常用网站。也可以访问显示出口 IP 的网站，查看这次请求使用的公网地址。已设置的直连规则和 Android 分应用选择仍会生效。[分流与 DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS-zh-CN) · [Android 分应用 VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN-zh-CN)

## 更换服务器或恢复普通 WARP

- 要更换服务器，选中另一个节点并应用，再核对 **当前连接**。切换时，原有连接可能会短暂中断。
- 如果节点连接失败、Usque 已断开，先查看错误，再选另一个节点并连接。想恢复普通 WARP 时，关闭 **启用链式代理** 并应用。
- 在 Android 上，VPN 断开后应用可能会恢复普通网络。要让它们在这种情况下保持断网，请同时打开 Android 的 **始终开启的 VPN** 和 **屏蔽未使用 VPN 的所有连接**。[Android 断网保护设置](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.0/docs/INSTALLATION.md#keep-apps-blocked-when-the-vpn-ends)

[VPN Gate 列表与连接说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.0/docs/VPN_GATE.md)
