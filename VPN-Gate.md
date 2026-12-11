# Choose a VPN Gate exit

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/VPN-Gate-zh-CN)

In Usque v0.4.0, you can use a volunteer VPN Gate server as the final exit after WARP. First check that an ordinary WARP connection works on your device. [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start)

## Find a server

1. Open **Proxy → Chain proxy**, choose **VPN Gate** and turn on **Enable chain proxy**.
2. Choose **Refresh list**. Under **All servers**, pick a country if you want to narrow the list. Each row shows whether the server uses TCP or UDP.
3. Open **Sort by**. The default, **Test result**, puts servers with a successful connection test first. **Tested latency** orders successful servers by the time taken for a test request. The tests run on the list provider’s equipment. A successful result is a starting point when choosing a server for your own network.
4. Select a server. **L4 mode does not support UDP servers.** If a UDP row is unavailable while L4 is on, select a TCP server. You can save frequently used servers to **Favorites**.

## Apply and check the exit

1. Wait for Usque to finish preparing the selected server. Choose **Apply changes**, or **Apply and reconnect** if already connected. Changing the highlighted row only edits your choice until you apply it.
2. If you started disconnected, return to **Home** and choose **Connect**. In **Proxy → Chain proxy**, check that **Current connection** shows the VPN Gate server you selected.
3. In a browser using Usque, open a familiar site. An address-checking site can show the public address for that request. Direct-routing rules and Android app exclusions still apply. [Routing and DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS) · [Android per-app VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN)

## Change servers or return to WARP

- To switch, select another server, apply and check **Current connection** again. Switching can briefly interrupt existing connections.
- If the server fails and Usque disconnects, check the error, select another server and reconnect. To go back to WARP alone, turn off **Enable chain proxy** and apply.
- On Android, a disconnected VPN can leave apps using the ordinary network. If you want apps to stay offline in that situation, turn on **Always-on VPN** and **Block connections without VPN** in Android. [Android protection settings](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.0/docs/INSTALLATION.md#keep-apps-blocked-when-the-vpn-ends)

[VPN Gate server list and connection details](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.0/docs/VPN_GATE.md)
