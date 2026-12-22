# astro-blog 项目说明

本文档介绍这个项目的结构，以及每个文件的作用。

- 文档日期：2026-12-22
- 项目来源：GitHub 仓库 `dearKJ/astro-blog`（分支 `main`）
- 线上地址：`https://astro-blog.ouyang1017005032.workers.dev`

## 1. 这个项目是什么

这是一个用 **Astro** 搭建的静态博客。

- 文章用 Markdown 或 MDX 写。
- Astro 在构建阶段把页面全部生成成 HTML、CSS、JS。
- Cloudflare 只负责托管 `dist/` 目录下的静态文件，不在请求时运行渲染代码。
- 部署由 Cloudflare Workers Builds 完成：它连接 Git 仓库，执行 `npm run build`，再把 `dist/` 上传到边缘节点。

## 2. 技术栈一览

| 项目 | 版本或取值 | 说明 |
| --- | --- | --- |
| Astro | `^7.5.1` | 核心框架，负责页面生成 |
| Node.js | `>=22.23.4` | 构建环境要求，来自 `package.json` 的 `engines` |
| `@astrojs/mdx` | `^8.2.0` | 支持 `.mdx` 文件 |
| `@astrojs/sitemap` | `^3.7.8` | 构建时生成 `sitemap-index.xml` |
| `@astrojs/rss` | `^4.0.20` | 生成 `/rss.xml` 订阅源 |
| sharp | `^0.35.0` | 图片处理库，Astro 图片优化依赖它 |
| 字体 | Atkinson（本地 woff） | 在 `astro.config.mjs` 的 `fonts` 字段注册 |
| 托管 | Cloudflare Workers 静态资产 | 配置文件是 `wrangler.jsonc` |

## 3. 目录结构

```text
Blog-astro\
├── astro.config.mjs          # Astro 配置
├── package.json              # 依赖与脚本
├── package-lock.json         # 依赖锁定版本
├── wrangler.jsonc            # Cloudflare 部署配置
├── tsconfig.json             # TypeScript 配置
├── .gitignore                # Git 忽略规则
├── README.md                 # 本说明文档
├── AGENTS.md                 # 给 AI 助手的开发约定
├── .vscode\                  # VS Code 推荐扩展与调试配置
├── public\                   # 原样复制到网站根目录的静态文件
│   ├── favicon.ico
│   └── favicon.svg
└── src\
    ├── consts.ts             # 站点标题与描述
    ├── content.config.ts     # 博客内容集合定义
    ├── assets\               # 需要 Astro 处理的图片与字体
    ├── components\           # 可复用的页面组件
    ├── content\blog\         # 文章目录（写文章放这里）
    ├── layouts\              # 页面布局
    ├── pages\                # 路由，每个文件对应一个页面
    └── styles\
        └── global.css        # 全局样式与颜色变量
```

## 4. 根目录文件逐个说明

| 文件 | 作用 | 关键内容 |
| --- | --- | --- |
| `astro.config.mjs` | Astro 主配置 | `site` 目前是 `https://example.com`；启用了 `mdx()`、`sitemap()` 两个集成；在 `fonts` 里注册了 Atkinson 本地字体 |
| `package.json` | 项目元数据与脚本 | 脚本有 `dev`、`build`、`preview`、`astro`；依赖见第 2 节；`engines.node >= 22.23.4` |
| `package-lock.json` | 锁定每个依赖的精确版本 | 不要手改；Cloudflare 构建按它安装依赖 |
| `wrangler.jsonc` | Cloudflare Workers 配置文件 | `name` 是 `astro-blog`，它决定网址前缀；`assets.directory` 是 `./dist`；没有 `main` 字段，说明不跑 Worker 代码 |
| `tsconfig.json` | TypeScript 配置 | 继承 `astro/tsconfigs/strict`，开启严格空值检查 |
| `.gitignore` | 告诉 Git 哪些文件不提交 | 忽略 `dist/`、`.astro/`、`node_modules/`、日志、`.env`、`.idea/` |
| `README.md` | 本说明文档 | 已由 Astro 模板说明改写为中文项目文档 |
| `AGENTS.md` | 给 AI 编码助手的约定 | 要求启动开发服务器时用后台模式 `astro dev --background` |
| `.vscode\extensions.json` | 推荐的 VS Code 扩展 | 打开项目时 VS Code 会提示安装 |
| `.vscode\launch.json` | VS Code 调试启动配置 | 用于调试项目 |
| `public\favicon.svg` | 浏览器标签图标（矢量） | 文件名和路径不会被打包改写，直接复制到站点根目录 |
| `public\favicon.ico` | 浏览器标签图标（旧格式） | 同上 |

## 5. `src\` 目录逐文件说明

### 5.1 顶层

| 文件 | 作用 | 关键内容 |
| --- | --- | --- |
| `src\consts.ts` | 全站共用的文字常量 | `SITE_TITLE = 'Astro Blog'`、`SITE_DESCRIPTION = 'Welcome to my website!'`，首页、列表页、RSS 都会读取 |
| `src\content.config.ts` | 定义博客内容集合 | `blog` 集合扫描 `src/content/blog` 下的 `**/*.{md,mdx}`；schema 字段：`title`（必填字符串）、`description`（必填字符串）、`pubDate`（必填日期）、`updatedDate`（可选日期）、`heroImage`（可选图片） |

### 5.2 文章目录 `src\content\blog\`

目前只有一篇文章：

| 文件 | 内容 |
| --- | --- |
| `review-prompt-template.md` | 《复盘提示词模板》，来自本地笔记 `01-复盘.md` |

以后你自己写的文章也放进这个目录。模板自带的 5 篇英文占位文章已删除。

文章文件名就是网址：`src/content/blog/hello-astro.md` 对应 `/blog/hello-astro/`。

### 5.3 页面与路由 `src\pages\`

| 文件 | 生成的网址 | 作用 |
| --- | --- | --- |
| `index.astro` | `/` | 首页。目前显示模板欢迎文案，可改成你的简介或文章列表 |
| `blog\index.astro` | `/blog/` | 文章列表页。用 `getCollection('blog')` 取出全部文章，按 `pubDate` 倒序排列；第一篇显示为大卡片，其余两列排布 |
| `blog\[...slug].astro` | `/blog/文章名/` | 文章详情页。用 `getStaticPaths` 在构建时为每篇文章生成一个页面，并套用 `BlogPost.astro` 布局 |
| `about.astro` | `/about/` | 关于页，目前只有一句占位文字，等你写自我介绍 |
| `rss.xml.js` | `/rss.xml` | 生成 RSS 订阅源，条目标题和描述来自 `consts.ts` |

### 5.4 布局 `src\layouts\`

| 文件 | 作用 |
| --- | --- |
| `BlogPost.astro` | 文章详情页的外壳：渲染文章的标题、发布日期、`description`、可选封面图，以及正文插槽；内嵌文章正文的样式 |

### 5.5 组件 `src\components\`

| 文件 | 作用 |
| --- | --- |
| `BaseHead.astro` | `<head>` 里的公共内容：字符集、视口、标题、描述、favicon、canonical、Open Graph 等 SEO 信息；包含一段内联脚本，在页面绘制前读取主题偏好并设置 `data-theme` |
| `Header.astro` | 页面顶栏导航（首页 / 博客 / 关于）+ 右上角的日夜模式切换按钮与点击脚本 |
| `HeaderLink.astro` | 顶栏的单个链接组件，当前页高亮 |
| `Footer.astro` | 页脚，只显示 `© 年份 站点名` |
| `FormattedDate.astro` | 把日期显示成统一格式，供列表页使用 |

### 5.6 资源与样式

| 文件 | 作用 |
| --- | --- |
| `src\styles\global.css` | 全局样式。`:root` 定义白天主题（暖纸底配赭石色），`html[data-theme='dark']` 定义黑夜主题（炭墨底配杏色）。常用变量：`--bg` 页面底色、`--surface` 卡片和顶栏底色、`--accent` 链接强调色、`--accent-dark` 悬停色、`--accent-soft` 选区色、`--gray` 系列文字与边框色 |
| `src\assets\fonts\atkinson-regular.woff` | Atkinson 常规体字体文件，在 `astro.config.mjs` 里注册 |
| `src\assets\fonts\atkinson-bold.woff` | Atkinson 粗体字体文件 |
| `src\assets\blog-placeholder-1.jpg` | 默认分享图（Open Graph），被 `src\components\BaseHead.astro` 引用；文章没有封面图时用它 |

`src\assets\` 里的图片会被 Astro 处理并优化后输出。`public\` 里的文件则原样复制，不做处理。

## 6. 浏览器请求是怎么拿到页面的

1. 你在本地执行 `npm run build`，或者 Cloudflare 构建机执行它。
2. Astro 读取 `src/content/blog` 下的文章和 `src/pages` 下的页面模板。
3. Astro 在构建阶段生成 HTML 页面和静态资源，写入 `dist/` 目录。
4. 本地构建时，`dist/` 在你电脑上；Cloudflare 构建时，`dist/` 会被上传。
5. Cloudflare 读取 `wrangler.jsonc`，把 `dist/` 作为静态资产部署到边缘节点。
6. 浏览器请求 `https://astro-blog.ouyang1017005032.workers.dev/blog/xxx/`，节点直接返回对应的 HTML 文件。

## 7. 常见改动入口速查

| 想改什么 | 改这个文件 |
| --- | --- |
| 站点名称和描述 | `src\consts.ts` |
| 正式域名（影响 sitemap、RSS） | `astro.config.mjs` 的 `site` |
| 主色 | `src\styles\global.css` 的 `--accent`（白天在 `:root`，黑夜在 `html[data-theme='dark']`，两处都要改） |
| 日夜模式配色 | `src\styles\global.css` 的 `:root` 与 `html[data-theme='dark']` 变量块；`--bg` 是页面底色，改它整站背景生效 |
| 日夜切换按钮 | `src\components\Header.astro` 的 `#theme-toggle` |
| 顶栏导航 | `src\components\Header.astro` |
| 页脚文字 | `src\components\Footer.astro` |
| 首页内容 | `src\pages\index.astro` |
| 文章列表样式 | `src\pages\blog\index.astro` |
| 文章详情样式 | `src\layouts\BlogPost.astro` |
| 关于页 | `src\pages\about.astro` |
| 标签页图标 | `public\favicon.svg` 与 `public\favicon.ico` |
| 文章字段规则（加 tags、draft 等） | `src\content.config.ts` |

## 8. 构建后才出现的目录

下面这些目录不在 Git 仓库里，执行命令后才出现：

| 目录 | 何时出现 | 说明 |
| --- | --- | --- |
| `node_modules\` | 执行 `npm install` 后 | 依赖包 |
| `.astro\` | 执行 `npm run dev` 或 `npm run build` 后 | Astro 生成的类型文件与缓存 |
| `dist\` | 执行 `npm run build` 后 | 最终静态产物，也是 Cloudflare 上传的目录 |

## 9. 待办与注意事项

1. `astro.config.mjs` 的 `site` 已改为 `https://astro-blog.ouyang1017005032.workers.dev`。以后绑定自定义域名时记得同步修改。
2. 关于页 `src/pages/about.astro` 目前只有一句占位文字，等待填写个人介绍。
3. 模板自带的 5 篇占位文章、占位配图、顶栏社交图标、页脚占位署名均已删除。
4. 推送 `main` 后 Cloudflare 会自动构建部署，通常 1 分钟左右生效。
5. 日夜模式：首次访问跟随系统的深浅色偏好；点右上角按钮后手动切换，选择保存在浏览器 `localStorage` 的 `theme` 键里，换设备不共享。想恢复跟随系统，清除该站点数据即可。

## Credit

主题基于 [Bear Blog](https://github.com/HermanMartinus/bearblog/) 的风格改造，来自 Astro 官方 blog 模板。
