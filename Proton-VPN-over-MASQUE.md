# Import a Proton VPN configuration

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE-zh-CN)

This guide covers Usque v0.4.1. It uses a WireGuard configuration you download from Proton so apps using Usque go through WARP and then attempt to use Proton VPN. Existing direct rules and Android per-app choices still apply.

## Before you begin

- Install Usque and set up a WARP account using [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start). First make sure an ordinary connection works.
- Have a Proton VPN account that can download a WireGuard configuration. Available servers depend on the account.
- If you downloaded a Proton OpenVPN file instead, choose **OpenVPN** in **Proxy → Chain proxy** and import the file there. These steps use a WireGuard `.conf` file. [Chain proxy reference](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/CHAIN_PROXY.md)
- The configuration contains a private key. Keep it private; do not share the file or screenshots of it.

## 1. Download the configuration from Proton

1. Sign in to the [Proton VPN account page](https://account.protonvpn.com/).
2. Open **Downloads → WireGuard configuration**, name the configuration and choose a device and server. For Android TV, choose Android.
3. Choose **Create**, wait for it to be generated, then choose **Download** and save the .conf file. Proton may change its page; follow its [current download instructions](https://protonvpn.com/support/wireguard-configurations).

Keep the file's contents intact. Do not remove unfamiliar items or copy someone else's configuration. This method does not require entering your Proton password in Usque.

## 2. Import it into Usque

1. Open **Proxy → Chain proxy** and choose **WireGuard** under **Exit source**. Do not choose the similarly named **WARP via WireGuard**.
2. Choose **Import file** and select the downloaded .conf file. Or choose **Paste configuration**, paste the complete text and choose **Check configuration**. If Android TV has no file picker, use paste.
3. Review the prompt, give the configuration a recognizable name and choose **Save configuration**.

Saving adds the configuration to the list; it does not connect. If checking fails, make sure the file is complete and came from Proton, and download it again if needed. Do not remove fields just to make it pass.

## 3. Select, apply and connect

1. On the chain proxy page, enable **Enable chain proxy** and select the saved configuration.
2. Choose **Apply changes**. If already connected, follow the prompt to **Apply and reconnect**; apps may be interrupted briefly.
3. If the page says L4 is unsupported, choose **Turn off L4 and apply** when offered.
4. If you were disconnected, return to Home and choose **Connect**.
5. Wait for **Current connection** on the chain proxy page to show the chosen configuration, then open a website in an app using Usque.

On Mac, use system-wide VPN after installing the background service, or configure the browser to use a local proxy. On Android, check that the test browser is included in the VPN. In **Bypass selected apps**, leave the browser unchecked. [Mac setup](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup) · [Android per-app VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN)

You can also visit [ip.me](https://ip.me) in that browser to see the address shown for that request; the site receives the request. One check cannot verify other apps, DNS or protection after disconnection.

To reuse this file later, open the exit on Home and select its saved WireGuard configuration under **Chain proxy**. Choosing while connected reconnects immediately. To browse servers by city instead, [sign in to Proton VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN) in Usque.

## If it does not work

- Still seeing ordinary WARP? Check that chain proxy is enabled, the saved configuration is selected and changes are applied. Check **Current connection**.
- Import failed? Confirm that the file is a Proton WireGuard configuration and download it again if needed.
- WARP works but Proton fails? Read the error, check whether the configuration and server are still available, and import another server's configuration if needed.
- The address did not change? Check that the browser uses the VPN or local proxy and that no direct rule applies to the site.
- To return to WARP alone, turn off **Chain proxy** and apply.

A terminal chain failure does not automatically continue with WARP alone; check the error. This feature does not promise faster speeds or access to a particular website. See [Common problems](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades) for more help.
