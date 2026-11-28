# HIK-Sense
海康4117超分软件
售后QQ群：672819936

本仓库用于发布 HIK-Sense Android 和桌面安装包。

## 桌面

- [Windows x64 1.0.4](https://github.com/beilusm/HIK-Sense/releases/download/desktop-v1.0.4/HIK-Sense-1.0.4-windows-x64.exe) · [发布说明](https://github.com/beilusm/HIK-Sense/releases/tag/desktop-v1.0.4) · [Qt 源码与替换说明](releases/desktop-v1.0.4/qt-source.txt)
- [Ubuntu 24.04 amd64](https://github.com/beilusm/HIK-Sense/releases/download/desktop-v1.0.1/hik-sense_1.0.1-1_amd64.deb)
- [Arch Linux x86_64](https://github.com/beilusm/HIK-Sense/releases/download/desktop-v1.0.1/hik-sense-1.0.1-1-x86_64.pkg.tar.zst)

[Ubuntu 和 Arch 1.0.1 发布说明](https://github.com/beilusm/HIK-Sense/releases/tag/desktop-v1.0.1) · [Qt 源码与替换说明](releases/desktop-v1.0.1/qt-source.txt)

## Android 1.0.36（v52）

发布日期：2026-11-21

[下载最新安装包](https://github.com/beilusm/HIK-Sense/releases/download/v1.0.36/HIK-Sense-1.0.36-v52-release.apk) · [最新发布](https://github.com/beilusm/HIK-Sense/releases/latest) · [历史版本](https://github.com/beilusm/HIK-Sense/releases) · [更新日志](CHANGELOG.md)

更新日志：

- 热像预览与拍照录像支持双指缩放。
- 优化横竖屏的取景与测温布局
- 修复已知问题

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
