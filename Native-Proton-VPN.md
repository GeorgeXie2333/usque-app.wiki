# Sign in to Proton VPN in Usque

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN-zh-CN)

In Usque v0.4.1, you can sign in to Proton and use it as the exit after WARP. First check that ordinary WARP works on your device. [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start)

This path applies to apps using Usque. Existing direct-routing rules and Android app selections continue to apply.

## 1. Add an account

Account setup can use your current network. If that fails, Usque may retry over a prepared WARP connection.

1. Open **Proxy → Chain proxy → Proton VPN**.
2. Under **Proton accounts**, choose **Sign in to Proton**. Windows, Linux and Android can also try **Continue as guest**. If an account already exists, choose **Add account** first.
3. Review Proton’s terms and privacy policies. Check the box to proceed with sign-in, reauthentication or guest registration. Cancelling sends no sign-in or registration request. Enter the requested details and six-digit authenticator code if prompted.
4. If verification is required, complete it yourself. Android opens a verification window; on Windows and Linux, choose **Complete verification** when prompted.
5. Wait for the account and server list to be saved. Proton is not connected yet.

On Mac, use ordinary sign-in and enter an authenticator code if asked. Guest registration and an embedded verification browser are available on Windows, Linux and Android. If Proton asks for browser verification on Mac, cancel sign-in and import a Proton WireGuard or OpenVPN file under its matching source in **Proxy → Chain proxy**. [Import a Proton WireGuard configuration](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE)

A rejected guest request does not mean ordinary account sign-in must fail. For a wrong password, rejected verification or too many requests, read the message and avoid repeated retries.

## 2. Select, apply and connect

1. Select the account. Choose a city under it, then a server from the menu, or choose **Automatic**. Search long lists by server name, country or city.
2. Check that **Enable chain proxy** is on. The selection stays in the editor until you apply it.
3. Choose **Apply changes**, or follow the prompt to **Apply and reconnect** if already connected. Apps may be interrupted briefly.
4. If you were disconnected, return to Home and choose **Connect**.
5. Return to the chain proxy page and check **Current connection** and any error. Open a website in an app using Usque to check the result.

To check with a browser, use system-wide VPN or configure its local proxy on Mac. On Android, make sure your browser is inside the VPN under the active per-app mode. If Usque reports that the selected exit is incompatible with L4, use the offered action to turn off L4 and apply. [Mac setup](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup) · [Android per-app VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN)

To switch later, select the exit on **Home**, choose **Chain proxy** and open the **Server** row under your account. Choosing a server here applies it immediately and reconnects if connected. Home shows the connected server’s flag and city. [Choose an exit on Home](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit)

## 3. If it fails or you want to stop

- Read the error beside the account or server. Try another server or Automatic. Disconnect the account when prompted before signing in again, refreshing its list or removing it.
- To use WARP alone, turn off **Chain proxy** and apply.
- A failed chain is not a working Proton connection. A terminal failure does not automatically continue with WARP alone.

See the [Proton guide](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/PROTON_VPN.md) and [Common problems](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades) for more limits. Never post passwords or verification details.
