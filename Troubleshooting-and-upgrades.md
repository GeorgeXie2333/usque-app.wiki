# Common problems and updates

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)

This guide covers Usque v0.3.5. When a problem occurs, note your device, Usque version and the error shown on screen.

## I cannot connect

1. Check that the device itself can go online and that your WARP account is ready under **Profiles → Manage accounts**.
2. For the first attempt, keep the default connection settings. If you enabled chain proxy, turn it off and apply, then check whether ordinary WARP works.
3. Read the error on Home or the relevant page. If a settings result is unconfirmed, choose **Refresh status** before retrying; do not submit the same action repeatedly.
4. If needed, open **Settings → Tools → Network quality → Run network diagnostics** and read the results. Standard checks read local state. Deep checks send test requests after you confirm, and can be cancelled.

## Connected, but an app cannot go online

- On **Proxy**, check that the VPN/TUN or local proxy you need is enabled.
- If using only a local proxy, check that the app has the correct address and port. Mac users can follow [Mac setup](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup).
- On Android, include the app if per-app selection is on. If “Block connections without VPN” is enabled in Android, unselected apps cannot go online.
- Check for direct or blocking rules. After a change, read the apply result and reopen the site.
- When using Proton or another exit, check **Current connection** and errors on the chain proxy page. WARP being connected does not mean the other exit is connected.

## Keep Android apps blocked after the VPN ends

The in-app protection cannot keep working after the VPN process ends. To keep blocking connections without a VPN, enable both **Always-on VPN** and **Block connections without VPN** in Android's system settings. You can open them from Usque's **Settings → Connection & protection → Open Always-on VPN settings**. System prompts may differ by device.

System blocking can also prevent apps outside the VPN from going online. A local proxy alone does not provide a system-wide VPN kill switch.

## Back up before updating

On first launch, v0.3.5 updates older settings. Afterwards, v0.3.4 and earlier cannot read those settings directly; reinstalling an older version does not restore them. The Windows installer also rejects downgrades.

If you may need to go back, back up the old installation and user data, including system-protected account information, before updating. Ask the maintainer about restoration for your device. A copied settings file, diagnostic export or WARP Secret export is not a complete backup. Do not edit version fields or delete recovery records to force an older version to start.

Once you have arranged any needed backup, use the in-app update or choose a matching official package from the [v0.3.5 downloads](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.5). Verify the file and signature using the [installation instructions](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/INSTALLATION.md#verify-before-installing), then follow the prompts. An update may briefly disconnect you. On Linux, keep the same installation format.

## Installation or removal fails

- If the file or signature does not match, do not continue or disable system security features to bypass the warning.
- Windows removal normally keeps personal data unless you explicitly choose to delete it. Android removal deletes app data. On Linux, deleting the AppImage does not remove an installed background service.
- If removal or network restoration fails, keep the error and recovery records. Do not delete services, network settings or recovery records yourself. See the [installation and removal instructions](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/INSTALLATION.md).

## Get help

Search existing [Issues](https://github.com/GeorgeXie2333/usque-app/issues) first. Include the device, version, whether you use VPN or a local proxy, the steps and an error message you have reviewed.

Diagnostic bundles are saved locally and are not uploaded automatically. Review them before sharing. Never post passwords, private keys, complete VPN configurations, verification details or raw diagnostic bundles. Report suspected privacy leaks or security problems privately using the [security policy](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/SECURITY.md).
