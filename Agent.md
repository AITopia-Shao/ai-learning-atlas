# Agent.md · 本分支改动说明（给 Review 用）

分支：`feat/notion-obsidian-ui` → `main`
主要提交：`03334e3 前端改版：浅色 Notion 风 / 深色 Obsidian 风`

这份文档写给审这个 PR 的人（以及他使用的 AI 代码审查工具），说明发现了哪些问题、怎么解决的、哪些地方**故意没有动**，以及审查时建议重点看哪里。

## 一句话总结

这次只改**界面层**（`graph/style.css`、`graph/template.html`、`graph/app.js`，`graph/layout.js` 改了一行），没有改课程数据、计分规则、学习记录格式和存储键。`AI学习图谱.html` 是 `python graph/build_graph.py` 重新生成的产物，不需要逐行审。

## 发现的问题与解决方案

| # | 问题（改版前） | 解决方案 | 位置 |
|---|---|---|---|
| 1 | 只有深色主题：`<meta name="color-scheme" content="dark">`，`:root` 写死 `color-scheme:dark`，浅色系统下也是黑底 | 新增浅色主题（Notion 风），保留深色（Obsidian 风）。默认跟随系统 `prefers-color-scheme`；侧栏按钮在「跟随系统 → 浅色 → 深色」之间循环 | `style.css` 顶部主题变量；`app.js` 的 `applyTheme` / `themeToggle` |
| 2 | 手动选的主题刷新后会先闪一下默认主题 | `<head>` 里加一段内联脚本，在首次绘制前读取 localStorage `ai-learning-theme` 并设置 `<html data-theme>` | `template.html` 第 2 行 |
| 3 | 颜色散落在各条规则里（旧 `style.css` 约 40 处十六进制色值），换主题必须到处改 | 所有界面颜色收拢为 CSS 变量（`--bg`、`--panel`、`--text`、`--accent`、`--node`、`--edge` 等），两套主题只覆盖变量值 | `style.css` |
| 4 | 旧 `style.css` 每个选择器挤在一行，很难读、很难 diff | 按「主题变量 / 基础元素 / 侧栏 / 目录 / 图谱 / 弹窗 / 移动端」分区，一条规则一行 | `style.css` |
| 5 | 字号偏小（大量 10–12px），长时间阅读吃力 | 基础字号调到 14px，目录 13.5–14px | `style.css` |
| 6 | 看不到整体进度，只能逐个领域看 | 侧栏顶部加总进度条：已完成章数 + 按预计学时加权的百分比（与现有计分口径一致，复用 `progress.get(domainId)` 的结果，不新增计分逻辑） | `app.js` 的 `updateOverall`；`template.html` `.overall` |
| 7 | 选中节点后不知道它在哪个领域/课程下 | 图面左上角加面包屑，显示选中节点的路径，可点击跳转；点根节点「AI 学习图谱」取消选中并适应画面 | `app.js` 的 `updateCrumbs`、`[data-crumb-root]` 点击处理 |
| 8 | 网络/层次布局切换藏在设置面板里 | 图面右上角加切换按钮。按钮只是设置原有 `#layout` 下拉框的值并触发 `change`，走原来的 `rebuild` 流程，没有第二套状态 | `app.js` `[data-layout]` 点击处理、`syncControls` |
| 9 | 图例放在侧栏底部，离图很远，也没有说明三种连线 | 图例移到图面左下角浮层，补充「子节点 → 母节点 / 先修 → 后续 / 知识关联」三种连线样式 | `template.html` `.graph-legend` |
| 10 | 选中节点时，相邻的未完成连线和其他连线颜色一样，看不出关联 | 选中/悬停时其余节点和连线变暗；相邻且**未完成**的连线改用主题强调色。**已完成连线仍保持分数颜色**，不被强调色覆盖 | `app.js` 新增 `paintEdge`；`layout.js` 的 `highlight()` 调用它 |
| 11 | 详情弹窗只是一段纯文本加链接列表 | 改为页面式：属性表（类型、状态、预计学时、优先级、所属、版本）、说明、资料卡片、「先修与知识联系」提示框 | `app.js` 的 `props` / `showInfo` |
| 12 | 已完成章节和未完成章节在目录里区别不明显 | 已完成章节名划线，分数显示为同色小标签；目录改为 Notion 页面树样式，按钮平时无底色、悬停才显示 | `style.css` 目录分区 |

## 故意没有改的部分（不变量）

审查时如果看到下面这些地方有变化，那是问题，请指出：

- **计分与记录规则**：`graph/progress.js` 未改动。章节 0–100 分、按预计学时加权、全部子章节完成才点亮母节点，规则不变。
- **存储**：学习记录仍在 localStorage `ai-learning-progress-v1`，导出/导入文件格式不变。主题偏好单独存在 `ai-learning-theme`，**不进入学习记录文件，也不进入 URL hash**。
- **课程数据**：`graph/build_graph.py`、`graph/curriculum.json`、各章节 Markdown 未改动。
- **分数光谱**：颜色仍由 `progress.js` 的 `scoreColor` 生成，两种主题共用，不随主题变化。
- **离线单文件**：没有引入任何外部字体、CDN 或依赖，页面仍可直接双击打开。

## 验证

在项目根目录执行：

```sh
python graph/build_graph.py      # 重新生成 HTML 与 JSON，之后 git status 应无变化
python scripts/check_project.py  # 链接、资料覆盖、图数据、HTML 一致性
node --test graph/progress.test.cjs
node graph/qa.cjs                # 浏览器交互检查，需要 Chromium 系浏览器
```

本地结果：

- `build_graph.py`：重新生成后工作区无变化（生成文件已与源码同步提交）。
- `check_project.py`：`status: passed`（354 个节点、147 个章节、28 个本地链接）。
- `progress.test.cjs`：9 / 9 通过。
- `qa.cjs`：提交前运行一次，49 / 49 通过（结果在被 Git 忽略的 `graph/qa-progress/results.json`）。当前这台机器没有装 Chromium，无法再次复跑，以 PR 上 GitHub Actions 的结果为准。

## 建议重点审查

1. `paintEdge` 在 `paintProgress()` 和 `highlight()` 中都会调用：确认已完成连线始终是分数颜色，未完成连线只在 `.active` 时用强调色。
2. 主题切换：`localStorage` 不可用（隐私模式、文件协议限制）时，`try/catch` 应让页面仍以「跟随系统」正常显示。
3. 布局切换按钮与设置面板 `#layout` 下拉框的 `aria-pressed` 是否始终同步（`syncControls`）。
4. 面包屑点击根节点后：选中状态清空、目录高亮消失、视图状态写回 URL（`saveView`）。
5. 移动端（≤ 760px）：面包屑和图例在这个宽度下直接隐藏（`display:none`），只保留菜单、布局切换和缩放工具；确认剩下的浮层不遮挡图面或菜单按钮。

## 已知的小问题 / 后续可做

- 仍有少量字面量颜色没有改成变量：完成复选框里的白色对勾、弹窗和移动端遮罩的半透明黑色背景、布局按钮的细阴影。这几处两种主题下效果都可接受，暂时保留。
- 面包屑中每一级名称最长 240px，超出部分显示省略号（`title` 中保留完整名称）；移动端不显示面包屑，只能靠目录看所在位置。
