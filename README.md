# HIK-Sense
海康4117超分软件
售后QQ群：672819936

本仓库用于发布 HIK-Sense Android 和桌面安装包。

## 桌面

- [Windows x64 1.0.13](https://github.com/beilusm/HIK-Sense/releases/download/desktop-v1.0.13/HIK-Sense-1.0.13-windows-x64.exe)
- [Ubuntu 24.04 amd64 1.0.11](https://github.com/beilusm/HIK-Sense/releases/download/desktop-v1.0.11/hik-sense_1.0.11-1_amd64.deb)
- [Arch Linux x86_64 1.0.11](https://github.com/beilusm/HIK-Sense/releases/download/desktop-v1.0.11/hik-sense-1.0.11-1-x86_64.pkg.tar.zst)

[桌面 1.0.13 发布说明](https://github.com/beilusm/HIK-Sense/releases/tag/desktop-v1.0.13) · [Qt 源码与替换说明](releases/desktop-v1.0.13/qt-source.txt)

## Android 1.0.37（v53）

发布日期：2026-12-19

[下载最新安装包](https://github.com/beilusm/HIK-Sense/releases/download/v1.0.37/HIK-Sense-1.0.37-v53-release.apk) · [最新发布](https://github.com/beilusm/HIK-Sense/releases/latest) · [历史版本](https://github.com/beilusm/HIK-Sense/releases) · [更新日志](CHANGELOG.md)

- 新增常用材质发射率预设，滑动调节时更稳定。
- 记住上次的全屏预览模式，优化横竖屏切换、工具栏自动隐藏和录制画面方向。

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
