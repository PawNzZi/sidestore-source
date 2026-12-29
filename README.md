# PawNzZi 应用源

> SideStore / AltStore 兼容的非官方应用合集。当前快照：**2026-12-29**。

**源地址：** `https://pawnzzi.github.io/sidestore-source/source.json`

iPhone 上添加（需已安装 SideStore）：

```text
sidestore://source?url=https%3A%2F%2Fpawnzzi.github.io%2Fsidestore-source%2Fsource.json
```

也可以打开 SideStore → Sources → 添加源，粘贴上面的 HTTPS 地址。LiveContainer 新版 Sources 同样读取 AltSource，JSON 同时保留当前版本入口字段与现代 `versions` 数组；未在 LiveContainer 真机上单独验证。应用页面：[https://pawnzzi.github.io/sidestore-source/](https://pawnzzi.github.io/sidestore-source/)。

## 当前收录

| 应用 | Bundle ID | 版本 (Build) | 最低系统 | IPA 大小 | SHA-256 | 来源 |
| --- | --- | --- | --- | ---: | --- | --- |
| Coda | `wow.caicai.coda` | 0.1.7 (102) | iOS 16.0+ | 11,253,583 字节 | `282a00b780a00fc96f3bc8834e0fec045cfd2f2b17370986bbbda979529ddcc5` | [发布页](https://github.com/Wow-CaiCai/Coda/releases/download/v0.1.7/Coda-iOS-0.1.7.ipa) |
| 知乎-- | `com.huamurui.ZhihuMinusMinus` | 0.10.3 (1) | iOS 16.4+ | 15,361,147 字节 | `8315aa449f9412fc38cfc49851e5d87963dfca7787908301a031b2eb9ca73160` | [发布页](https://github.com/huamurui/zhihu-minus-minus/releases/download/v0.10.3/zhihu-minus-minus-v0.10.3-unsigned.ipa) |
| RubyReel | `com.example.RubyReel` | 1.3.0 (12) | iOS 26.0+ | 18,250,626 字节 | `c867eece8db6fd3fce78be3a55c86763718ab7c0f759d7d83ef0b4df70ec3f5a` | [发布页](https://github.com/mengangs/RubyReel/releases/download/v1.3.0/RubyReel-v1.3.0-unsigned.ipa) |
| HGhubX | `com.hghubx.app` | 3.10.0 (3.10.0) | iOS 15.0+ | 8,290,643 字节 | `7d60e0966a84c06e5314efac433c526d6e8ba0f605c08fcbd990a0a99a73c393` | [发布页](https://github.com/zxsos/HGhubX/releases/download/v3.10.0/HGhubX_3.10.0_ios.ipa) |

以上版本、Build、最低系统、图标、权限和哈希均从**实际 IPA**读取/计算，而不是抄自 README。下载地址直连四位作者原仓库的 GitHub Release，本仓库不转存或修改 IPA；若上游删除旧资产，旧链接会失效，届时更新本清单即可。

## 实现与校验

- 采用 AltSource v2 字段：应用含 `appPermissions`（权限以 IPA 实际 entitlement 与 `Info.plist` 中的 `*UsageDescription` 为准），版本含 `version`、`buildVersion`、`date`、`downloadURL`、`size`、`minOSVersion`、`sha256`。
- 同时保留与最新版一致的 `version`、`versionDate`、`versionDescription`、`downloadURL`、`size` 顶层兼容字段，便于 LiveContainer 当前读取器直接展示和安装；`versions[0]` 即最新版。
- 不含 `marketplaceID`，按非公证/未签名 IPA 处理，避免 SideStore 误判为公证应用。
- 四个 IPA 实际都未携带签名 entitlement，`appPermissions.entitlements` 因此均为空数组；隐私权限按 IPA 实际声明填写。**Coda 官方自带清单遗漏了实际的相册写入权限**，本聚合源已修正为包含 `NSPhotoLibraryAddUsageDescription`。
- 图标取自作者仓库的官方图像（Coda 1024、知乎-- 192、RubyReel 512、HGhubX 256），保存在 `docs/icons/`；源图标是四枚原图标的本地拼合。

### 兼容性提示

| 应用 | 最低 iOS 版本 | 使用前须知道 |
| --- | --- | --- |
| Coda | 16.0 | 不内置音乐平台；需自行在设置里安装插件才有在线内容。 |
| 知乎-- | 16.4 | 第三方非官方客户端；上游说明 iOS 15.1–16.3 应使用旧版 v0.9.3。本清单目前只列最新稳定版。 |
| RubyReel（显示名 Ruby） | 26.0 | IPA 的 Bundle ID 是上游原样的 `com.example.RubyReel`；仅 iOS 26+，旧系统不会显示可安装版本。 |
| HGhubX | 15.0 | 不内置视频源；官方 IPA 是 ad-hoc signed、无额外 entitlement。遵守其 PolyForm 非商业许可与使用须知。 |

这是静态版本快照：上游日后发布新版本时 GitHub Pages 不会自动改写清单，需要重新生成/提交。下载 URL 指向原 Release，因此若上游删除了旧资产，本仓库也无法恢复下载，需要更新清单或改链。

## 本地预览与更新

```powershell
cd E:\workspace\新建文件夹\sidestore-source
python -m http.server 8080 --directory docs
# 打开 http://127.0.0.1:8080/
```

源 JSON 是 [docs/source.json](docs/source.json)，说明页是 [docs/index.html](docs/index.html)。更新版本时请同时更新新版 IPA 的版本/Build/权限/大小/SHA-256，以及三处兼容字段与 `versions[0]`。

## 声明

本仓库仅聚合公开的第三方发布信息，与 Coda、知乎--、RubyReel、HGhubX、SideStore 或 AltStore 的开发者均无隶属、授权或背书关系。各应用及其图标、内容、许可证归原作者所有；请阅读每个上游仓库的许可与使用说明。IPA 为未签名原包，安装时的签名、证书与 Apple ID 均由你的 SideStore 管理。
