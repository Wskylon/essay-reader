# 自动清理报告（CLEANUP_REPORT）

生成时间：2026-12-25（Asia/Shanghai）
仓库：`Wskylon/essay-reader`　分支：`chore/auto-cleanup`
改造前基线：`eb9215e`（main）　回滚快照：`581ce79`（`chore: snapshot before auto-cleanup`）

> 一键回滚：`git checkout main && git branch -D chore/auto-cleanup`，或把分支硬重置到 `581ce79`。

## 一、战果统计

| 指标 | 清理前 | 清理后 | 变化 |
| --- | --- | --- | --- |
| `index.html` 行数 | 5088 | 4831 | −257 |
| `index.html` 字节 | 300,463 | 292,270 | −8,193 |
| 仓库文件数 | 4（含 `.new-style.css`） | 3 | −1 |
| 死代码声明（引用数 ≤ 1） | 4（B1 后）/ 更多（B1 前） | 0 | 全部清除 |
| 未被引用的 CSS 规则 | 10 / 268 | 0 / 258 | −10 |
| 未被使用的自定义属性 | 1（`--hair-2`） | 0 / 37 | −1 |
| 未被使用的 `@keyframes` | 0 / 12 | 0 / 12 | — |
| 4–12 行重复代码块 | 4 组 | 0 组 | −4 |
| 净 diff（对比快照） | — | — | 2 文件，+52 / −721 |

## 二、提交清单（每个批次/模块一个提交）

| 提交 | 内容 |
| --- | --- |
| `581ce79` | 清理前快照（回滚点） |
| `deaf599` | 批次 1：删除未使用的函数、视图与监听器（`statOf`、`FONT_STEPS`、`fmtNum`、`suppressPosUntil`、`quizHasWrong`、`toolbarHTML`、`segButtons`、`withPending`、全屏相关、`rWordCount`、`iconVolume`、`hintHTML`、`maskModeLabel`、`updateReciteSideSum` + `reciteSideSumEl`、`reciteToolbarHTML`、`currentQueueLabel`），−129 行 |
| `7d778c6` | 批次 2：删除 more-menu 桩、抽屉桩与无用统计（`moreMenuEl`/`moreMenuTrigger`/`ensureMoreMenu`/`openMoreMenu`/`closeMoreMenu`/`moreMenuOpen`、`drawerBody`、`buildDrawerHTML`、`rStats` 及相关监听/调用），−33 行 |
| `e05c571` | 批次 3：删除孤儿样式表 `.new-style.css`（仓库内 0 引用）与 10 条无引用 CSS 规则 |
| `2582b46` | 批次 4a：删除无效的旧设置/主题同步代码（`syncThemeQuickButtons` 及 3 处调用、`syncControls` 中全部 no-op 语句、`toggleCompact` 不可达分支、`fontSizeRange` 监听分支、`--hair-2`、`.home-title`），−53 行 |
| `877a488` | 批次 4b：删除整套死抽屉子系统（`drawerOpen`/`drawerTimer`/`lastTrigger`/`drawerFocusable`/`openDrawer`/`closeDrawer`/`trapFocus`、`drawerRoot`/`drawerEl`、8 处 `drawerOpen` 读取、6 处 `closeDrawer(false)` 调用、不可达 keydown 分支），−32 行 / 改写 8 行 |
| `8646d8e` | 结构整理 1：`pickOption` / `submitQuiz` 共用守卫抽为 `activeQuizContext()` |
| `64713a8` | 结构整理 2：`pushRoute` / `goToc` 共用的「提交位置 + 开始路由过渡」抽为 `commitPositionBeforeRoute()` |
| `d531dab` | 结构整理 3：`goReciteHome` 两个分支的「重绘 + 滚动恢复 + 焦点恢复」抽为 `repaintReciteHome(pos, restoreFocus, protectBrowser)` |
| `42f3ac6` | 结构整理 4：`loadQuiz` 与备份校验中两份已发生文本漂移的选项归一化逻辑统一为 `normalizeQuizPicks()` |

## 三、验证方式与结果

本项目没有 `package.json`、构建脚本或测试，因此采用「静态扫描 + 语法校验 + 浏览器冒烟 + 等价性证明」四层验证：

1. **语法校验**：抽取 2 段内联脚本逐个 `node --check`（Node v24.15.0），每个提交后均 `exit=0`。
2. **静态扫描**（自写脚本，位于临时目录，未入库）：
   - 声明引用扫描：614 个声明，死声明 0；
   - CSS 规则引用扫描：258 条规则，无引用 0；已确认不存在动态拼接类名前缀（`classList.add('x' + …)` 0 处），文本搜索可靠；
   - 自定义属性 / `@keyframes` 扫描：37 / 12，未使用 0；
   - 重复块扫描（4–12 行）：0 组。
3. **浏览器冒烟**（最终构建，`file://…/index.html?v=finalN` 强制整页重载）：`#/`（12 篇文章、筛选胶囊、重点标记）、`#/essay/1`（正文、段落编号、复习记录、笔记、5 道题、dock）、`#/recite`（42 句 / 9 个知识点分组）、`#/recite/s/1`（背诵卡片、掌握度、遮挡、上下句）全部正常渲染。
4. **等价性证明**：
   - 批次 4a/4b 删除的分支全部不可达或为空实现（标记中不存在 `data-act="openDrawer|closeDrawer|toggleCompact"`、`data-setting`、`#drawer`、`#drawerRoot`；`drawerOpen` 从未被赋值为 true）；
   - `normalizeQuizPicks` 与两份原实现做了 6000 组输入的逐项对比（`null/undefined/0/-0/1.5/-1/NaN/±Infinity/'1'/true/{}/[]/1e21/2^53` × 3 种题目结构 × 长度 0–4），`mismatches=0`。

## 四、跳过清单（只标记、未改动）

以下属于「高风险 / 需要测试兜底」的结构整理项，本次**未改动**，建议后续在补充交互测试后再做：

| 模块 | 位置（清理后） | 规模 | 未动原因 |
| --- | --- | --- | --- |
| `handleReciteClick` | L4394–4617 | 224 行 / 91 决策点 / 嵌套 6 | 事件分发与跨模块状态流转，改成表驱动需回归全部背诵交互 |
| 全局 click 分发器（匿名） | L3090–3169 | 80 行 / 42 决策点 | 同上，且与 `data-act` 契约耦合 |
| `validateBackupPayload` | L2884–2945 | 62 行 / 53 决策点 | 导入/备份校验，误改会静默丢数据；建议先补导入导出往返测试 |
| `sanitizeReciteObj` | L3345–3387 | 43 行 / 49 决策点 | 已是线性结构，各字段校验规则不同，表驱动化收益低、风险高 |
| `quizInnerHTML` | L1847–1933 | 87 行 / 33 决策点 | 模板拼接，拆分需逐题视觉回归 |
| `enterReciteStudy` | L3941–4024 | 84 行 / 40 决策点 | 状态机入口 |
| `init` | L4748–4824 | 77 行 / 28 决策点 | 启动序列，顺序敏感 |
| `renderReciteSidebar` | L3559–3629 | 71 行 / 28 决策点 | 与折叠/筛选状态耦合 |
| 数据块（匿名 IIFE/字面量） | L530–1186 | 657 行 | 纯数据，非逻辑 |

另有两项工具局限导致的未处理项：图标映射 `ICONS` 未被扫描脚本的正则覆盖（未做引用分析）；CSS 中 `.quiz-sub`、`.r-item-state` 等规则已随批次 3 删除，若后续恢复相关视图需一并恢复样式。

## 五、已知限制与建议人工回归点

- 本次浏览器验证只能做**导航级**冒烟：会话受外部内容污染后，点击/键盘操作被安全策略拦截，因此**做题选项点击、核对答案、重置、导入导出、遮挡/掌握度切换**等交互路径未做实机点击验证；其中被重构触及的路径（`activeQuizContext`、`normalizeQuizPicks`、`commitPositionBeforeRoute`、`repaintReciteHome`）依靠静态等价与 6000 组单元对比保证。
- 合并前建议人工点检：① 文章页做题全流程（选题 → 核对答案 → 重置）；② 刷新后作答状态是否保留；③ 导出备份 → 修改 → 导入恢复；④ 背诵页掌握度 / 遮挡 / 上下句 / 返回列表；⑤ 移动端窄屏（400px）下的 dock 与抽屉式面板。
