# 俄罗斯方块游戏

一个经典的手机/电脑网页版俄罗斯方块游戏。

## 游戏特性

- 🎮 经典俄罗斯方块玩法
- 📱 支持 PC 和手机端
- 🕹️ 支持键盘和触屏控制
- 📈 计分和等级系统
- 🔄 下一个方块预览
- 💾 PWA 支持，可添加到主屏幕

## 如何运行

### 方法1：直接在浏览器打开
```bash
# 使用任意 HTTP 服务器
npx serve .
# 或者
python -m http.server 8080
```
然后访问 http://localhost:8080

### 方法2：安装为 PWA 应用
1. 用手机浏览器打开游戏网页
2. 点击"添加到主屏幕"
3. 即可像原生应用一样使用

## APK 构建指南

由于当前环境无法直接生成 APK，请选择以下方式：

### 方式1：使用在线服务（推荐）

1. **PWABuilder** (免费)
   - 访问 https://www.pwabuilder.com/
   - 输入游戏网址或上传文件
   - 下载 APK

2. **Capacitor** (需要本地配置)
   ```bash
   npm install @capacitor/core @capacitor/cli @capacitor/android
   npx cap add android
   npx cap open android
   ```

3. **Apache Cordova**
   ```bash
   npm install -g cordova
   cordova create tetris-app
   cd tetris-app
   cordova platform add android
   # 复制 index.html 到 www 目录
   cordova build android
   ```

### 方式2：Android Studio
1. 下载 Android Studio: https://developer.android.com/studio
2. 创建新项目 → 选择 "Empty Views Activity"
3. 将 web 文件放入 assets 文件夹
4. Build → Build APK

## 操作说明

| 操作 | 键盘 | 触屏 |
|------|------|------|
| 左移 | ← | ← 按钮 |
| 右移 | → | → 按钮 |
| 下落 | ↓ | ↓ 按钮 |
| 旋转 | ↑ | ↻ 按钮 |
| 暂停 | 空格 | - |

## 文件结构

```
tetris/
├── index.html      # 游戏主文件
├── manifest.json   # PWA 配置
├── sw.js          # Service Worker
└── README.md      # 说明文档
```

## 托管游戏

你可以通过以下方式托管游戏：
- GitHub Pages
- Vercel
- Netlify
- 任意静态网页托管
