# Add a WARP endpoint subscription

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Endpoint-subscriptions-zh-CN)

An endpoint is the server address Usque contacts to reach WARP. In v0.4.1, you can save a list of these addresses, test them from your device and switch between them from Home.

To choose where traffic leaves WARP, use the [exit picker](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit). A region’s temporary helper leaves your saved endpoint unchanged.

## Add your list

1. Open **Profiles → Subscriptions → Add subscription**. Give it a name and paste the HTTPS link to a plain-text endpoint list from a source you trust.
2. Choose the tier that matches the account that will use it. The choices are **Free plan**, **WARP+ plan** and **Zero Trust org**. Pick manual refresh, every 24 hours or every 7 days.
3. Choose **Add subscription**. Open the saved list and check that endpoints are shown. Choose **Refresh** to fetch an updated list. If Usque reports no usable endpoints, check that the link opens a plain-text list of public addresses.

A list can contain public IPv4 addresses, bracketed IPv6 addresses or hostnames. Each entry can include a port and a note. For example, `host.example.com:443@Office` illustrates the format. Use real addresses supplied by your provider. Keep subscription links with personal access tokens private.

## Test, pin and select an endpoint

1. Open the list and choose **Test latency**. The result measures how long this device takes to establish a WARP handshake. Smaller values mean a quicker handshake on the current network.
2. Use the star to pin an endpoint you want to find again. Select its row to use it. If Usque asks you to confirm a scene change or reconnect, review the prompt and check which row is marked **Active**.
3. Once the current account uses the subscription, open the endpoint row below the scene on **Home**. Choose another endpoint there. If disconnected, choose **Connect** when ready.

For example, a scene can use a subscription named *Office*. Switching between two endpoints in *Office* updates the address the scene uses. The scene stays linked to *Office*. Changing to a different subscription can mark the scene as modified. [Save and switch scenes](https://github.com/GeorgeXie2333/usque-app/wiki/Scenes)

## If the list or switch is unavailable

- **No matching subscription.** Check the current account tier. For a personal account whose tier is unknown, verify or refresh the account in **Manage accounts**. A Zero Trust subscription requires confirmation when you activate it.
- **Refresh unavailable.** Wait for a connection or reconnection in progress to finish. Usque only refreshes when it can use an allowed network path. If a connected Mac using system VPN still shows this message, try after a normal disconnect once protection is cleared.
- **Removed upstream.** The provider removed the endpoint from the latest list. Usque keeps the active address until you choose another. To return to your earlier endpoint settings, choose **Stop using subscription**.

[Supported list formats and limits](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/ENDPOINT_SUBSCRIPTIONS.md)
