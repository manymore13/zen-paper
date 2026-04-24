# ZenPaper Theme Development

## 开发环境设置

### 前提条件

- [Hugo](https://gohugo.io/) (v0.120.0 或更高版本)
- Git
- 文本编辑器（推荐 VS Code）

### 克隆仓库

```bash
git clone https://github.com/manymore13/zen-paper.git
cd zen-paper
```

### 本地开发

```bash
# 在主题目录中创建一个测试站点
mkdir exampleSite
cd exampleSite

# 初始化 Hugo 站点
hugo new site . --force

# 配置主题
# 编辑 config.yaml 或 config.toml，设置 theme = "../.."

# 启动开发服务器
hugo server --bind=0.0.0.0 --disableLiveReload=false
```

访问 http://localhost:1313/ 查看效果。

## 目录结构

```
zen-paper/
├── archetypes/        # 内容模板
├── i18n/              # 国际化文件
├── layouts/           # 模板文件
│   ├── _default/      # 默认模板
│   ├── partials/      # 部分模板
│   └── *.html         # 特殊页面模板
├── static/            # 静态文件
│   ├── css/           # CSS 文件
│   ├── js/            # JavaScript 文件
│   └── favicon.svg    # 网站图标
├── theme.toml         # 主题元数据
├── README.md          # 主题文档
└── LICENSE            # 许可证文件
```

## 模板结构

- `baseof.html` - 基础模板
- `single.html` - 文章页面模板
- `list.html` - 列表页面模板
- `index.html` - 首页模板
- `archives.html` - 归档页面模板
- `404.html` - 404 页面模板

## 样式开发

主题使用纯 CSS 开发，主要样式文件：

- `static/css/main.css` - 主样式文件
- `static/css/search.css` - 搜索功能样式
- `static/css/chroma.css` - 代码高亮样式

## JavaScript 功能

- `static/js/main.js` - 主要 JavaScript 功能，包括：
  - 主题切换
  - 搜索功能
  - 回到顶部
  - 阅读进度条

## 国际化

主题支持多语言，默认包含中文翻译：

- `i18n/zh.yaml` - 中文翻译文件

## 发布流程

1. 确保所有代码已提交
2. 更新 `theme.toml` 中的版本信息
3. 推送代码到 GitHub
4. 创建新的发布版本

## 贡献指南

1. Fork 仓库
2. 创建功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 打开 Pull Request

## 问题报告

如果发现任何问题，请在 GitHub 仓库中创建 Issue。

## 功能请求

欢迎提出新功能建议，在 GitHub 仓库中创建 Issue 并描述您的想法。