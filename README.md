# CarWithin · 三阳 HUSKY 150/300 云端构建仓库

本仓库只放构建配置与补丁，不含上游源码。工作流会从 `xmz28/CarWithin` 拉取固定基线 `98a21ab`（1.2.0），打上下面的补丁后在云端编译。

## 文件

| 文件 | 用途 |
|---|---|
| `carwithin-husky.patch` | 150/300 档位与抓包适配补丁，SHA256 `69ba024604c75e3a560e76d2b98d2686d21b987565853b6d44adfc51c1759916` |
| `.github/workflows/build-android.yml` | GitHub Actions 云端编 Android debug APK |
| `.github/workflows/build-ios.yml` | 备用：GitHub Actions macOS runner 编未签名 IPA |
| `codemagic.yaml` | Codemagic 云端编未签名 IPA（含 MFi 身份注入） |

## 出包

- Android：GitHub 仓库 **Actions** → `Build CarWithin HUSKY Android APK` → Run workflow → 下载 artifact。
- iOS：Codemagic 选 `husky-unsigned-ipa` 工作流；或 GitHub Actions 跑 `Build CarWithin HUSKY iOS IPA (unsigned)`。产物需自行用 Sideloadly 签名。

## 修改补丁后

重新生成 `carwithin-husky.patch`，把新 SHA256 同步到上面三个配置里的 `PATCH_SHA256`，并按需更新 `UPSTREAM_REF`，再推送。

> 抓包证据、改动明细、安装与实车验证步骤见同级的 `../carwithin-150-300-delivery/` 目录（`打包说明.md`、`改动说明.md`、`HUSKY300抓包分析结论.md`）。

代码按 AGPL-3.0 开源，请保留上游署名与协议。
