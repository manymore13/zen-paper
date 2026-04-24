# ZenPaper

A minimalist Hugo theme for reading and writing - 简洁优雅的 Hugo 主题

## 特性

- ✅ 简洁优雅的设计风格
- ✅ 响应式布局（支持移动端）
- ✅ 深色/浅色主题自动切换
- ✅ 文章目录（TOC）
- ✅ 代码高亮（使用 Chroma）
- ✅ 搜索功能
- ✅ 文章阅读时间
- ✅ 归档页面
- ✅ Giscus 评论支持
- ✅ 自定义导航菜单
- ✅ 流畅的滚动体验
- ✅ 回到顶部按钮
- ✅ 文章前后导航
- ✅ 中文支持

## 安装

### 方法 1：作为 Git 子模块

```bash
git submodule add https://github.com/manymore13/zen-paper.git themes/zen-paper
```

### 方法 2：直接克隆

```bash
git clone https://github.com/manymore13/zen-paper.git themes/zen-paper
```

## 配置

在你的 Hugo 站点配置文件中（`config.yaml` 或 `config.toml`），设置主题为 `zen-paper`：

### YAML 配置示例

```yaml
baseURL: ""  # 本地开发时留空，部署时设置为你的网站域名
languageCode: "zh-cn"
title: "你的网站标题"
theme: "zen-paper"

hasCJKLanguage: true

params:
  description: "网站描述"
  mainSections: ["notes", "posts", "blog"]  # 主内容 sections
  enableToc: true  # 启用文章目录
  enableSearch: true  # 启用搜索功能
  enableReadingTime: true  # 启用阅读时间
  enableProgressBar: true  # 启用阅读进度条
  enableBackToTop: true  # 启用回到顶部按钮
  enablePostNavLinks: true  # 启用文章前后导航
  enableComments: true  # 启用评论
  colorMode: "auto"  # 主题模式：auto, light, dark
  intro:
    title: "网站标题"
    text: "网站简介"
  comments:
    provider: "giscus"
    giscus:
      repo: "your-username/your-repo"  # 你的 GitHub 仓库
      repoID: "your-repo-id"  # 仓库 ID
      category: "Announcements"  # 评论分类
      categoryID: "your-category-id"  # 分类 ID
      mapping: "title"
      theme: "preferred_color_scheme"
      reactionsEnabled: 1
      emitMetadata: 0
      inputPosition: "top"
      lang: "en"
      strict: 0
      loading: "lazy"

menu:
  main:
    - name: "首页"
      url: "/"
      weight: 1
    - name: "笔记"
      url: "/notes/"
      weight: 2
    - name: "归档"
      url: "/archives/"
      weight: 3
    - name: "分类"
      url: "/categories/"
      weight: 4
    - name: "标签"
      url: "/tags/"
      weight: 5
```

### TOML 配置示例

```toml
baseURL = ""
languageCode = "zh-cn"
title = "你的网站标题"
theme = "zen-paper"

hasCJKLanguage = true

[params]
  description = "网站描述"
  mainSections = ["notes", "posts", "blog"]
  enableToc = true
  enableSearch = true
  enableReadingTime = true
  enableProgressBar = true
  enableBackToTop = true
  enablePostNavLinks = true
  enableComments = true
  colorMode = "auto"
  
  [params.intro]
    title = "网站标题"
    text = "网站简介"
  
  [params.comments]
    provider = "giscus"
    
    [params.comments.giscus]
      repo = "your-username/your-repo"
      repoID = "your-repo-id"
      category = "Announcements"
      categoryID = "your-category-id"
      mapping = "title"
      theme = "preferred_color_scheme"
      reactionsEnabled = 1
      emitMetadata = 0
      inputPosition = "top"
      lang = "en"
      strict = 0
      loading = "lazy"

[[menu.main]]
  name = "首页"
  url = "/"
  weight = 1

[[menu.main]]
  name = "笔记"
  url = "/notes/"
  weight = 2

[[menu.main]]
  name = "归档"
  url = "/archives/"
  weight = 3

[[menu.main]]
  name = "分类"
  url = "/categories/"
  weight = 4

[[menu.main]]
  name = "标签"
  url = "/tags/"
  weight = 5
```

## 内容组织

建议的内容组织方式：

```
content/
├── notes/          # 笔记类内容
│   ├── _index.md   # 笔记列表页
│   └── post1.md    # 具体文章
├── posts/          # 博客文章
│   ├── _index.md
│   └── post1.md
└── archives.md     # 归档页面
```

## 文章前置参数

每篇文章可以设置以下前置参数：

```yaml
---
title: "文章标题"
date: 2026-04-23
draft: false
categories:
  - 技术
tags:
  - Hugo
  - 主题
---
```

## 自定义

### 颜色主题

主题使用 CSS 变量定义颜色，你可以在 `static/css/main.css` 中修改颜色变量：

```css
:root {
  --accent: #3b82f6;        /* 主色调 */
  --text-primary: #1f2937;   /* 主要文字颜色 */
  --text-secondary: #4b5563; /* 次要文字颜色 */
  --bg-primary: #ffffff;     /* 主要背景色 */
  --bg-secondary: #f9fafb;   /* 次要背景色 */
  --border: #e5e7eb;         /* 边框颜色 */
  /* 更多颜色变量... */
}

.dark {
  --accent: #60a5fa;         /* 深色模式主色调 */
  --text-primary: #f3f4f6;   /* 深色模式文字颜色 */
  /* 更多深色模式颜色... */
}
```

### 扩展头部

如果你需要在页面头部添加自定义内容，可以在 `layouts/partials/extend_head.html` 中添加：

```html
<!-- 自定义头部内容 -->
```

## 搜索功能

主题内置搜索功能，基于 Fuse.js 实现。搜索结果会实时显示在搜索框下方。

## 评论系统

主题支持 Giscus 评论系统，需要在配置中设置你的 GitHub 仓库信息。

## 开发

### 本地预览

```bash
hugo server
```

访问 http://localhost:1313/ 查看效果。

### 构建

```bash
hugo
```

构建结果会生成在 `public` 目录中。

## 浏览器支持

- Chrome/Edge (最新版本)
- Firefox (最新版本)
- Safari (最新版本)

## 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

## 贡献

欢迎提交 Issue 和 Pull Request 来改进这个主题！

## 致谢

- [Hugo](https://gohugo.io/) - 优秀的静态网站生成器
- [Fuse.js](https://fusejs.io/) - 轻量级搜索库
- [Giscus](https://giscus.app/) - 基于 GitHub Discussions 的评论系统
- [Chroma](https://github.com/alecthomas/chroma) - 代码高亮库

---

**ZenPaper** - 为阅读和写作而生的极简 Hugo 主题