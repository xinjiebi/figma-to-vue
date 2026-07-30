# figma-to-vue

将 Figma 设计稿转化为可运行的 Vue / Nuxt 页面、组件、路由与静态资源。

本 skill 覆盖从 Figma 链接解析、项目环境识别、设计稿读取、页面类型推断、代码生成到构建验证的完整流程。

---

## 使用场景

在以下情况下触发本 skill：

- 用户提供 Figma 链接，要求生成 Vue 页面或组件
- 提到 `figma-to-vue`、`Figma 转 Vue`、`Figma 生成 Vue 页面`
- 在空白或已有的 Vue / Nuxt 项目中接入 Figma 设计稿
- 需要同步、批量生成或验证 Figma 生成的 Vue 代码

示例触发语：

> "根据这个 Figma 链接生成 Vue 首页"
> "用 figma-to-vue 把这个设计稿转成代码"
> "帮我在新项目里接入 Figma 设计"
> "把这个 Figma 页面做成移动端 Vue 页面"

---

## 前置依赖

- Node.js >= 18
- Figma MCP 已连接（用于读取设计稿结构、样式和资源）
- 本地 LLM 服务或 OpenAI / Anthropic API key（用于生成代码）

> 默认使用 Figma MCP 读取设计稿，无需 Figma access token。若 MCP 不可用，可回退到 REST API 模式，此时需要 `FIGMA_TOKEN`。

---

## 支持的项目类型

| 框架 | 语言 | 构建工具 | 路由模式 |
|---|---|---|---|
| Vue 3 | TypeScript / JavaScript | Vite（优先） | 配置式 / 约定式 |
| Vue 2 | TypeScript / JavaScript | Vue CLI / Vite | 配置式 |
| Nuxt 3 | TypeScript / JavaScript | Vite | 约定式 |
| Nuxt 2 | TypeScript / JavaScript | Webpack | 约定式 |

可识别的 CSS 方案：Tailwind CSS、UnoCSS、SCSS、Less、CSS Modules、Scoped CSS。

---

## 完整工作流程

```
1. 解析 Figma 链接，提取 fileKey 与 nodeId
2. 识别当前项目环境（Vue / Nuxt、版本、目录结构）
3. 若非 Vue 项目 → 询问是否初始化 Vue 3 + Vite 项目
4. 确认目标页面类型（web / mobile / tablet / responsive）
5. 使用 Figma MCP 读取设计稿数据
6. 生成 Vue 页面、组件、静态资源
7. 写入路由配置（配置式路由）
8. 运行类型检查或构建验证
9. 输出变更摘要
```

---

## 页面类型与适配策略

| 页面类型 | 适配策略 |
|---|---|
| **mobile** | 根容器 `width: 100vw`，使用 rem 适配，内容占满视口 |
| **tablet** | 最大宽度 1024px 居中，小屏 fallback 到 mobile 布局 |
| **web** | 最大宽度 1440px 或画板实际宽度居中，使用 flex/grid |
| **responsive** | 结合三种方案，使用媒体查询或容器查询 |

页面类型在生成前**必须**由用户确认，不会直接按推断结果生成。

---

## 目录结构

```
figma-to-vue/
├── SKILL.md          # skill 主文档（Claude Code 加载用）
├── README.md         # 本文件
├── evals/
│   └── evals.json    # skill 评测配置
├── references/       # 参考文档目录
└── scripts/          # 脚本目录
```

在目标 Vue 项目中生成的文件路径：

| 项目类型 | 页面目录 | 组件目录 | 资源目录 | 路由文件 |
|---|---|---|---|---|
| Vue 3 配置式路由 | `src/views` | `src/components/figma` | `src/assets/figma` | `src/router/index.ts` |
| Vue 3 约定式路由 | `src/pages` | `src/components/figma` | `src/assets/figma` | 无需 |
| Nuxt 3 | `pages` | `components/figma` | `assets/figma` | 约定式 |
| Vue 2 | `src/views` | `src/components/figma` | `src/assets/figma` | `src/router/index.ts` |
| Nuxt 2 | `pages` | `components/figma` | `assets/figma` | 约定式 |

---

## 安全说明

- 所有密钥必须写入 `.env`，**不得**硬编码到源码、配置文件或日志中。
- 写入 `.env` 后必须检查 `.gitignore`，确保已忽略：

```gitignore
# Environment variables
.env
.env.*
```

- 明确提醒用户：`.env` 包含敏感密钥，请勿提交到 git。

---

## 约束与注意事项

- 不生成恶意、破坏性代码。
- 不覆盖已有文件，除非用户明确同意。
- 不修改 Figma 源文件。
- 不假设目录结构，以实际扫描结果为准。
- 复杂交互逻辑（表单校验、接口调用等）仅生成占位代码和 TODO 注释。
- 当前不是 Vue 项目且用户拒绝初始化、也不指定其他路径时，必须终止流程，禁止生成任何文件。
- 所有汇报、代码注释、TODO 均使用中文。

---

## 常见问题

**Q1: 没有 Figma MCP 连接怎么办？**
询问用户是否已配置 Figma MCP server。若未配置，可回退到 REST API 模式，此时需要 `FIGMA_TOKEN`。

**Q2: 没有 OpenAI / Anthropic key 怎么办？**
询问是否有其他兼容 OpenAI API 的模型服务。如果没有，仅生成静态结构和样式代码，复杂逻辑留 TODO。

**Q3: 当前目录不是 Vue 项目怎么办？**
会询问用户是否初始化 Vue 3 + Vite 项目、指定其他路径，或终止任务。若用户拒绝且不指定路径，流程立即终止。

**Q4: 生成的页面与设计稿差异较大怎么办？**
调用 Figma 截图与本地 dev server 截图对比，列出差异点并修复。

**Q5: 只想生成组件而不是页面怎么办？**
询问目标组件名和输出目录，仅生成组件文件和静态资源，不写入路由。

---

## License

本项目为内部 skill，使用范围遵循所属仓库的许可证约定。
