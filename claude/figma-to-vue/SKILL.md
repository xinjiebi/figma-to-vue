---
name: figma-to-vue
description: |
  读取 Figma 设计稿并生成可运行的 Vue/Nuxt 页面、组件、路由与静态资源。
  当用户粘贴 Figma 链接并要求生成 Vue 代码、提到 figma-to-vue 或其别名 fvg、
  或想要在空白/现有的 Vue 2 / Vue 3 / Nuxt 2 / Nuxt 3 项目中接入 Figma 设计稿时使用本 skill。
  跳过以下场景：编辑 Figma、转换为 React/HTML、在 Figma 中绘制、Figma 插件用法、纯 Vue 配置问题。
metadata:
  version: "1.0.0"
---

# figma-to-vue

将 Figma 设计稿转化为可运行的 Vue 页面、组件、路由与静态资源。本 skill 负责项目识别、Figma 数据读取、页面类型推断、代码生成与构建验证的完整流程。

## 版本管理

使用 YAML frontmatter 中的 `metadata.version` 作为本 skill 的版本来源。

- 初始版本为 `1.0.0`，保持 Semantic Versioning 格式：`major.minor.patch`。
- 文案、校验规则或窄范围问题修复更新时递增 `patch`。
- 新增支持流程、输出规则或有实质能力增加时递增 `minor`。
- 移除支持能力、改变必需输入或显著改变预期输出行为时递增 `major`。
- 每次修改本 skill 时，在同一次变更中更新 `metadata.version`，并在最终报告里说明旧版本和新版本。

## 触发条件

当用户表达以下任意意图时调用本 skill：

- 提到 `figma-to-vue`、`Figma 转 Vue`、`Figma 生成 Vue 页面`、`Figma 链接生成 Vue 代码`
- 提供 Figma 链接并要求生成 Vue 页面、组件或路由
- 想在空白/现有 Vue 项目中接入 Figma 设计稿
- 要求同步、批量生成、验证 Figma 生成的 Vue 代码

示例触发语：
- "根据这个 Figma 链接生成 Vue 首页"
- "用 figma-to-vue 把这个设计稿转成代码"
- "帮我在新项目里接入 Figma 设计"
- "把这个 Figma 页面做成移动端 Vue 页面"

## 前置依赖

- Node.js >= 18
- Figma MCP 已连接（用于读取设计稿结构、样式和资源）
- 本地 LLM 服务或 OpenAI/Anthropic API key（用于生成代码）

> 注：默认使用 Figma MCP 读取设计稿，无需 Figma access token。如果 MCP 不可用，可回退到 REST API 模式，此时需要 `FIGMA_TOKEN`。

## 整体执行流程

```
1. 解析 Figma 链接，提取 fileKey 与 nodeId
2. 项目环境识别（是否为 Vue 项目、版本、目录结构）
3. 若不是 Vue 项目 → 询问是否初始化 Vue 项目
   - 用户选择初始化 → 执行初始化，然后回到步骤 2
   - 用户选择指定其他路径 → 切换到该路径，然后回到步骤 2
   - 用户拒绝且不指定路径 → 终止流程，不再继续
4. 若是 Vue 项目 → 询问页面类型（web / mobile / tablet / responsive）
5. 使用 Figma MCP 读取设计稿数据（metadata、design context、assets）
6. 生成 Vue 页面、组件、静态资源
7. 写入路由配置（仅配置式路由需要）
8. 运行项目级类型检查或构建
9. 输出变更摘要
```

每一步完成后向用户简要汇报状态，关键决策必须询问用户。

---

## 步骤 1：解析 Figma 链接

### 1.1 支持的 URL 形式

- `https://www.figma.com/design/FILE_KEY/NAME?node-id=NODE_ID`
- `https://www.figma.com/file/FILE_KEY/NAME?node-id=NODE_ID`
- `FILE_KEY/NODE_ID`
- 仅 `FILE_KEY`

从 URL 中提取 `fileKey` 和 `nodeId`。

### 1.2 缺失 nodeId 时的处理

如果 URL 中没有 `nodeId`，使用 `mcp__figma__get_metadata` 列出 Figma 页面和顶层 Frame，让用户选择目标画板。

---

## 步骤 2：项目环境识别

读取当前工作目录，识别项目类型。检查以下文件：

| 文件 | 含义 |
|---|---|
| `package.json` | 项目存在 |
| `vite.config.*` | 构建工具为 Vite |
| `nuxt.config.*` | 框架为 Nuxt |
| `vue.config.*` | 框架为 Vue CLI |
| `tsconfig.json` | 使用 TypeScript |
| `src/router/index.ts` | 配置式路由 |
| `src/pages/` 或 `pages/` | 约定式路由 |

需要识别并记录的信息：

- 框架：Vue 2 / Vue 3 / Nuxt 2 / Nuxt 3
- 语言：JavaScript / TypeScript
- 构建工具：Vite / Webpack / 其他
- 路由模式：配置式 / 约定式 / 未知
- CSS 方案：Tailwind CSS / UnoCSS / SCSS / Less / CSS Modules / Scoped CSS
- UI 组件库：Element Plus / Ant Design Vue / Vuetify / Naive UI / 自研 / 无
- 路径别名：`@/`、`~/`、`#/` 等

### 2.1 空白项目的定义

满足以下任一条件即视为空白：

- 当前目录不存在 `package.json`
- 当前目录为空或仅有少量无关文件
- 用户明确表示"这是新项目"、"空白项目"、"从零开始"

### 2.2 当前不是 Vue 项目时的处理

询问用户：

> 当前路径不是 Vue 项目。是否：
> 1. 在此目录初始化一个 Vue 3 + Vite 项目？
> 2. 指定其他已有项目路径？
> 3. 不继续，终止任务。

默认选项为第 1 项。得到确认后再继续。

**重要**：如果用户选择第 3 项（不继续），必须立即终止整个流程，不得读取 Figma 设计稿，不得生成任何文件，也不得尝试在任何路径下创建页面。此时仅向用户说明原因并结束任务。

---

## 步骤 3：初始化空白 Vue 项目

如果用户确认在空白目录初始化项目，执行：

```bash
npm create vue@latest . -- --ts --router --pinia --eslint --prettier
npm install
```

参数说明：
- `--ts`：使用 TypeScript
- `--router`：包含 vue-router
- `--pinia`：包含 Pinia
- `--eslint --prettier`：代码规范

如果用户不需要某一项，在创建前询问。创建完成后再次执行步骤 2 的项目识别。

---

## 步骤 4：确认页面类型

在执行生成前，**必须向用户确认目标页面类型**（web / mobile / tablet / responsive），并说明推断依据。不得在未确认的情况下直接按 auto-infer 结果生成。

### 4.1 根据画板宽度推断默认值

读取 Figma 目标 Frame 的宽度，作为推荐选项：

- ≤ 480px → 推荐 mobile
- 481px ~ 1024px → 推荐 tablet
- > 1024px → 推荐 web

使用 AskUserQuestion 展示推荐选项并让用户确认或修改。例如：

> 根据 Figma 画板宽度（360px），推荐生成 **mobile** 页面。请确认页面类型：
> 1. mobile（手机屏幕，宽度 100% 自适应）
> 2. tablet（平板屏幕，居中最大宽度 1024px）
> 3. web（电脑屏幕，居中最大宽度 1440px）
> 4. responsive（响应式，结合上述三种方案）

如果用户明确提到"手机"、"移动端"、"H5"，默认推荐 mobile；提到"PC"、"电脑"、"后台"，默认推荐 web；提到"响应式"、"自适应"，默认推荐 responsive。仍须用户确认一次。

### 4.2 页面类型与适配策略的对应关系

确认页面类型后，按以下策略生成 CSS：

**mobile**
- 根容器使用 `width: 100%; max-width: 100vw; min-height: 100vh; overflow-x: hidden; box-sizing: border-box;`
- `100vw` 仅用于最外层 viewport 容器，不得和横向 padding / margin 放在同一个元素上
- 页面内容宽度必须占满视口，不得出现固定 360px/375px 的居中留白
- 使用 `rem` 单位，基于设计稿实际宽度设定根字体大小：`font-size: calc(100vw / 设计稿宽度px)`
- 桌面端预览时可通过媒体查询（如 `@media (min-width: 480px)`）恢复为居中手机画布，但 mobile 类型本身以 100% 宽度为首要目标
- 间距、尺寸使用 `rem` 或百分比
- 图片使用 `max-width: 100%; height: auto;`

**tablet**
- 根容器最大宽度 1024px，居中显示
- 在小屏上 fallback 到 mobile 布局

**web**
- 根容器最大宽度 1440px 或画板实际宽度，居中显示
- 使用 flex/grid 布局
- 边距使用 px 或项目已有变量

**responsive**
- 结合上述三种方案，使用 CSS 媒体查询或容器查询
- 优先使用项目已有响应式方案（如 Tailwind 的响应式类）

### 4.3 滚动模式推断

根据画板高度推断，并在确认页面类型时一并告知用户：

- ≤ 850px → 单屏不可滚动
- > 850px 或包含长列表 → 可滚动长页面

---

## 步骤 5：使用 Figma MCP 读取设计稿数据

默认使用 Figma MCP 工具读取设计稿，而不是 REST API。

### 5.1 读取文件结构

使用 `mcp__figma__get_metadata` 获取页面和 Frame 列表（如果步骤 1.2 已做，可直接复用）。

### 5.2 读取目标节点数据

使用 `mcp__figma__get_design_context` 获取目标 Frame 的完整结构、样式、文本、组件信息。

### 5.3 读取静态资源

使用 `mcp__figma__download_assets` 下载目标 Frame 中的图片资源。

### 5.4 组装离线 JSON

将以上数据写入临时 JSON 文件（例如 `/tmp/figma-to-vue-{fileKey}-{nodeId}.json`），格式如下：

```json
{
  "fileKey": "ABC123",
  "name": "App",
  "platform": "mobile",
  "metadata": {
    "fileKey": "ABC123",
    "name": "App",
    "pages": [...]
  },
  "nodes": {
    "1:2": { ... }
  },
  "assets": {
    "3:4": {
      "filename": "3-4.png",
      "bytes": "base64...",
      "mime": "image/png"
    }
  }
}
```

### 5.5 MCP 不可用时的回退

如果 Figma MCP 调用失败，询问用户是否回退到 REST API 模式。回退时需要用户提供 `FIGMA_TOKEN`。

获取 token 后：
1. 将 token 写入项目根目录 `.env` 文件，例如：`FIGMA_TOKEN=your_figma_token_here`
2. **立即检查 `.gitignore`**，确保 `.env` 和 `.env.*` 已被忽略。如果 `.gitignore` 中没有，必须追加：
   ```
   # Environment variables
   .env
   .env.*
   ```
3. 明确提醒用户：`.env` 文件包含敏感密钥，请勿提交到 git。

在生成代码过程中，token 只能作为脚本/命令读取 `.env` 后的环境变量使用，不得硬编码到任何源码、配置文件或日志中。

---

## 步骤 6：生成 Vue 代码

### 6.1 输出目录推断

根据项目类型自动选择输出目录：

| 项目类型 | 页面目录 | 组件目录 | 资源目录 | 路由文件 |
|---|---|---|---|---|
| Vue 3 + 配置式路由 | `src/views` | `src/components/figma` | `src/assets/figma` | `src/router/index.ts` |
| Vue 3 + 约定式路由 | `src/pages` | `src/components/figma` | `src/assets/figma` | （无需） |
| Nuxt 3 | `pages` | `components/figma` | `assets/figma` | （约定式） |
| Vue 2 | `src/views` | `src/components/figma` | `src/assets/figma` | `src/router/index.ts` |
| Nuxt 2 | `pages` | `components/figma` | `assets/figma` | （约定式） |

如果目标目录不存在，自动创建。

### 6.2 页面名生成

从 Figma Frame 名转换：
- 去除首尾空格
- 将空格、连字符、下划线统一处理为小驼峰或短横线连接
- 推荐短横线连接（kebab-case）作为文件名

例如："Home Page" → `home-page.vue`。

### 6.3 代码风格

- Vue 3 项目：默认使用 `<script setup>` + Composition API
- Vue 2 项目：使用 Options API
- TypeScript 项目：为页面和组件生成 `.vue` 文件并附带类型声明
- JavaScript 项目：生成纯 JS 代码

### 6.4 自适应策略

根据步骤 4 确认的页面类型生成对应的自适应方案。页面类型必须在生成代码前由用户确认，不同平台的 CSS 策略不得混用。

**mobile**
- 根容器使用 `width: 100%; max-width: 100vw; min-height: 100vh; overflow-x: hidden; box-sizing: border-box;`
- `100vw` 仅用于最外层 viewport 容器，不得和横向 padding / margin 放在同一个元素上
- 页面宽度必须占满视口，不得使用固定 360px/375px 宽度加居中留白
- 使用 `rem` 单位，根字体大小基于设计稿实际宽度：`font-size: calc(100vw / 设计稿宽度px)`
- 例如设计稿宽 360px 时：`font-size: calc(100vw / 3.6)`
- 桌面端预览时可通过 `@media (min-width: 480px)` 等媒体查询回退为居中手机画布，但 mobile 类型本身以 100% 宽度为首要目标
- 间距、尺寸使用 `rem` 或百分比
- 图片使用 `max-width: 100%; height: auto;`

**tablet**
- 根容器最大宽度 1024px，居中显示
- 在小屏上 fallback 到 mobile 布局

**web**
- 根容器最大宽度 1440px 或画板实际宽度，居中显示
- 使用 flex/grid 布局
- 边距使用 px 或项目已有变量

**responsive**
- 结合上述三种方案，使用 CSS 媒体查询或容器查询
- 优先使用项目已有响应式方案（如 Tailwind 的响应式类）

### 6.5 优先复用项目已有 CSS 方案

如果项目已安装：
- Tailwind CSS → 使用 Tailwind 工具类生成样式
- UnoCSS → 使用 UnoCSS 工具类
- SCSS/Less → 使用 `<style scoped lang="scss">` 或 `<style scoped lang="less">`
- CSS Modules → 使用 CSS Modules
- 无特殊方案 → 使用 scoped CSS

### 6.6 横向溢出防护

生成每个 Figma 页面和模块时，必须先检查盒模型，避免 `width: 100%` 叠加横向 padding / margin 后超出父容器。

- 为生成的 Figma 页面或模块添加局部盒模型保护，例如：
  ```css
  .figma-page,
  .figma-page * {
    box-sizing: border-box;
  }
  ```
- 对页面 section、组件根节点、卡片、工具栏、列表行、表单控件、固定底栏、图片容器逐一检查：声明宽度 + 左右 padding + border + margin 不得超过父容器宽度。
- Figma auto-layout 的 padding 应转成当前元素的内部 padding，不要转成 `width: 100%` 子元素的外部 margin。
- 不要在同一个元素上同时使用 `width: 100%` / `width: 100vw` 和左右 margin。需要视觉缩进时，优先用父级 padding、flex/grid 的 `gap`，或增加内部内容容器。
- 嵌套模块默认使用 `width: 100%; max-width: 100%; min-width: 0;`。flex/grid 子元素包含长文本、图片、chip 或控件时必须设置 `min-width: 0`，避免撑开父容器。
- 兄弟元素间距优先使用父级 `gap`。避免用子元素 margin 模拟 Figma auto-layout spacing，因为子元素 margin 容易让整行超过父容器。
- 绝对定位元素如果左右贴边，使用 `left` + `right` 或 logical inset，不要使用 `left` + `width: 100%`。如果 Figma 节点开启 clipping，需要在对应容器上设置 `overflow: hidden`。
- 图片、SVG、canvas 和导出资源默认使用 `max-width: 100%` 和稳定显示尺寸，除非 Figma 设计明确需要横向滚动。

### 6.7 组件拆分

如果 Figma 中存在可复用元素（按钮、卡片、列表项等），建议拆分为独立组件，放到 `components/figma/` 目录，并在页面中引用。

### 6.8 覆盖已有文件

在生成任何文件之前，必须先检查目标路径是否已存在文件。

- 如果目标文件已存在：
  1. 暂停生成流程
  2. 明确告知用户哪些文件已存在
  3. 询问用户是否覆盖
  4. 仅在用户明确同意覆盖后，才写入文件
  5. 如果用户拒绝覆盖，则跳过该文件，继续生成其他不冲突的文件，或根据情况终止任务

- 禁止行为：
  - 静默覆盖已有文件
  - 在未经用户同意的情况下自动备份并重命名旧文件
  - 忽略文件冲突直接写入

如果用户一次性确认覆盖多个文件，可以批量执行。

---

## 步骤 7：写入路由配置

### 7.1 配置式路由

如果项目使用配置式路由，在 `src/router/index.ts` 中追加新路由：

```typescript
{
  path: '/home-page',
  name: 'HomePage',
  component: () => import('@/views/home-page.vue')
}
```

### 7.2 约定式路由

如果使用约定式路由（Nuxt、Vue 3 pages 目录），无需手动写入路由，文件即路由。

---

## 步骤 8：代码验证

根据项目类型选择合适的验证命令：

| 项目类型 | 验证命令 |
|---|---|
| Vue 3 + TypeScript | `npx vue-tsc --noEmit` |
| Vue 3 + JavaScript | `npm run build` |
| Nuxt 3 | `npx nuxt typecheck` |
| Vue 2 | `npm run build` |
| Nuxt 2 | `npm run build` |

如果验证失败：
1. 读取错误日志
2. 定位到失败文件
3. 尝试自动修复以下常见问题：
   - 缺少 import
   - 路径别名错误
   - 类型不匹配（如 `any` 替换）
   - 组件未注册
4. 修复后重新验证
5. 仍失败则列出问题清单，请用户手动处理

如果执行视觉对比或截图 QA，还必须检查页面是否存在非预期横向滚动：

```js
document.documentElement.scrollWidth <= document.documentElement.clientWidth
```

如果 `scrollWidth` 大于 `clientWidth`，定位并修复超出 viewport 的生成元素；只有 Figma 设计明确要求横向滚动时，才允许对应容器横向滚动。

---

## 步骤 9：输出变更摘要

使用 Markdown 格式输出最终汇报，必须包含以下内容：

```markdown
## 执行摘要
- 项目路径：/path/to/project
- 项目类型：Vue 3 + Vite + TypeScript
- 目标平台：mobile / web / tablet / responsive
- 滚动模式：单屏不可滚动 / 可滚动长页面

## 生成文件
1. src/views/home-page.vue — 首页
2. src/components/figma/FigmaButton.vue — 复用按钮组件
3. src/assets/figma/banner.png — 静态资源
4. .env — Figma token（已加入 .gitignore，勿提交）

## 路由变更
- 在 src/router/index.ts 追加 /home-page

## 安全说明
- ✅ `.env` 已加入 `.gitignore`，Figma token 不会被提交到 git
- ⚠️  请勿手动将 `.env` 文件添加到版本控制

## 验证结果
- ✅ vue-tsc 通过
- ⚠️  以下需手动完善：轮播图自动播放逻辑、接口对接
```

---

## 约束

- 不生成恶意、破坏性代码。
- 不覆盖已有文件，除非用户明确同意。
- 不修改 Figma 源文件。
- 所有密钥必须写入 `.env`，不得硬编码到配置文件中。
- 写入 `.env` 后必须检查并确保 `.gitignore` 已忽略 `.env`，防止敏感信息被提交。
- 不假设目录结构，必须以实际扫描结果为准。
- 复杂交互逻辑（如表单校验、接口调用）仅生成占位代码和 TODO 注释。
- 如果当前不是 Vue 项目且用户拒绝初始化、也不指定其他项目路径，必须终止流程，禁止生成任何文件。
- 所有汇报、代码注释、TODO 均使用中文。

---

## 常见问题处理

### Q1: 用户没有 Figma MCP 连接
询问用户是否已配置 Figma MCP server。如果未配置，可回退到 REST API 模式，此时需要 `FIGMA_TOKEN`。

### Q2: 用户没有 OpenAI/Anthropic key
询问用户是否有其他兼容 OpenAI API 的模型服务。如果没有，仅生成静态结构和样式代码，复杂逻辑留 TODO。

### Q3: 当前目录不是 Vue 项目且用户拒绝初始化
必须终止流程，不读取 Figma，不生成任何文件。向用户说明原因，并提示如需继续，请提供一个 Vue 项目路径。

### Q4: 生成的页面与设计稿差异较大
调用 `mcp__figma__get_screenshot` 获取 Figma 截图，与本地 dev server 截图对比，列出差异点并修复。

### Q5: 用户只想生成组件而非页面
询问用户目标组件名和输出目录，然后仅生成组件文件和静态资源，不写入路由。
