# Save and switch scenes

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Scenes-zh-CN)

This guide covers Usque v0.4.1. A scene saves a set of connection choices, such as one for WARP and another for an exit you have already prepared.

## Create a scene

1. Open **Profiles** and choose **New scene**. Usque starts with your current saved connection settings.
2. Give the scene a recognizable name.
3. Open **WARP account** and choose **Use the current account** or a specific account.
4. Choose default WARP, save a country or manual helper under **WARP exit region**, or use **Chain proxy** to select a configuration or VPN Gate country. Only one exit can be active.
5. Choose **Save scene**. This saves the scene without changing the current connection. Or choose **Save and use**, review the changes and confirm; cancelling the confirmation does not delete the saved scene.

Smart selection checks available helpers each time you connect. The scene saves the country. Changing the country on Home marks the scene **Modified** until you update it or restore its settings. [Choose an exit on Home](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit)

## Switch or restore

In **Profiles**, select a scene's row. You can also select the scene row on Home and choose from the list. Review and confirm any changes shown. Switching while connected can require a reconnection and briefly interrupt apps.

Selecting a scene while disconnected does not connect automatically. Return to Home and choose **Connect**. After a switch, Profiles may offer **Restore previous settings** to return to the choices used before that switch. Later edits can make this option unavailable.

Use a scene row's menu to edit, duplicate or delete it. Deleting a scene keeps the current network settings.

## Follow an endpoint subscription

In the scene editor, choose **Subscription** for the endpoint and pick a list that matches the scene’s WARP account. For example, a *Work* scene can follow an *Office* subscription. When you change the endpoint within *Office* on Home, *Work* follows that endpoint. Switching to a different subscription may mark the scene as modified. If the subscription was deleted, edit the scene and select an available one. [Add and switch endpoint subscriptions](https://github.com/GeorgeXie2333/usque-app/wiki/Endpoint-subscriptions)

## What stays the same?

Scenes can remember the account and whether to use another exit. VPN and proxy switches, ad blocking, routing, DNS and Android per-app selection are still shared device settings. On Mac, enable system-wide VPN separately after installing the background service. [Mac setup](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup)

“Selected” or “Saved” does not always mean the running connection has switched. Check the result shown on the page; if it is unconfirmed, refresh before deciding whether to retry. On Android, first-time VPN permission may require you to disconnect, select the scene, then connect and approve the system prompt.

For details, see the [scene reference](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/SCENARIOS.md).
