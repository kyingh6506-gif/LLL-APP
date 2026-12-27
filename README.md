# LL Android 打包工程

本工程已内置最新 `LL.html`，并配置好 WebRTC 语音/视频通话所需的相机与麦克风权限以及文件上传选择器。

## 方式一：使用 Android Studio 打包
1. 解压后用 Android Studio 打开本目录。
2. 等待 Gradle 同步完成。
3. 菜单栏点击 `Build` -> `Build Bundle(s) / APK(s)` -> `Build APK(s)`，即可在 `app/build/outputs/apk/debug/` 得到 `app-debug.apk`。

## 方式二：GitHub Actions 云端自动打包（无需本地安装）
1. 在 GitHub 新建仓库并上传本目录全部文件。
2. 在仓库 `Actions` 页面运行 `Build LL APK`。
3. 构建完成后下载 `LL-debug-apk` 即可安装到手机。
