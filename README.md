<div align="center">

<img src="docs/screenshots/tree.webp" alt="粉樱星光圣诞树演出画面：粉色粒子圣诞树与手写体圣诞祝福" width="100%">

<h1>Merry Christmas · 粉樱星光圣诞树</h1>

<p><strong>一棵用原生 WebGL2 手写的粉色粒子圣诞树。</strong><br>
没有框架，没有构建步骤；一个 HTML 文件，就是一整场圣诞演出。</p>

<p>
  <img alt="HTML5 single file" src="https://img.shields.io/badge/HTML5-single--file-e34f26?logo=html5&amp;logoColor=white">
  <img alt="WebGL2" src="https://img.shields.io/badge/WebGL2-2.0-ff69b4">
  <img alt="npm dependencies 0" src="https://img.shields.io/badge/npm%20deps-0-2ea44f">
  <img alt="MIT License" src="https://img.shields.io/badge/license-MIT-f5c542">
</p>

<p><a href="https://moshang-2007.github.io/christmas-tree/"><strong>🎄 在线体验</strong></a> · <a href="#english">English ↓</a></p>

</div>

> **开场约 21 秒**：冷暖双星流画出 ∞ 汇聚成一只高定星光蝴蝶，试翼俯冲轻点星海，再沿十层树形螺旋飞升、织出整棵圣诞树；它在树顶落定加冕，超新星与烟火绽放，最后手写祝福逐行浮现。  
> 建议在桌面端或手机横屏体验，并自选一首喜欢的音乐。

这不只是一棵静态的树：你可以拖动它、把它散成星尘、切进双旋臂星海；可以挂上自己的照片，让它们平时停在树上，散开时围成一颗发光的爱心；还可以打开摄像头，用手掌、拳头和食指控制它。

---

## 🎬 画面预览

**星光蝴蝶长镜头开场**

<img src="docs/screenshots/butterfly-opening.webp" alt="星光蝴蝶长镜头开场关键帧：双星流汇聚、蝴蝶成形、试翼俯冲、螺旋织树、树体成形与树顶加冕" width="100%">

**开场封面与星海模式**

| 开场封面 | 星海模式 |
| :---: | :---: |
| <img src="docs/screenshots/cover.webp" alt="开场封面：Merry Christmas 与播放圣诞演出按钮" width="100%"> | <img src="docs/screenshots/star-sea.webp" alt="星海模式：双旋臂银河与旋转星尘" width="100%"> |

## ✨ 亮点

- **93 万+ 粒子，十层 S 型收腰树体**：以月光珍珠白、玫瑰香槟金、樱粉石英与暮光浅紫为主调的水晶松枝，加上花环、星冠、树干、落星、冲击波、烟火与星尘核心等 13 类粒子层，共同组成一棵会呼吸的圣诞树。
- **约 21 秒的电影感开场**：左右冷暖双星流在画面中央画出 ∞ 汇聚成一只高定星光蝴蝶；3.1 秒起试翼、4.0 秒俯冲轻点星海，随后沿十层树形螺旋飞升，边飞边织出水晶松枝与四股香槟金丝缎带；10.8 秒在树顶落定加冕并触发超新星与烟火，最后落到逐行浮现的手写祝福。
- **重制的星海模式**：在深靛蓝星云与三层漂浮星点之上，14% 核球与星棒、77% 旋臂、9% 深空星群组成一座倾斜的双主旋臂银河——核心是玫瑰金星棒与白金核球，旋臂由樱粉过渡到紫罗兰与电光蓝，并缀有亮星团、星轨环、流星雨与环游银河的星光蝴蝶。镜头抬高拉远，银心居中、整条旋臂完整入画。
- **可以玩的圣诞树**：拖动旋转与俯仰；单击让星尘散开/聚拢；一键切换双旋臂银河「星海」，可旋转、缩放。
- **照片爱心**：照片挂在 3D 树上，散开时沿发光爱心轮廓排布；点击照片进入灯箱，每 3 秒自动轮播。
- **手势控制**：基于 MediaPipe Hands，支持转掌旋转、张掌散开、握拳聚拢、捏合缩放星海、食指选择照片；摄像头预览可隐藏，识别不中断。
- **本地音乐**：自选本地音频作为背景音乐，循环播放；仓库不附带任何音乐文件，避免版权问题。
- **单文件分享**：点一下「保存分享版」，就会导出一个内嵌当前照片与音乐的独立 HTML，发给对方即可打开。
- **隐私友好**：没有后端、没有统计、没有 Cookie；照片、音乐和分享版都在浏览器本地处理。

## 🎮 怎么玩

点击封面的 **「播放圣诞演出」** 开始。

| 操作 | 效果 |
| --- | --- |
| 在画面空白处按住并拖动 | 旋转圣诞树；在「星海」中左右拖动旋转、上下拖动或滚轮缩放 |
| 开场约 15 秒后单击画面 | 散开 / 聚拢星尘（也可以点「散开星尘」按钮） |
| 点击「进入星海」 | 切换到双旋臂银河，再点一次「回到圣诞树」 |
| 点击「添加照片」 | 选择本地图片，照片会挂到树上；散开时聚成心形 |
| 点击照片 | 灯箱放大并自动轮播；点遮罩或「收起照片」关闭 |
| 点击「播放音乐」/「选择音乐」 | 未选音乐时打开文件选择；选择后循环播放，可随时暂停 |
| 点击「开启手势」 | 授权摄像头后进入手势识别；可点「隐藏画面」收起预览 |
| 点击「保存分享版」 | 下载内嵌当前照片与音乐的单个 HTML 文件 |
| 点击「暂停」/「重播」 | 暂停/继续动画；暂停时音乐也会随之暂停，继续后可用「播放音乐」恢复；重播从头开始整场演出 |

### 🖐 手势对照

先点击「开启手势」并允许摄像头权限，然后把一只手放进画面：

| 手势 | 效果 |
| --- | --- |
| 张开手掌并转动 | 拖动视角，旋转圣诞树 |
| 张开手掌保持片刻 | 散开星尘；再次握拳或点击画面收回 |
| 握拳保持片刻 | 聚拢星尘；在星海中握拳会回到圣诞树 |
| 星海中伸出至少两根手指并捏合 | 缩放星海 |
| 食指指向照片并停留约 0.4 秒 | 打开这张照片 |

> 手势识别需要摄像头权限、HTTPS 或 localhost，以及可访问 `cdn.jsdelivr.net` 的网络。  
> 首次开启手势时才会按需加载 MediaPipe Hands 的运行时与模型（约 10–20 MB），网速较慢时状态栏会在「正在启动摄像头与手势识别…」停留一会儿，请耐心等待；加载失败或没有摄像头时，页面其余功能不受影响。

## 📸 照片、音乐与分享

- 照片只在你点击「添加照片」时读取，并在浏览器内压缩：缩略图最长边 180px，灯箱大图最长边 1280px（JPEG）。
- 照片和音乐只保存在当前页面的内存中，**刷新页面后不会保留**。想长期保存或发给别人，请使用「保存分享版」。
- 导出的文件名为 `粉色圣诞分享.html`，其中包含当前所有照片与音乐的数据；状态栏会提示导出文件的大致体积。文件越大，部分聊天软件越可能限制发送。
- 分享版把照片与音乐直接内嵌在 HTML 里，**请只发送给你信任的人**，不要把它公开发布到网上。
- 音乐请使用你有权使用的本地音频文件；本项目不提供、不托管、不推荐任何受版权保护的歌曲。

## 🚀 本地运行

没有 npm 依赖，无需 `npm install`。

```bash
# 方式一：直接打开
# 双击 index.html 即可查看画面与交互

# 方式二：项目自带的零依赖预览服务器（Node.js 18+）
npm start
# 等价于：node scripts/serve.mjs
# 换端口：node scripts/serve.mjs 4174

# 方式三：Python
python -m http.server 4173
```

然后打开 <http://localhost:4173/>。

若要通过摄像头测试手势，请使用 `http://localhost` 或 HTTPS 地址；直接双击 `file://` 页面时，部分浏览器会拒绝摄像头权限。手机真机测试建议使用部署后的 GitHub Pages HTTPS 地址。

**浏览器与环境**

- 需要支持 WebGL2 的现代浏览器（较新的 Chrome、Edge、Firefox、Safari）；建议开启浏览器硬件加速。
- 页面以 1920×1080 的 16:9 舞台等比缩放，桌面端效果最佳，手机建议横屏。
- 手势识别会额外请求 jsDelivr 上的 MediaPipe Hands 静态资源（首次约 10–20 MB，耗时取决于网络）；核心画面与交互不需要网络。

## 🔐 隐私与网络请求

- 本项目没有后端、账号系统、统计工具、Cookie 或追踪脚本。
- 照片、音乐、摄像头画面都只在本机浏览器中处理，**项目代码不会把它们上传到任何服务器**。
- 页面唯一的第三方运行时请求发生在开启手势时：从 `cdn.jsdelivr.net` 加载 `@mediapipe/hands` 的脚本、WASM 与模型文件。这是静态资源请求，不会携带你的照片、音频或摄像头画面。
- 如果你修改代码接入其他服务、统计或 CDN，请自行同步更新本节与 [SECURITY.md](SECURITY.md)。

## 🌐 发布到 GitHub Pages

仓库已经包含一个开箱即用的工作流 [`.github/workflows/pages.yml`](.github/workflows/pages.yml)，推送到 `main` 后会自动发布到 GitHub Pages：

1. 在 GitHub 新建一个公开仓库（例如 `christmas-tree`），把本目录的全部文件上传或推送上去；注意保留 `.github`、`.nojekyll` 等以点开头的文件/文件夹。
2. 打开仓库 **Settings → Pages → Build and deployment**，把 **Source** 设为 **GitHub Actions**。
3. 推送到 `main` 分支，或在 **Actions → Deploy static site to GitHub Pages → Run workflow** 手动运行一次。
4. 部署完成后访问 `https://<你的用户名>.github.io/<仓库名>/`。

> 如果工作流报 `Get Pages site failed`，通常是因为第 2 步的 Source 还没设为 GitHub Actions；设置后再运行一次即可。
>
> 不想用 Actions？也可以在 **Settings → Pages** 选择 **Deploy from a branch → main → / (root)**，然后删除 `.github/workflows/pages.yml`，避免工作流因 Pages 未设为 Actions 而报错。

完整的发布清单（仓库简介、Topics、社交预览图、自定义域名与排错）见 [docs/PUBLISHING.md](docs/PUBLISHING.md)。

## 🗂️ 项目结构

```text
christmas-tree/
├── index.html                    # 全部画面、样式与交互（单文件）
├── favicon.svg                   # 站点图标
├── package.json                  # 仅提供本地预览脚本，无依赖
├── scripts/
│   └── serve.mjs                 # 零依赖本地预览服务器
├── docs/
│   ├── PUBLISHING.md             # 发布清单与排错
│   ├── social-preview.jpg        # GitHub 社交预览图（1280×640）
│   └── screenshots/              # README 截图
├── .github/
│   ├── workflows/pages.yml       # GitHub Pages 自动部署
│   ├── ISSUE_TEMPLATE/           # Issue 表单
│   └── PULL_REQUEST_TEMPLATE.md
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
├── LICENSE
└── ...
```

## 🎨 想改成自己的版本

- **祝福语**：在 `index.html` 中搜索 `亲爱的你`、`圣诞快乐` 或 `wishArticle`，修改左侧三行手写祝福；三行文字会依次淡入。
- **封面与按钮文案**：搜索 `播放圣诞演出`、`Merry Christmas`、`<title>`。
- **粒子配色**：粒子构建代码中搜索 `pushP(` 附近的 `cr`、`cg`、`cb`；粒子数量与层结构也在同一段代码中，改动后请注意性能。
- **手势模型来源**：搜索 `MP_BASE`，可以替换为镜像地址或本地目录。
- **截图与社交预览**：替换 `docs/screenshots/` 下的图片与 `docs/social-preview.jpg`（建议 1280×640，小于 1MB）。
- **署名**：修改 `LICENSE` 与 README 中的 `moshang-2007` 为你的名字或 GitHub 用户名。

## English

**Merry Christmas · Pink Starlight Tree** is a single-file, hand-coded WebGL2 Christmas experience with no framework and no build step.

- 930k+ particles across 13 particle layers, a slim 10-tier S-curve tree in moonlight pearl, rose-champagne, sakura quartz and twilight lavender, and a ~21-second cinematic intro: warm and cool star streams trace an infinity symbol into a starlight butterfly, which tests its wings, dips to touch the star-sea, spirals up weaving the tree, lands on the crown as the supernova blooms, and finally gives way to handwritten wishes.
- Drag to rotate, click to scatter or gather stardust, and switch into a reworked two-arm spiral galaxy mode with a tilted, fully framed disc, rose-gold bar and ice-blue outer arms.
- Add local photos that hang on the tree or gather into a glowing heart; open them in a lightbox.
- Optional hand-gesture control through MediaPipe Hands: turn an open palm, spread with an open palm, gather with a fist, pinch to zoom the galaxy, and point at photos.
- Pick local background music and export a self-contained HTML file with your photos and music embedded.

Open `index.html` directly, or run `npm start` and visit <http://localhost:4173/>. Photos and audio are processed locally and are never uploaded by the page. The only third-party runtime request is the MediaPipe Hands bundle loaded on demand from jsDelivr when gestures are enabled. Licensed under the [MIT License](LICENSE).

## 🤝 贡献与许可

欢迎提交 Issue 和 Pull Request！开始之前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)；涉及隐私或安全问题请先看 [SECURITY.md](SECURITY.md)。

本项目以 [MIT License](LICENSE) 发布，© 2026 moshang-2007。运行时按需加载的 MediaPipe Hands 遵循其各自的 [Apache-2.0](https://github.com/google-ai-edge/mediapipe/blob/master/LICENSE) 许可；页面使用的花体与楷体来自访问者设备的系统字体，本项目未打包任何字体文件。

<div align="center">
  <sub>如果这棵树让你想起了某个重要的人，把它发给对方，也算一份小小的圣诞礼物。🎄</sub>
</div>
