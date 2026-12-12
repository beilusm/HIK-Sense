# 发布与更新接口规范

## 仓库结构

```text
README.md
CHANGELOG.md
docs/releasing.md
releases/
  v1.0.31/notes.md
  v1.0.32/
    notes.md
    latest.json
  desktop/
    latest.json
  desktop-v<versionName>/
    notes.md
    qt-source.txt
```

Git 仅保存发布说明、更新元数据和规范。安装包和扩展文件作为 GitHub Release 附件分发。
版本标签标记发布元数据提交，并非应用源码提交；应用源码在独立仓库管理。

## Android Release 约定

- 一个正式版本对应一个标签 `v<versionName>`，例如 `v1.0.32`。
- 标题统一为 `HIK-Sense <versionName>`，正文使用该版本 `notes.md`。
- 每个 Release 仅包含本版本 APK 和 `latest.json`；历史迁移版 v1.0.31 保留原 APK 与说明。
- APK 文件名为 `HIK-Sense-<versionName>-v<versionCode>-release.apk`。
- 已发布版本不改号、不移动标签、不替换原 APK；新版本建立新的 Release。
- 只有完整上传并核对附件后，才能发布并显式标记最新稳定版；草稿/预发布不作为最新正式版。
- 不再使用共用的 `app` 标签混放不同版本。

## 客户端固定地址

```text
https://github.com/beilusm/HIK-Sense/releases/latest/download/latest.json
```

每个新 Release 都上传文件名完全相同的 `latest.json`，因此软件中的请求地址无需随版本变化。
客户端需允许 HTTPS 重定向；该地址最终返回 JSON。缓存可能短暂保留旧版本信息。

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| schemaVersion | integer | 接口结构版本，当前为 1 |
| applicationId | string | Android 包名 |
| versionName | string | 展示版本，例如 1.0.32 |
| versionCode | integer | Android 内部版本号，例如 48；用于更新比较 |
| releaseDate | string | 发布日期，YYYY-MM-DD |
| minSdkVersion | integer | 最低 Android API 级别 |
| changelog | string[] | 本版本面向用户的更新条目 |
| downloadUrl | string | 指向本版本 APK 的 HTTPS 固定下载地址 |
| releaseUrl | string | 本版本 Release 页面 |
| apkSize | integer | APK 字节数，用于展示和下载长度检查 |

客户端读取 JSON 后，仅当 `applicationId` 匹配且远端 `versionCode` 大于本机时提示更新；
显示 `versionName`、`changelog`，使用 `downloadUrl` 下载。不能按版本字符串字典序比较。
元数据和文件长度不构成应用授权依据；升级兼容性继续依赖 Android 包名、版本与原签名证书校验。
本仓库不提供 APK SHA 字段、不计算或比对整包 SHA、不发布 `.sha256` 文件。

也可直接使用 GitHub 标准 API：

```text
https://api.github.com/repos/beilusm/HIK-Sense/releases/latest
```

其中 `tag_name` 为版本标签，`body` 为 Markdown 更新日志，`assets` 为附件列表。
自定义 JSON 额外提供 `versionCode`、最低系统版本等 Android 更新需要的明确字段。

## Android 发布顺序

1. 取得用户对该批正式发布的明确授权，确认现有 APK 的版本、包名、原证书及静态检查记录。
2. 新增 `releases/v<versionName>/notes.md` 和 `latest.json`，更新 README 与 CHANGELOG。
   JSON 的更新条目与 Release 正文一致，下载地址使用本次独立版本标签。
3. 核对 JSON、版本、文件名、字节数、文档链接和提交范围。引用来源仓库中对应 APK 的测试记录和发行批准。
4. 提交元数据到 `main`，创建对应版本标签，建立草稿 Release。
5. 上传唯一的该版本 APK 及该版本 `latest.json`，核对附件名称、大小和 uploaded 状态。
6. 发布正式 Release 并显式设为 latest；读取固定 JSON 地址和标准 latest API，核对返回同一版本。
7. 记录实际发布地址和提交。测试人员在获准的目标设备上验证实际更新入口与升级，并登记版本和结果。产品体验反馈单独记录。

## 桌面正式版

- 同批批准的桌面目标共用 `desktop-v<versionName>`。标签指向本批的发布元数据提交，
  正文使用版本目录中的 `notes.md`，附对应的 Qt 源码与替换说明链接。
- Windows x64 发布 `HIK-Sense-<versionName>-windows-x64.exe`，小于 100,000,000 字节。
  Ubuntu 24.04 amd64 发布 `hik-sense_<versionName>-1_amd64.deb`，Arch x86_64 发布
  `hik-sense-<versionName>-1-x86_64.pkg.tar.zst`。Linux 的 `-1` 是包管理器修订，应用版本为三段式 `versionName`。
- GitHub 分发包使用 H4D1 签名清单验证正式程序组件和可选 CUDA 扩展。发布说明写明
  安装包未使用 Authenticode 发布者签名，Windows 可能提示「未知发布者」。
- 在草稿核对安装包的文件名、大小和 SHA-256 与 4117 正式打包回执一致，发布桌面 Release 时关闭 GitHub 的「设为最新版」。
  从公网读回桌面附件，并确认 GitHub latest API 及 Android 固定更新 JSON 继续指向当前 Android 版本。
- 三端客户包读取 `releases/desktop/latest.json`。索引格式为 `schemaVersion: 1`，
  `applicationId` 为 `com.hikvision.hik-sense.desktop`。目标分别为
  `windows-x64`、`ubuntu-24.04-amd64` 和 `arch-x86_64`。每个目标最多保留一条已公开发行记录，
  包含版本、发布日期、附件字节数、更新说明、发行页和固定下载地址。无已公开桌面版本时保留空 `releases` 列表。
- 从 `main` 的当前索引暂存新条目，保留本批未更新目标。每份获准主包都公开且可读回后，
  更新固定索引并匿名核对。桌面草稿与 CUDA 扩展均不进入主包索引。

## Windows CUDA 超分扩展

使用独立预发布标签 `desktop-cuda-<build_id>`。首次上架时采用当批 Windows H4D1 构建 ID。
`releases/desktop/cuda-assets.json` 以文件名为键、含 `size` 和 `sha256` 的对象为值组成附件清单，按键递归排序、紧凑 ASCII JSON 编码后计算 SHA-256，以此摘要映射到既有标签。相同集合复核全部附件后复用。每个主包独立签名并登记到格式 3 目录。扩展 Release 始终保留预发布标记，Android 正式版继续提供 `releases/latest`。
附件使用 4117 构建导出的固定文件名及内容。扩展的 Release 说明列出对应主包构建、
系统与显卡要求、依赖许可和需下载的字节数。

1. 取得用户对当前主包和扩展批次的明确发布许可。
2. 新集合创建草稿并上传扩展导出的文件。对所有集合核对文件名、字节数和固定 SHA-256。
3. 新集合发布为预发布，所有集合均公开读回附件。通过拟配置的代理逐项验证文件，再核对 Android
   固定更新地址和标准 latest API 仍指向当前 Android 正式 Release。
4. 在 HIK-Server 启用对应 build ID，读回公网目录。设置页按该 ID 查询下载地址。
   如实记录对应 Windows 构建的下载、安装、CUDA 预览和卸载验证状态。
5. 下架时移除对应的主包 ID 映射，保留供其他构建使用的附件。

官方地址规则：[固定最新版及附件链接](https://docs.github.com/en/repositories/releasing-projects-on-github/linking-to-releases)、
[最新版 API](https://docs.github.com/en/rest/releases/releases#get-the-latest-release)。
