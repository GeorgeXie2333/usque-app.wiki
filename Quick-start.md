# Quick start

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)

This guide covers Usque v0.3.5. Start with an ordinary WARP connection before trying other features.

## 1. Download and install

1. Open the [v0.3.5 downloads](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.5) and expand **Assets**.
2. Choose a file for your device:
   - **Windows:** choose the windows-x64-v2 EXE for a compatible 64-bit PC, or the windows-arm64 EXE for an ARM PC. Use the EXE for manual installation.
   - **Mac:** choose the macos-arm64 DMG for Apple silicon, or macos-x86_64 DMG for Intel. Check the chip in Apple menu → About This Mac.
   - **Linux:** Ubuntu and Debian normally use deb; Fedora normally uses rpm. AppImage is another option. First read [Linux setup](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup).
   - **Android and Android TV:** choose the APK for your device, or android-universal if you are unsure.
3. Follow the [installation instructions](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/INSTALLATION.md#verify-before-installing) to verify the file and signature. Do not install if they do not match.
4. Open the file and follow the system prompts. Windows asks for administrator permission; Android may ask to allow installation from the browser or file manager. For a Mac, see [Mac setup](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup).

## 2. Set up a WARP account

1. Open Usque and read the first-use prompts.
2. Follow the guide to register a personal WARP account. A WARP License Key is optional; enter one if you have one.
3. If setup is interrupted, use **Check result** or **Continue with saved account** when offered before trying registration again. Avoid repeated registrations.
4. Afterwards, open **Profiles → Manage accounts** to view or manage accounts. One WARP account is used at a time.

Account information stays on the device. An exported WARP Secret cannot currently be imported back into Usque and is not a complete backup.

## 3. Choose how apps use the connection

Open **Proxy** and check the switches you need:

- **Windows and Linux:** turn on **TUN** under **Device traffic** to let device traffic use the connection according to your settings.
- **Android:** turn on **VPN** under **Device traffic**. The system asks for permission when first needed, and may disconnect another VPN.
- **Mac:** the release does not provide a system-wide VPN. Turn on the **SOCKS5 proxy** or **HTTP proxy**, and enter its address in each app you want to use. See [Mac setup](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup).
- **For individual apps:** enable the appropriate **SOCKS5 proxy** or **HTTP proxy**, then enter the address in the app's network settings. The defaults are 127.0.0.1:1080 and 127.0.0.1:8080 respectively. If you changed a port, use the value shown in Usque.

A local proxy only handles apps configured to use it. If all switches are off, Usque can be connected without providing a way for apps to use the connection.

On Android, when per-app selection is on, only selected apps use the VPN. Select newly installed apps yourself. If Android's “Block connections without VPN” is also on, unselected apps cannot go online.

## 4. Connect and check

1. Return to **Home**, choose **Connect**, and wait for **Connected**.
2. On a device using the VPN, open a browser included in the VPN and visit a familiar website.
3. When using only a local proxy, configure the browser or another app first, then open a website from that app.
4. To see the address shown to the outside world, visit [ip.me](https://ip.me) in that browser. The site receives your request. If the result is unexpected, check that the app uses the VPN or proxy and that you have not set a direct rule for the site.

Opening a website confirms that one request worked. It does not verify every app, every network request or protection after disconnection.

## 5. Next steps

- Save different connection choices with [scenes](https://github.com/GeorgeXie2333/usque-app/wiki/Scenes).
- Use Proton VPN after WARP by [importing a Proton configuration](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE).
- If you cannot connect or a change has not taken effect, see [Common problems and updates](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades).

The defaults are a good place to start. In v0.3.5, **Settings → Advanced network settings → MASQUE multiplexed connections** lets you choose 1 to 8 connections; the default is 1. Choose **Apply changes** after editing; an active connection reconnects. More connections use more resources and do not guarantee higher speed, so leave the default if unsure.
