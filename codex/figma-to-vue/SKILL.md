---
name: figma-to-vue
description: Convert Figma designs into runnable Vue/Nuxt pages, components, routes, styles, and static assets. Use when the user provides a Figma link and asks for Vue code, says figma-to-vue or fvg, wants to implement a Figma design in an empty or existing Vue 2, Vue 3, Nuxt 2, or Nuxt 3 project, or needs generated Vue code synchronized, batch-created, validated, or visually compared against Figma. Do not use for editing Figma files, drawing in Figma, converting to React/plain HTML, Figma plugin development, or unrelated Vue configuration tasks.
metadata:
  version: "1.0.0"
---

# Figma To Vue

Turn a Figma frame into a working Vue/Nuxt implementation while respecting the target project's existing framework, routing, styling, and file ownership.

## Versioning

Use `metadata.version` in the YAML frontmatter as the skill version source of truth.

- Start from `1.0.0` and keep Semantic Versioning format: `major.minor.patch`.
- Bump `patch` for wording, validation, or narrow bug-fix instruction updates.
- Bump `minor` for new supported workflows, new output rules, or meaningful capability additions.
- Bump `major` for changes that remove support, change required inputs, or materially alter expected output behavior.
- When modifying this skill, update `metadata.version` in the same change and mention the old and new version in the final report.

## Workflow

1. Parse the Figma link and extract `fileKey` and `nodeId`.
2. Inspect the current project before reading design data.
3. If the current path is not a Vue/Nuxt project, ask whether to initialize a Vue project, switch to another path, or stop.
4. Read the Figma frame metadata/context/assets with available Figma MCP tools; if unavailable, ask whether to use REST API mode with `FIGMA_TOKEN`.
5. Confirm the target page type: `mobile`, `tablet`, `web`, or `responsive`.
6. Generate Vue page files, components, styles, routes, and assets.
7. Run typecheck/build validation and fix generated-code errors when practical.
8. Report the project type, generated files, route changes, asset handling, security notes, and validation result in Chinese unless the user requested another language.

Do not modify the Figma source file. Do not silently overwrite existing project files.

## Figma Input

Support these inputs:

- `https://www.figma.com/design/FILE_KEY/NAME?node-id=NODE_ID`
- `https://www.figma.com/file/FILE_KEY/NAME?node-id=NODE_ID`
- `FILE_KEY/NODE_ID`
- `FILE_KEY`

Normalize URL node IDs such as `1-2` to Figma node IDs such as `1:2` when the called tool expects colon format.

If `nodeId` is missing, use Figma metadata tools to list pages and top-level frames, then ask the user to choose the target frame before generating files.

## Project Inspection

Read the local project before changing anything. Check at least:

- `package.json`
- `vite.config.*`
- `nuxt.config.*`
- `vue.config.*`
- `tsconfig.json`
- `src/router/index.*`
- `src/pages/`, `pages/`
- `src/assets/`, `assets/`
- style config files such as `tailwind.config.*`, `uno.config.*`, `postcss.config.*`

Record:

- framework: Vue 2, Vue 3, Nuxt 2, or Nuxt 3
- language: TypeScript or JavaScript
- build tool: Vite, Webpack, or other
- routing: configured router, filesystem routing, or unknown
- CSS approach: Tailwind, UnoCSS, SCSS, Less, CSS Modules, or scoped CSS
- UI libraries: Element Plus, Ant Design Vue, Vuetify, Naive UI, project-specific library, or none
- aliases: `@/`, `~/`, `#/`, and any project-specific aliases

Treat the path as blank/non-target when `package.json` is missing, the directory is empty or unrelated, or the user explicitly says it is a new project.

If the path is not a Vue/Nuxt project, ask the user to choose:

1. Initialize a Vue 3 + Vite project in this directory.
2. Provide another existing Vue/Nuxt project path.
3. Stop.

If the user stops, end the task immediately. Do not read Figma, generate files, or create a Vue page elsewhere.

## Optional Project Initialization

Only initialize after explicit user confirmation. Prefer:

```bash
npm create vue@latest . -- --ts --router --pinia --eslint --prettier
npm install
```

If `create-vue` treats `.` as an invalid package name and enters interactive mode, do not get stuck in the prompt. Either provide a valid package name when interaction is reliable, or scaffold into a temporary valid subdirectory such as `figma-vue-temp` and move the generated files into the empty target directory. After moving, remove only the empty temporary directory.

If scaffolded dependency versions conflict during `npm install`, fix the narrow generated-version mismatch instead of using `--force` by default. Prefer aligning peer dependency ranges when the error identifies a clear template mismatch.

If the environment requires network or unsandboxed execution, request approval through the available Codex approval mechanism. After initialization, inspect the project again.

## Figma Data

Use the available Figma MCP tools in the current Codex environment. Do not assume Claude-specific tool names like `mcp__figma__get_metadata` exist; discover the actual tool names/schema if needed.

Collect:

- file/page/frame metadata
- target frame design context, including layout, text, fills, strokes, effects, constraints, components, and variants
- image/vector assets used by the target frame
- a reference screenshot when visual comparison is needed
- actionable UI geometry for controls, especially icon bounding boxes, click target frames, editable fields, chips, switches, primary buttons, fixed/sticky bars, and safe-area/navigation bars

When useful, write a temporary offline JSON file under `/tmp`, for example `/tmp/figma-to-vue-{fileKey}-{nodeId}.json`, containing:

```json
{
  "fileKey": "ABC123",
  "nodeId": "1:2",
  "platform": "mobile",
  "metadata": {},
  "nodes": {},
  "assets": {}
}
```

If Figma MCP is unavailable, ask whether to use REST API mode. REST API mode requires `FIGMA_TOKEN`; store it in `.env` only, never in source, config, generated code, or logs. After writing `.env`, ensure `.gitignore` contains both `.env` and `.env.*`, and warn the user not to commit secrets.

In REST API mode, use the files/nodes endpoint for structure and the images endpoint for a visual reference screenshot. Keep JSON and screenshots under `/tmp` unless the user asks to save references in the project. If a user pasted a token in chat, still store it only in `.env`, scan generated source for accidental token leakage, and recommend rotating the token in the final report.

## Page Type

Confirm the page type before generating code, even if it can be inferred. Offer a recommendation based on the Figma frame width and the user's wording:

- `mobile`: width <= 480px, or user says mobile, H5, phone
- `tablet`: 481px to 1024px
- `web`: width > 1024px, or user says PC, desktop, dashboard, admin
- `responsive`: user asks for responsive/adaptive behavior

Also infer scroll behavior:

- height <= 850px: likely single-screen
- height > 850px or long list content: scrollable page

Apply the confirmed page type consistently:

- `mobile`: root uses `width: 100%; max-width: 100vw; min-height: 100vh; overflow-x: hidden; box-sizing: border-box;`; content must not be hard-coded as a centered 360/375px canvas; use `rem`, percentages, and responsive images. Use `100vw` only for the outermost viewport layer, and never combine it with horizontal padding or margin on the same element.
- `tablet`: max width 1024px, centered, with mobile fallback on small screens.
- `web`: max width 1440px or the actual frame width, centered, using flex/grid and the project's spacing conventions.
- `responsive`: combine breakpoints or container queries, preferring the project's existing responsive system.

## Output Paths

Derive output paths from the actual project:

| Project | Page directory | Component directory | Asset directory | Route update |
|---|---|---|---|---|
| Vue 3 configured router | `src/views` | `src/components/figma` | `src/assets/figma` | `src/router/index.*` |
| Vue 3 filesystem routing | `src/pages` | `src/components/figma` | `src/assets/figma` | none |
| Nuxt 3 | `pages` | `components/figma` | `assets/figma` | none |
| Vue 2 | `src/views` | `src/components/figma` | `src/assets/figma` | `src/router/index.*` |
| Nuxt 2 | `pages` | `components/figma` | `assets/figma` | none |

Create missing target directories when needed. Convert the Figma frame name to kebab-case for page filenames, for example `Home Page` to `home-page.vue`.

Before writing any target file, check whether it already exists. If it exists, pause and ask for overwrite permission. If the user refuses, skip that file or stop when continuing would produce a broken result.

## Code Generation

Use the project's existing patterns first:

- Vue 3: `<script setup>` and Composition API.
- Vue 2: Options API.
- TypeScript project: keep TypeScript-compatible props, emits, and data shapes.
- JavaScript project: do not introduce TypeScript-only syntax.
- Tailwind/UnoCSS project: use utility classes where it improves consistency.
- SCSS/Less project: use `<style scoped lang="scss">` or `<style scoped lang="less">`.
- CSS Modules project: follow existing module conventions.
- Otherwise use scoped CSS.

Prevent horizontal layout overflow during generation:

- Add a component-scoped box model guard for generated Figma pages and modules, for example `.figma-page, .figma-page * { box-sizing: border-box; }` or the project's equivalent reset.
- For every generated page section, reusable component root, card, toolbar, list row, form control, fixed bar, and image wrapper, check the horizontal footprint before writing CSS: declared width + horizontal padding + border + margin must not exceed the parent width.
- Treat Figma auto-layout padding as internal padding on the element, not as external margins on a `width: 100%` child. A `width: 100%` element may keep horizontal padding/border only when it uses `box-sizing: border-box`.
- Do not combine `width: 100%` or `width: 100vw` with horizontal margins on the same element. Prefer parent padding, `gap`, or an inner content wrapper. If a visual inset is required on the same node, use `width: auto`, `max-width: 100%`, and `margin-inline` carefully, or use `width: calc(100% - <left inset> - <right inset>)`.
- Nested modules should use `width: 100%` plus `max-width: 100%` and `min-width: 0`; reserve `100vw` for the viewport root only. Flex/grid children that contain long text, images, chips, or controls must include `min-width: 0` so they can shrink inside the parent.
- Prefer `gap` for spacing between sibling items. Avoid using child margins to recreate Figma auto-layout spacing when the parent is flex/grid, because sibling margins can make rows exceed the parent width.
- For absolutely positioned elements pinned to both sides, use `left` and `right` or logical insets instead of `left` plus `width: 100%`. If the Figma node has clipping enabled, mirror it with `overflow: hidden` on the clipping container.
- Images, SVGs, canvases, and exported assets must use `max-width: 100%` and stable display sizing unless the Figma frame intentionally scrolls horizontally.

Generate real controls for user-editable UI:

- Use `textarea`, `input`, `button`, `checkbox`/switch, tab/chip buttons, and form state where the design shows editable fields or selectable controls.
- Preserve Figma's displayed initial value, placeholder, character count, selected chip, disabled/enabled state, and fixed/sticky footer behavior.
- Wire minimal local state for expected interactions, such as typing into inputs, character counting, toggling switches, selecting chips/options, and pressing primary buttons.
- Stub API submission with a concise Chinese TODO comment and a typed payload shape when exact backend requirements are unknown.
- Do not replace editable regions with static text unless the design is clearly read-only.

Match Figma geometry before approximating:

- Derive icon size from the icon node's bounding box, and derive touch target size from its parent/control frame. For example, a `24 x 24` icon inside a `48 x 52` app-bar control should render a 24px visual icon with the larger click target preserved.
- Use exported SVG/path or an icon library when it matches the design. If drawing with CSS or inline SVG, verify the visual bounds against the Figma node, not only the button size.
- For mobile fixed-format UI, keep stable dimensions for app bars, status bars, input cards, chips, counters, switches, and bottom action areas so typed content or focus states do not resize the layout.
- Respect visible overflow/clipping from the Figma frame. Horizontal chip rows should usually scroll; long text inputs should scroll internally or expand only when the Figma frame does.

Split obvious reusable elements into `components/figma/` when it reduces duplication, such as buttons, cards, list items, tabs, or toolbar sections. Keep business logic minimal; complex validation, API integration, auth, animation timing, or data fetching should be stubbed with concise Chinese TODO comments unless the user provides exact requirements.

For configured Vue Router, append a lazy route such as:

```ts
{
  path: "/home-page",
  name: "HomePage",
  component: () => import("@/views/home-page.vue")
}
```

Respect the project's quote style, import aliases, formatting, and route naming.

## Validation

Run the most appropriate project-level check:

| Project | Preferred validation |
|---|---|
| Vue 3 + TypeScript | `npx vue-tsc --noEmit` |
| Vue 3 + JavaScript | `npm run build` |
| Nuxt 3 | `npx nuxt typecheck` |
| Vue 2 | `npm run build` |
| Nuxt 2 | `npm run build` |

If the command fails, inspect the first relevant errors in generated or touched files, fix practical issues, and rerun. Common fixes include missing imports, alias mismatches, type errors, unregistered Vue 2 components, invalid asset paths, and route syntax mistakes.

When visual fidelity matters, start the dev server if appropriate, capture the local page, compare it with the Figma screenshot, and fix layout differences that are clearly caused by generated code.

For visual QA:

- Remove or disable development-only overlays that change the screenshot, such as `vite-plugin-vue-devtools`, route debug panels, or framework inspection widgets, unless the project requires them.
- Capture the target route at the Figma frame size first, for example `360x800` for a 360px mobile frame. Prefer an installed browser channel such as Chrome if Playwright's bundled browser is missing.
- Wait for a page-specific selector before screenshotting. If the screenshot is blank, check the dev server process, route URL, browser console/runtime errors, and whether the server is bound to the requested host.
- Check both static fidelity and expected interaction behavior: type into editable fields, toggle switches, select options/chips, and ensure text does not overflow controls.
- During screenshot QA, assert that the page has no unintended horizontal overflow. In the browser console or Playwright, compare `document.documentElement.scrollWidth` and `document.documentElement.clientWidth`, and inspect/fix any generated element whose bounding rect extends past the viewport unless the Figma frame intentionally requires horizontal scrolling.

## Final Report

Return a concise Chinese summary with:

- project path and detected project type
- confirmed page type and scroll mode
- generated/modified files
- route changes
- asset location
- security notes for `.env` or tokens, if relevant
- validation command and result
- remaining manual TODOs, if any

## Constraints

- Do not generate malicious or destructive code.
- Do not overwrite existing files without explicit approval.
- Do not modify Figma source files.
- Do not hard-code secrets.
- Do not assume directory structure without scanning it.
- Do not continue if the path is not Vue/Nuxt and the user declines initialization or does not provide another target path.
- Keep generated comments and TODOs in Chinese unless the user asks for another language.
