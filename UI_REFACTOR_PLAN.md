# UI 重构方案 · 对标 Claude 质感

> 项目：`essay-reader`（刘晓燕58篇基础阅读 · 离线阅读器）
> 分支：`ui/claude-redesign`　基线 commit：`960c898`（tag `baseline-before-redesign`）
> 状态：**第 3 步实施中（全自动）**　执行模式：全自动（用户已确认）

---

## 0. 配置确认

| 项 | 取值 | 说明 |
|---|---|---|
| 项目一句话简介 | 面向专升本英语学习者的**离线阅读器**：12 篇阅读文章 + 42 句长难句分组背诵，纯静态单文件 | 由代码与 README 描述判断 |
| 技术栈 | 原生 HTML + CSS + Vanilla JS，**单文件 `index.html`（6761 行）**，无框架、无构建、无外部依赖 | 沿用，不换栈、不引库 |
| 品牌色方案 | **A（完全 Claude 配色）** | 未指定，按默认 |
| 暗色模式 | **原本已支持**（`data-theme` + `prefers-color-scheme` + 手动切换）→ 保持并同步重做 | |
| 执行模式 | **先确认** | 方案确认后再动代码 |
| Git 基线 | 工作区干净，无未提交改动；已建分支 + 基线 tag | 未经明确要求不推远端 |

**红线复核（4.1/4.2）**：不改 `ESSAYS` / `RECITE_GROUPS` 数据结构、不改 23 个 `localStorage` 键名、不改 hash 路由（`#/essay/{id}`、`#/recite`、`#/recite/g/{gid}`、`#/recite/s/{no}`）、不改权限规则（本地单机无权限）、不改 11 个快捷键、不删任何功能入口。

---

## 1. 《官网实测 Token 对照表》

取证方式：Playwright + Chromium，1440×900，读取 `getComputedStyle` 与样式表内 CSS 自定义属性。原始报告：
- `probe-report.json`（claude.com 首页 / anthropic.com 首页 / claude.com/pricing）
- `probe3-report.json`（claude.com/product/overview / support.claude.com / docs.claude.com，亮+暗双scheme）

### 1.1 取证受限项（如实记录）

| 项 | 状态 | 原因 | 补齐方式 |
|---|---|---|---|
| **claude.ai 应用内产品 UI** | ❌ 未抓到 | 访问 `https://claude.ai` 被 **Cloudflare 人机验证**拦截（页面标题 "Performing security verification"，返回的是验证页而非应用） | 用 `claude.com`（同一套 `--theme-*` token 体系）+ `support.claude.com`（品牌色对齐）+ `anthropic.com` 交叉补齐 |
| 应用内 hover/active 精确色差 | ⚠️ 部分 | 营销站 hover 探测会触发导航下拉导致脚本超时，第二轮取证被终止 | 用官网 CSS 变量（`--theme-button-*-fg-hover` 等）+ 实测 `transition` 时长推断 |
| 官网字体文件 | ⚠️ 不采用 | 官网用专有字体 `anthropicSans` / `anthropicSerif`（自托管 woff2），属品牌资产且无公开 CDN | 采用系统字体栈回退，**不引 Google Fonts**（4.5 性能红线） |

### 1.2 对照表

| 样式项 | 官网实测值 | 来源 | 本文兜底值 | **最终采用** |
|---|---|---|---|---|
| 页面主背景 | `#FAF9F5` `--color-gray-050` / `--theme-background-primary` | claude.com | `#FAF9F5` | **`#FAF9F5`** ✅实测 |
| 侧栏/次级背景 | `#F5F4ED` `--color-gray-100` | claude.com | `#F5F4ED` | **`#F5F4ED`** ✅实测 |
| hover/选中浅底 | `#F0EEE6` `--color-gray-150` | claude.com | `#F0EEE6` | **`#F0EEE6`** ✅实测 |
| 按下态 | `#E8E6DC` `--color-gray-200` | claude.com | `#E8E6DC` | **`#E8E6DC`** ✅实测 |
| 输入框/浮层表面 | `#FFFFFF`（"Ask Claude" 输入框实测 `rgb(255,255,255)`） | claude.com/product | `#FFFFFF` | **`#FFFFFF`** ✅实测 |
| 主文字 | `#141413` `--color-gray-950` | claude.com | `#141413` | **`#141413`** ✅实测 |
| 次文字 | `#30302E` `--color-gray-750` / `--theme-foreground-secondary`（nav 链接实测 `rgb(48,48,46)`） | claude.com | `#3D3D3A` | **`#30302E`** ✅实测（比兜底更深） |
| 弱化/辅助文字 | `#5E5D59` `--color-gray-600` / `--theme-foreground-tertiary`（实测 `rgb(94,93,89)`） | claude.com | `#73726C` | **`#5E5D59`** ✅实测 |
| 占位符 | `#5E5D59` `--theme-input-placeholder` | claude.com | `#73726C` | **`#5E5D59`** ✅实测 |
| 常规边框 | `#D1CFC5` `--color-gray-300`（输入框 border 实测 `rgb(209,207,197)`） | claude.com/product | `rgba(31,30,29,.10)` | **`#D1CFC5`** ✅实测（实色，替代透明度写法） |
| 极浅分隔线 | `#E8E6DC` `--color-gray-200` / `--theme-border-tertiary` | claude.com | `rgba(31,30,29,.06)` | **`#E8E6DC`** ✅实测 |
| 强边框（输入 hover/焦点前） | `#B0AEA5` `--color-gray-400` / `--theme-border-primary` | claude.com | — | **`#B0AEA5`** ✅实测 |
| **主 CTA 底色** | `#C6613F` `--theme-button-clay-bg` → `--color-clay-hover` | claude.com | `#C6613F` | **`#C6613F`** ✅实测 |
| 品牌点缀色 | `#D97757` `--color-clay` | claude.com | `#D97757` | **`#D97757`** ✅实测 |
| CTA active（深一号） | `#C46849` `--color-clay-dark` | claude.com | color-mix 88% | **`color-mix(in srgb, #C6613F 88%, #141413)`** |
| 焦点环 | `#C46849` `--color-focus`（skip-link border 实测 `rgb(196,104,73)`） | claude.com | primary 或 #141413 | **`2px solid #C46849` + offset 2px** ✅实测 |
| CTA 文字 | `#FFFFFF` `--theme-button-clay-fg` → `--color-gray-000` | claude.com | `#FAF9F5` | **`#FFFFFF`** ✅实测 |
| 次级按钮 | 底 `#E8E6DC` / 字 `#4D4C48` / hover 字 `#141413` / 字重 500 | claude.com | 白底+`rgba(31,30,29,.15)` 边 | **底 `#FFFFFF` + 边 `#D1CFC5` + 字 `#141413`**，hover 底 `#F5F4ED`（结合实测与规范） |
| Switch/Checkbox 选中 | `#141413` `--theme-switch-primary-bg-selected`；复选选中 `#000`/`#FAF9F5` | claude.com | primary 或 #141413 | **`#141413`** ✅实测（不用主色） |
| Switch 轨道（关） | `#F0EEE6` `--theme-switch-bg` | claude.com | — | **`#F0EEE6`** ✅实测 |
| 分段控件 | 轨道 `#F0EEE6` / 选中块 `#FFFFFF` / 选中字 `#141413` | claude.com `--theme-tab-*` | 同 | **同** ✅实测 |
| 浮层阴影 | `0 4px 16px rgba(0,0,0,.10)` `--shadow-lg` | claude.com | `0 4px 16px rgba(31,30,29,.08)` | **`0 4px 16px rgba(20,20,19,.10)`** ✅实测 |
| 浮层阴影（弱） | `0 2px 8px rgba(0,0,0,.04)` `--shadow-sm` | claude.com | — | **`0 2px 8px rgba(20,20,19,.04)`** |
| 卡片阴影 | `0 4px 24px rgba(0,0,0,.05)`（产品页卡片实测） | claude.com/product | 默认无阴影 | **无阴影**，靠 `#E8E6DC` 1px 边 + 明度分层 |
| 圆角刻度 | 官网有 2/4/6/8/12/16/24/32/48/64 + `999999px` | claude.com `--br-*`；anthropic `--radius-xs/sm/md/lg/max` = 4/8/12/16/full | `{4,8,12,16,full}` | **`{4,8,12,16,999px}`**（规则类收敛，丢弃 2/6/9/10/11/13/14 等杂值） |
| 按钮圆角 | `8px`（Button-module 实测） | claude.com | `8px` | **`8px`** ✅实测 |
| 主输入大容器圆角 | `16px`（"Ask Claude" 实测） | claude.com/product | `16px` | **`16px`** ✅实测 |
| 卡片/面板圆角 | `12px`（support 卡 `--card-border-radius`）/ `16px`（产品页卡） | support.claude.com / claude.com | `12px` | **`12px`**（面板/弹窗），`16px` 仅主输入容器 |
| 无衬线字体 | `anthropicSans, "anthropicSans Fallback", system-ui, sans-serif` | claude.com | Inter 打头栈 | **`system-ui, -apple-system, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Noto Sans SC", sans-serif`**（不引外链字体） |
| 衬线字体 | `anthropicSerif, "anthropicSerif Fallback", Georgia, serif` | claude.com | Newsreader 打头栈 | **`Georgia, "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", serif`** |
| 等宽字体 | `anthropicMono`（专有） | claude.com | JetBrains Mono 栈 | **`ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`** |
| UI 基础字号 | `15px / 22.5px`（lh 1.5） | claude.com body | 14 或 16px | **UI 15px**；阅读正文保留用户可调 15–28px（业务功能） |
| 辅助字号 | `12px / 19px`，`letter-spacing .12px` | claude.com caption | 12–13px | **`12px`**（次要）/ `13px`（元信息） |
| 字重 | 400 / 500（按钮 500，主按钮 480） | claude.com `--font-weight-*` | 只用 400/500 | **仅 400 / 500**（规则类，全站清零 600/650/700/800） |
| 控件高度 | 按钮 `28px`(s) / `40px`(nav)；主输入 `54px` | claude.com | 36/32/40 | **常规 36px / 紧凑 32px / 主 CTA 40px**（官网 s 号 28px 偏小，取规范值） |
| 过渡时长 | `color .1s`、`background-color .2s` | claude.com button | 120–180ms | **hover/active 120ms，浮层 180ms** |
| 缓动曲线 | `cubic-bezier(.215,.61,.355,1)` ease-out-cubic；`cubic-bezier(.19,1,.22,1)` ease-out-expo | claude.com / anthropic | `cubic-bezier(.2,0,0,1)` | **统一 `--ease: cubic-bezier(.2,0,0,1)`**（规则类统一） |
| 暗色主背景 | `#141413`（product 暗色 body 实测 `rgb(20,20,19)`） | claude.com/product | `#262624` | **`#141413`** ✅实测（比兜底更深） |
| 暗色侧栏 | `#1F1E1D` `--color-gray-850` | claude.com | `#1F1E1D` | **`#1F1E1D`** ✅实测 |
| 暗色表面 | `#30302E` `--color-gray-750` | claude.com | `#30302E` | **`#30302E`** ✅实测 |
| 暗色文字 | `#FAF9F5` / 辅助 `#87867F`（暗色实测 `rgb(135,134,127)`） | claude.com/product | `#FAF9F5`/`#C2C0B6`/`#9C9A92` | **`#FAF9F5` / `#C2C0B6` / `#87867F`** |
| 暗色边框 | `rgba(250,249,245,.10)` | 规范 + 官网灰阶 | 同 | **`rgba(250,249,245,.10)`** |
| 语义色-错误 | `#BF4D43` `--color-error` | claude.com | 底 `#F7ECEC` 字 `#B53333` | **底 `#F7ECEC` 字 `#B53333`**（浅底深字对比度达标） |
| 语义色-成功 | 底 `#D7EFDC` 字 `#0F7134` | support.claude.com | 底 `#E9F1DC` 字 `#4F7A00` | **底 `#E9F1DC` 字 `#4F7A00`** |
| 语义色-警告 | 底 `#FFEBDB` 字 `#B24D00` | support.claude.com | 底 `#F6EEDF` 字 `#8A5300` | **底 `#F6EEDF` 字 `#8A5300`** |
| 内联链接 | `#1B67B2` + 下划线 | 规范（官网正文链接少） | `#1B67B2` | **`#1B67B2` + 1px 下划线** |

**对比度自校（主文字/次文字/弱化 vs `#FAF9F5`）**：`#141413` ≈ 17.4:1 ✅　`#30302E` ≈ 12.1:1 ✅　`#5E5D59` ≈ 6.4:1 ✅（均 ≥ 4.5:1）

---

## 2. 现状诊断（四维度）

### 2.1 视觉 AI 味

| # | 问题 | 位置 | 违反条款 |
|---|---|---|---|
| V1 | 品牌色是深棕橘 `#9C5227`（亮）/ `#D98F5C`（暗），非 Claude 赤陶橘；背景 `#FAF7F2` 偏黄 | L68–79 | 2.1 色彩 |
| V2 | **3 处玻璃拟态** `backdrop-filter: blur(10/12/16px)` | L1004, L1020, L1251 | 黑名单 2、4.4 |
| V3 | **背诵评级红/蓝/绿三色彩虹**：`--r-hard`(accent 红) / `--r-mid`(`#2F607E` 蓝) / `--ok`(绿)，"熟练"用蓝色 | L1496–1499, 1586–1631, 1730–1841 | 黑名单 5、2.1 语义色 |
| V4 | 重点篇目用 `font-weight:800` + `-webkit-text-stroke:.3px` 渲染 hack + 红色 | L326–331 | 2.2 字重、4.4 |
| V5 | **字重泛滥**：600×46、700×7、650×5、800×1（仅 10 处 500） | 全站 | 2.2 只用 400/500 |
| V6 | **圆角 15 种值**：2/3/5/6/7/8/9/10/11/12/13/14/16/999px/50% | 全站 | 2.3 只允许 5 档 |
| V7 | **8 种重阴影**：`0 24px 60px rgba(0,0,0,.28)`、`0 14px 40px rgba(0,0,0,.2)`、`18px 0 48px rgba(0,0,0,.18)` 等 | 全站 | 2.3 仅浮层极淡阴影 |
| V8 | 英文大写 kicker 装饰：`READING DESK` / `ESSAY 01` / `SENTENCE RECITATION` / `KNOWLEDGE 01` / `REVIEW LOG` | 多处 | 2.6 文案 |
| V9 | **废话副标题**：「左侧可直接搜索、筛选和切换紧凑目录；阅读位置会自动保存在这台设备上。」「按知识点分成 9 组；共 42 句（与上方阅读文章相互独立）。每句保留原知识点标签和出处；字号、行距、字体与阅读设置同步。」 | 目录首页、背诵首页 | 2.6 去 AI 腔 |
| V10 | 符号当图标：`★`（星标）、`✓`、`✕` | 多处 | 2.4 图标统一线性库 |
| V11 | 目录项 `min-height:88px`、标题衬线 `16.5px/600` | L263–301 | 2.2、2.8 行高 44–52px |
| V12 | 目录首页 **3 个等大 KPI 卡**（`0/12`、`0`、`0`）+ hero 卡 | 目录首页 | 黑名单 3、2.8 Dashboard |

### 2.2 整体布局与信息架构

| # | 问题 | 位置 | 违反条款 |
|---|---|---|---|
| L1 | 侧栏 `330px` 过宽，主工作区被压缩 | L206, L897–904 | 2.8 侧栏 232–248px |
| L2 | 阅读页侧栏**常驻**，正文列被挤在 636px | 布局 | 2.8 主区占大头 ~70% |
| L3 | 目录首页 = hero 卡 + 3 KPI 卡 + 说明文字 + 快捷键说明，**无真实任务优先** | 目录首页 | 2.8 列表页范式 |
| L4 | **背诵首页功能三重重复**：顶部 3 按钮（从第 01 句开始背 / 全部乱序抽背 / 只背未背熟）+ 侧栏 2 按钮（从 #01 开始 / 乱序抽背）+ 每组 2 按钮（顺序背这组 / 乱序抽这组） | 背诵首页 + 侧栏 | 2.8 删重复 |
| L5 | **背诵学习页 4 个实心主色按钮**（遮挡 / 范围-本组 / 顺序 / 全文熟读）+ 6 个等大工具钮 + 3 个底部大按钮 | 背诵学习页 | 2.4 一个视口最多一个 primary |
| L6 | 练习区 **20 个选项白卡**（5 题 × 4 选项），卡片癌 | L568–723 | 黑名单 4 |
| L7 | 工具栏 **12 个控件一行**无主次：目录/正文/进度/上一篇/原文/练习/下一篇/A-/18px/A+/🌙/Aa | L330–395 | 2.8 统一页头 |
| L8 | 设置抽屉 **4 处分段控件**用赤陶橘描边 + 浅橘底（应白底细边） | 抽屉 | 2.4 分段控件 |
| L9 | 筛选 chip「紧凑」在 1440 下被挤出容器（右侧溢出） | 侧栏 | 2.6 不撑破布局 |
| L10 | Tab 激活态用**实心赤陶橘块**（「练习」tab） | 工具栏 | 2.1 导航选中不用主色块 |
| L11 | 侧栏在背诵区重复展示进度卡 + 按钮，与主区功能重叠 | 侧栏 | 2.8 |

### 2.3 交互手感

| # | 问题 | 位置 | 违反条款 |
|---|---|---|---|
| I1 | **11 处裸 `outline:none`** | L113,114,586,697,743,796,1084,1486,1500 等 | 2.4 禁裸写 outline:none |
| I2 | 过渡时长混乱：`.16s` / `.24s` / `.25s` / `.5s` / `1.2s` 混用，曲线有 `ease`/`ease-out`/`ease-in-out`/多种 cubic-bezier | 全站 | 2.5 统一 120–180ms + 单一曲线 |
| I3 | Toast 出现在**底部正中遮挡正文** | L1362 | 2.5 结果反馈 |
| I4 | 导出/导入/保存**无 pending 态**，可连点 | JS | 2.5 防误触 |
| I5 | 「显示段落编号」用**按钮**模拟开关，不是 Switch | 抽屉 | 2.4 小元件统一 |
| I6 | 「开启」类状态按钮用赤陶橘描边，语义不清 | 抽屉 | 2.4 |
| I7 | 滑块用赤陶橘轨道 | 抽屉 | 2.4 控件色统一 |

### 2.4 边角细节

| # | 问题 | 位置 | 违反条款 |
|---|---|---|---|
| D1 | 12 处 `!important` | 全站 | 4.4 |
| D2 | **内联 style 魔法值**：`style="background:' + (lv===3 ? 'var(--ok)' : ...) + '"` | L5545 | 4.4 |
| D3 | **`data-page-node-id` 属性 + `<!--pnid:...-->` 注释污染整个 DOM**（生成工具残留，数千处） | 全文件 | 代码卫生（非 data-test 属性） |
| D4 | 快捷键说明文字占据首屏视觉空间 | 目录首页/背诵页 | 2.8 删无信息装饰块 |
| D5 | 需全量排查空值显示（`null`/`undefined`/`NaN`/`Invalid Date`） | JS | 2.6 |

---

## 3. 改造方案

### 3.1 最终 design tokens（写入 `:root`，全站唯一来源）

```css
:root{
  /* —— 字体 —— */
  --font-ui: system-ui, -apple-system, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Noto Sans SC", sans-serif;
  --font-serif: Georgia, "Songti SC", "Noto Serif CJK SC", "Source Han Serif SC", serif;
  --font-num: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;

  /* —— 圆角（仅 5 档）—— */
  --r-4:4px; --r-8:8px; --r-12:12px; --r-16:16px; --r-full:999px;

  /* —— 间距（4px 基准）—— */
  --sp-4:4px; --sp-8:8px; --sp-12:12px; --sp-16:16px; --sp-24:24px; --sp-32:32px; --sp-48:48px;

  /* —— 骨架 —— */
  --sidebar-w:248px; --topbar-h:56px; --dock-h:56px;
  --col-read:760px;      /* 阅读主列 */
  --col-wide:1200px;     /* 列表/背诵容器上限 */

  /* —— 动效（唯一一档）—— */
  --ease:cubic-bezier(.2,0,0,1);
  --t-fast:120ms; --t-pop:180ms;

  /* —— 控件尺寸 —— */
  --ctl-h:36px; --ctl-h-sm:32px; --ctl-h-lg:40px;
}

[data-theme="light"]{
  --bg:#FAF9F5; --bg-side:#F5F4ED; --bg-hover:#F0EEE6; --bg-press:#E8E6DC;
  --surface:#FFFFFF; --surface-2:#F5F4ED;
  --text:#141413; --text-2:#30302E; --text-3:#5E5D59;
  --border:#D1CFC5; --border-soft:#E8E6DC; --border-strong:#B0AEA5;
  --primary:#C6613F; --primary-hover:#D97757; --primary-active:color-mix(in srgb,#C6613F 88%,#141413);
  --primary-fg:#FFFFFF; --focus:#C46849;
  --link:#1B67B2;
  --ctl-on:#141413;         /* switch/checkbox 选中 */
  --err-bg:#F7ECEC; --err-fg:#B53333;
  --ok-bg:#E9F1DC;  --ok-fg:#4F7A00;
  --warn-bg:#F6EEDF;--warn-fg:#8A5300;
  --neu-bg:#F0EEE6; --neu-fg:#30302E;
  --shadow-pop:0 4px 16px rgba(20,20,19,.10);
  --shadow-sm:0 2px 8px rgba(20,20,19,.04);
  color-scheme:light;
}

[data-theme="dark"]{
  --bg:#141413; --bg-side:#1F1E1D; --bg-hover:#262624; --bg-press:#30302E;
  --surface:#262624; --surface-2:#1F1E1D;
  --text:#FAF9F5; --text-2:#C2C0B6; --text-3:#87867F;
  --border:rgba(250,249,245,.10); --border-soft:rgba(250,249,245,.06); --border-strong:rgba(250,249,245,.18);
  --primary:#D97757; --primary-hover:#C6613F; --primary-active:#C46849;
  --primary-fg:#141413; --focus:#D97757;
  --link:#8BB8D4;
  --ctl-on:#FAF9F5;
  --err-bg:#3A2523; --err-fg:#F2B8B3;
  --ok-bg:#232D1C;  --ok-fg:#B8D48A;
  --warn-bg:#33291A;--warn-fg:#E8C08A;
  --neu-bg:#262624; --neu-fg:#C2C0B6;
  --shadow-pop:0 4px 16px rgba(0,0,0,.32);
  --shadow-sm:0 2px 8px rgba(0,0,0,.2);
  color-scheme:dark;
}
```

**保留不改的业务变量**：`--fs-body`（15–28px 用户可调）、`--lh-body`、`--measure-factor`、`--font-reading`、`--col`（阅读列宽）——这是阅读器核心功能。

### 3.2 基础组件变体

| 组件 | 变体 | 规格 |
|---|---|---|
| **Button** | `primary` | 底 `--primary`、字 `--primary-fg`、圆角 8px、字重 500、高 40px（主 CTA）/36px；hover `--primary-hover`；active `--primary-active` |
| | `secondary` | 底 `--surface`、边 1px `--border`、字 `--text`、圆角 8px；hover 底 `--bg-side` |
| | `ghost` | 透明底、字 `--text-2`；hover 底 `--bg-hover` |
| | `danger` | 描边款：字 `--err-fg` + 边 `color-mix(--err-fg 40%, --border)`；实心款仅最终确认弹窗 |
| | 尺寸 | `sm` 32px / `md` 36px / `lg` 40px；左右 padding 12–16px；图标文字间距 8px |
| **Input / Search** | — | 白底、1px `--border`、圆角 8px、15px 字、placeholder `--text-3`；hover 边 `--border-strong`；focus 边 `--border-strong` + `outline:2px solid var(--focus); outline-offset:2px` |
| **主输入大容器** | — | 白底、1px `--border`、圆角 **16px**、padding `8px 8px 8px 24px`（对齐官网 "Ask Claude"） |
| **Segmented 分段控件** | — | 轨道 `--bg-hover` 圆角 12px + 2px 内边距；选中块 `--surface` 圆角 8px + 1px `--border-soft`；字 13px/500 |
| **Switch** | — | 轨道关 `--bg-hover` / 开 `--ctl-on`(#141413)；滑块 `--surface`；尺寸 36×20px |
| **Checkbox/Radio** | — | 选中 `--ctl-on` + 勾 `--bg` |
| **Tabs（页内）** | — | 文字型：默认 `--text-3`、选中 `--text` 字重 500 + 底部 2px `--text`（**不用主色块**） |
| **Chip / Tag** | — | 高 22–24px、圆角 full、底 `--neu-bg` 字 `--neu-fg`；语义 chip 用对应语义色浅底深字 |
| **Card / Panel** | — | 底 `--surface`、1px `--border-soft`、圆角 12px、**无阴影**；仅浮层用 `--shadow-pop` |
| **Modal / Drawer** | — | 底 `--surface`、圆角 12px（drawer 顶部 16px）、遮罩 `rgba(20,20,19,.32)`、淡入 180ms、位移 ≤4px |
| **Toast** | — | 底 `--text`、字 `--bg`、圆角 8px、`--shadow-pop`；位置**右上**（不再遮挡正文底部） |
| **Tooltip** | — | 底 `--text`、字 `--bg`、圆角 4px、12px 字 |
| **图标** | — | 统一内联线性 SVG、`stroke-width:1.5`、`currentColor`、16px（内联）/20px（独立钮）；替换 `★ ✓ ✕` |
| **焦点** | — | 全站 `:focus-visible { outline:2px solid var(--focus); outline-offset:2px }`；容器型 focus（`tabindex="-1"` 的 main/dialog）改用 `:focus:not(:focus-visible){outline:none}` |
| **选中色** | — | `::selection{ background:color-mix(in srgb,var(--primary) 20%,transparent); color:var(--text) }` |

### 3.3 信息架构与布局线框

#### 统一骨架（所有视图）

```
┌──────────────────────────────────────────────────────────────┐
│ 顶栏 56px（sticky，实色 --bg + 底部 1px --border-soft）        │
│  左：站点名 / 返回   中：当前上下文（篇名·进度）  右：主次操作   │
├────────────┬─────────────────────────────────────────────────┤
│ 侧栏 248px  │  主区                                            │
│ （桌面常驻  │  容器：阅读 760px / 列表 1200px                   │
│  窄屏抽屉） │  内边距 桌面 32px / 平板 24px / 手机 16px          │
│            │                                                  │
└────────────┴─────────────────────────────────────────────────┘
```

#### ① 目录首页 `#/`（用户来这：挑一篇继续读）

**①来干什么** 选一篇文章继续读，或切到长难句背诵　**②第一眼必须看到** 最近读到哪（1 条）、文章列表、搜索/筛选　**③可弱化** 统计数字、快捷键说明、模式切换说明

```
[侧栏 248px]                          [主区 ≤1200px]
┌────────────────────┐               ┌──────────────────────────────────┐
│ 刘晓燕58篇基础阅读   │               │ 继续阅读                          │
│                    │               │ ┌──────────────────────────────┐ │
│ ┌────────────────┐ │               │ │ 03 What I Like About College│ │
│ │阅读文章│长难句 │ │ ← 分段控件     │ │ 读到 42% · 5 分钟前      继续 →│ │
│ └────────────────┘ │               │ └──────────────────────────────┘ │
│                    │               │                                  │
│ [🔍 搜索标题或正文] │               │ 全部文章               12 篇     │
│                    │               │ ──────────────────────────────── │
│ 全部 未复习 重点 有错题│             │ 01 True Happiness Is Not Fun     │
│                    │               │    261 词 · 2 分钟      已复习 2  │
│ 12 篇              │               │ ──────────────────────────────── │
│                    │               │ 02 The People We Call the...     │
│ （侧栏不再重复列表，│               │    288 词 · 2 分钟      未复习    │
│  列表在主区）      │               │ ──────────────────────────────── │
└────────────────────┘               │ ...                              │
                                     └──────────────────────────────────┘
```

改动说明：
- **删** hero 卡 + 3 个 KPI 卡 + 说明副标题 + 快捷键说明（V9/V12/D4）
- 侧栏保留：品牌名、模式分段控件、搜索、筛选 chip、计数；**移除**侧栏文章列表（避免与主区重复，主区列表是主工作面）
- 主区新增「继续阅读」条（**仅当有阅读记录时显示**），1 条，占据第一顺位
- 目录行高 `88px → 52px`；标题改无衬线 15px/500（去衬线 600）；序号 12px `--text-3` tabular-nums；元信息右对齐
- 「重点」标记：`font-weight:800` + 红色 → **标题左侧 4px `--primary` 圆点** + 标题字重 500（语义保留、视觉克制）
- 当前项：`--bg-hover` 浅底 + 标题 `--text`（不用主色文字）
- 「紧凑」toggle 移入筛选行末尾，1440 下不再溢出（L9）

#### ② 阅读页 `#/essay/{id}`（用户来这：读文章、查词、做练习）

**①来干什么** 读完一篇英文文章并做 5 道理解题　**②第一眼必须看到** 文章标题、正文、进度　**③可弱化** 上一篇/下一篇（放页脚）、字号控件（进 Aa 抽屉）、目录（按需抽屉）

```
[顶栏 56px]
┌──────────────────────────────────────────────────────────────┐
│ ☰ 目录   True Happiness Is Not Fun          42%   Aa  ⋯     │
└──────────────────────────────────────────────────────────────┘
              [主区 760px，目录默认收起]
              ┌────────────────────────────────┐
              │ ESSAY 01               ← 删英文 kicker
              │ True Happiness Is Not Fun      │ 26px 衬线 500
              │ 261 词 · 2 分钟 · 未复习        │ 13px --text-3
              │ ─────────────────────────────  │
              │ ☆ 标为重点   复习 +1           │ ghost 按钮
              │                                │
              │ 01 The way people hold to...   │ 正文 18px 衬线
              │ 02 As a result, many people... │ （用户可调）
              │ ...                            │
              │ ─────────────────────────────  │
              │ 阅读理解 · 5 题                 │ 区块标题 16px/500
              │                                │
              │ 1  Which of the following...   │
              │    A  Marriage and raising...  │ 行内选项
              │    B  Real happiness...        │ 非卡片
              │    C  People should avoid...   │
              │    D  A fun-filled life...     │
              │ ─────────────────────────────  │
              │ ← 上一篇      下一篇 →          │ 页脚导航
              └────────────────────────────────┘
```

改动说明：
- **目录侧栏在阅读页默认收起**（`data-panel` 默认 `closed`），主区占满 → 主工作区 ~100%（L2）。目录走顶栏「☰ 目录」按钮开合（桌面推挤 / 窄屏抽屉）
- 工具栏 12 控件 → **4 组**：左 `☰ 目录`、中 篇名+进度、右 `Aa`（设置）+ `⋯`（更多：全屏/导出备份/导入备份/重置）。「原文/练习」不再是 tab，改为**正文内锚点**（练习在文末，页脚提供「跳到练习」链接）
- Tab 激活态从实心赤陶橘块 → 文字型（`--text` + 2px 底部线）（L10）
- 标题 44px → **26px 衬线 500**（2.2 衬线点缀 20–26px）
- 删 `ESSAY 01` 英文 kicker（V8）
- 练习选项：**20 个白卡 → 行内选项行**（序号 A/B/C/D + 文本，行高 44px，1px `--border-soft` 分隔，hover `--bg-hover`，选中 `--bg-hover` + 左 2px `--primary` 线；判分后正确/错误用语义浅底深字）（L6）
- 正文阅读列 `--col-read:760px`（2.3 限宽 680–760px），保留 `--col` 用户可调宽度功能

#### ③ 背诵首页 `#/recite`（用户来这：挑一组/一句开始背）

**①来干什么** 选一个知识点组开始背句子　**②第一眼必须看到** 整体进度、主 CTA、知识点分组　**③可弱化** 背诵方式/自动下一句/语速（进设置抽屉）、每组内的双按钮（改为行内单一入口）

```
[侧栏 248px]                       [主区 ≤1200px]
┌────────────────────┐            ┌────────────────────────────────────┐
│ 刘晓燕58篇基础阅读   │            │ 长难句背诵        已背熟 0 / 42     │
│                    │            │ ▓▓░░░░░░░░░░░░░░░░░░░  (进度条)     │
│ ┌────────────────┐ │            │                  [ 开始背诵 ]  ← 唯一 primary│
│ │阅读文章│长难句 │ │            │ ────────────────────────────────── │
│ └────────────────┘ │            │ 01 后置定语            9 句   ›   │
│                    │            │    介词短语 · 分词 · 不定式…         │
│ [🔍 搜索句子]       │            │    ▓░░░░░░░░  0/9                  │
│                    │            │ ────────────────────────────────── │
│ 背诵设置 ⚙         │            │ 02 非谓语做状语        2 句   ›   │
│ （方式/自动下一句/  │            │    现在分词与过去分词做状语           │
│  语速/只背未背熟）  │            │ ────────────────────────────────── │
│                    │            │ ...                                │
└────────────────────┘            └────────────────────────────────────┘
```

改动说明：
- **删** 侧栏重复的进度卡 + 2 按钮（L4、L11）
- **删** 顶部 3 个等大按钮 → **1 个 primary「开始背诵」**（从上次位置继续）+ 次级「乱序抽背」+ ghost「只背未背熟」
- **删** 每组内「顺序背这组 / 乱序抽这组」双按钮 → 整行可点 + 右侧 `›`；组内句子列表展开后每句单行可点
- 设置项（默认背诵方式 / 评后自动下一句 / 朗读语速）**收进侧栏「背诵设置」抽屉**（L4、2.8 表单页范式）
- 删 `SENTENCE RECITATION` / `KNOWLEDGE 01` 英文 kicker、删废话副标题（V8/V9）
- 进度条配色：三色堆叠（红/蓝/绿）→ **单色 `--ctl-on` 进度 + `--bg-hover` 轨道**；分档用文字标注（生疏 3 / 熟练 5 / 背熟 0）而非彩色堆叠（V3）

#### ④ 背诵学习页 `#/recite/s/{no}`（用户来这：背这一句）

**①来干什么** 看英文原句 → 遮挡 → 翻面核对 → 自评　**②第一眼必须看到** 句子本身、翻面按钮、上一句/下一句　**③可弱化** 范围/顺序选择、朗读/语速/译文笔记/复制（工具行，ghost）

```
[顶栏 56px]
┌──────────────────────────────────────────────────────────────┐
│ ‹ 返回   后置定语 · 3 / 9              朗读  语速  ⋯   Aa   │
└──────────────────────────────────────────────────────────────┘
        [主区 760px]
        ┌──────────────────────────────────────────┐
        │ 2018 T3 第 1 段第 1 句      ☆     未背   │ 13px --text-3
        │                                          │
        │ Any fair-minded assessment of the        │ 句子 20px 衬线
        │ dangers of the deal between Britain's   │ lh 1.7
        │ National Health Service (NHS) and       │
        │ DeepMind must start by acknowledging... │
        │                                          │
        │ 单纯介词 3 连环做后置定语                 │ 知识点标签 chip
        │ ──────────────────────────────────────── │
        │ [ 翻面 ]  ← 唯一 primary（宽固定）        │
        │ ──────────────────────────────────────── │
        │ 这句背得怎么样？                          │
        │  生疏      熟练      背熟                 │ 语义色：警告/中性/成功
        │                                          │
        │ ‹ 上一句                    下一句 ›     │ ghost 按钮
        └──────────────────────────────────────────┘
```

改动说明：
- **4 个实心主色按钮 → 1 个**（翻面/下一个）；范围与顺序选择合并为**一行分段控件**（本组/全部/未背熟 × 顺序/乱序），放工具行（V5/L5）
- 6 个等大工具钮 → 工具行 ghost 图标+文字（朗读 / 语速 / 遮挡 / 译文笔记 / 复制 / 更多）
- **三色评级去彩虹**：生疏=警告橙（`--warn-bg/--warn-fg`）、熟练=中性（`--neu-bg/--neu-fg`）、背熟=成功绿（`--ok-bg/--ok-fg`）；**删蓝色 `#2F607E`**（V3）
- 快捷键提示从页面正文移入「⋯ 更多 → 快捷键」浮层（D4）
- 底部 3 大按钮 → 主 CTA「翻面」+ 两侧 ghost「上一句/下一句」
- 句子卡与自评卡合并为**一张卡 + 细分隔线**（去卡中套卡）

#### ⑤ 设置抽屉（手机 Aa / 桌面 Aa）

```
┌──────────────────────────────┐
│ 阅读设置              关闭 ×  │
├──────────────────────────────┤
│ 字号                    18 px│
│ A−  ━━━━━●━━━━━━━  A+        │ 轨道 --bg-press / 滑块 --ctl-on
│                              │
│ 行距                          │
│ ┌──────────────────────────┐ │
│ │ 紧凑 │ 舒适 │ 宽松 │      │ │ 轨道 --bg-hover
│ └──────────────────────────┘ │ 选中 --surface + 1px 边
│                              │
│ 正文宽度                      │
│ ┌──────────────────────────┐ │
│ │ 窄栏 │ 标准 │ 宽栏 │      │ │
│ └──────────────────────────┘ │
│                              │
│ 正文字体                      │
│ ┌──────────────────────────┐ │
│ │ 衬线（书感）│ 无衬线（清爽）│ │
│ └──────────────────────────┘ │
│                              │
│ 显示段落编号          [●  ]  │ Switch（--ctl-on）
│ ─────────────────────────────│
│ 主题                          │
│ ┌──────────────────────────┐ │
│ │ 跟随系统 │ 浅色 │ 深色 │  │ │
│ └──────────────────────────┘ │
│ ─────────────────────────────│
│ 备份                          │
│ [导出备份] [导入备份]         │ secondary
│ [重置字号版式]                │ ghost
└──────────────────────────────┘
```

改动说明：分段控件统一（去赤陶橘描边+浅橘底）、开关改 Switch、滑块去主色、说明文字精简、删除快捷键说明段落（L8/I5/I6/I7）

#### ⑥ 响应式

| 断点 | 侧栏 | 主区 | 页头 | 表格/列表 |
|---|---|---|---|---|
| ≥1024 桌面 | 248px 常驻（阅读页默认收起） | 容器 760/1200px，内边距 32px | 单行：左标题+上下文，右操作 | 完整列 |
| 640–1023 平板 | 抽屉（带遮罩） | 内边距 24px，多列→两列 | 单行，低频入「⋯」 | 保留核心列 |
| <640 手机 | 抽屉 | 内边距 16px，单列 | 标题与操作上下排布，主 CTA 直接可见 | 行展开次要字段 |

- 手机底部 dock（上一篇/原文/练习/重点/下一篇）保留 5 个入口，但去实心主色块（改 `--bg-hover` 选中态）
- 移动端热区 ≥40×40px；`env(safe-area-inset-bottom)` 保留
- 宽表窄屏：练习选项本就单列；目录行窄屏隐藏元信息列（词数/时长）改为行内第二行

### 3.4 逐页/逐组件任务勾选表

| 阶段 | 任务 | 状态 |
|---|---|---|
| **① tokens 与主题** | 写入 `:root` / `[data-theme]` 新 tokens，替换全部硬编码色值 | ⬜ 未开始 |
| | 清理 15 种圆角 → 5 档 | ⬜ |
| | 字重 600/650/700/800 → 400/500 | ⬜ |
| | 移除 3 处 `backdrop-filter` | ⬜ |
| | 阴影收敛为 2 档（`--shadow-pop` / `--shadow-sm`），删 8 种重阴影 | ⬜ |
| | 统一 `--ease` + 120/180ms，删 `transition` 杂值 | ⬜ |
| | 暗色 token 同步重做（`#141413` 主背景） | ⬜ |
| **② 基础组件变体** | Button 四变体 + 三尺寸 | ⬜ |
| | Input / Search / 主输入大容器 | ⬜ |
| | Segmented 分段控件（白底选中块） | ⬜ |
| | Switch / Checkbox / Radio（`--ctl-on`） | ⬜ |
| | Chip / Tag / Tooltip / Toast（右上） | ⬜ |
| | 图标统一线性 SVG，替换 `★ ✓ ✕` | ⬜ |
| | `:focus-visible` 全站统一，清理 11 处裸 `outline:none` | ⬜ |
| **③ 全局骨架** | 侧栏 248px / 顶栏 56px / 容器宽度 / 内边距 | ⬜ |
| | 页头统一结构（左标题+上下文，右主次操作） | ⬜ |
| | 桌面侧栏 ↔ 窄屏抽屉统一 | ⬜ |
| | `scrollbar-gutter: stable`、背景锁滚 | ⬜ |
| **④ 核心高频页** | 目录首页：去 hero/3 KPI/废话副标题，加「继续阅读」条，行高 52px，重点改圆点 | ⬜ |
| | 阅读页：工具栏 12→4 组，目录默认收起，标题 26px，删 kicker | ⬜ |
| | 练习区：20 白卡 → 行内选项，语义色判分 | ⬜ |
| | 背诵首页：删三重重复入口，1 个 primary，设置进抽屉，进度条去彩虹 | ⬜ |
| | 背诵学习页：4 primary→1，三色评级去蓝，工具钮 ghost，合并卡片 | ⬜ |
| **⑤ 次要页与弹窗** | 设置抽屉：分段控件/Switch/滑块统一，删快捷键说明 | ⬜ |
| | 确认弹窗：标题具体对象、按钮「删除/确认」语义、右对齐主按钮在右 | ⬜ |
| | 导入/导出备份弹窗：pending 态 + 错误提示在输入框下方 | ⬜ |
| | 回到顶部按钮、Toast 位置 | ⬜ |
| **⑥ 边角状态** | 空状态（「现在还没有 XX」+ 主操作） | ⬜ |
| | 骨架屏（`--bg-hover` 1.2s opacity 脉冲） | ⬜ |
| | 错误态、无结果态、disabled 态（`--bg-side`） | ⬜ |
| | 空值统一 `—`，排查 `null/undefined/NaN/Invalid Date` | ⬜ |
| | `prefers-reduced-motion` 完整支持 | ⬜ |
| | 清理 `!important`（12 处）与内联 style 魔法值 | ⬜ |
| **⑦ 验收** | build/语法检查通过 | ⬜ |
| | 全路由《页面验收台账》（1440/768/390 截图 + 控制台 0 error + 0 404） | ⬜ |
| | 视觉自检（圆角/字重/过渡/黑名单/共线） | ⬜ |
| | 手感实测（连点 5 次、纯键盘、慢网、排雷） | ⬜ |

### 3.5 功能入口零丢失对照（改造前后）

| 功能入口 | 改前位置 | 改后位置 | 可见性 |
|---|---|---|---|
| 目录开合 | 侧栏「收起」/ 工具栏「目录」 | 顶栏「☰ 目录」 | 首屏 ✅ |
| 搜索文章 | 侧栏搜索框 | 侧栏搜索框（不变） | 首屏 ✅ |
| 筛选（全部/未复习/重点/有错题） | 侧栏 chip | 侧栏 chip（不变） | 首屏 ✅ |
| 紧凑目录 | 侧栏 chip | 侧栏 chip 末尾（修溢出） | 首屏 ✅ |
| 模式切换（文章/背诵） | 侧栏分段控件 | 侧栏分段控件（不变） | 首屏 ✅ |
| 上一篇/下一篇 | 工具栏 + 页脚 | 页脚 + 顶栏「⋯」 | 页脚 ✅ |
| 原文/练习 | 工具栏 tab | 正文锚点 + 页脚「跳到练习」 | 正文内 ✅ |
| 字号 A−/A+ | 工具栏 | Aa 抽屉（保留快捷键 `+`/`-`） | 抽屉 ⚠️ 需确认 |
| 主题切换 | 工具栏月亮图标 | Aa 抽屉（保留快捷键 `T`） | 抽屉 ⚠️ 需确认 |
| 阅读设置 | 工具栏 Aa | 顶栏 Aa | 首屏 ✅ |
| 标为重点 | 正文下方按钮 | 正文下方按钮（不变） | 首屏 ✅ |
| 复习 +1 | 正文下方按钮 | 正文下方按钮（不变） | 首屏 ✅ |
| 全屏阅读 | 抽屉内按钮 | 顶栏「⋯」+ 快捷键 | 菜单 ⚠️ 需确认 |
| 导出/导入备份 | 抽屉底部 | Aa 抽屉「备份」区 | 抽屉 ✅ |
| 重置字号版式 | 抽屉 | Aa 抽屉（不变） | 抽屉 ✅ |
| 段落编号开关 | 抽屉按钮 | 抽屉 Switch | 抽屉 ✅ |
| 朗读/语速 | 背诵页工具钮 | 顶栏工具行 | 首屏 ✅ |
| 遮挡/译文笔记/复制 | 背诵页工具钮 | 顶栏工具行 / 「⋯」 | 首屏 ✅ |
| 范围/顺序选择 | 背诵页 chip 行 | 工具行分段控件 | 首屏 ✅ |
| 三档自评 | 背诵页底部 | 句子卡内（不变位置） | 首屏 ✅ |
| 上一句/下一句 | 背诵页底部 | 句子卡页脚 | 首屏 ✅ |
| 背诵设置（方式/自动下一句/语速） | 背诵首页设置卡 | 侧栏「背诵设置」抽屉 | 抽屉 ⚠️ 需确认 |
| 回到顶部 | 右下按钮 | 右下按钮（不变） | ✅ |
| 快捷键（`/` `+` `-` `T` `Esc` `空格` `1/2/3` `←/→` `R`） | 全局 | **全部保留**，仅把说明文字移入浮层 | ✅ |

**11 个快捷键全部保留**，不新造快捷键，不劫持输入框内按键。

---

## 4. 遗留项决策（用户已确认：全部按推荐执行）

| # | 议题 | **决策** | 落地方式 |
|---|---|---|---|
| Q1 | 字号 A−/A+ 与主题切换位置 | ✅ **移入 Aa 抽屉** | 工具栏 12 控件 → 4 组；快捷键 `+` `-` `T` 保留 |
| Q2 | 阅读页目录默认收起 | ✅ **默认收起** | `data-panel` 默认 `closed`，主区占满；用户手动开合状态仍记忆 |
| Q3 | 背诵评级配色 | ✅ **去蓝**：生疏=警告橙、熟练=中性灰、背熟=成功绿 | 删除 `--r-mid:#2F607E`，统一走语义色 token |
| Q4 | 「重点篇目」标记 | ✅ **改为 4px 主色圆点** | 删除 `font-weight:800` + `-webkit-text-stroke` + 红色 |
| Q5 | `data-page-node-id` 属性与 `<!--pnid:-->` 注释 | ✅ **清理** | 非 `data-testid`/`data-test`，不影响 E2E |
| Q6 | 全屏阅读入口 | ✅ **移入顶栏「⋯」** | 低频操作入菜单 |

---

## 5. 执行计划（确认后启动）

严格按 6 阶段推进，每阶段：语法检查 → 更新本文件勾选 → 单独 commit。

```
① tokens 与组件库主题覆盖          → commit: refactor(ui): 建立 Claude 暖纸 design tokens
② 基础组件变体                    → commit: refactor(ui): 统一按钮/输入/分段/开关/图标变体
③ 全局骨架/导航/页头              → commit: refactor(ui): 统一侧栏 248px 与顶栏 56px 骨架
④ 核心高频页面（目录/阅读/练习/背诵）→ commit: refactor(ui): 重构目录、阅读、练习与背诵页面布局
⑤ 次要页面、表单与弹窗            → commit: refactor(ui): 重做设置抽屉、弹窗与 Toast
⑥ 空/错/加载等边角状态            → commit: refactor(ui): 补齐空态、骨架屏与错误态
⑦ 全量实测验收与交付              → commit: test(ui): 全路由验收台账与手感实测
```

**安全承诺**：不 `git reset --hard`、不 `git push --force`、未经你明确要求不推远端；本地测试不写生产数据；业务数据（`ESSAYS`/`RECITE_GROUPS`/23 个 localStorage 键/4 条 hash 路由/11 个快捷键）零改动。

---

## 6. 留档位置

| 内容 | 路径 |
|---|---|
| 官网取证原始报告 | `/root/.codebuddy/artifact/.../probe/probe-report.json`、`probe3-report.json` |
| 官网取证截图 | `/root/.codebuddy/artifact/.../probe/*.png`（含暗色） |
| before 截图（26 张） | `/root/.codebuddy/artifact/.../before/before-*-{1440,768,390}.png` |
| before 控制台/资源日志 | `/root/.codebuddy/artifact/.../before/before-log.json`（全部 0 error、0 404） |
| 本地预览 | `http://127.0.0.1:8765/index.html` |
