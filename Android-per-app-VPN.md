# Choose which Android apps use the VPN

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN-zh-CN)

On an Android phone, tablet or TV running Usque v0.4.1, **Settings → Per-app proxy** controls which apps use the device VPN. This choice is shared by your WARP accounts. Local HTTP and SOCKS5 proxies have their own app settings.

## Choose a mode

| Mode in Usque | Apps you check | Other apps, including new installs | With Android’s **Block connections without VPN** on |
| --- | --- | --- | --- |
| **All apps use the VPN** | No list to fill in | Use the VPN | Apps can go online through an active VPN |
| **Proxy only selected apps** | Use the VPN | Go directly unless you add them to the list | Unchecked apps are blocked |
| **Bypass selected apps** | Go directly | Use the VPN | Checked apps are blocked |

For example, to use the VPN only in your browser, choose **Proxy only selected apps** and check your browser. To use the VPN everywhere except a streaming app, choose **Bypass selected apps** and check the streaming app. A bypassed app uses the ordinary network and skips Usque’s DNS, ad blocking and routing rules.

## Save and check

1. In **Proxy → Device traffic**, turn on **VPN**. Open **Settings → Per-app proxy**, then choose your mode.
2. For either list mode, find and check at least one app. The two modes keep separate lists. On Android TV, use the directional pad to focus a row and press Select to toggle it.
3. Choose **Save**. Return to **Home** and connect if needed. If Android asks for VPN permission, approve it and wait for **Connected**.
4. Open a fresh request in an app you expect to use the VPN. If a second app behaves differently than expected, reopen **Per-app proxy** and check both the selected mode and its list.

## An excluded app is offline

Open **Settings → Connection & protection → Open Always-on VPN settings** to check Android’s **Block connections without VPN** setting. While blocking is on, Android denies ordinary network access to every app outside the VPN. To keep blocking enabled and let a particular app connect, include it in **Proxy only selected apps**, or remove it from **Bypass selected apps**.

To keep apps blocked even if the VPN process stops, enable both **Always-on VPN** and **Block connections without VPN** in Android. [Android installation and protection](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md#keep-apps-blocked-when-the-vpn-ends)
