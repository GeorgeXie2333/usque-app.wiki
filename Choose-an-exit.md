# Choose an exit on Home

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit-zh-CN)

In Usque v0.4.1, select the exit under the connection status on **Home**. On desktop, press **Ctrl+L** or **⌘L** on Mac. For example, if you want a WARP address in Japan, choose Japan under **WARP**. If you want a volunteer server to carry your traffic, choose Japan under **Chain proxy → VPN Gate**.

| Choice | Who forwards your traffic after setup? |
| --- | --- |
| **WARP → Default** | Cloudflare picks the exit based on your network. No helper is needed. |
| **WARP → Choose a country or region** | A temporary server helps set up WARP, then disconnects. Cloudflare carries the traffic. |
| **Chain proxy** | WARP sends traffic onward through the selected provider. Its operator can see destination addresses and unencrypted content. |

Only one exit is active. Changing it while connected **reconnects immediately** and may interrupt apps. While disconnected, Usque saves the choice for the next connection. Wait for any connection or reconnection in progress to finish. Direct rules and app exclusions still apply.

## Choose a WARP country

1. If prompted, set up [Proton VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN) or select **Download server list** for [VPN Gate](https://github.com/GeorgeXie2333/usque-app/wiki/VPN-Gate). One ready source is enough. IPv6 presets alone do not complete setup. Try connecting to default WARP first if the download fails.
2. Under **WARP**, search by country name or two-letter code such as `JP`. Choose the country and review the first-use notice. Smart selection can contact IPv6 presets, Proton VPN and volunteer servers in parallel. Usque temporarily uses one MASQUE HTTP/3 CONNECT-IP connection.
3. Follow the attempt number and remaining time on Home. Usque tries up to five candidates in two minutes. For a particular helper, open **Proxy → WARP exit region → Server**. This selects a setup server without requiring the exit to be in that country.

## Check where traffic exits

**WARP starts carrying traffic before the country check finishes.** Traffic can briefly exit in a different country. The WARP label on Home shows the requested country while the check runs.

- A match adds the country to **Recent**, which keeps up to five confirmed choices on this device.
- A mismatch pauses WARP traffic and triggers another attempt. If no candidate succeeds, the connection stops. Choose **Use default exit and reconnect** to return to ordinary WARP.
- If Cloudflare gives no location after retries, the connection stays up with the country unconfirmed. Sites can also assign different locations to the same IP.

## Use a chain exit or go back

Under **Chain proxy**, choose a saved configuration, a Proton server or a VPN Gate country. Use **Manage chain proxy** to add a configuration. Each configuration keeps its own endpoint or Proton server. Choose **WARP → Default** to use ordinary WARP again. Saved chain configurations remain available.

[Save an exit in a scene](https://github.com/GeorgeXie2333/usque-app/wiki/Scenes) · [WARP exit region reference](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/WARP_EXIT_REGION.md)
