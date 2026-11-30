# ADR 0042：文件栏与大纲栏并排（四栏布局）

状态：Accepted，2026-12-01。修订 ADR 0031 的侧栏导航部分。

## 背景

ADR 0031 把文档切换收敛到左侧单一抽屉，抽屉内部用 `Files` / `Outline` 两个 tab 互斥切换（`DrawerTab`）。写长文档时需要在文件树里找文件、同时看大纲定位章节，互斥 tab 每次都要来回切。

要求是四栏：**文件栏 | 大纲栏 | 编辑栏 | 预览栏**。

## 决策

1. **两栏是兄弟，不是 tab**。`DrawerTab` 枚举删除，改为两个独立布尔：`AppState.drawer_open`（文件栏）与 `AppState.outline_open`（大纲栏）。两者互不影响，可同时挂载。
2. **宽度各自持久化**。`Preferences.drawer_width`（180–480，默认 250）保留；新增 `Preferences.outline_width`（160–420，默认 220，`sanitize_outline_width` 夹取 NaN）。老配置缺字段时由 serde 默认值补齐，不需要迁移。
3. **宽度只有一个入口**。新增 `WorkspaceView::sidebar_total_width(viewport)`，所有布局计算——编辑器软换行宽度、正文标题左内边距、查找栏位置、`Split` 分隔条拖动基准、拖拽上限——都必须经过它，禁止再直接读 `drawer_width`。编辑器的 `cached_visual_width_bits` 以它为 key，读错会导致文字压到侧栏下面且不触发重排。
4. **窄窗自动折叠，且是派生状态**。`outline_pane_visible(viewport)` = 用户开启 && `viewport - 文件栏宽 - 大纲栏宽 >= MIN_CANVAS_WITH_OUTLINE(720)`。不写回状态，窗口变宽自动恢复，不改用户设定。
5. **快捷键语义调整**。`ToggleSidebarTab`（`Cmd+Shift+O` / `Ctrl+Shift+O`）从「切换 tab」改为「开关大纲栏」，显示名同步为「开启/关闭大纲栏」（10 种语言）。`ToggleDrawer`（`Cmd+Shift+B`）仍是文件栏开关。
6. **只有最左可见栏承载窗口拖拽**。macOS 交通灯与 `WindowControlArea::Drag` 只挂在最左挂载的栏（通常是文件栏；文件栏收起时是大纲栏），避免两个拖动区抢原生窗口移动（ADR 0029）。
7. **滚动与动画各自独立**。新增 `outline_scroll_handle`；大纲栏有自己的 `outline_closing` 与 180ms 滑入滑出任务，与文件栏的 `drawer_closing` 互不干扰。`Reduce Motion` 下两者都立即切换。
8. **拖拽边缘各自独立**。文件栏手柄在 `drawer_w - 3`，大纲栏手柄在累计偏移 `drawer_w + outline_w - 3`；双击分别恢复各自的默认宽度并持久化。

## 结果

- 默认即为四栏（大纲栏默认开启），喜欢单栏的用户按 `Cmd+Shift+O` 或点文件栏头部的大纲按钮收起。
- 窄窗口（约 1200px 以下、或文件栏拖得很宽时）大纲栏自动隐藏，编辑器不会被压到不可用；拉宽窗口即恢复。
- 布局宽度不再有第二处真值，后续再加侧栏（例如搜索栏）应继续扩展 `sidebar_total_width`，而不是新增一处独立的宽度计算。
- 已知限制：极窄窗口下按快捷键只改变开关状态而栏不出现，没有额外提示；两栏总宽上限为主观值（700px 左右），超宽屏用户可自行拖动到各自上限。
