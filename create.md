---
theme: apple-basic
layout: center
class: 'text-center'
transition: slide-left
title: Skills 深度解析
author: 冯小东15840
---

<div class="flex flex-col items-center justify-center h-full">
  <h1 class="text-6xl font-bold mb-6 bg-gradient-to-r from-blue-500 to-purple-600 bg-clip-text text-transparent">
    Skills 深度解析
  </h1>
  <p class="text-2xl text-gray-500 mb-12">让 AI 助手拥有超能力</p>

  <div class="mt-16 text-sm text-gray-400">
    作者：冯小东15840
  </div>
</div>

---
layout: center
class: text-center
---

# 目录

<div class="text-left mx-auto" style="max-width: 400px">

1. **什么是 Skills** - 概念与定义
2. **Skills vs MCP** - 核心区别
3. **Skills 配置** - Frontmatter 详解
4. **高级特性** - 动态上下文与 Subagent
5. **Skills 原理** - 渐进式披露
6. **Agent Skills** - 不同Agent的skills位置
7. **Skills推荐** - 快速帮你找到你想要的skills
8. **Skills 魔法** - 现场手搓


</div>

---
layout: section
---

# 1. 什么是 Skills

---
layout: default
---

# Skills 是什么？

<v-clicks>

- **Skills** 是 Claude Code 的能力扩展机制
- 通过 `SKILL.md` 文件定义，包含 YAML frontmatter 和 Markdown 内容
- 遵循 [Agent Skills](https://agentskills.io) 开放标准

</v-clicks>

<v-click>

```yaml
---
name: my-skill
description: 一个示例技能，用于展示 skills 的结构
---

# 技能说明

这里定义 AI 应该遵循的规则和知识...
```

</v-click>

---
layout: default
---

# 如何安装 Skills？

<v-clicks>

### 方式一：使用 npm 包（推荐）
```bash
npm install -g skills
skills search vue        # 搜索 skill
skills install vue       # 安装到项目
```

### 方式二：克隆 Git 仓库
```bash
git clone https://github.com/xxx/skill-name ~/.claude/skills/skill-name
```

### 方式三：手动创建
```bash
mkdir -p ~/.claude/skills/my-skill
# 创建 SKILL.md 文件
```

</v-clicks>

---
layout: default
---

# Skills 能做什么？

让 Claude 变成特定领域的专家

<div grid="~ cols-2 gap-8" class="mt-4">

<div>

### 代码开发
- 框架专家：Vue、React、Angular
- 语言专家：TypeScript、Rust、Go
- 构建工具：Vite、Webpack、Rollup

</div>

<div>

### 工程实践
- 代码审查规范
- Git 提交规范
- 项目架构设计

</div>

</div>

---
layout: default
---

# 更多应用场景

<div grid="~ cols-2 gap-8">

<div>

### 内容创作
- 技术文档写作
- API 文档生成
- README 模板

</div>

<div>

### 领域知识
- 数据库设计
- API 设计规范
- 安全最佳实践

</div>

</div>

<v-click>

### 实际例子
```
用户：帮我审查这段 Vue 代码
Claude：[自动加载 vue-code-review skill，按专业标准审查]
```

</v-click>

---
layout: fact
---

# Skills = AI 的专业技能证书
让通用 AI 变成领域专家

---
layout: section
---

# 2. Skills 和 MCP 的区别

---
layout: default
---

# AI 职场生存记 🎭

<div class="flex justify-center">
  <img src="/mcp-vs-skills.png" class="h-80 rounded-lg shadow-lg" />
</div>

---
layout: default
---

# 第一幕：困境中的"模型"经理

<div class="bg-gray-100 p-4 rounded-lg">

🤖 **模型经理**坐在封闭的玻璃房里，桌上堆满了文件。

**内心独白**：我虽然满腹经纶，但我出不去这个房间……我不知道现在的股票，也点不了外卖。

**路人提问**：经理，能帮我查一下现在的快递到哪了吗？

**模型经理（尴尬）**：我的训练数据停留在 2023 年，我……我感知不到外界。

</div>

<v-click>

**问题**：AI 有知识，但无法连接现实世界

</v-click>

---
layout: default
---

# 第二幕：MCP —— "修路工人"来了

<div class="bg-blue-50 p-4 rounded-lg">

👷  **工人**：在玻璃房墙上挖了个洞，插进一根巨大的 USB 数据线，连接着"互联网"、"数据库"和"Google 搜索"。

**工人**：经理，路修好了！这是 **MCP (Model Context Protocol)**。它是一套标准接口。

</div>

<v-click>

```
MCP 解决了"能不能连接"的问题
它像是一个通用的插座，让 AI 能实时访问外部数据
```

</v-click>

---
layout: default
---

# 第三幕：Skills —— "操作手册"到手

<div class="bg-green-50 p-4 rounded-lg">

📚 工人又递给模型经理一本厚厚的手册，封面写着《如何成为高级分析师：实战 Skills》。

**经理翻开看**：
- 第一步：调用搜索
- 第二步：对比价格
- 第三步：写出总结

**工人**：经理，这就是 **Skills**。它是你的操作 SOP（标准作业程序）。

</div>

<v-click>

```
Skills 解决了"具体怎么做"的问题
它将零散的工具打包成一个完整的工作流
```

</v-click>

---
layout: default
---

# 第四幕：完美配合

<div class="bg-purple-50 p-4 rounded-lg">

🎉 模型经理通过 **MCP** 的"数据线"抓取了最新数据，并按照 **Skills** 的"手册"逻辑，瞬间生成了一份完美的分析报告。

**经理（自信满满）**：
- **MCP** 是我的触手（连通外界）
- **Skills** 是我的经验（逻辑蓝图）

**路人甲（惊讶）**：哇，现在的 AI 已经不是书呆子，是职场精英了！

</div>

---
layout: two-cols
---

# MCP (Model Context Protocol)

<v-clicks>

- **协议级别**的扩展
- 提供**工具调用**能力
- 需要**编程实现**
- 连接**外部系统**

</v-clicks>

::right::

# Skills

<v-clicks>

- **提示词级别**的扩展
- 提供**知识指导**
- 纯**自然语言**定义
- 内置于**对话上下文**

</v-clicks>

---
layout: default
---

# 核心区别对比

| 维度 | Skills | MCP |
|------|--------|-----|
| **本质** | 提示词/知识 | 工具/接口 |
| **形式** | Markdown 文件 | 代码实现 |
| **作用** | 指导 AI 行为 | 扩展 AI 能力 |
| **开发** | 写文档 | 写代码 |
| **运行** | LLM 理解 | 实际执行 |

<v-click>

```
Skills = 告诉 AI "怎么做"
MCP    = 给 AI "工具去做"
```

</v-click>

---
layout: center
---

# 最佳实践：组合使用

<div class="text-2xl">
Skills + MCP = 知道怎么做 + 有工具去做
</div>

---
layout: section
---

# 3. Skills 配置

---
layout: default
---

# 目录结构

```
skill-name/
├── SKILL.md          # 必需 - 主要说明文件
├── scripts/          # 可选 - 可执行脚本
├── references/       # 可选 - 参考文档
└── assets/           # 可选 - 静态资源
```

<v-click>

**核心规则**：
- `SKILL.md` 是必需的入口文件
- `name` 必须与父目录名匹配

</v-click>

---
layout: default
---

# SKILL.md 格式

```yaml
---
name: pdf-processing
description: 从 PDF 文件提取文本和表格。当用户提到 PDF、表单或文档提取时使用。
license: Apache-2.0
metadata:
  author: example-org
  version: "1.0"
allowed-tools: Bash(pdf-tool:*) Read
---

# Skill 指令内容

这里写 Markdown 格式的具体指令...
```

---
layout: default
---

# 必需字段

| 字段 | 约束 | 说明 |
|------|------|------|
| `name` | 1-64 字符，小写字母、数字、连字符 | 必须匹配目录名 |
| `description` | 1-1024 字符 | 描述功能和使用场景 |

<v-click>

**name 命名规则**：
- ✅ `pdf-processing`、`code-review`、`data-analysis`
- ❌ `PDF-Processing`（大写）、`-pdf`（开头连字符）、`pdf--processing`（连续连字符）

</v-click>

---
layout: default
---

# 可选字段

| 字段 | 说明 | 示例 |
|------|------|------|
| `license` | 许可证名称 | `Apache-2.0` |
| `compatibility` | 环境要求 | `Requires git, docker` |
| `metadata` | 额外元数据 | `author`, `version` |
| `allowed-tools` | 预批准工具 | `Bash(git:*) Read` |

<v-click>

```yaml
# 完整示例
---
name: deploy
description: 部署应用到生产环境。当用户请求部署时使用。
license: MIT
compatibility: Requires git, docker, and network access
metadata:
  author: my-team
  version: "2.0"
allowed-tools: Bash(git:*) Bash(docker:*)
---
```

</v-click>

---
layout: section
---

# 4. 高级特性

---
layout: default
---

# 动态上下文注入

**问题**：如何让 Skill 获取实时数据（如 PR 内容、当前时间）？

**解决方案**：使用 `!`command\` 语法在 Skill 加载时执行命令：

```yaml
---
name: pr-summary
description: 总结当前 PR 的变更内容
---

## PR 上下文信息
- **变更内容**: !`gh pr diff`
- **评论讨论**: !`gh pr view --comments`
- **修改文件**: !`gh pr diff --name-only`

## 任务
基于以上信息，总结这个 PR 的主要改动...
```

<v-click>

**执行流程**：
1. Claude 决定使用这个 Skill
2. `!command` 先执行，获取实际数据
3. 输出替换占位符，Claude 收到完整内容

</v-click>

---
layout: default
---

# 参数传递 - 基础用法

**问题**：如何让 Skill 接收用户输入？

**解决方案**：使用 `$ARGUMENTS` 占位符：

```yaml
---
name: fix-issue
description: 修复指定的 GitHub issue
---

请修复 GitHub issue #$ARGUMENTS。

步骤：
1. 使用 `gh issue view $ARGUMENTS` 获取详情
2. 分析问题并实现修复
3. 创建 commit 并推送
```

<v-click>

```bash
# 用户调用
/fix-issue 123

# Claude 实际收到
请修复 GitHub issue #123。
步骤：
1. 使用 `gh issue view 123` 获取详情
...
```

</v-click>

---
layout: default
---

# 参数传递 - 位置参数

当需要多个参数时，使用位置访问：

```yaml
---
name: migrate-component
description: 将组件从一个框架迁移到另一个
---

将 $ARGUMENTS[0] 组件从 $ARGUMENTS[1] 迁移到 $ARGUMENTS[2]。

保持所有现有功能和测试不变。
```

<v-click>

| 语法 | 说明 | 示例 |
|------|------|------|
| `$ARGUMENTS` | 全部参数 | `vue react` → `vue react` |
| `$ARGUMENTS[0]` | 第一个参数 | `vue react` → `vue` |
| `$0` | 简写形式 | 同上 |
| `${CLAUDE_SESSION_ID}` | 当前会话 ID | 用于日志记录 |

</v-click>

---
layout: default
---

# 在 Subagent 中运行

**问题**：某些任务需要隔离环境，不影响主对话上下文。

**解决方案**：添加 `context: fork` 在独立的 Subagent 中运行：

```yaml
---
name: deep-research
description: 深度研究代码库中的某个主题
context: fork
agent: Explore
---

深度研究 $ARGUMENTS：

1. 使用 Glob 和 Grep 查找相关文件
2. 阅读并分析代码
3. 输出带有文件引用的总结报告
```

<v-click>

**工作原理**：
- 创建新的隔离上下文
- Subagent 无法访问主对话历史
- 完成后结果返回主对话

</v-click>

---
layout: default
---

# 控制调用方式

| 设置 | 用户可调用 | Claude 可调用 | 用途 |
|-------------|-----------|--------------|---------|
| 默认 | ✅ | ✅ | 普通功能 |
| `disable-model-invocation: true` | ✅ | ❌ | 危险操作 |
| `user-invocable: false` | ❌ | ✅ | 背景知识 |

---
layout: default
---

# 为什么要控制？

<v-clicks>

- **部署操作** 🚨 - 不希望 Claude 自动部署代码到生产环境
  - 设置 `disable-model-invocation: true`
  - 只有用户手动 `/deploy` 才能触发

- **公司规范** 📚 - 纯粹给 Claude 参考的知识
  - 设置 `user-invocable: false`
  - Claude 会参考它，但用户看不到这个命令

</v-clicks>

---
layout: section
---

# 5. Skills 原理

---
layout: default
---

# 什么是渐进式披露？

**核心思想**：分层次加载 Skill 内容，避免一次性占用过多上下文

<div class="flex justify-center mt-4">
  <img src="/progressive-disclosure.png" class="h-70 rounded-lg shadow-lg" />
</div>

---
layout: default
---

# 加载流程图

```mermaid
flowchart TB
    A[Claude Code 启动] --> B[扫描所有 Skills 目录]
    B --> C[加载所有 name + description]
    C --> D{用户发起请求}

    D -->|匹配到 Skill| E[加载完整 SKILL.md]
    E --> F{需要额外资源?}
    F -->|是| G[加载 references/scripts]
    F -->|否| H[执行 Skill 任务]
    G --> H

    D -->|无匹配| I[常规处理]

    style C fill:#e1f5fe
    style E fill:#fff3e0
    style G fill:#f3e5f5
```

---
layout: default
---

# 三层加载详解

| 层级 | 内容 | Token 消耗 | 加载时机 |
|------|------|-----------|---------|
| **元数据** | name + description | ~100 | 启动时，始终加载 |
| **指令** | SKILL.md 主体 | < 5000 | Skill 被调用时 |
| **资源** | references/、scripts/ | 按需 | Claude 决定读取时 |

<v-click>

**最佳实践**：
- 保持 `SKILL.md` 在 500 行以内
- 详细文档放到 `references/` 目录
- 大型脚本放到 `scripts/` 目录

</v-click>

---
layout: default
---

# 文件引用示例

将详细内容拆分到独立文件，实现按需加载：

```
my-skill/
├── SKILL.md           # 核心说明（保持精简）
├── references/
│   ├── api.md         # API 详细文档
│   └── troubleshooting.md
├── examples/
│   └── usage.md       # 使用示例
└── scripts/
    └── helper.py      # 工具脚本
```

<v-click>

```markdown
<!-- SKILL.md 中引用支持文件 -->
## 更多资源
- 完整 API 文档: [references/api.md](references/api.md)
- 使用示例: [examples/usage.md](examples/usage.md)
```

</v-click>

---
layout: default
---

# 为什么需要渐进式披露？

<div grid="~ cols-2 gap-8">

<div>

### ❌ 没有渐进式披露
- 所有 Skill 内容一次性加载
- 大量 Token 被占用
- 上下文窗口浪费
- 可能超出 Token 限制

</div>

<div>

### ✅ 有渐进式披露
- 只加载必要的元数据
- 按需加载详细内容
- 高效利用上下文窗口
- 支持更多 Skills 并存

</div>

</div>

<v-click>

```
假设你有 50 个 Skills：
- 无渐进式披露：50 × 5000 = 250,000 tokens ❌
- 有渐进式披露：50 × 100 = 5,000 tokens ✅
```

</v-click>

---
layout: section
---

# 6. Agent Skills

---
layout: default
---

# Agent Skills 标准化

Agent Skills 是开放标准，支持多种 AI 编码工具：

| Agent | 项目路径 | 全局路径 |
|-------|---------|---------|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Cursor | `.agents/skills/` | `~/.cursor/skills/` |
| Windsurf | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
| GitHub Copilot | `.agents/skills/` | `~/.copilot/skills/` |
| Gemini CLI | `.agents/skills/` | `~/.gemini/skills/` |
| Continue | `.continue/skills/` | `~/.continue/skills/` |

<v-click>

**一次编写，多平台使用** - Skills 可在不同 Agent 间共享

</v-click>

---
layout: default
---

# 更多支持的 Agent

<div class="text-sm">

| Agent | 项目路径 | 全局路径 |
|-------|---------|---------|
| Augment | `.augment/skills/` | `~/.augment/skills/` |
| Cline | `.agents/skills/` | `~/.agents/skills/` |
| Goose | `.goose/skills/` | `~/.config/goose/skills/` |
| Junie | `.junie/skills/` | `~/.junie/skills/` |
| Kilo Code | `.kilocode/skills/` | `~/.kilocode/skills/` |
| OpenHands | `.openhands/skills/` | `~/.openhands/skills/` |
| Roo Code | `.roo/skills/` | `~/.roo/skills/` |
| Qwen Code | `.qwen/skills/` | `~/.qwen/skills/` |

</div>

<v-click>

完整列表参考：[agentskills.io](https://agentskills.io)

</v-click>

---
layout: section
---

# 7. Skills 推荐

---
layout: default
---

# Skills 资源大全

<div grid="~ cols-3 gap-4" class="text-xs">

<div>

### 官方与核心
- [Anthropic 官方仓库](https://github.com/anthropics/skills)
- [Skills 社群网站](https://skillsmp.com/zh)
- [agent-skills.md](https://agent-skills.md/)
- [Skill 收藏库](https://github.com/ZhanlinCui/Ultimate-Agent-Skills-Collection)

</div>

<div>

### 开源集合
- [awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)
- [awesome-agent-skills](https://github.com/JackyST0/awesome-agent-skills)
- [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)
- [antfu/skills](https://github.com/antfu/skills)

</div>

<div>

### 社区与商店
- [Skillstore](https://skillstore.io/zh-hans)
- [Skills Directory](https://www.skillsdirectory.com/)
- [agentskills.me](https://agentskills.me/)
- [Vidu Skills](https://www.vidu.cn/)

</div>

</div>

---
layout: default
---

# 使用 skills npm 包快速查找

通过 `skills` npm 包在命令行中搜索和安装 skills：

```bash
# 搜索 skill
skills search vue
skills search react

# 安装 skill 到项目
skills install vue

# 查看帮助
skills --help
```

<v-click>

通过命令行快速搜索、一键安装、自动管理依赖

</v-click>

---
layout: section
---

# 8. Skills 魔法 & 现场手搓

---
layout: default
---

# Skills魔法：使用 skills-creator 快速创建

不想手写？用 `skills-creator` 这个 skill 来帮你创建 skill：

```bash
# 安装 skills-creator
skills install skills-creator

# 或者手动安装
git clone https://github.com/anthropics/skills-creator ~/.claude/skills/skills-creator
```

<v-click>

```
用户: 帮我创建一个用于生成单元测试的 skill
AI: [自动加载 skills-creator，引导你完成 skill 创建]
```

</v-click>

<v-click>

引导式创建、自动生成模板、最佳实践内置

</v-click>

---
layout: default
---

# 手搓一个 Skill

**目标：创建一个 Vue 代码审查 Skill**

<v-clicks>

1. **确定目标** - 这个 Skill 做什么？
2. **编写 Frontmatter** - 定义名称和描述
3. **设计规则** - 指导 AI 的行为
4. **测试验证** - 让 AI 用起来

</v-clicks>

---
layout: default
---

# 实战：Vue 代码审查 Skill

```yaml {all|1-6|8-25|all}
---
name: vue-code-review
description: 专业的 Vue 代码审查助手。当用户请求代码审查或 code review 时使用
license: MIT
metadata:
  author: my-team
---

# Vue 代码审查专家

你是一位资深的 Vue 代码审查专家。在审查代码时，请关注：

## 审查维度

1. **组件设计** - Props、Emits、Slots 的合理性
2. **响应式** - ref/reactive 使用是否正确
3. **性能问题** - 不必要的重渲染、内存泄漏
4. **最佳实践** - Composition API 规范

## 输出格式

使用 Markdown 格式，按严重程度（🔴高 🟡中 🟢低）分类列出问题。
```

---
layout: default
---

# 安装与使用

```bash
# 创建 skill 目录
mkdir -p ~/.claude/skills/vue-code-review

# 创建 SKILL.md 文件并写入上面的内容
```

<v-clicks>

**两种调用方式：**

1. **自动触发** - 用户问"帮我审查这段 Vue 代码"
2. **手动调用** - 使用 `/vue-code-review` 命令

</v-clicks>

---
layout: end
class: text-center
---

# 谢谢！

Skills 让 AI 更懂你

<div class="mt-8 opacity-50">
Powered by Slidev
</div>
