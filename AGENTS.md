# AGENTS.md

本文件为在此仓库中工作的 AI 助手提供项目级约定。保持内容项目相关、可公开，不要写入本机路径、私有网络信息或凭据。

## 项目概览

LearningBase 是一个基于 [Docsify](https://docsify.js.org/) 4 的中文技术知识库。Docsify 在浏览器端按需加载 Markdown，仓库本身没有前端构建流程或打包产物。

- 站点入口与全局配置：`index.html`
- 在线文档根目录：`src/`
- 站点首页：根目录 `README.md`
- 当前发布地址：<https://blog.afauria.top/LearningBase/>
- 仓库：`Afauria/LearningBase`

## 目录与职责

- `index.html`：Docsify 入口、`window.$docsify` 配置、第三方插件与生命周期 hook。修改站点路由、主题、插件或全局脚本时从该文件入手。
- `README.md`：Docsify 首页内容（`homepage: "../README.md"`），不只是仓库说明。
- `src/`：Docsify 的 `basePath`，放置所有在线 Markdown 文档与文档资源。
- `src/_sidebar.md`、`src/_navbar.md`、`src/_coverpage.md`、`src/_404.md`：全站导航、封面与 404 页面。
- `src/<分类>/_sidebar.md`：分类及其子目录的侧边栏配置；新增或移动文档时同步维护相应侧边栏。
- `css/main.css`、`static/`：自定义样式、图标、水印等静态资源。
- `SUMMARY.md`：旧 GitBook 目录结构，当前 Docsify 导航以 `_sidebar.md` 为准。
- `草稿/`、`待整理*`：暂存或整理中的资料，不在 Docsify 的 `src/` 内容根目录内，除非任务明确要求，否则不要当作已发布文档修改。
- `.nojekyll`：确保 GitHub Pages 直接提供静态文件，保留该文件。

## 部署与域名

- GitHub Pages 直接发布 `master` 分支根目录；推送到 `master` 后自动更新站点。
- 没有构建命令、`dist`/`docs` 产物目录，也没有 GitHub Actions 部署流程。不要无必要地引入打包工具、框架或部署脚本。
- 站点绑定自定义域名 `blog.afauria.top`，原 `afauria.github.io/LearningBase/` 会跳转到 `https://blog.afauria.top/LearningBase/`。
- 博客已经由 `blog.afauria.xyz` 迁移到 `https://blog.afauria.top/`。新增或修改博客链接时必须使用新域名，不要重新引入 `blog.afauria.xyz` 或 `afauria.xyz`。
- 页面依赖 jsDelivr、unpkg 等运行时 CDN 资源；不要随意增加外部依赖，改动后需关注加载失败对页面的影响。

## 文档编辑约定

1. 文档以中文为主，沿用现有 Markdown 风格和术语。
2. 新增、移动或重命名 `src/` 下的文档时，同步更新对应的 `_sidebar.md`；嵌套分类需确认侧边栏链接路径与 Docsify 的 `relativePath: true` 配合正常。
3. 引用的图片优先使用标准 Markdown 相对路径，例如 `![](Activity/Activity生命周期.png)`，以便 Docsify 自动补全路径。仅在需要特殊样式或完整路径时使用 HTML，并注意 HTML 的 `src` 不会被 Docsify 自动补全。
4. 如需 Docsify 的图片缩放语法，可使用 `![](Activity/Activity生命周期.png 'size: 50%')`；修改后以实际渲染结果为准。
5. Markdown 中不会执行 `<script>`。需要页面级或路由切换后的脚本行为时，使用 `index.html` 中 `window.$docsify.plugins` 的 `hook.doneEach` 等方式实现。
6. 修改 `index.html` 中的全局配置、插件或资源地址时，确认首页、封面、侧边栏、搜索、评论和 Mermaid 等功能没有回归。
7. 改变部署方式、访问地址、目录结构或维护流程时，同步更新本文件或相关说明文档。

## 验证方式

仓库没有自动化测试或 lint 脚本。完成修改后至少执行：

```bash
git diff --check
```

检查站点文档中是否残留废弃域名（排除本说明文件，预期无输出）：

```bash
rg -n --hidden --glob '!.git/**' --glob '!AGENTS.md' 'blog\.afauria\.xyz|afauria\.xyz' .
```

涉及页面内容、导航或样式时，建议本地预览并检查：

- 首页、本次修改的文档页面；
- 侧边栏/导航栏跳转与嵌套分类路径；
- 图片、代码高亮、Mermaid 等页面资源；
- `index.html` 或脚本改动后的浏览器控制台与网络请求。

如果本机安装了 `docsify-cli`，可在仓库根目录运行：

```bash
docsify serve .
```

不要在没有实际执行的情况下声称完成过本地预览或自动化测试。

## Git 提交规范

- 一个提交只包含一个逻辑变更，不要把无关的整理、重构或格式化混入同一提交。
- 使用 Conventional Commits 格式，类型用英文、摘要用中文：`<type>: <中文摘要>`。
- 常用类型：`docs`（文档）、`fix`（修复）、`feat`（功能）、`refactor`（重构）、`build`（构建/主题依赖）、`chore`（维护）。
- 示例：
  - `docs: 更新 Hexo 笔记并修复页面元数据`
  - `docs: 新增 Apple常见问题笔记`
  - `refactor: 更新域名，从xyz更新到top`
- 多处相关修改可在正文中使用 `-` 列表说明；提交标题保持简短明确。
- 不要在未要求时自动提交或推送；未经明确授权不要强推或改写已发布历史。
- 不提交 `.DS_Store`、本地环境配置、凭据、令牌或私有路径。
