# 选择 VPN Gate 出口

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/VPN-Gate) · **简体中文**

在 Usque v0.4.1 中，可以选择由志愿者提供的 VPN Gate 服务器作为最终出口。流量先经过 WARP，再由所选服务器访问互联网。第一次使用前，先确认本机的普通 WARP 连接正常。[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)

**志愿者服务器会在整个会话中转发流量。** 运营者能够看到目标地址和未加密的内容。如果只想借助它建立 WARP 连接，请在 WARP 一侧选择国家。[在首页选择出口](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit-zh-CN)

## 选择国家或指定节点

在**首页**点击连接状态下方的出口，打开**链式代理**，选择 VPN Gate 国家，让 Usque 自动寻找节点。未连接时会保存选择，已连接时会立即重连。

首次下载列表或需要指定节点时，请进入完整编辑页。

1. 打开**代理 → 链式代理 → VPN Gate**，打开**启用链式代理**，点击**刷新列表**。以后刷新会复用未变化的文件。
2. 选择**按国家**即可自动选用节点。Usque 优先尝试最近 24 小时内通过隧道测试的节点，每轮最多尝试八个。测试来自列表提供方，本机网络的结果可能不同。
3. 如需固定一台服务器，改选**指定节点**。在**全部服务器**中按国家筛选，或从**收藏**中选择。注意查看 TCP 或 UDP，L4 只支持 TCP 节点。

## 应用并确认出口

1. 在完整编辑页等待准备完成，点击**应用修改**或**应用并重新连接**。应用前，选择只保留在草稿中。
2. 如果尚未连接，回到首页点击**连接**。在**代理 → 链式代理 → 当前连接**中查看实际使用的服务器。
3. 在一个经过 Usque 的浏览器中打开常用网站。也可以访问显示出口 IP 的网站，查看这次请求使用的公网地址。已设置的直连规则和 Android 分应用选择仍会生效。[分流与 DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS-zh-CN) · [Android 分应用 VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN-zh-CN)

## 节点掉线后怎么办

按国家选择时，如果 WARP 仍然可用，Usque 会尝试同一国家的其他节点，出口 IP 可能变化。指定节点不会被自动替换。如果恢复失败导致连接结束，WARP 也会断开。如果刷新后该国仍无可用节点，请更换出口。要恢复普通 WARP，在首页选择 **WARP → 默认**。

- Linux 系统 VPN 需要开启 Kill Switch 才会继续重试。未开启时，VPN 会断开，设备恢复普通联网。
- macOS 系统 VPN 的隧道会话会结束，随后按常规流程恢复。Android 会先重连，再选择下一个节点。
- 在 Android 上，VPN 断开后应用可能会恢复普通网络。要让它们在这种情况下保持断网，请同时打开 Android 的 **始终开启的 VPN** 和 **屏蔽未使用 VPN 的所有连接**。[Android 断网保护设置](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md#keep-apps-blocked-when-the-vpn-ends)

[VPN Gate 列表与连接说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/VPN_GATE.md)
