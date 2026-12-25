# Allow a Windows program to connect directly

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Windows-per-app-routing-zh-CN)

Usque v0.4.1 lets you allow specific desktop programs to use the ordinary network for one VPN connection. **Sites can see your regular public IP even when Kill Switch is on.** Unlisted programs stay in the VPN. For phones and TV, see [Android per-app VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN).

## Check the VPN first

Use a dual-stack CONNECT-IP tunnel with tunnel DNS and Kill Switch. Windows must have route policies enabled for both IPv4 and IPv6. Usque checks them without changing them.

Local HTTP and SOCKS5 listeners, system proxy, LAN access, chain proxy, ad blocking, private network rules, Mesh inbound, domain rules and other direct routes must all be off. If you rely on any of these, keep your existing setup and leave per-app routing off.

## Approve the programs

1. Open **Settings → Per-app proxy → Direct**. Choose a program, browse to its `.exe`, or enter the full path and choose **Add app**. Check the path carefully. A browser and its updater can use separate files. Approval covers all your instances of that executable, including other browser profiles.
2. To protect particular programs first, use **Through Usque** mode. In **Edit**, select the protected programs, then switch to **Direct** in the editor to choose exceptions. In this mode a program on both lists stays protected.
3. Save the list. **Saving alone changes no routes.** Choose **Use for this connection**, check the exact programs and confirm. Check the active count and reopen the apps to start new connections. Existing connections may keep their previous path or close.

## Stop or troubleshoot

- Choose **Stop app routing** before editing the list or updating a selected program. Disconnecting ends approval. Recheck after sleep, a network change or reconnection.
- If activation fails, check the VPN requirements and paths. Prefer standalone programs in Program Files. Each list allows up to 16 executables. Short names, links and writable locations can be rejected.
- If Usque cannot confirm that routing stopped, disconnect the VPN and wait for recovery before trying again.

[Windows requirements, DNS behavior and route policy checks](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/DESKTOP_PER_APP.md)
