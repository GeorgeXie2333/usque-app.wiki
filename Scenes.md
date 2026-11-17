# Save and switch scenes

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Scenes-zh-CN)

This guide covers Usque v0.3.5. A scene saves a set of connection choices, such as one for WARP and another for an exit you have already prepared.

## Create a scene

1. Open **Profiles** and choose **New scene**. Usque starts with your current saved connection settings.
2. Give the scene a recognizable name.
3. Open **WARP account** and choose **Use the current account** or a specific account.
4. To use another exit, enable **Chain proxy** and choose an exit you have already prepared. Leave it off for WARP alone.
5. Choose **Save scene**. This saves the scene without changing the current connection. Or choose **Save and use**, review the changes and confirm; cancelling the confirmation does not delete the saved scene.

## Switch or restore

In **Profiles**, select a scene's row. You can also select the scene row on Home and choose from the list. Review and confirm any changes shown. Switching while connected can require a reconnection and briefly interrupt apps.

Selecting a scene while disconnected does not connect automatically. Return to Home and choose **Connect**. After a switch, Profiles may offer **Restore previous settings** to return to the choices used before that switch. Later edits can make this option unavailable.

Use a scene row's menu to edit, duplicate or delete it. Deleting a scene keeps the current network settings.

## What stays the same?

Scenes can remember the account and whether to use another exit. VPN and proxy switches, ad blocking, routing, DNS and Android per-app selection are still shared device settings. A scene cannot turn on the unavailable system VPN on a Mac.

“Selected” or “Saved” does not always mean the running connection has switched. Check the result shown on the page; if it is unconfirmed, refresh before deciding whether to retry. On Android, first-time VPN permission may require you to disconnect, select the scene, then connect and approve the system prompt.

For details, see the [scene reference](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/SCENARIOS.md).
