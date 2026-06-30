# 配置文件速查：Mizuki Blog

该博客基于 Astro 框架 + Svelte / Tailwind CSS 搭建，所有用户级配置集中在以下文件中。按修改频率从高到低排列。

---

## 1. `src/config.ts`：**博客主配置**

这是改得最频繁的文件，几乎所有外观和行为都在这里控制。

| 配置块 | 可修改内容 |
|---|---|
| `siteConfig` | 站点标题、副标题、语言（`en`/`zh_CN`/`ja`/`ko` 等）、主题色色相、翻译开关、字体开关 |
| `siteConfig.banner` | Banner 壁纸开关、桌面/移动端图片路径、轮播间隔、图片 API、首页标题/副标题打字机效果、图片来源标注、导航栏透明模式 |
| `siteConfig.toc` | 目录开关、目录深度（1-3） |
| `siteConfig.favicon` | 自定义站点图标数组（路径+主题+尺寸） |
| `siteConfig.generateOgImages` | 是否生成 Open Graph 分享图（本地调试建议关） |
| `siteConfig.font` | 全局圆体字体 Zen Maru Gothic 开关 |
| `fullscreenWallpaperConfig` | 全屏壁纸开关、图片路径、轮播、透明度、模糊程度、层级 |
| `navBarConfig` | 导航栏链接（支持多级菜单）、图标、内外链 |
| `profileConfig` | 头像路径、昵称、签名、社交链接、Umami 统计 |
| `licenseConfig` | 文章许可协议名称与链接 |
| `expressiveCodeConfig` | 代码块主题（目前仅深色主题） |
| `commentConfig` | Twikoo 评论开关、服务地址、语言 |
| `announcementConfig` | 公告标题、内容、可关闭性、链接 |
| `musicPlayerConfig` | 音乐播放器开关 |
| `footerConfig` | Footer 自定义 HTML 注入开关 |
| `sidebarLayoutConfig` | 侧边栏开关、位置（左/右）、组件排序、动画延迟、响应式断点与布局模式 |
| `sakuraConfig` | 樱花特效开关、数量、大小、速度、层级 |
| `pioConfig` | 看板娘开关、模型路径、位置、宽高、拖拽模式、对话框文案 |

---

## 2. `package.json`：**依赖与脚本**

| 字段 | 可修改内容 |
|---|---|
| `name` / `version` | 项目名称与版本号 |
| `scripts` | 自定义命令，如改端口、改构建流程、追加 Pagefind 索引选项 |
| `dependencies` / `devDependencies` | 增减依赖包版本 |
| `packageManager` | pnpm 版本锁定 |

**常用脚本说明：**
- `pnpm dev` / `pnpm start` — 启动本地开发服务器（默认 `localhost:4321`）
- `pnpm build` — 构建并生成 Pagefind 搜索索引
- `pnpm new-post -- <文件名>` — 用脚本快速创建新文章
- `pnpm format` — Biome 格式化代码
- `pnpm lint` — Biome 检查并修复代码

---

## 3. `astro.config.mjs`：**Astro 构建配置**

| 配置项 | 可修改内容 |
|---|---|
| `site` | 站点 URL（影响 RSS 和 Sitemap 生成） |
| `base` | 部署子路径（如 `/blog/`） |
| `trailingSlash` | URL 尾部斜杠策略 |
| `integrations` | 各插件的详细参数（Tailwind、Swup 页面切换动画、Expressive Code 代码块、Sitemap、Svelte） |
| `markdown.remarkPlugins` | Markdown 解析插件列表 |
| `markdown.rehypePlugins` | HTML 渲染插件列表 |
| `vite` | Vite 底层配置，如 Rollup 警告抑制 |

---

## 4. `tailwind.config.cjs`：**Tailwind CSS 主题**

| 配置项 | 可修改内容 |
|---|---|
| `content` | 扫描路径，决定哪些文件会被 Tailwind 处理 |
| `darkMode` | 深色模式策略（目前为 `"class"`） |
| `theme.extend.fontFamily` | 自定义全局字体 |
| `plugins` | 增减 Tailwind 插件（目前仅 `@tailwindcss/typography`） |

---

## 5. `tsconfig.json`：**TypeScript 编译选项**

| 配置项 | 可修改内容 |
|---|---|
| `compilerOptions.paths` | 模块路径别名（如 `@components/*` -> `src/components/*`） |
| `compilerOptions.target` / `module` | 编译目标与模块系统 |
| `include` | TypeScript 检查范围 |

---

## 6. `vercel.json`：**Vercel 部署配置**

| 配置项 | 可修改内容 |
|---|---|
| `buildCommand` | 构建命令（默认 `pnpm build`） |
| `outputDirectory` | 输出目录（默认 `dist`） |
| `installCommand` | 安装命令（默认 `pnpm install`） |
| `framework` | 框架标识（`astro`） |
| `headers` | 自定义 HTTP 响应头（安全头 + 缓存策略） |
| `cleanUrls` | 是否去除 `.html` 后缀 |

---

## 7. `biome.json`：**代码格式化与 lint（Biome）**

| 配置项 | 可修改内容 |
|---|---|
| `formatter.indentStyle` | 缩进风格（tab / space） |
| `linter.rules` | 开启/关闭/配置具体的 lint 规则 |
| `javascript.formatter.quoteStyle` | 引号风格（双引号/单引号） |
| `files.includes` / `overrides` | 匹配文件范围、对特定文件禁用某些规则 |
| `vcs` | 与 Git 集成配置 |

---

## 8. `postcss.config.mjs`：**PostCSS 插件**

指定 PostCSS 处理链，目前启用 `postcss-import` + `tailwindcss/nesting` + `tailwindcss`。一般无需修改。

---

## 9. `svelte.config.js`：**Svelte 预处理器**

目前仅启用 Vite 预处理器。如需添加 Svelte 其他预处理器（如 TypeScript），在此修改。

---

## 10. `.vscode/settings.json`：**VS Code 工作区设置**

| 配置项 | 可修改内容 |
|---|---|
| `editor.defaultFormatter` | 默认格式化工具（设为 `biomejs.biome`） |
| `editor.codeActionsOnSave` | 保存时自动修复与 import 整理 |
| `frontMatter.*` | Front Matter CMS 面板开关 |

## 11. `.vscode/extensions.json`：**VS Code 推荐插件**

当前推荐：Biome 和 Astro 官方插件。可追加其他推荐。

---

## 12. `_frontmatter.json`：**Front Matter CMS 面板配置**

若使用 VS Code 的 Front Matter 插件管理文章，此文件定义：

| 配置项 | 可修改内容 |
|---|---|
| `frontMatter.content.pageFolders` | 文章目录路径 |
| `frontMatter.taxonomy.contentTypes` | 文章的 Front Matter 字段定义（标题、日期、标签、分类等） |

---

## 13. `src/constants/constants.ts`：**布局常量**

| 常量 | 控制内容 |
|---|---|
| `PAGE_SIZE` | 每页文章数（默认 8） |
| `DEFAULT_THEME` | 默认主题模式（`auto` / `light` / `dark`） |
| `BANNER_HEIGHT` | Banner 高度（vh） |
| `MAIN_PANEL_OVERLAPS_BANNER_HEIGHT` | 主面板与 Banner 重叠高度（rem） |
| `PAGE_WIDTH` | 页面宽度（rem） |

---

## 快速定位

| 想改什么 | 去哪个文件 |
|---|---|
| 站点标题/副标题/语言/主题色 | `src/config.ts` -> `siteConfig` |
| Banner 图片/轮播/打字机 | `src/config.ts` -> `siteConfig.banner` |
| 导航栏菜单项 | `src/config.ts` -> `navBarConfig` |
| 侧边栏组件（分类/标签等） | `src/config.ts` -> `sidebarLayoutConfig` |
| 公告栏 | `src/config.ts` -> `announcementConfig` |
| 个人资料/社交链接 | `src/config.ts` -> `profileConfig` |
| 评论系统 | `src/config.ts` -> `commentConfig` |
| 代码块样式 | `astro.config.mjs` -> `expressiveCode` 对象 |
| 每页文章数 | `src/constants/constants.ts` -> `PAGE_SIZE` |
| 构建/部署 | `vercel.json` + `package.json` scripts |
| 代码风格 | `biome.json` |
| 新增文章 | `pnpm new-post -- 文件名` |
