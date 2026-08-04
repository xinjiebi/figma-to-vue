# Figma to Vue Skill

将 Figma 设计稿转换为可运行的 Vue/Nuxt 页面、组件、路由和静态资源。

本仓库同时提供 Codex 和 Claude 两个版本。两者安装目录和元数据格式不同，请按你使用的 Agent 选择对应目录。

## 目录结构

```text
figma-to-vue/
├── codex/
│   └── figma-to-vue/
│       ├── SKILL.md
│       └── agents/
│           └── openai.yaml
├── claude/
│   └── figma-to-vue/
│       ├── SKILL.md
│       └── evals/
│           └── evals.json
├── .gitignore
└── README.md
```

## 安装到 Codex

```bash
git clone git@github.com:xinjiebi/figma-to-vue.git
mkdir -p ~/.codex/skills
cp -R figma-to-vue/codex/figma-to-vue ~/.codex/skills/
```

安装后，在 Codex 中使用：

```text
$figma-to-vue https://www.figma.com/design/FILE_KEY/NAME?node-id=NODE_ID
```

Codex 版本包含 `agents/openai.yaml`，用于 Codex 的 skill 展示和默认提示。

## 安装到 Claude

```bash
git clone git@github.com:xinjiebi/figma-to-vue.git
mkdir -p ~/.claude/skills
cp -R figma-to-vue/claude/figma-to-vue ~/.claude/skills/
```

安装后，在 Claude 中使用：

```text
/figma-to-vue https://www.figma.com/design/FILE_KEY/NAME?node-id=NODE_ID
```

Claude 版本保留 `evals/evals.json`，用于 Claude skill 的评测场景。

## 功能范围

- 解析 Figma 链接中的 `fileKey` 和 `nodeId`
- 检查当前项目是否为 Vue/Nuxt 项目
- 在用户确认后初始化 Vue 3 + Vite 项目
- 读取 Figma 画板结构、文本、布局、颜色、图标、组件和截图参考
- 按 mobile/tablet/web/responsive 生成 Vue 页面
- 生成真实可交互控件，而不是只生成静态截图还原
- 写入 Vue Router 路由
- 运行类型检查或构建验证

## Figma Token

优先使用当前 Agent 环境中的 Figma MCP。没有 Figma MCP 时，可以回退到 Figma REST API，并在目标项目本地 `.env` 中配置：

```env
FIGMA_TOKEN=your_figma_token_here
```

安全要求：

- `FIGMA_TOKEN` 只保存在本地目标项目的 `.env`。
- 不要把 token 写入 skill 仓库、Vue 源码、配置文件、README 或日志。
- 本仓库 `.gitignore` 已忽略 `.env` 和 `.env.*`。
- 如果 token 曾经发到聊天或日志中，建议在 Figma 中轮换新 token。

## 适用项目

- Vue 3 + Vite
- Vue 2 / Vue CLI
- Nuxt 3
- Nuxt 2
- TypeScript 或 JavaScript 项目
- Tailwind、UnoCSS、SCSS、Less、CSS Modules 或 scoped CSS

## 注意事项

- 不修改 Figma 源文件。
- 不覆盖已有项目文件，除非用户明确同意。
- 当前目录不是 Vue/Nuxt 项目且用户拒绝初始化时，skill 会停止执行。
- mobile 页面使用 `width: 100vw; min-height: 100vh; overflow-x: hidden;`，不硬编码为居中的 360/375px 画布。
