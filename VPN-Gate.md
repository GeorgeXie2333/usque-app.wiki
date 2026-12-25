# Choose a VPN Gate exit

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/VPN-Gate-zh-CN)

In Usque v0.4.1, you can use a volunteer VPN Gate server as the final exit after WARP. First check that an ordinary WARP connection works on your device. [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start)

**The volunteer server forwards traffic for the whole session.** Its operator can see destination addresses and unencrypted content. To use a helper only during setup, choose a country on the WARP side instead. [Choose an exit on Home](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit)

## Choose a country or a server

On **Home**, select the exit below the connection status and open **Chain proxy**. Choose a VPN Gate country to let Usque find a server. This saves your choice while disconnected and reconnects immediately while connected.

For the first download or a specific server, use the full editor.

1. Open **Proxy → Chain proxy → VPN Gate**, turn on **Enable chain proxy** and choose **Refresh list**. Later refreshes reuse unchanged files.
2. Choose **Country** for automatic selection. Usque prioritizes servers that passed tunnel tests in the last 24 hours and tries up to eight per round. Results come from the list provider. Your network may differ.
3. To keep one server, choose **Server** instead. Filter **All servers** by country or use **Favorites**. Check TCP or UDP before selecting. L4 supports TCP servers only.

## Apply and check the exit

1. In the full editor, wait for preparation to finish. Choose **Apply changes** or **Apply and reconnect**. Until you apply, the selection is a draft.
2. If disconnected, choose **Connect** on Home. Open **Proxy → Chain proxy → Current connection** to see which server is actually in use.
3. In a browser using Usque, open a familiar site. An address-checking site can show the public address for that request. Direct-routing rules and Android app exclusions still apply. [Routing and DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS) · [Android per-app VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN)

## If a server drops

In country mode, when WARP stays up, Usque tries another server in the same country. The exit IP may change. A fixed server is never replaced automatically. If recovery fails and the connection ends, WARP disconnects too. If no eligible server remains after a refresh, choose another exit. Choose **WARP → Default** on Home to return to ordinary WARP.

- With Linux system VPN, continued retries require Kill Switch. Without it the VPN ends and ordinary networking returns.
- With macOS system VPN the packet session ends and normal recovery applies. Android reconnects before selecting the next server.
- On Android, a disconnected VPN can leave apps using the ordinary network. If you want apps to stay offline in that situation, turn on **Always-on VPN** and **Block connections without VPN** in Android. [Android protection settings](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md#keep-apps-blocked-when-the-vpn-ends)

[VPN Gate server list and connection details](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/VPN_GATE.md)
