# APK 存放目录（更新仓库）

本目录位于专用更新仓库 `https://github.com/EAIONE/eryuxide-updates`（公开），APK 通过 GitHub raw 匿名下载，Gitee raw 因 >10MB 强制登录故不使用。

把签名后的发布包放在这里，文件名用 ASCII 小写、避免中文与空格（URL 稳定），与 `updates.json` 的 `apkUrl` 保持一致，例如 `eryuxide_v1.0.0.apk`。

发布新版本步骤：
1. 用发布 keystore 签名打包，得到 APK（如 `eryuxide_v1.0.0.apk`）。
2. 计算 SHA-256：`certutil -hashfile eryuxide_v1.0.0.apk SHA256`（Windows）。
3. 用发布证书计算签名指纹（SHA-256 摘要）并固化进客户端常量（客户端只认这个指纹，不从更新源取）。
4. 更新仓库根目录 `updates.json`：`versionCode`、`versionName`、`apkUrl`（raw 完整 URL）、`sha256`、`size`、`minSupportedVersion`、`publishedAt`、`changelog`。
5. 把新 APK 放进本目录，`git add && git commit && git push`（旧包可保留供回退）。
6. App 内「我的 → 检查更新」即可发现新版本；推送后可用 curl 验证 raw 链接可匿名下载。

注意：
- 签名私钥（keystore）**不要**放进本目录、不要进仓库、不要上传；它只在你本地离线保管。
- `signatureFingerprint` 是公钥指纹（可公开），私钥永不外泄。
- 每次发布都要同步版本号与 `minSupportedVersion`；低于该值的旧版本会被强制提示更新。
