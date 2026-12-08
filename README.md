# BupoBar 安装与更新

这里是 BupoBar 的公开安装包仓库，用于发布 Windows x64 安装包、校验文件和更新说明。

[查看发布版本](https://github.com/bupocc/bupobarRes/releases)

## 安装

当前提供 [v0.1.1 未签名预览版](https://github.com/bupocc/bupobarRes/releases/tag/v0.1.1)，附件为 `.unsigned.msix` 与校验文件。该包尚不能作为普通 Windows 设备可直接安装的正式安装包；常规双击安装需要可信签名。本预览的临时 Publisher 后续可能变化，不承诺原位升级到正式版。

正式签名版本发布后，再从 Releases 下载 `.appinstaller` 或 `.msix`，使用 Windows 应用安装程序完成安装。首次从便携版切换前，请退出旧版 BupoBar。

首次使用时，应用会自动准备天气地区与通知接收。Windows 可能请求定位和通知读取权限，请根据需要选择；允许后自动完成配置。此前已拒绝或关闭权限时，应用会提供对应的系统设置入口。

## 更新

正式版本可在 BupoBar 的“设置 → 数据与关于 → 软件更新”检查。正式 `.appinstaller` 安装入口也支持 Windows 的后续更新检查。当前未签名预览不提供 `.appinstaller`，不通过应用内正式更新通道推送。

每个安装附件附带同名 `.sha256` 文件。当前未签名预览已明确标识；不要求用户导入开发证书或关闭 Windows 安全功能。

可信签名、真实安装、权限及跨版本升级验收仍待完成，正式签名安装版将另行发布。
