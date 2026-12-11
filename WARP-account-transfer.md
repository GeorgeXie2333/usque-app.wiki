# Move a WARP account with `config.json`

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer-zh-CN)

Usque v0.4.0 can move a personal WARP account or an experimental Zero Trust account between devices. The same file also works with the upstream `usque` command-line app.

## Export from the device that has the account

1. Open **Profiles → Manage accounts → Accounts** and open the account you want to move.
2. Choose **Export config.json**. The file contains this account’s **private key and access token in plain text**. Anyone who gets a copy can use the account.
3. Confirm the export, save the file in a private location and transfer it securely to the other device. Keep it out of support tickets, screenshots and public file shares.

The file carries one account and its endpoint addresses. Keep a separate copy of any License Key. To prepare for a downgrade, also back up your installation, settings and platform-protected credentials before updating. [Back up before updating](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades#back-up-before-updating)

## Import on the other device

1. During first setup, choose **Import config.json**. If you already use Usque, open **Profiles → Manage accounts → Accounts → Add account**. To repair an account with missing or damaged sign-in information, open that account and choose **Set up WARP account**.
2. Choose the import option and pick a file you trust. For an organization account, confirm **Zero Trust** and enter the team name if asked. The file must contain both registered endpoint addresses, IPv4 and IPv6.
3. Confirm the import. Check that the account appears in **Accounts**. If Usque says the selected account already has working sign-in information, go back and use **Add account**.
4. Select the imported account. On **Home**, connect and check the result in an app that uses Usque. [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start#4-connect-and-check)

If you want to choose a different WARP endpoint after importing, verify the account tier in **Manage accounts**, then add its list in **Profiles → Subscriptions**. [Add and switch endpoint subscriptions](https://github.com/GeorgeXie2333/usque-app/wiki/Endpoint-subscriptions)

## Use the addresses from the file

- **Personal WARP.** If the file includes a custom endpoint, look in **Profiles → Scenes** for a scene named after the account and `config.json`. Select it to use those addresses. Importing leaves your current connection and shared endpoints in place. The standard addresses produce no extra scene. If the scene library is full, the account can still be imported.
- **Zero Trust.** The imported pair becomes the registered addresses for that account. Usque clears its previous custom endpoint or subscription. Only import a file from a trusted source. If an organization device must be revoked, ask the administrator to remove it in the Zero Trust dashboard.

[Account file format and import errors](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.0/docs/CONFIG_IMPORT_EXPORT.md)
