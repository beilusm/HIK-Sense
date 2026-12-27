# HIK-Sense
海康4117超分软件
售后QQ群：672819936

本仓库用于发布 HIK-Sense Android 和桌面安装包。

## 桌面

- [Windows x64 1.1.0](https://github.com/beilusm/HIK-Sense/releases/download/desktop-v1.1.0/HIK-Sense-1.1.0-windows-x64.exe)
- [Ubuntu 24.04 / Debian 13 amd64 1.1.0](https://github.com/beilusm/HIK-Sense/releases/download/desktop-v1.1.0/hik-sense_1.1.0-1_amd64.deb)
- [Arch Linux x86_64 1.1.0](https://github.com/beilusm/HIK-Sense/releases/download/desktop-v1.1.0/hik-sense-1.1.0-1-x86_64.pkg.tar.zst)

[桌面 1.1.0 发布说明](https://github.com/beilusm/HIK-Sense/releases/tag/desktop-v1.1.0) · [Qt 源码与替换说明](releases/desktop-v1.1.0/qt-source.txt)

## Android 1.0.38（v54）

发布日期：2026-12-27

[下载最新安装包](https://github.com/beilusm/HIK-Sense/releases/download/v1.0.38/HIK-Sense-1.0.38-v54-release.apk) · [最新发布](https://github.com/beilusm/HIK-Sense/releases/latest) · [历史版本](https://github.com/beilusm/HIK-Sense/releases) · [更新日志](CHANGELOG.md)

- 新增新设备免费试用软件
- 调色板新增 15 种渐变色彩预览，选色更加直观
- 进一步优化性能

## 软件检查更新的固定接口

Windows、Ubuntu 和 Arch 使用[桌面平台更新索引](releases/desktop/latest.json)。Android 使用下面的固定地址获取更新日志与安装包：

```text
https://github.com/beilusm/HIK-Sense/releases/latest/download/latest.json
```

字段说明和后续发布流程见[发布规范](docs/releasing.md)。客户端以整数 `versionCode` 判断是否需要更新。

GitHub 标准最新版 API：

```text
https://api.github.com/repos/beilusm/HIK-Sense/releases/latest
```

Android 使用 `v<versionName>` 标签，桌面使用 `desktop-v<versionName>` 标签。安装包随对应 Release 发布。
