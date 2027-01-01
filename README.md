# 拾错本（Android APK 自动打包工程）

这是已配置好 **Capacitor 6 + GitHub Actions** 的极简打包工程，无需在本地安装 Android Studio 或 Gradle，推送到 GitHub 后即可在云端自动生成可安装的 Android APK。

## 上传到 GitHub（rwt625）并打包步骤

1. 登录 GitHub，在账号 `rwt625` 下新建一个仓库，例如命名为 **`shicuoben`**（Public 或 Private 均可，推荐先用 Private）。
2. 将本压缩包解压，把里面的全部文件（**注意包含隐藏文件夹 `.github/workflows/build-apk.yml`**）上传到仓库根目录并提交到 `main` 分支：
   - **方法 A（命令行）**：
     ```bash
     git init
     git branch -M main
     git add .
     git commit -m "init shicuoben apk project"
     git remote add origin https://github.com/rwt625/shicuoben.git
     git push -u origin main
     ```
   - **方法 B（网页上传）**：打开仓库 → 点击 `Add file` → `Upload files` 拖入文件（部分系统会隐藏 `.github` 文件夹，请在网页上用 `Add file` → `Create new file`，路径填入 `.github/workflows/build-apk.yml` 并粘贴内容）。
3. 进入仓库顶部的 **Actions** 标签页，等待约 2～4 分钟直到 `Build Android APK` 出现绿色对勾 ✅。
4. 点进该次构建任务，在底部 **Artifacts** 区域点击 **`shicuoben-debug-apk`** 下载解压，得到 `app-debug.apk`，发送到手机直接安装即可。

## 后续更新

以后只需修改 `www/index.html`（或新增功能文件）并重新提交到 `main` 分支，GitHub Actions 会自动重新打包新版 APK。
