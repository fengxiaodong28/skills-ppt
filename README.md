# Skills 深度解析

一份关于 Claude Code Skills 的 Slidev 演示文稿，帮助理解 Skills 的概念、配置和使用方法。

## 技术栈

- [Slidev](https://sli.dev/) - 基于 Markdown 的演示文稿工具
- [Vue 3](https://vuejs.org/) - 渐进式 JavaScript 框架
- [UnoCSS](https://unocss.dev/) - 即时原子化 CSS 引擎
- [Mermaid](https://mermaid.js.org/) - 基于 JavaScript 的图表工具

## 快速开始

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npx slidev create.md
```

启动后访问 http://localhost:3030 查看演示。

## 打包与导出

### 构建生产版本

```bash
npx slidev build create.md
```

构建产物将输出到 `dist/` 目录。

### 导出为 PDF

```bash
npx slidev export create.md
```

导出的 PDF 文件将保存在项目根目录。

### 导出为 PNG 图片

```bash
npx slidev export create.md --format png
```

每张幻灯片将导出为独立的 PNG 图片。

## 演示内容

| 章节 | 内容 |
|------|------|
| 1. 什么是 Skills | 概念与定义 |
| 2. 如何安装 Skills | npm、git、手动创建 |
| 3. Skills 能做什么 | 应用场景与实例 |
| 4. Skills vs MCP | 核心区别对比 |
| 5. Skills 配置 | Frontmatter 详解 |
| 6. 高级特性 | 动态上下文、参数传递、Subagent |
| 7. Skills 原理 | 渐进式披露机制 |
| 8. Agent Skills | 多平台 Skills 位置 |
| 9. Skills 推荐 | 社区资源与 npm 包 |
| 10. Skills 魔法 | 现场手搓 Skill |

## 项目结构

```
skills-ppt/
├── create.md          # 主演示文稿
├── public/            # 静态资源
│   ├── mcp-vs-skills.png        # MCP vs Skills 对比图
│   └── progressive-disclosure.png  # 渐进式披露示意图
├── CLAUDE.md          # Claude Code 项目配置
├── package.json       # 项目依赖
└── README.md          # 项目说明
```

## 快捷键

演示模式下常用快捷键：

| 快捷键 | 功能 |
|--------|------|
| `→` / `Space` | 下一页 |
| `←` | 上一页 |
| `f` | 全屏 |
| `o` | 幻灯片总览 |
| `d` | 切换暗色模式 |
| `c` | 显示绘图工具 |

## 相关链接

- [Slidev 官方文档](https://sli.dev/)
- [Claude Code Skills 文档](https://docs.anthropic.com/claude-code/skills)
- [Agent Skills 开放标准](https://agentskills.io)

## 作者

冯小东15840

## 许可证

MIT
