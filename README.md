# BupoBar 安装与更新

这里是 BupoBar 的公开安装包仓库，用于发布 Windows x64 安装包、校验文件和更新说明。

[查看发布版本](https://github.com/bupocc/bupobarRes/releases)

## 安装

正式版本发布后，从 Releases 下载 `.appinstaller` 或 `.msix`，使用 Windows 应用安装程序完成安装。首次从便携版切换前，请退出旧版 BupoBar。

首次使用时，应用会自动准备天气地区与通知接收。Windows 可能请求定位和通知读取权限，请根据需要选择；允许后自动完成配置。此前已拒绝或关闭权限时，应用会提供对应的系统设置入口。

## 更新

在 BupoBar 的“设置 → 数据与关于 → 软件更新”检查新版。正式 `.appinstaller` 安装入口也支持 Windows 的后续更新检查。

每个正式安装包附带同名 `.sha256` 文件。此仓库不发布开发自签包，不要求用户导入开发证书或关闭 Windows 安全功能。

目前尚无正式安装包；首个版本将在可信签名及安装验收完成后发布。
