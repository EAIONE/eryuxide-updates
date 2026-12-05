# 二语习得 App · 更新源

本仓库是「二语习得」Android App 的**应用内更新专用源**，公开、供匿名下载。不与其他 App 共用。

## 文件

- `updates.json`：机器可读的版本清单，App「我的 → 检查更新」读取此文件。字段见下。
- `index.html`：人看的下载落地页，读取同一份 `updates.json`。
- `apks/`：签名后的发布包，文件名用 ASCII 小写（如 `eryuxide_v1.0.0.apk`），通过 `raw.githubusercontent.com` 匿名下载。
- `apks/README.md`：发版步骤。

## updates.json 字段

| 字段 | 含义 |
| --- | --- |
| `versionCode` | Android 版本号，递增整数 |
| `versionName` | 展示版本，如 `1.0.0` |
| `apkUrl` | APK 的 raw 完整 HTTPS 地址 |
| `sha256` | APK 的 SHA-256，下载后校验 |
| `size` | 字节大小 |
| `minSupportedVersion` | 低于此版本强制更新 |
| `signatureFingerprint` | 发布证书公钥指纹（展示用；客户端校验用的是构建期内置的常量） |
| `publishedAt` | 发布日期 |
| `changelog` | 更新日志数组 |

## 安全边界

- 签名私钥（keystore）**永不**进本仓库，只在发布者本地离线保管。
- 客户端内置发布证书指纹常量，下载后校验 `sha256` + 签名 + 包名，任一失败即丢弃更新、保留旧版本。
- 安装需用户显式授权（Android 8+ `REQUEST_INSTALL_PACKAGES`），不静默安装。

## 发版

见 `apks/README.md`。核心：签名打包 → 算 SHA-256 → 改 `updates.json` → 放 APK → `git push`。
