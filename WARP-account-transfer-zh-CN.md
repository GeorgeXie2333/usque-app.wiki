# 用 `config.json` 迁移 WARP 账号

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer) · **简体中文**

在 Usque v0.4.1 中，可以把个人版 WARP 或实验性 Zero Trust 账号迁移到另一台设备。导出的文件也可以交给上游 `usque` 命令行工具使用。

## 在原设备导出

1. 打开 **配置 → 账号管理 → 账号**，点开要迁移的账号。
2. 选择 **导出 config.json**。文件会**明文保存这个账号的私钥和访问令牌**。任何拿到文件的人都可以使用这个账号。
3. 确认导出，存到只有自己能访问的位置，再通过私密渠道传到新设备。不要把文件或内容截图贴到公开网盘、Issue 或求助帖。

这个文件只包含一个账号的凭据和端点地址。许可证密钥请单独保管。如果还打算回退应用版本，升级前也要备份安装、设置和由系统保护的凭据。[升级前先备份](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN#升级前先备份)

## 在新设备导入

1. 首次设置时选择 **导入 config.json**。如果已经在使用 Usque，打开 **配置 → 账号管理 → 账号 → 添加账号**。要修复登录信息缺失或损坏的账号，则打开该账号，选择 **设置 WARP 账号**。
2. 选择导入，打开来自可信来源的文件。组织账号请确认已选择 **Zero Trust**，按提示填写团队名称。文件需要同时包含登记的 IPv4 和 IPv6 端点地址。
3. 确认导入，在 **账号** 列表查看结果。如果提示当前账号已有可用的登录信息，返回并选择 **添加账号**。
4. 选用导入的账号，在 **首页** 点击 **连接**，再用一个经过 Usque 的应用检查结果。[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN#4-连接并检查)

导入后如果想换一个 WARP 端点，可在 **账号管理** 中核对账号类型，再到 **配置 → 端点订阅** 添加对应的列表。[添加和切换端点订阅](https://github.com/GeorgeXie2333/usque-app/wiki/Endpoint-subscriptions-zh-CN)

## 使用文件中的端点

- **个人版 WARP**。如果文件带有自定义端点，请到 **配置 → 场景** 找到以账号名和 `config.json` 命名的场景，选用后才会使用这组地址。导入期间，当前连接和共享端点会继续使用原来的设置。文件使用标准地址时不会新增场景。场景库已满时，账号仍可导入。
- **Zero Trust**。导入的两个地址会成为该账号登记的端点，原先给这个账号设置的自定义端点或订阅会清除。请确认文件来源可信。如果需要撤销组织设备的使用权，请管理员在 Zero Trust 后台移除设备。

[账号文件格式与导入错误说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/CONFIG_IMPORT_EXPORT.md)
