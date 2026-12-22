# 发布清单 · GitHub Pages

这份清单帮你把这个单页项目体面地发布到 GitHub，并让访客一眼看懂它是什么。全部步骤都可以在浏览器里完成，不需要服务器或数据库。

## 1. 创建仓库并上传文件

1. 登录 GitHub，点击右上角 **+ → New repository**。
2. 仓库名建议：`christmas-tree`（也可以换成你喜欢的名字，后面把 URL 里的仓库名一起替换）。
3. 可见性选择 **Public**（GitHub Pages 在免费账户下需要公开仓库）。
4. 不要勾选 “Add a README file” 等初始化选项，保持空仓库。
5. 上传本目录的**全部内容**，至少确认下面这些文件/文件夹都在仓库根目录：

```text
index.html
favicon.svg
.nojekyll
.github/workflows/pages.yml
docs/
```

### 用 Git 推送

```bash
cd christmas-tree
git init
git add .
git commit -m "feat: initial release of Merry Christmas tree"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree.git
git push -u origin main
```

> 也可以使用 GitHub Desktop：**Add Local Repository** 选择本目录 → 填写提交信息 → **Publish repository**。  
> 如果电脑上没有安装 Git，可以在仓库页面使用 **Add file → Upload files** 上传；更稳妥的方式是安装 Git 或 GitHub Desktop，这样可以完整保留 `.github`、`.nojekyll` 等隐藏文件/文件夹。

## 2. 开启 GitHub Pages

1. 进入仓库 **Settings → Pages**。
2. 在 **Build and deployment → Source** 下拉框中选择 **GitHub Actions**。
3. 不需要手动选择主题或分支。

工作流 [`.github/workflows/pages.yml`](../.github/workflows/pages.yml) 会在每次推送到 `main` 时自动部署，也可以在 **Actions** 页面手动触发：

1. 打开仓库的 **Actions** 标签页。
2. 左侧选择 **Deploy static site to GitHub Pages**。
3. 点击 **Run workflow → Run workflow**。
4. 等 `deploy` 任务变成绿色，进入任务摘要中的 `github-pages` 链接。

> **如果第一次运行报 `Get Pages site failed`**：说明第 2 步的 Source 还没设为 GitHub Actions。设置好后再运行一次即可。  
> **如果工作流列表里没有出现这个工作流**：检查文件是否位于 `.github/workflows/pages.yml`，默认分支是否为 `main`，以及仓库是否启用了 Actions（Settings → Actions → General → Allow all actions and reusable workflows）。

部署成功后，站点地址为：

```text
https://<你的用户名>.github.io/<仓库名>/
```

例如 `https://octocat.github.io/christmas-tree/`。

## 3. 不想用 Actions？

也可以使用传统分支部署：

1. **Settings → Pages → Build and deployment → Source** 选择 **Deploy from a branch**。
2. Branch 选择 `main`，目录选择 `/ (root)`，点击 **Save**。
3. 删除仓库里的 `.github/workflows/pages.yml`，避免 Actions 工作流因 Pages 未设为 "GitHub Actions" 而报错。

两种方式选一种即可，不要同时启用。Actions 方式会在每次推送后自动更新；分支方式更简单，但需要等 GitHub 完成构建。

## 4. 完善仓库主页

### About

点击仓库首页右侧的 ⚙️ **About**，填写：

- **Description（中文）**：一棵用 WebGL2 手写的粉樱色粒子圣诞树：93 万+ 粒子、十层收腰树体、星光蝴蝶长镜头开场、星海模式、照片爱心、手势互动与单文件分享。
- **Description（English）**：A hand-coded WebGL2 pink particle Christmas tree with 930k+ particles, a slim 10-tier couture silhouette, a long-take starlight-butterfly opening, a spiral galaxy mode, a photo heart, hand-gesture control, and a self-contained share export.
- **Website**：填入部署后的 Pages 地址。
- **Topics**：

```text
christmas  christmas-tree  webgl2  creative-coding  generative-art
particles  mediapipe  hand-gesture  javascript  html  github-pages
```

### 社交预览图

进入 **Settings → General → Social preview**，上传 [`docs/social-preview.jpg`](social-preview.jpg)。

这张图是 1280×640 的 JPEG，来自演出画面截图，适合用作链接分享时的卡片。修改视觉后记得重新截图并替换。

### 可选：发布第一个 Release

进入仓库 **Releases → Draft a new release**：

- Tag：`v1.0.0`
- Title：`Merry Christmas · 粉樱星光圣诞树 v1.0.0`
- 描述：可以简述粒子、星海、照片与手势功能，并附上 Pages 链接。
- 附件：不需要额外上传，源码已经包含在自动生成的 Source code 压缩包里。

## 5. 上线后自检

在电脑和手机各打开一次 Pages 地址：

- [ ] 封面正常显示，点击「播放圣诞演出」后能看到星光蝴蝶开场、圣诞树、粒子与约 21 秒演出末尾的手写祝福。
- [ ] 拖动旋转正常；点击「散开星尘」「进入星海」切换正常，星海可以拖动、滚轮/上下拖动缩放。
- [ ] 「添加照片」能添加本地图片；散开时照片沿爱心排列；点击照片能打开灯箱并自动轮播。
- [ ] 「选择音乐」能选择本地音频并播放；「暂停/重播」行为正常。
- [ ] 「保存分享版」能下载 HTML；用新标签页打开该文件，照片与音乐仍然存在。
- [ ] 在 HTTPS 地址下，点击「开启手势」并允许摄像头，能识别手势；「隐藏画面」后识别仍继续。
- [ ] 手机横屏时按钮没有溢出或遮挡关键内容（手机竖屏时 16:9 舞台会缩小，这是预期行为）。
- [ ] 浏览器 Console 没有新增报错。

## 6. 可选：绑定自定义域名

1. 在域名服务商处添加一条 CNAME 记录：主机名填你想要的子域名（如 `christmas`），目标填 `<你的用户名>.github.io`。
2. 等待 DNS 生效，然后在 **Settings → Pages → Custom domain** 填入 `christmas.example.com` 并保存。
3. DNS 检查通过后，勾选 **Enforce HTTPS**。
4. GitHub 会在仓库里生成一个 `CNAME` 文件，请保留它，不要在工作流里删除。

如果使用 apex 域名（如 `example.com`），需要按 GitHub 文档配置 A/AAAA 记录，不能只加 CNAME。

## 7. 常见问题

| 现象 | 排查方向 |
| --- | --- |
| Actions 报 `Get Pages site failed` | 到 **Settings → Pages** 把 Source 改为 **GitHub Actions**，再重新运行工作流 |
| Actions 显示 skipped | 推送的分支不是 `main`；或仓库 Settings → Actions 禁用了 Actions |
| 打开 Pages 地址是 404 | 确认 `index.html` 在仓库根目录、Pages 已启用、部署任务为绿色；清理浏览器缓存后重试 |
| 可以打开页面但手势一直提示失败 | 必须使用 HTTPS 或 localhost；允许摄像头权限；确认网络能访问 `cdn.jsdelivr.net`。首次开启需要加载十余 MB 的运行时与模型，网速慢时可能等待数十秒 |
| 分享版里照片或音乐丢失 | 需先添加照片/音乐，再点击「保存分享版」；刷新页面不会自动保存到本地 |
| 动画很卡 | 确认浏览器开启硬件加速；关闭其他占用 GPU 的页面；在性能较弱的设备上可减少粒子数量后再发布 |
| 手机上字太小 | 页面按 16:9 舞台等比缩放，建议横屏并全屏查看 |

## 8. 发布后可以做的事

- README 顶部已经放好在线体验链接；如果更换了用户名或仓库名，记得同步修改。
- 在社交平台分享时附上 `docs/social-preview.jpg` 或直接附上页面链接。
- 在仓库 About 里填写 Website，让访客可以一键打开。
- 如果更换了默认分支名（不是 `main`），同步修改 `.github/workflows/pages.yml` 中的 `branches`。
