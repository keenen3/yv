# 2026考研打卡 - Android APK 项目

## 快速开始（3步生成 APK）

### 第1步：注册 GitHub 账号
访问 https://github.com/signup 注册（免费，不需要梯子）

### 第2步：创建仓库并上传代码
1. 登录 GitHub，点击右上角 **+** → **New repository**
2. 仓库名称填：`kaoyan-checkin`
3. 选择 **Public**（免费）
4. 点击 **Create repository**
5. 在仓库页面，点击 **uploading an existing file**
6. 把本项目所有文件拖拽上传（或点击选择文件）
7. 点击 **Commit changes**

### 第3步：等待自动编译
上传后，GitHub Actions 会自动开始编译：
1. 点击仓库顶部的 **Actions** 标签
2. 看到 `Build APK` 工作流正在运行（约 3-5 分钟）
3. 变绿后点击进入，找到 **Artifacts** 区域
4. 下载 `kaoyan-checkin-apk` 压缩包
5. 解压得到 `.apk` 文件，安装到手机即可！

---

## 项目结构

```
KaoyanCheckin/
├── .github/workflows/build.yml    # GitHub Actions 自动编译配置
├── app/
│   ├── src/main/
│   │   ├── java/com/kaoyan2026/app/MainActivity.kt   # 原生 Kotlin 代码
│   │   ├── res/layout/activity_main.xml              # 布局文件
│   │   ├── res/values/                               # 颜色、主题、字符串
│   │   ├── res/mipmap-xxx/                           # 应用图标（需替换）
│   │   └── assets/index.html                         # 打卡页面（核心）
│   └── build.gradle.kts                              # App 构建配置
├── build.gradle.kts                                  # 项目构建配置
├── settings.gradle.kts
├── gradle.properties
└── gradlew / gradlew.bat                             # Gradle wrapper
```

---

## 自定义图标

默认使用 Android 默认图标。要替换：
1. 准备 5 种尺寸的 PNG 图标：
   - 48x48 (mdpi)
   - 72x72 (hdpi)
   - 96x96 (xhdpi)
   - 144x144 (xxhdpi)
   - 192x192 (xxxhdpi)
2. 替换 `app/src/main/res/mipmap-xxx/` 下的 `ic_launcher.png`
3. 重新上传，GitHub Actions 会自动重新编译

---

## 常见问题

**Q: GitHub 访问慢怎么办？**
A: 国内大部分地区可以直接访问 GitHub。如果很慢，可以尝试：
   - 使用手机流量
   - 使用 GitHub 加速器（如 ghproxy.com）
   - 修改 hosts（搜索 "GitHub 加速"）

**Q: 编译失败怎么办？**
A: 进入 Actions 页面，点击失败的运行记录，查看日志。常见问题：
   - 文件没上传完整 → 重新上传
   - 网络问题 → 点击 "Re-run jobs" 重新运行

**Q: 可以修改打卡内容吗？**
A: 可以！直接修改 `app/src/main/assets/index.html` 里的内容，重新上传即可。

**Q: APK 安装时提示风险？**
A: 因为不是应用商店签名的，属于正常提示。点击"继续安装"即可。

---

## 技术说明

- **Kotlin + Android WebView**：原生 App 外壳，加载本地 HTML
- **localStorage 持久化**：打卡数据保存在手机本地，完全离线
- **GitHub Actions 自动编译**：免费 CI/CD，每次推送代码自动构建 APK
