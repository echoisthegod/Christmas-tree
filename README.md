# Ethan Dai·Merry Christmas

一个无需构建的 Three.js 手势圣诞树网页。包含粒子圣诞树、极光背景、相框照片、圣诞倒计时、循环音乐、鼠标/触屏交互和 MediaPipe 摄像头手势。

## 功能

- 张开手掌：散开圣诞树。
- 握拳：聚拢圣诞树；聚拢后低速自转。
- 散开时挥手：惯性旋转，触发后有 1.5 秒冷却。
- 散开时比数字 1：按顺序打开相框照片。
- 支持摄像头画面显示开关、照片上传、祝福编辑、音乐开关和全屏。
- 手部短暂出画时保留约 0.8 秒跟踪状态，并动态缩放输入辅助接回。

## 项目结构

```text
Ethan-Dai-Merry-Christmas/
├── index.html
├── assets/
│   ├── christmas-music.mp3
│   ├── hands/                 # MediaPipe Hands 本地模型、WASM 与许可
│   └── vendor/
│       ├── three.min.js       # Three.js 0.152.2
│       └── three.LICENSE.txt
├── .github/workflows/pages.yml
├── .gitattributes
├── .gitignore
├── .nojekyll
├── README.md
└── THIRD_PARTY_NOTICES.md
```

## 本地预览

不要直接双击 HTML。请在项目文件夹启动本地服务器：

```bash
python -m http.server 8080
```

然后打开 `http://localhost:8080`。摄像头手势需要授权，并使用 localhost 或 HTTPS 环境。

## 上传到 GitHub

1. 在 GitHub 新建一个空仓库，建议名为 `Ethan-Dai-Merry-Christmas`，不要额外初始化 README。
2. 在本文件夹中执行：

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<你的GitHub用户名>/Ethan-Dai-Merry-Christmas.git
git push -u origin main
```

也可以把本文件夹作为本地仓库添加到 GitHub Desktop，再执行 **Publish repository**。

## 开启 GitHub Pages

1. 推送后进入仓库 **Settings → Pages**。
2. 在 **Build and deployment → Source** 中选择 **GitHub Actions**。
3. 打开 **Actions**，等待 `Deploy static site to GitHub Pages` 完成；若首次未自动运行，手动执行 **Run workflow**。
4. 完成后访问：

```text
https://<你的GitHub用户名>.github.io/Ethan-Dai-Merry-Christmas/
```

以后推送到 `main` 分支会自动重新发布。无需 npm、Node.js 或构建命令。使用免费 GitHub Pages 时，最简便的方式是创建公开仓库。

## 修改内容

- 网页标题、左上角名称与加载页名称：编辑 `index.html`。
- 默认祝福：搜索 `圣诞快乐！`，同步修改初始文本和备用文本。
- 音乐：替换 `assets/christmas-music.mp3`，保持文件名不变。
- 相框照片：运行网页后使用“替换相框照片”按钮；上传照片仅当前会话有效。
- 手势、树形和粒子参数：集中在 `index.html` 内，修改前建议保留备份。

## 注意

- 请完整保留 `assets/`，不要只上传 `index.html`。
- 浏览器可能拦截有声自动播放；首次点击、触摸或键盘操作后会自动尝试播放。
- 手完全离开摄像头范围后无法识别动作。
- 公开发布前请确认音乐等素材的使用和分发权，详见 `THIRD_PARTY_NOTICES.md`。
