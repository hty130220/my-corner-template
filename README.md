# My Corner · 个人主页模板

一块暖米色的自留地：纯 HTML、CSS 和几行 JavaScript，**零依赖、零构建**，改几行字就能上线。

[**在线预览 →**](https://130220.top/)

![我的小站模板预览](preview.png)

> A warm, minimal personal homepage template. Pure HTML/CSS/JS, no build step, no trackers, MIT licensed.

## 特点

- **打开就能看**：双击 `index.html`，不需要安装 Node、打包器或任何依赖。
- **干净的单页结构**：首屏、现在在折腾、关于我、找到我，一共四个内容区。
- **真的有响应式**：桌面三列卡片，小屏自动变单列；窄屏下联系方式改为纵向排列。
- **配色好改**：颜色、圆角、最大宽度、字体都集中在 `style.css` 顶部的 `:root` 变量里。
- **没忘可访问性**：语义化标签、导航与按钮有 `aria-label`，保留键盘焦点轮廓，支持 `prefers-reduced-motion`。
- **只有一处动态内容**：`script.js` 只负责把页脚年份改成当前年份；禁用 JavaScript 也只是年份停在 2026。
- **没有外链依赖**：字体用系统中文字体栈，不加载 CDN、字体文件、统计脚本或追踪器。

## 快速开始

方式一：直接下载仓库的 ZIP，解压后用浏览器打开 `index.html`。

方式二：克隆下来慢慢改。

```bash
git clone https://github.com/hty130220/my-corner-template.git my-corner
cd my-corner
```

改完后直接刷新浏览器即可，没有编译步骤。

## 改成你自己的内容

所有内容都在 `index.html`。搜索下面的文字并替换：

| 位置 | 模板里的内容 | 改成 |
| --- | --- | --- |
| `<title>` 与顶栏 `.logo` | `我的小站` | 你喜欢的站名 |
| `<meta name="description">` | `我的个人小站` | 一句话介绍，方便搜索引擎与分享摘要 |
| 首屏 `.eyebrow` / `<h1>` / `.lead` | 你好，这里是我在互联网上的一小块地方…… | 你的开场白；`<em>` 里的字会变成强调色 |
| 首屏 `.hero-tags` | 个人主页 / 慢慢更新 / 保持好奇 | 你的三个关键词 |
| 「现在在折腾」`.cards` | 三张示例卡片 | 你正在做的事；标签配色可用 `tag-green` / `tag-amber` / `tag-blue` |
| 「关于我」`.about` | 两段示例文字 | 你是谁、喜欢什么、最近在琢磨什么 |
| 邮箱 | `hello@example.com` | 你的邮箱；全页共三处——首屏按钮的 `mailto:`、联系区的 `mailto:`、联系区显示的文字 |
| GitHub | `github.com/yourname` | 你的 GitHub 地址；共两处——`href` 与显示文字 |
| 「其他」联系项 | `href="#"` 且带 `aria-disabled="true"` | 换成你的博客、即刻、B 站或邮箱等；暂时不用就删掉这一项 |

想让页面活起来，可以继续补充：

1. 把 `preview.png` 换成你自己的页面截图，方便分享。
2. 在 `script.js` 里加入一点点交互；保持现在这样也很完整。
3. 在 `index.html` 的 `<head>` 里加自己的 favicon：
   ```html
   <link rel="icon" href="favicon.svg" type="image/svg+xml">
   ```

## 换一套配色

打开 `style.css`，最上面这一组变量控制全局：

```css
:root {
  --bg: #faf7f1;          /* 页面底色 */
  --surface: #ffffff;     /* 卡片与联系项底色 */
  --ink: #1e2a2b;         /* 主文字 */
  --ink-soft: #5c6868;    /* 次要文字 */
  --line: #e6ded1;        /* 分割线、描边 */
  --accent: #d8684a;      /* 强调色：圆点、按钮 hover、下划线 */
  --accent-soft: #f6e2d8; /* 强调色的浅底 */
  --radius: 18px;         /* 卡片圆角 */
  --max: 1080px;          /* 内容最大宽度 */
}
```

标签还有 `--green` / `--green-soft`、`--amber` / `--amber-soft`、`--blue` / `--blue-soft` 三组。改 `--font` 可以替换整个页面的字体栈。

## 项目结构

```text
my-corner-template/
├── index.html     # 页面内容与结构
├── style.css      # 全部样式、配色变量、响应式布局
├── script.js      # 自动更新页脚年份
├── preview.png    # README 里的预览图
├── LICENSE        # MIT
└── README.md
```

## 部署上线

上线只需要 `index.html`、`style.css`、`script.js` 三个文件；`preview.png`、`README.md`、`LICENSE` 可以一起放到仓库里。

### GitHub Pages

1. 在 GitHub 建一个仓库，把项目推上去。
2. 进入仓库 **Settings → Pages**。
3. 在 **Build and deployment** 选择 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，保存。
4. 等 Pages 构建完成，页面地址通常形如 `https://你的用户名.github.io/仓库名/`。模板的样式与脚本都用相对路径，放在子路径下也能正常工作。

### Cloudflare Workers / Pages（直接上传）

1. 把 `index.html`、`style.css`、`script.js` 放在同一个文件夹。
2. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)，进入 **Workers 和 Pages** → 创建应用 → 上传静态文件，选这三个文件后部署。
3. Cloudflare 会先给一个 `*.workers.dev` 地址；需要自己的域名时，在 Worker 的 **域** 中绑定即可。

其他任何能托管静态文件的平台同理：把三个文件放进同一个目录，确保 `style.css`、`script.js` 和 `index.html` 在同一层。

## 兼容性

- 现代 Chrome、Edge、Firefox、Safari。
- 模板目前是暖色亮色主题；想改暗色可在 `:root` 里覆盖颜色变量，`prefers-reduced-motion` 已处理。
- 没有构建流程、没有依赖需要更新，也没有后端或数据存储。

## 许可

[MIT](LICENSE) © 2026 hty130220。可以自由使用、修改、分发和商用，保留版权与许可声明即可。

如果拿它做出了自己的小站，欢迎回来分享一下。
