# LessonMate（学员排课系统）— 项目说明

> 本文件供 AI 编程助手（Claude Code / Codex / Cursor / Hermes 等）快速了解本项目。改代码前请先读完。

## 项目概览

- **产品名**：LessonMate（品牌名），一个机构学员排课工作台
- **架构**：纯前端（HTML + 原生 JS + Tailwind CDN），无后端服务器
- **主站**：`index.html`（电脑完整版）+ `mobile.html`（手机版）
- **线上**：https://lesson-mate.pages.dev （Cloudflare Pages，项目名 `lesson-mate`）
- **仓库**：GitHub `zerowind01/student-scheduler-web`

## 关键文件

| 文件 | 作用 |
|---|---|
| `index.html` | 电脑端主页面 |
| `mobile.html` | 手机端页面 |
| `js/app.js` | 电脑端逻辑 |
| `js/mobile.js` | 手机端逻辑（~2500行，单 IIFE） |
| `css/mobile-theme.css` | 手机端 Intercom 风格主题（渐变底/软陶卡/岛台导航） |
| `css/tokens.css` `css/styles.css` | 通用样式（尽量别动） |
| `design-preview/` | 设计稿（HTML+PNG），改 UI 前先看规范稿 |
| `LessonMate-项目优化方案.md` | 产品优化方案文档 |

## 数据层（⚠️ 最重要，键名/结构不能改）

- 存储：`localStorage` + Upstash 云同步（2秒轮询 + BroadcastChannel 跨标签同步 + URL 扫码同步）
- localStorage 键：
  - `edu_scheduler_students_v2` — 学员（课程内嵌 `st.courses[].name` / `remainingLessons` / `unitPrice`）
  - `edu_scheduler_schedules_v2` — 排课（`subject`，兼容 `courseName` 字段）
  - `edu_scheduler_teachers_v2` — 老师（`accessPin` 是**本地-only字段**，云同步用 `mergeTeachersKeepPin` 保护）
  - `edu_scheduler_debts_v2` — 欠课账（字段 `amount`）
  - `edu_scheduler_checkin_logs_v2` — 消课记录
  - `edu_teacher_session_v1` — 老师登录会话
  - `edu_scheduler_school_key` — 云同步键（默认 `school_demo_2026`）
- **欠课规则**：消课才扣课时；课时为负 = 欠课，`syncAllDebts()` 自动校准进欠课账（所有数据入口都要触发）
- **课时预警**：剩余 ≤2 节 = 待续费

## 权限模型

- 管理员：全部数据 + 教师管理 + 导出
- 老师视角：排课全量可见 + 全功能，**隔离仅财务 + 个人待办**；PIN 登录门（设置页可发PIN）；设置页 `msetIdentity` 可切身份
- 手机端底部导航 6 项：首页（默认）/ 课表 / 学员 / ＋ / 财务 / 设置

## UI 设计规范（Intercom 风格，已定稿勿随意改）

- 背景：奶油亮渐变 上 `#FDFBF8` → 下 `#F1EADE`
- 卡片：白色软陶质感（多层柔影，无细边框），圆角 18~24px
- 文字：炭黑 `#111` 主色，灰阶 `#626260` / `#9c9fa5`
- 状态色：粉 `#ff2067`=欠费、橙 `#fe4c02`=待续费、**Fin 橙 `#ff5600`=唯一主按钮色（仅课表页）**
- ⚠️ **禁止使用琥珀色（amber）**——唯一例外：学员头像调色板按人配色
- 底部导航：悬浮毛玻璃岛台 `.lm-island`（blur 26px、白 42% 半透明、高62、距边18）
- 手机首页顺序：本周课时 Hero → 统计四卡 → 今日课程 → **待补课（近 7 天请假未补）** → 续费跟进清单

## 部署

```bash
export CLOUDFLARE_API_TOKEN=<token>
npx wrangler pages deploy . --project-name lesson-mate --branch main --commit-dirty=true
```

- 部署完必须线上验证（curl 或浏览器）
- git push 走真 github.com（网络慢时重试 3~5 次）

## 开发注意事项

1. 改 `js/mobile.js` 后必须跑 `node --check js/mobile.js`
2. `mobile.js` 是单 IIFE，函数间作用域私有；跨作用域用 `window.__switchMobileView` 桥
3. 云同步会覆盖本地 localStorage（2秒轮询）——本地测试种子数据会被冲掉，注意时序
4. 渲染函数：`renderMobileHome` / `renderCalendar`（课表渲染门面，按 `calView` 分派到 `renderTimeline3` 或 `renderCalGrid`）/ `renderMobileStudents` / `renderMobileFinance`
5. 课表三档视图由**单一状态** `calView('day3'|'week'|'month')` 驱动，入口只有一个分段控件（`[data-calview]`）；旧的双入口 `calMode`+`calExpanded` 已移除，不要再加回来
6. 状态徽章（已消课/请假/正在上课/待消课/待上课）统一走 `buildStatusBadge(s, {isToday, interactive})`，判定口径在 `resolveStatusKey`，不要在别处重写一份
7. 弹窗用真按钮弹窗（`lm-sheet`），**不要用 `prompt()`**
8. 每次改完端到端验证真实用户操作路径，再部署
9. 周/月网格只有一份 DOM：`renderCalGrid` 永远渲染「选中日所在整月」，周档只是把 `#calGridWrap` 裁剪到一行（高度）+ 把 `#calGrid` 上移（位移）。**任何周↔月的视觉差异都必须由 `applyCalGridHeight(单一标量)` 推出**，不要在 calView 上分叉 DOM；跨月日期压暗也归 `#calGrid.is-month` 状态类管（周档那一行可能整行跨月）
10. 切档只有 `setCalView()` 一个入口（分段控件 / `#calGrabber` 手势滑条 / 键盘共用）；周↔月的高度动画由 GSAP 驱动（`animateCalGridHeight`），**不要**再往 `#calGridWrap` 上写 CSS `transition:max-height`（那条过渡无法跟手、也无法从中途接管）
11. `#calGrabber` 的拖动方向**固定为「下滑展开整月 / 上滑收起为周」**（`move` 里是 `h0 + dy`，`end` 里 `v > 0.5 → month`，键盘 `ArrowDown → month`）。滑条贴在日历底边，往下拉才跟着手指走；写成 `h0 - dy` 会变成「手指往下、滑条往上跑」的倒挂手感
12. 「老师进课表默认只看自己的课」由 `applyTeacherScopeDefault()` 负责，且**只能在渲染门面 `renderCalendar()` 里调用**（三档视图共用，写进 `renderTimeline3`/`renderCalGrid` 就只对那一档生效）。它每次老师会话只应用一次，之后用户手动改的筛选范围不被覆盖；`teacherLogout()` 负责把范围重置回 `all`，设置页「切换身份」进出都要调它，否则课表会卡在上一位老师的范围里
13. 底部弹层（`flex items-end` 的遮罩容器）**必须贴屏幕底部**：容器上**不要**加 `padding-bottom` 去给底部岛台留位置。岛台 `z-40` 本来就被弹层遮罩 `z-50` 盖住、点它也只会关弹层，留出高度只会让弹层悬空、把那条半透明灰带露在下面（看起来像块空隙）。内容与 home indicator 的间距由**弹层自身**的 `padding-bottom: calc(…rem + env(safe-area-inset-bottom))` 负责，这也是全站其它 `lm-sheet` 的做法
14. 动效分两套，**别混用同一个元素**：① 常驻 HTML、靠 `.hidden` 显隐的 `.modal-box` → CSS 过渡 + `@starting-style`（styles.css 第 7 节，带 `!important`，GSAP 写不进去）；② 运行时 `appendChild` 出来的浮层（课表操作菜单等，不挂 `.modal-box`）→ `uiAnim.sheetIn / sheetOut`（anim.js 第 5 节）驱动上滑进场 / 下滑退场。第 ② 类浮层**必须**有唯一的关闭出口（`closeActionMenu()`），不能各处零散 `menu.remove()` —— 直接摘节点就没有退场动画。遮罩要做成独立子节点 `[data-sheet-backdrop]`，否则一个节点同时挂"整块淡出"和"面板上滑"会互相牵制
15. 第 ② 类浮层的**动作要排在退场之后**：`closeActionMenu(() => 动作())`。同步执行会让紧跟着打开的弹窗和退场动画叠在一起；而依赖 FLIP / 高亮的动作（请假沉底等）在弹层还没走时执行，用户等于什么都没看见（被弹层挡着）。**能改数据后再关**的另说（消课三态要跑在按钮上，所以它是反过来：跑完才关）
16. **Tailwind 是预生成的静态样式（`css/tailwind.css`），不是 Play CDN。** 2026-10 换掉了 `cdn.tailwindcss.com`：它在页面里挂 `MutationObserver`，每次 DOM 变更都重新扫描/生成样式表，而本项目所有渲染都是 `innerHTML` 整块重建 —— 等于每渲染一次就付一次全量样式重算。实测（4x CPU 节流）冷态单个转场最长帧：周→月 143→18ms、点日期格（纯重渲染，无动画）108→18ms、容器切换 179→54ms。
    **改完任何 JS/HTML 里的 class 之后必须重新生成**：`tools\build-tailwind.cmd`（内部是 `npx -y tailwindcss@3.4.17 -c tailwind.config.js -i tools/tailwind-input.css -o css/tailwind.css --minify`），然后提升两个 HTML 里的 `?v=`。
    两条硬约束：① 两个 HTML 里的 `<link href="css/tailwind.css">` **必须留在 `</head>` 之前**（即排在所有自有样式之后）—— 旧 CDN 是把 `<style>` append 到 head 末尾的，工具类实际压过自有样式，挪到 head 前部会翻转层叠顺序；② **不要写 `text-${size}` 这类前缀拼接式 class**（扫描器扫不到，漏了就会掉样式），过渡属性也显式列出。
17. **退场补间不能用 `ease-in` 家族**（`power1.in / power2.in` …）：退出时用户盯的就是"第一帧有没有动"。实测面板高 420px / 退场 220ms：`power1.in` 前 70ms 只走 134px（32%），`power2.out` 走 225px（54%）—— 前者手感就是"先黏半拍再走"。`uiAnim.sheetOut` 现在用 `power2.out` + 0.20s（进场 0.34s，刻意非对称）。
18. **整站重渲染（`refreshMobileAll` 这类）不要和动画抢同一帧**：排在退场补间之后（`closeActionMenu(() => refresh)`），否则冷态下这块同步活儿能造出 100ms+ 长任务，正好砸在退场起步那几帧上。
19. **两端各有一份「共享原子类」，加新类要写两处。** 手机端引 `css/intercom-tokens.css`，电脑端**不引它**（引的是 `css/legacy-tokens.css`，两者都定义 `.lm-btn-ink` / `.lm-*` 同名类，是并行的两套）。往 `intercom-tokens.css` 加了 `.lm-btn-leave` / `.lm-sheet-del` 之后，电脑端会完全没有样式 —— 表现是「请假按钮没有底色、删除图标变成标题行里一个裸图标」，而且 `getBoundingClientRect()` 的尺寸断言**照样通过**（裸图标本来就很小）。写两端共用的原子类时，`legacy-tokens.css` 里必须再抄一份（沿用现有做法，两处都注明来源）。
20. **弹层里的动作按「可逆性」分配视觉重量**：不可逆的删除不许占一条满宽按钮（会和请假抢重量、也容易被扫读成主操作），收成右上角 40px 角标 `.lm-sheet-del`；标题块用 `.lm-sheet-head`（`padding-right:52px`）给角标让位，否则长学员名会钻到图标底下。请假用 `.lm-btn-leave`（暖黄 `#FEF3C7`/`#7C4A03`，口径「请假=黄」），别再用玫红 —— 玫红是删除的色，两者同色会让人以为点错就没了。
21. **补课链路（F11）只落三个字段，不新增集合。** `needMakeup`（源请假课是否要补）、`makeupOfId`（补课课次 → 源请假课）、`madeUpById`（源请假课 → 核销它的补课课次）。不加集合就绕开了「7 处 × 2 文件」那套高风险改动。**不是每次请假都要补** —— 请假时必须让用户二选一（`[data-ask]` 两步交互，两张面板同一容器内切内容，不新开浮层），**不许给默认值**：漏选等于直接错在账上。`needMakeup` 缺省 `false`，历史请假数据不能凭空冒出一堆待补。
22. **补课链路的双向标记由 `syncMakeupLink(sch)` 一处反推**，不变量：`madeUpById` 只在「源课仍是请假」且「补课课次已消课」时存在。于是「撤销消课 / 请假被还原 / 补课被删/改请假」都能自动把课退回待补，不用到处写 if。新增状态变更（消课、还原、请假、删除）**必须调它**（删除走 `cleanupMakeupLinks(id)`）。两端各有一份，语义必须一致。
23. **请假子态统一走 `resolveStatusKey`**：`leavePend`（待补，暖黄）/ `leaveDone`（已补，灰米）/ `leave`（不补，玫红）。电脑端没有这个函数，用同一组 `isPendingMakeup` / `isMakeupDone` 判定，别再各写一份。
24. **排补课预填源课时间必须 `snapTo5Min()`**：排课表单的时间框是 `step="300"`，而历史/导入数据的分钟位未必是 5 的倍数 —— 那种值填进去会让 **原生校验静默拦下提交**（用户点保存毫无反应，也看不出哪个字段有问题）。测试里特意留了一个非 5 分钟整的种子来钉住这条。
25. **待补池的回溯窗口是「含今天在内的最近 7 天」**，取数走两端的 `pendingMakeupList(scopeFn)`（`MAKEUP_WINDOW_DAYS = 7`），**禁止在渲染里另写过滤**。口径：只列「请假 + `needMakeup` + 未核销」——补完 / 当初选不补 / 超窗 都不出现，**清单空则整块不渲染**（不留空标题占位）。排序**按日期升序**（拖最久的排最前，先补最容易烂的那节）。今日行上的「排补课」只管今天，这块才是整周的口子；入口统一走 `openMakeupFor(schId)`（预填学员/时间，**日期取今天** —— 补课排的是接下来要上的课，不是回到请假那天去补）。手机端渲染在 `renderMobileHome`（`#mobileHomeMakeup`），电脑端在 `renderDashboard`（`#dashMakeupCard`，空则整卡 `hidden`）。注意今天请的假会同时出现在「今日课程」和这里：这是刻意的 —— 计数要是把今天排除掉，「还欠几节」就报不准了。
26. **「与上月对比」的环比徽章口径锁死为「本月累计 vs 上月整月合计」**，取数走两端的 `prevMonthLogs()`（跨年由 `Date` 自动回退），渲染走两端的 `momBadge(cur, prev, unit, fmt, big)`（`js/app.js` 与 `js/mobile.js` **各一份同语义副本，改口径必须两边一起改**）。三条硬约束：① **上月为 0 时不出徽章** —— 除零算出的「+∞%」是假数据；② 只给能由消课流水直接推出的两项（**本月课消 / 消课价值**），「待消存量 / 欠课学员」没有历史快照（充值不进流水、欠课账只存当前值），硬算会出假数；③ 徽章是卡片标题行**右上方**（label 左、徽章右，靠 `margin-left:auto` 顶开，**不要**为了它去引新 tailwind 类 —— `css/tailwind.css` 是预生成的）。样式类 `.lm-mom / .is-up / .is-down / .is-flat / .is-lg` 在 `css/legacy-tokens.css` 和 `css/intercom-tokens.css` **各一份**（并行的两套，见第 19 条）。颜色只用绿（升）/玫红（降）/暖灰（持平），不碰琥珀色。悬停 `title` 带两侧绝对值，口径可核对。三处 UI 都挂了徽章：财务页 4 卡（桌面 `renderPageFinance` / 手机 `renderMobileFinance`）+ 待排课抽屉的「本月经营」小卡（桌面 `updateFinancePanel`，见第 27 条）。
27. **桌面端「待排课学生」抽屉（`#sidebarStudent`，含底部的「本月经营」`#financePanel`）入口已恢复。**
    唯一开关 `#btnBatchSchedule` 曾在 commit `fb1c3e3`（「课表去新建学员/批量排课」）被删掉，抽屉连同底部的财务面板一起变成点不到的代码；本轮回补了顶栏按钮（课表页可见，**月历视图下由 `setCalendarViewMode` 收起**，避免抽屉压住月历）。`expandSidebar()` / `collapseSidebar()` 与事件绑定一直都在，恢复只需给按钮一个 id。
    **回补时暴露了两处被「入口缺失」掩盖已久的问题，都已修**：
    ① **筛选行被挤成竖排**：抽屉只有 288px 宽，4 个筛选按钮 + 两个下拉挤一行时按钮文字会逐字换行。改成「按钮一行（`flex-wrap` + `whitespace-nowrap`）+ 两个下拉一行（`flex-1`）」。
    ② **选中态从来没生效过**：`.filter-student-btn.active` 只定义在 `css/desktop-theme.css` 里，而**那个文件没有被任何 HTML 引用**（历史遗留，见第 19 条附近），JS 又只切 `.active` / `.lm-t2`，于是按钮的深色底一直靠 HTML 上硬编码的 `bg-[#111111] text-white` 装样子 —— 点别的筛选项时旧按钮不脱色，出现「两个都像选中」。已把规则搬进 `css/legacy-tokens.css`（`!important` + 双类特异性压过 `.lm-t2` 的 `!important`），HTML 上的硬编码底色删掉，**选中态由 `.active` 独家驱动**。
    另注：这处的「预警(≤2)」筛选**故意包含欠课**（负课时 ≤2 也算命中）—— 它是**待排课筛选**，欠课的人更该排课；与财务页「续费预警」口径不同是刻意的，别顺手统一（`tmp/renewal-check.mjs` 的 O6 用固定值 5 人钉住了这点）。
28. **退款（F12）复用 `checkInLogs` 记账，不新建集合。** 记法靠三个字段表达，这是本轮最关键的取舍：
    ① `deductedLessons = 0` —— 退的是「没上过的课」，**不该动「本月课消节数」**；
    ② `paymentAmount = -金额` —— 「课消价值 / 收入 / 环比徽章 / 明细 / 导出」全部**自动被扣减**；
    ③ `type = 'refund'` —— 与消课流水区分（**老数据没有该字段，读取处一律按消课处理**，判定统一走 `isRefundLog(l)`）。
    这样撤销快照（`pushUndo` 已含 `checkInLogs`）、云同步、跨标签同步、`refreshView` 都是现成路径，
    完全绕开了「7 处 × 2 文件」那套高风险改动。**别为了「台账更干净」再去拆一个 refunds 集合。**
    口径（用户当场拍板）：**支持部分退款**（按课时退，金额默认 = 节数 × 单价、可手改）；**从收入里扣减**（不另立指标）；
    入口在**学员详情**（桌面 `openStudentDetail` 的 `#detailRefundBtn` / 手机 `openMobileStudentDetail` 的 `#mDetailRefundBtn`），
    **不建第二个入口**。校验：退款节数 ≥ 1 且 ≤ 该包剩余课时，余额 ≤ 0（用光 / 欠课）直接拒绝 —— 退款只会让余额朝 0 变小，
    永远造不出负余额，**所以不要调 `syncAllDebts()`**。金额显示统一用 `fmtMoney()`（负数写成 `-¥1400` 而不是 `¥-1400`）。
    两处必须记住的口径细节：**「本月课消」节数不变、「课消价值」变负是正常的**（退的钱可能超过本月已消的价值）；
    **老师视角不摊分退款**（一笔退款不对应某一节课，若走 `logRelatedToTeacher` 的兜底分支会被每个老师重复扣一次），
    「本月老师课时」排行里也要跳过退款行，否则会冒出一行「未指定老师」。学员详情里退款**单列一个「退款记录」区块**，
    并且要从「消课记录」里排除（退款不是消课，混着读会把节数看糊涂）。双端各一份 `isRefundLog / recordRefundLog /
    refundableCourses / executeRefund / fmtMoney`，**语义必须一致**。核对脚本 `tmp/refund-check.mjs`（43 项）。
29. **低课时续费预警（F1）三处共用一套口径。** 阈值全站唯一 `LOW_LESSON_THRESHOLD = 2`（侧边栏筛选那处见第 27 条的例外），
    取数走两端的 `lowLessonRows(studentsScope, courseOf)`（`js/app.js` 与 `js/mobile.js` **各一份同语义副本，改口径必须两边一起改**），
    **禁止在渲染里另写过滤**。三处 UI：财务页「续费预警」卡（桌面右栏 / 手机在 4 张 KPI 之后）+ 看板「课时预警」（`#dashLowList`）。三条硬约束：
    ① **只收余额落在 [0, 阈值] 的课程包** —— 欠课（负数）**不进预警**，它们归「欠课名单」；两处同时列同一个人会让老师以为要退钱。
       余 0 节仍要提醒，文案统一走 `lowLessonText()`（0 写「已用完」，不写「剩 0 节」）。
    ② **按课程包逐条判，不按学员聚合**：同一学员可以同时「竖琴 2 节进预警 + 长笛欠课进欠课名单」（这正是分开两块的理由）。
    ③ 排序：剩余节数升序（最该续费的排最前），同数按学员名。
    点一行 → **直通充值**并预选到该课程包：`openRechargeModal(student, presetCourseName)` / `openMobileRechargeModal(student, presetCourseName)`
    （**第二个入参是本轮新增的**，课程下拉预选该项并且单价随之带出）。手机端老师视角沿用既有的 `relStudents` + `myCoursesOf` 收窄；
    电脑端财务页历来不分老师视角，保持一致。
    核对脚本 `tmp/renewal-check.mjs`（50 项）—— 其中 **H3 直接拿手机端实测行集合与电脑端逐条比对**，跨端口径不一致会立刻报红。
30. **断言「颜色 / 位置」时的两个陷阱（实操踩过）：**
    ① **带 transition 的元素，改完 class 立刻读 `getComputedStyle` 拿到的是过渡起始值（旧色）**。`.filter-student-btn` 有 `transition: background-color .15s`，
        同一个任务里点完按钮马上读，`.active` 明明切对了、颜色断言却报「样式没生效」（本轮白查了一轮）。
        正确做法：`await waitForTimeout(>过渡时长)` 再读，或把「改 class」和「读颜色」拆成两次 evaluate。
        反面样板：**读 `.classList` 不受影响**（它不等过渡），所以「class 对 + 颜色不对」这个组合基本就是撞上过渡了。
    ② **flex 容器里 `innerText` 会在 flex item 之间插换行**，想截「一行」别用 `[^\n]*`（卡头 `续费预警` + 阈值 span 是 flex 兄弟，
       只截到「续费预警」）。先 `innerText.replace(/\s+/g,' ')` 压平再匹配。

31. **桌面月视图（`#monthViewWrap`）按 Google Calendar 形态实现：事件整行铺在格子里，不再只画小圆点。**
    渲染全在 `renderMonthView()`（`js/app.js`）+ `css/styles.css` 第 17 节（`.month-cell-num` / `.month-ev` / `.month-evs`）。
    用户当场定的三条：**保留右栏**（380px，含当日清单与「查看周课表 →」）/ **沿用自有暖色 tokens**（不照搬 Google 的蓝灰）/
    **事件全部显示，放不下由格子内部滚动**（不做「还有 N 项」，也不让格子被撑高）。
    几条硬口径，改动时别踩：
    - **网格自身不滚动**：`#monthViewGrid` 是 `overflow-hidden` + `auto-rows-fr` 铺满高度；每格 `flex flex-col` 且
      **必须有 `overflow-hidden`**（grid item 一旦 `overflow != visible`，自动最小尺寸归零，行高才不会被 8 节课顶开）。
      事件区 `.month-evs` 是 `flex-1 min-h-0 overflow-y-auto`。滚动条**默认隐形、悬停格子才浮出**（42 格各挂一条常驻滚动条太吵）。
    - **点事件行 → `openScheduleActionMenu(sch)`**（对齐 Google 点事件）；**点格子空白 → 切 `monthSelectedDate` + 右栏跟随**。
      两件事靠 `#monthViewGrid` 上**一次性的事件委托**区分（网格 innerHTML 每次渲染都重建，绑在格子上会随渲染丢掉）；
      先判 `closest('[data-month-sch]')` 再判 `closest('[data-month-day][data-in-month="1"]')`。**非本月格故意不带 `data-in-month`** → 点了不改右栏。
    - **日期数字不是固定宽度正圆**：`min-width: 26px` + `padding: 0 5px` + `white-space: nowrap`。写死 `width: 26px` 会把
      1 号的「10月1」（对齐 Google 的月份前缀）折成两行。
    - **今天 = 橙描边圈；选中 = 炭黑实心。默认进月视图时选中日就是今天** → 必须补 `.is-sel.is-today`（橙外圈）这一条，
      否则选中态的实心圆会把「今天是哪一格」整个吞掉（本轮就是这个组合翻车，靠断言抓出来的）。
    - 已消课整行灰化（`.is-done`）；请假是**玫红 + 删除线 + 空心圆点**（`.is-leave`），对齐 Google 的「已谢绝」事件。
    - 窄列（1280 下约 108px/列）事件标题会截断成「19:30 钢琴 …」——这是「保右栏」的既定代价，不是 bug。
    核对脚本 `tmp/month-gcal-check.mjs`（78 项，宽屏 1600 + 窄屏 1280 各一遍），出图 `tmp/month-gcal-shots.mjs`。

32. **「点击后大块区域瞬换」要有一条空间线索，但只给每天/每屏看几次的地方加。**
    2026-10-14 用 `find-animation-opportunities` 技能扫了一遍双端，结论是**动效已经接近刚好，缺的是「桥」而不是数量**。
    落地四项，规则如下：
    - **月视图「选中日清单」进场**：桌面 `renderMonthDayList(..., animate)`、手机 `renderCalGrid()` 末尾调
      `uiAnim.listIn(el)`（`js/anim.js` 第 4.5 节，淡入 + 上浮 6px，0.18s `power2.out`，`clearProps` 收尾）。
      **只有用户主动换一天才播**：桌面由 `renderMonthView({ dayListIn: true })` 传入，调用点是「点格子 / 翻月 / 回今天」；
      **进入月视图本身不播**（那里已有 `viewIn(monthWrap)`，会重复）。
      手机端**拖动中（`calDrag`）绝对不播** —— 那一刻整页在跟手改高度，再插一个补间会互相抢。
      容器是常驻节点，所以 `listIn` 内部先 `killTweensOf` 再起新的（连点格子必须能被打断重放）。
    - **桌面「待排课学生」抽屉**（`#sidebarStudent` + `#batchSidebarBackdrop`，`css/styles.css` 第 18 节）：
      从左侧滑入 / 原路滑出。`display:none` 无法过渡，所以退场是「先加 `.lm-drawer-closing` 播动画 → 延迟 200ms 摘 `.hidden`」。
      **两个必须保留的硬保证**：① 定时器一定会跑完（transitionend 不来也照摘，否则遮罩会卡住界面）；
      ② `cancelDrawerHide()` 要能被重开取消。**`#btnBatchSchedule` 的判据看「最终会不会是开着」，不是「此刻有没有 `.hidden`」** ——
      退场途中节点还没带 `.hidden`，按 hidden 判会再走一次 collapse，而 collapse 在退场中会直接 return，
      症状就是「点了没反应、然后自己关掉」（本轮真实翻车，靠脚本里的「退场途中重开」用例抓出来的）。
      例外：**拖拽开始时的自动收起仍走直接切类**（`dragstart` 里那处）—— 拖拽要的是遮罩立刻消失，不该等退场动画。
    - **按压反馈**：`.month-ev:active`（月视图事件行）与 `.lm-card:active`（手机端学员/日程卡）加 `transform: scale(0.97~0.98)`，
      `transition` 里**显式列出 `transform`**（禁 `transition: all`）。**不要给 `.schedule-event-card` 加 `:active` 缩放** ——
      它被 `animateCardsStagger` 用 `clearProps:'opacity,transform'` 管着，两者会争同一个属性（会静默失效）。
      另：`.lm-tile` 只在**未被任何 HTML 引用的** `css/desktop-theme.css` 里，是死代码，别去改它。
    - **「点击排课」浮动指示条**（`#mobileTapScheduleBanner`，**在 `index.html` 里、不在 mobile.html**）：
      **原先挂 Tailwind `animate-bounce`（整条横幅持续弹）**，属 `anim.js` 文件头明令禁止的「循环动画」，已删除，
      改为 `.lm-tap-banner` 的 `opacity + translateY` 进出场（`css/styles.css` 第 19 节）。
      **它靠 `left:50%` + `translateX(-50%)` 居中 —— 动 `transform` 就必须把 `-50%` 一起带上**，
      所以居中从 Tailwind 的 `-translate-x-1/2` 搬进了这个类（漏掉会跳到屏幕左侧）。
      退场同抽屉：先加 `.lm-tap-banner-out`，延迟 180ms 再摘 `.hidden`；**重开前必须先 `clearTimeout`**，
      否则挂起的定时器会把刚显示的横幅又藏掉。点上的 `animate-ping`（呼吸点）**保留**，它是「进行中」的状态指示。
    - **reduced-motion**：`css/tokens.css` 的全局兜底会把 `transition-duration` 压到 0.01ms，但**位移要单独去掉**（位移才是眩晕来源），
      上面两个组件都在第 18/19 节的 `@media (prefers-reduced-motion: reduce)` 里改成「只留 120ms 淡入」。
      **注意 `translateX(-50%)` 是布局不是动效，RM 下也必须保留**（指示条那条已按此处理）。
    - **明确不做**：底部 tab / 侧边栏切页整页淡入（高频 + 撞最重的重渲染帧，代码里早有注释，别翻案）；
      学员列表 stagger（搜索框即搜即渲，每敲一个字会重播一遍）；看板/财务数字与柱状图的进场（**用户在读的功能性数据**，
      且云同步 2s 轮询会反复打断重播）；`.lm-tile`/`.nav-page-btn` 之类死代码或纯导航元素的按压。
    - 核对脚本 `tmp/motion-gaps-check.mjs`（39 项：机制 / 终态 / 真实路径接线 / 连点稳定 / RM 降级），出图 `tmp/motion-shots.mjs`。
      **踩坑**：`file://` 下 `document.styleSheets[].cssRules` 全部读不到（CORS）→ 断言「规则是否存在」只能查 CSS **源文本**；
      **`display:none` 的元素 `getComputedStyle().transform` 恒为 `none`**，测位移前必须先让它可见；
      **元素在 0×0 容器里时 transform 也恒为 `none`**（构造成「没切到课表页就点月视图」会误判成「过渡没生效」）。

33. **电脑端财务页支持「按老师查看」（2026-10-16）。** 需求原话：「除了全校的财务信息，也要能分别看每个老师单独的」。
    - **状态是 `financeTeacherFilter`（`'all'` 或 teacherId），故意不复用课表页的 `selectedTeacherFilter`**：
      顶栏那个选择器只在课表页可见（`switchPage` 里 `mainTopbar` 加 `header-hide-desktop` 的条件是 `page !== 'schedule'`），
      若共用，用户在课表页筛了某老师、切到财务页会看到数字变了却找不到原因（选择器根本不在屏幕上）。
    - **取数三件套**：`teacherRelatedStudent(st, teacherId)` / `teacherRelatedCourse(st, courseName, teacherId)` /
      `teacherRelatedLog(log, teacherId)`，与手机端 `js/mobile.js` 的 `studentRelatedToTeacher` / `courseRelatedToTeacher` /
      `logRelatedToTeacher` **同语义**（那边靠 `teacherSession` 登录态，这边靠参数）。**改判定逻辑必须两边一起改**，
      核对脚本 `tmp/finance-teacher-check.mjs` 的 I 段会拿手机端老师登录态的实测行集合与电脑端逐条比对。
    - **切到某老师后「全部指标」都收窄**（用户拍的板）：4 张 KPI（本月课消 / 课消价值 / 待消存量 / 欠课学员）+
      本月收入明细 + 续费预警 + 欠课名单 + 课时存量价值 + **环比徽章**。少收窄任何一个都会出现「这个数到底是谁的」。
    - **退款不摊分到老师**（与手机端一致）：一笔退款不对应某一节课，`scheduleId=''` 会让 `teacherRelatedLog` 的兜底分支
      （`!sch` → true）对**每个**老师都返回 true → 一笔退款被重复扣。故老师视角先 `!isRefundLog(l)` 过滤，
      于是 `monthRefund` 在老师视角下天然为 0、表头的「已退 ¥N」也不会出现。
    - **课程包归属只看排课**（照抄手机端）：`teacherRelatedCourse` 查的是 `schedules` 里该老师（主讲或助教）上过/将上的课，
      **不看 `st.teacherIds`**。所以「被 `teacherIds` 关联但零排课」的学员会算进 `relStudents`（人在名单里）却一个课程包都不归该老师
      → 待消存量计 0。这是既有语义，别顺手"修"成看 teacherIds，否则两端立刻不一致。
    - **同一学员可拆给两位老师**：孙八的竖琴（排课给 t1）算 t1、长笛（排课给 t2）算 t2 → t1 视角只看到竖琴那 2 节，
      长笛的欠课也不进 t1 的欠课名单。核对脚本 B16/B17 用「孙八出现但『长笛』一个字都不该露」钉住这点。
    - **老师被删除 → 静默回退全校**：`vSel.value = tId` 落空时（下拉里没这个 option）把状态重置成 `'all'` 并重设 value，
      **不重渲染**（避免递归）。
    - 核对脚本 `tmp/finance-teacher-check.mjs`（60 项：全校 14 / t1 17+1 / t2 11 / 视角隔离 5 / 窄屏与零老师 4 / 跨端 7），
      出图 `tmp/finance-teacher-shots.mjs` → `tmp/fin-f1-all / f2-t1 / f3-t2-narrow.png`。
    - **两个测试坑（踩过）**：
      ① **`page.addInitScript(fn)` 会把函数序列化后丢进浏览器执行 —— 函数体里引用的外部常量在那边根本不存在**，
         静默抛 `ReferenceError`，而**函数里排在前面的字面量 `setItem` 已经成功写入了**。
         症状极迷惑：`students` / `teachers` / `debts` 都生效，只有引用了 `T1` / `MONTH` 的 `schedules` / `checkin_logs` 是空的
         → 现象是「全校视角课消/明细全是 0，但待消存量和欠课人数正常」。
         **fixture 必须完全自包含**（日期在函数内部自算），或走 `addInitScript(fn, arg)` 传参。
      ② **环比徽章排在数值前面**（「本月课消 ▲ 300% 4.0 节」）→ 断言别取「第一个数字」（会抠到百分比）。按单位匹配 `/\d+\.\d 节/`。

34. **桌面看板「今日时间轴」的欠课标签按「这一行的科目」判，不是学员级（2026-10-16 修）。**
    - **症状**（用户报的）：「一位学生排了钢琴课显示欠费，但当前的钢琴课程没有欠费，欠费的是她声乐课程。」
    - **原因**：`renderDashboard` 里那行 `debtTag` 只判 `debts.find(d => d.studentId === student.id && d.amount > 0)`，
      **完全没比对科目** → 学员只要有**任一**科目欠费，她当天**所有**课的行都挂「欠课」。
      而 `debts` 本来就是 `(studentId × courseName)` 维度的账（见第 5 条 / `syncDebtForCourse`），
      查询漏掉 `courseName` 这一半条件，等于把账降级成了学员级。
    - **修法**：新增 `scheduleDebt(sch, student)` —— 科目名**优先取排课指向的课程包名**（`sch.courseId` → `student.courses` 里的 `name`），
      **回退** `sch.subject`（老排课可能没有 `courseId`）。标签 hover 的 `title` 写明「〈课程包〉 欠课 N 节」，
      免得只看到「欠课」两个字还得去猜是谁欠、欠的哪一科。
    - **哪些地方该科目级、哪些该学员级**（改之前先想清楚渲染的是「一节课」还是「一个人」）：
      - **科目级**（按节课渲染）：看板今日时间轴。此外周课表课卡、月视图事件、手机端今日课程行**本来就没有**这个标签。
      - **学员级**（按人渲染，本轮**刻意保留**）：学员卡片 / 财务页「欠课名单」/ 课程操作菜单的
        「⚠ 该学员有欠课：声乐 3节」—— 最后这个虽然是「节课」的弹层，但它**列了科目名**，不误导，
        而且老师点开某节课时知道「她还有别的科目欠着」是有用信息。
    - **两端差异是「有无该功能」不是「口径不一致」**：手机端 `renderTodayRow` 从来没挂过欠课标签，
      所以别为了「两端一致」往手机端补一个（会挤爆那行）。核对脚本 F2 钉住了这点。
    - 核对脚本 `tmp/debt-tag-check.mjs`（21 项：用户场景 / 同行同人对照 / 两科都欠 / 请假与已消课 / courseId 回退 /
      学员级视图未被误改 / 手机端无此标签），出图 `tmp/debt-tag-shots.mjs` → `tmp/debt-tag-d1-dash / d2-today.png`。
    - **一个测试选择器的坑**：`#studentListContainer` 是**课表页那个「待排课学生」抽屉**的容器；
      学员管理页的列表是 `#pageStudentsList`，且卡片类名是 `lm-stat-card` + `data-student-page-id`（**不是** `.student-card`）。
      两个别搞混（本轮断言先踩了一次）。

35. **手机端三档日历的翻页步长：只有「周」档是按天，别再改回按周**（2026-10-16 修复回归）
    - 三档共用同一条 `#mobileDateBar`（翻页按钮 + `#mobileDateText`）和 `shiftCalPage(dir)`：
      **3日档 ±3 天**（`mobileStartDate` 整窗平移，走 `setupCalendarSwipe` 里的 `dir * 3`）/
      **周档 ±1 天**（`calSelected` 按天步进）/ **月档 ±1 月**（保持"选中日序号"）。
    - **为什么周档是按天而不是按周**：周档渲染的其实是**整月网格**（`#calGrid` 从 `getMonday(月初)` 到月末），
      只是靠「裁剪到一行 + 上移」露出选中周。所以它的操作对象是**唯一的选中日游标**，
      手势语义就是「换选中的那一天」；跨周时网格自己上移一行，用户看到的是"一格一格挪"。
      月档才是真正的"翻页"（整月换），也才该整月跳。
    - **⚠️ 回归史（这是第三次被改坏的风险点）**：
      `66d87a4` 专门做过「week-calendar swipe now steps one day (was a full week)」；
      之后 `f7ed5ce`（三档视图整合）把 `shiftCalPage` 的周档分支写回 `addDays(sel, dir * 7)`，
      **没有任何测试报红**，直到用户报「又变成上下周了」。改这段前先看 `shiftCalPage` 上方那段注释。
    - **按钮文案必须与真实步长一致**，唯一写入点是 `syncCalViewChrome()`：
      周档「前一天 / 后一天」、3日档「前3天 / 后3天」、月档「前月 / 后月」。
      按钮与手势**共用** `shiftCalPage`，所以改了步长就必须改文案 ——
      写着「前周」却只跳一天，比手势本身更让人费解。`mobile.html` 里的静态文案也要同步（首屏不闪）。
    - 手势判定（`setupCalSwipe`，绑 `#viewCalweek`）：`|dx| > 48px` 且 `|dx| > |dy| * 1.2` 且耗时 `< 900ms`，
      move 阶段以 `|dx| > 14 && |dx| > |dy|` 锁定横向。别顺手放宽阈值 —— 按天步进本来就更"敏感"，
      放宽后会跟纵向滚动抢手势。
    - 跨周的断言**不要写「首行日期变了」**：跨周但没跨月时，网格范围仍是同一个整月，
      首行永远是那月的第一个周一（`firstRowDate` 不该变）。要断言的是
      **「选中格在网格里的布局位移 + 网格 transform 位移 ≈ 0」**（= 选中格在屏幕上纹丝不动），
      以及反向滑同样次数能精确回位（按天步进不能有累积漂移）。
    - 核对脚本 `tmp/cal-swipe-day-check.mjs`（38 项：A 初始态 / B 按天步进与按钮同口径 / C 跨周网格跟随与可逆性 /
      D 月档仍翻月 / E 3日档仍跳 3 天 / F 短距·纵向·慢速守卫 / G 点格子）。
      **护栏自检法**：把 `addDays(sel, dir)` 临时改回 `dir * 7` 再跑，应看到 B1~B7 + C1/C3/C4 报红；
      这 9 条就是用户在真机上遇到的现象，改完一定复查它们还绿着。
      出图 `tmp/cal-swipe-day-shots.mjs` → `tmp/swipe-day-1today / 2next / 3nextweek.png`。

36. **新建排课必须显式写 `status`，否则 ICS 日历订阅会整条漏掉**（2026-10-17 修）
    - **症状**：界面上明明有这节课，但手机日历订阅（ICS）里没有；老课都在，**偏偏新排的没有**。
    - **根因链**：
      1. `makeSchedule()`（`js/app.js` + `js/mobile.js` 各一份）构造排课对象时**没写 `status` 字段**；
      2. `saveData()` → `pushToCloudSync()` 是 `JSON.stringify(schedules)` **原样推送**，不做任何补全；
      3. 于是云端那条记录**压根没有 `status` 这个键**；
      4. `functions/api/ics.js` 用的是**白名单**判断 `if (s.status !== 'scheduled' && s.status !== 'completed') return;`
         → `undefined` 不等于任何一项 → 整条被跳过。
    - **为什么界面看不出问题**：`normalizeSchedule()`（`if (!sch.status) sch.status = 'scheduled'`）只挂在
      **加载 / 云端同步 / 导入**这几条入口上（`js/app.js` 的 134/1385/647/740/776 行）。
      新建的对象**不经过它**直接 push 进数组，而界面渲染按「非完成、非请假」处理，恰好表现正常。
      一刷新页面 → 加载时 normalize → 内存对象补上 `status` → 下次保存才会推回去。
      **所以这个 bug 有"自愈"的假象：刷新一下就好了，很难复现**。
    - **修法（三处，缺一不可）**：
      1. 两个 `makeSchedule` 都显式加 `status: SCHEDULE_STATUS.SCHEDULED`（治本）；
      2. 数据导入（`importScheduleData` 的 overwrite / merge 两条分支）都要 `.map(normalizeSchedule)`；
      3. `functions/api/ics.js` 改成 `const st = s.status || 'scheduled';`（**兜底**）——
         这一步是**必须**的：已经推到云端的那批缺 `status` 记录不会自己变好（除非用户刷新页面再保存一次）。
         兜底口径与前端 `normalizeSchedule` 完全一致，不会误收请假/取消。
    - **改 `ics.js` 的判断时记住它是白名单**：`completed` 分支也要用同一个 `st`（`const completed = st === 'completed'`）。
    - **运维提醒**：`functions/api/ics.js` 是 Cloudflare Pages Function，**必须重新 deploy 才生效**（不是改静态文件就行）。
    - 核对脚本 `tmp/ics-check.mjs`（35 项，用假 Upstash 真跑 `onRequest`，不依赖网络/真实同步码）：
      A 缺 status 必须进日历（用户场景）/ B 状态白名单与完成课透明化 / C 老师三字段匹配 / D 时间窗与跨天 /
      E ICS 结构（UID/DTSTAMP/折行 ≤75 字节/CRLF）/ F 参数校验与 `no-store` / G 按老师姓名订阅。
      **护栏自检法**：把兜底改回 `const st = s.status;` 再跑，应看到 A2/A3/A4 报红、事件清单里少掉那条课。
    - **写 ICS 断言的两个坑**：① 别用 `BEGIN:VEVENT[\s\S]*?VALARM` 判"某节课有没有提醒"，
      非贪婪会越过 `END:VEVENT` 抓到**后面**那节课的 VALARM（本轮先踩了这个，伪造出一个"失败"）；
      ② `DTEND` 是 **UTC**，跨天课别拿本地日期算（23:30 CST + 60min = 次日 00:30 CST = **当日** 16:30Z）。

37. **一节课永远 = 1 节，计费不按时长折算**（2026-10-17 修，Jackson 定的口径）
    - **症状**：财务页「本月课消」节数和「课消价值」偏大；90 分钟的课在流水里是 `deductedLessons = 2`、
      金额 = 2 × 单价、课程包余额多扣 1 节。
    - **根因**：`getLessonCost()` 按时长折算，而且**两端基准还不一样**：
      `js/app.js` = `Math.max(1, Math.round(durationMinutes / 60))`，`js/mobile.js` = `Math.max(1, Math.round(durationMinutes / 45))`
      → 90 分钟的课两边都 = 2 节；一台电脑上一节 60 分钟课 = 1 节，同一节课在手机上再算一遍可能又是别的数。
    - **口径**：**与 durationMinutes 完全无关**。时长只影响课表排版、冲突检测、ICS 的 DTEND。
      这条是**用户明确要求**的（"不管我设置的课程是多长，就是算一节课的钱"）。
    - **改法**：`getLessonCost()` 恒 `return 1`（两端各一份，**保留函数和入参签名**——
      将来若要支持「一节课记 N 节」只需改这一处，别在各处写死 1）。
    - **历史账目一起回正**：新增 `migrateLessonUnits()`（两端同语义），在 `loadData()` /
      `pullFromCloudSync()` / `checkUrlSyncData()` 里各调一次，且**必须在 `syncAllDebts()` 之前**
      （欠课账是按 `remainingLessons` 反推的，先改余额再对账）。规则：
      1. 只看 `checkInLogs` 里 `deductedLessons > 1` 的记录 —— 消课流水的节数只可能是 1（正常）或 0（退款），
         **>1 的必定是旧折算产物**，所以跑完不会再有 >1 → **天然幂等**，刷新/多设备各跑一遍都安全；
      2. 流水：节数回 1、金额 `/= oldUnits`（旧值就是 节数 × 单价）、`remarks` 追加「历史校准：…」；
      3. 课时包：`remainingLessons += oldUnits - 1`，定位顺序 = 排课的 `courseId` → 流水上的 `courseName`
         （流水的 `courseName` 存的是 `schedule.subject`，可能不等于课时包名）；
      4. **退款流水（`isRefundLog`）一律不碰** —— 它没有节数概念，`deductedLessons` 本来就是 0；
      5. 负余额不要清零：0 节时上了一节 90 分钟的课，正确欠课是 1 节（旧口径记成 2 节欠账）。
    - **坑：测试种子数据不能再用「一笔 N 节」**。`tmp/refund-check.mjs` 原来用一条 `deductedLessons: 3 / ¥600`
      的种子，被校准成 1 节 / ¥200 后 12 项断言全红；要表达「本月已消 3 节」请写成**三条 1 节记录**。
      `tmp/dash-bars-test.mjs` 同理（柱高按天聚合，同一天 3 节 = 同一天 3 条记录）。
    - 核对脚本 `tmp/lesson-unit-check.mjs`（39 项）：A 45/60/75/90/120 分钟消课都 = 1 节 /
      B 历史校准（含负余额与退款不被碰）/ C 操作菜单文案「消课签到（1节）」/
      D 老数据无 `durationMinutes` 与 `=0` 不炸 / E 财务 KPI 跟着走 / F 刷新幂等 / G 手机端同口径。
      **护栏自检**：把 `getLessonCost` 改回按 `/60` 折算 → A5/A6/A7/A8 报红（90/120 分钟变 2 节、¥400、余额 8）；
      把 `migrateLessonUnits()` 注释掉 → B1~B7 报红。
    - 当时发现的「删除排课白送课时」问题已在第 38 条修掉。


38. **删除排课 = 回滚这节课「真实发生过」的一切；退还课时只认消课流水，不看 status**（2026-10-17 修）
    - **症状**：删一节**待上课**的课，课程包 `remainingLessons` 反而 +1 —— 待消存量越删越多（白送课时）。
    - **根因**：`handleDeleteScheduleWithCleanup()`（桌面）用 `if (sch.status === SCHEDULED) remainingLessons += getLessonCost(sch)`
      来"退还"。但**排课环节从来不扣课时**（`makeSchedule` 只写对象、不碰余额），只有消课（`executeCheckIn`）才扣。
      所以给待上课退课时 = 凭空加一节。手机端更糟：`deleteMobileScheduleWithScope()` 既不退课时、**也不删消课流水**
      （删掉一节已消课的课，财务流水还挂在那儿，指向一个不存在的排课 id）。
    - **口径（两端统一）**：删除一节课 = 把这节课存在过的所有痕迹一起回滚。
      而"这节课扣过多少课时"的唯一可信来源，就是它自己的**消课流水之和**：
      ```js
      const deductedUnits = checkInLogs
        .filter((l) => l.scheduleId === id && !isRefundLog(l))
        .reduce((sum, l) => sum + (Number(l.deductedLessons) || 0), 0);
      ```
      → `deductedUnits` 就是该退的节数，退完再删流水。四种状态自动正确：
      待上课（无流水）= 0 节不退 ✅ / 已消课（1 条 1 节）= 退 1 节 ✅ / 请假（无流水）= 不退 ✅ / 退款流水（`deductedLessons=0`）= 不计 ✅。
      **别再用 status 猜**，也别读 `getLessonCost(sch)` —— 那是在"这节课该扣几节"，不是在问"它到底扣过没有"。
    - **同时把手机端对齐到桌面语义**：删课也要 `checkInLogs.filter(l => l.scheduleId !== id)`。
      否则两端删同一节课，一边财务回滚、一边数字不动。
    - **确认文案跟着改**：`'确定删除该课程？待上课状态的课程会退还已扣课时。'` →
      `'确定删除该课程？已消课的记录会一并撤销，并退还对应课时。'`（旧文案描述的是错的语义）。
    - **撤销安全**：`pushUndo()` 快照本来就含 `students` + `checkInLogs`，所以课时加减都能被撤销还原，不用额外处理。
    - **欠课账不在这里同步**：`debts` 是按 `remainingLessons` 反推的派生数据，全站约定是**加载时**由 `syncAllDebts()` 校准
      （撤销消课、改请假这些同样改余额的路径也都不当场同步），别在这个函数里单独调，否则口径分叉。
    - 核对脚本 `tmp/delete-credit-check.mjs`（39 项，桌面 A 段 + 手机 M 段）：
      A0 基线 / A2 删待上课不退（旧实现 10→11）/ A3 确认文案 / A4 撤销还原 /
      A6·A8 删已消课退 1 节且流水同步移除 / A10 删请假不退 / A12 退款伪流水不计退还 / A13 无关流水不被误删 /
      A15·A16 「本次及之后」系列逐节清理；M 段同语义逐条比对。
      **护栏自检**：把桌面端改回 `if (status === SCHEDULED) += getLessonCost()`，应见 A2/A6/A8/A10/A12/A16 共 6 条报红。
      ⚠️ 本地 `file://` 打开时 favicon 是绝对路径 `/icons/...`，控制台必有一条 `Failed to load resource`，
      那是打开方式的噪音，脚本里已过滤；别把它当成 JS 报错。

39. **学员详情的消课记录：合计按全量、时间必须转本地、点行直达课程菜单**（2026-10-18）
    - **入口结构变了**：`openStudentDetail()` 拆成「重置展开状态 + `renderStudentDetail()` + `showModal()`」。
      因为整块是 `innerHTML` 重建的，而「查看全部」要触发重渲染 —— 展开状态必须放在函数外的
      `detailLogExpanded`，且 `openStudentDetail()` 每次都重置成 `false`（重进详情先看最近 30 条）。
      手机端同理：`openMobileStudentDetail()` + `renderMobileStudentDetail()`。
    - **累计合计按全量算**（`allLogs`），不是渲染出来的那 30 条 —— 分页只影响"渲染多少"。
      合计口径：节数 `Σ deductedLessons`、金额 `Σ paymentAmount`，**退款流水（`isRefundLog`）先排除**。
    - **时间必须转本地**：`checkInTime` 是 `new Date().toISOString()`（UTC ISO），
      `logClock()` 要 `new Date(l.checkInTime)` 再取 `getHours()/getMinutes()`。
      **别切字符串**（`.slice(11,16)`）—— 会正好差 8 小时。本轮第一次跑测试就是被这个抓到的（显示 06:30）。
      日期仍然优先用流水上的 `date`（老数据可能没有 `checkInTime`）。
    - **补课 / 请假状态不要新造判断**：消课行用 `isMakeupLesson(sch)` 打「补课」标；
      请假行用 `isPendingMakeup(s)` / `isMakeupDone(s)` 打「待补课 / 已补课」。
      三者都只认排课上的 `makeupOfId` / `needMakeup` / `madeUpById`，与课表一致。
    - **点记录行直达课程菜单**：`hideModal(详情)` → 280ms 后 `openScheduleActionMenu(sch)`（手机端
      `openMobileScheduleActionMenu`）。这让「想撤销某条消课」不用再回课表翻。
      **两种情况要守住**：① 排课已被删（`scheduleId` 找不到）→ `showToast('这节课的排课已被删除…')`
      且**不能顺手关掉详情**（用户还在看）；② `scheduleId` 为空（老数据/退款）→ 提示没有关联排课。
    - **监听用 `body.onclick = …` 赋值，不要 `addEventListener`**：body 是常驻节点，每次渲染都挂一个会叠加，
      点一次触发 N 次。
    - **备注 `truncate`（单行省略号）**，别让一条长备注把行撑高。展开后**去掉 `max-h-56` 限高**
      （`${detailLogExpanded ? '' : 'max-h-56'}`）—— 展开 30+ 条还塞在 224px 小框里二次滚动很别扭，
      让弹层自己滚。折叠时保留限高，半条露出反而暗示"可滚动"。
    - **`.btn-quiet` 其实没有样式**：它只定义在 `css/desktop-theme.css`，而那个文件**没有任何 HTML 引用**
      （同一类坑在 `.filter-student-btn` 上踩过）。桌面两个次要按钮改成显式
      `bg-white border border-[#f0ebe2] hover:bg-[#f8f5f0]`，别再往 `.btn-quiet` 上加东西。
    - `courseName` 渲染要兜底 `|| '课程'`（导入/老数据可能为空，否则页面上直接出现 `undefined`）。
    - 核对脚本 `tmp/log-detail-check.mjs`（35 项）：A 合计与分页 / B 时间·补课标·请假状态·截断·无单价 /
      C 展开与点击（含"排课已删"两个分支）/ M 手机端同语义 / N 空数据。
      两个断言陷阱：① 找备注节点要取**最内层**（`children.length === 0`），外层 `flex-1` 容器
      `textContent` 也含那段字，会误判成"没有 truncate"；② 断言 toast 文案读 `#toastMsg`，
      别用 `#toast`（它可能还留着上一条"操作成功"）。
      测「查看全部」之后要保持展开态才能点到底部那些行 —— 重开详情会重置展开状态。

40. **课时总结图：纯 Canvas 手绘，用图片高度验条数**（2026-10-18，Jackson 提的需求）
    - **需求原话**：「需要总结十节课或者任意节课，生成图片发给家长看」。
      所以入口放在**学员详情**（`课时总结图` 按钮），范围可选 5/10/20/30/全部 + 可选起止日期。
    - **不引 html2canvas / dom-to-image**：本项目 PWA 无构建步骤、要能离线，多一个第三方库就多一份失效风险，
      而且截图库在长图/字体/滚动容器上有一堆不可控行为。Canvas 手绘 ~200 行，完全可控。
    - **几何是写死的**：宽 1080，高 `= 780 + 96 × 条数`（`LIST_TOP 640 + n*96 + 44 + 96`）。
      好处是**"取了几条"可以用 `img.naturalHeight` 直接断言**，比截图比对和 OCR 都稳、也更快。
      改布局常量就要同步改 `tmp/lesson-summary-check.mjs` 里的 `IMG_H(n)`。
    - **取数**：`count = 0` 表示"全部"，但**上限 `SUMMARY_MAX_ROWS = 40`**（再长一张图在微信里就糊了），
      被截断时 `rangeText` 会写「最近 40 节（共 N 节记录）」。日期范围与节数**叠加生效**（先过滤再截前 N）。
    - **KPI**：本期上报节数（`Σ deductedLessons`，不是条数）、本期课时费（`Σ paymentAmount`，为 0 显示 `—`
      而不是 `¥0`）、当前剩余课时（默认**所有课程包合计**；按课程出图时只算该课程包，见下条）。
      明细下方还有一行科目汇总（「钢琴 7 节 · 声乐 2 节」），家长最关心这个。
    - **保存 / 分享**：先 `navigator.canShare({ files: [file] })` → `navigator.share()`（手机能直接发微信），
      不支持（桌面）再退回 `<a download>`。`AbortError` 是用户自己取消，**必须静默返回**，不能当失败提示。
    - **Canvas 的两个必要兜底**：① `ctx.roundRect` 是 Chrome 99+，老内核要用 `arcTo` 手画；
      ② 文字没有 `truncate`，`summaryFit()` 自己量宽度加省略号。
      字体用系统栈 `PingFang SC / Microsoft YaHei / Noto Sans CJK SC`，**不要引 web font**
      （canvas 不会等字体加载完再画，会退化成默认衬线体）。
    - **两端各一份实现**（与项目其他双端逻辑一致）：`buildSummaryRows` / `buildSummaryMeta` /
      `buildLessonSummaryCanvas` / `exportSummaryImage` 同名同语义，弹层 id 前缀 `summary*` / `mSummary*`。
    - **坑：`max-h-[52vh]` 这类任意值 class 必须重建 tailwind**，否则类不存在、静默没样式 ——
      本轮改预览框限高时就是这样，截图看着"没变化"，其实是 CSS 里根本没这条。
    - 核对脚本 `tmp/lesson-summary-check.mjs`（48 项）：S 入口与默认值 / T 取数范围→图片高度 /
      U 像素采样（橙带、暖白底、深色文字数）/ V 下载文件名 / P 手机同尺寸 / Q 走分享不重复下载 /
      G 多课程按课程出图 / M 手机端同上 / E 空数据。
      出图 `tmp/lesson-summary-shots.mjs` → `summary-d1-detail / d2-modal / d3-preview / d4-course-modal /
      d5-course-preview / img-10 / img-course / m1-detail / m2-preview.png`。

41. **按课程出总结图：一个学员多门课必须能分开出**（2026-10-18 第 2 轮，Jackson：「有不同课程的学生，需要按课程生成总结图」）
    - **课程下拉只在课程数 ≥ 2 时渲染**（`#summaryCourse` / `#mSummaryCourse`）。只有一门课时不出现，
      别为了"两端一致"补个单选题。选项来源 `summaryCourseNames()` = **课程包 ∪ 消课流水出现过的课程名**
      —— 历史改名/课程包已删的旧课也要能选到，否则那部分钱永远出不了图。
    - **过滤顺序：课程 → 日期 → 节数**。「最近 10 节」的口径是**这门课**最近 10 节，不是"全科最近 10 节里挑这门课的"。
      传给 `buildSummaryMeta` 的 `allLogs` 必须是**课程收窄后**的集合，否则截断文案「共 N 节记录」会算错。
    - **剩余课时跟着课程走**：选了课程只累加该课程包的 `remainingLessons`（家长问的是"这门课还剩几节"）。
      课程包匹配不到（只剩历史流水）时显示 `—` 而不是 `0 节` —— 别谎报。
    - **图片标题带课程名**：`课时总结 · 声乐`（`meta.titleText`，`summaryFit` 限宽避免撞右侧"生成于"）。
      同一学员的多张图在微信里必须一眼分得清。文件名同步带课程：`课时总结_学员_课程_日期.png`。
    - **换条件就收起旧预览**：`courseSel/countSel/fromInput/toInput` 的 `change` 一律 `pendingCanvas = null`
      ＋ 隐藏预览框。否则预览里挂着上一门课的图，用户点保存就发出去了（生成失败分支同样要收起）。
    - 单课程学员路径完全不变，所以 G/M 段用**多课程种子**（钢琴 3 + 声乐 7 + 古筝 1 + 一分没上过的乐理）：
      高度断言天然能证明过滤生效（7 条 vs 3 条 vs 11 条不可能同时成立）。
      手机端找学员卡片是 `.lm-card`（**不是** `div[class*="bg-white"]`，按名字找认准这个类）。

42. **导入历史消课：只追加流水，一行 N 节必须拆成 N 条**（2026-10-18 第 3 轮，Jackson：「加入一个导入数据功能，
    记录使用 LessonMate 之前的学生历史数据」）
    - **定位**：老师换到本系统前用 Excel / 纸质账本，要把**过去上过的课**补进来，否则财务历史、家长对账、
      学员详情全空。与第 13 条的「导入课表数据」完全不同 —— 那个是全量 JSON 覆盖/合并（会改学员和排课），
      这个**只往 `checkInLogs` 追加**，不动已有排课、不动余额。
    - **入口**：设置页 `#btnPageHistoryImport`（电脑）/ `#msetHistoryImport`（手机）。
      用户选的口径：**CSV 文件上传**（不是粘贴）、**只导历史明细**、**计入财务统计**。
    - **CSV 列**：`日期 / 学员 / 课程 / 节数 / 金额 / 老师 / 备注`，表头靠 `HISTORY_HEADER_ALIASES` 认别名、
      顺序随意；**认不到表头就按固定列序读**（并 toast 提醒）。
    - **解析容错**（`historyParseDate` / `historyParseAmount`）：`2026-04-02` `2026/4/2` `2026.4.2`
      `2026年4月16日` `20260423`；`¥1,200` `1200元`；带时间的只取日期部分。
      金额看不懂**报错该行**而不是当 0（当 0 等于悄悄少记一笔钱）。
    - **⚠️ 一行 N 节必须展开成 N 条 `deductedLessons: 1`**，金额均摊、余数补最后一条。
      `deductedLessons > 1` 会被第 37 条的 `migrateLessonUnits` 当成旧折算产物改回 1，金额同步错位。
    - **⚠️ 日期双写**：`date` = `YYYY-MM-DD`，`checkInTime` = **本地中午 12:00** 转 ISO。
      财务按月聚合用的是 `checkInTime` 前 7 位（`updateFinancePanel` / `prevMonthLogs`），
      取本地 00:00 会变成前一天 UTC，月初的记录直接滑到上个月。
    - **⚠️ 新建学员的课程包必须在 `normalizeStudent` 之前带好**：`courses: []` 会被补一个
      「基础课程 10 节」的默认包，等于凭空给历史学员 10 节存量（财务"待消存量"虚高）。这是本轮真踩到的 bug。
    - **新课程包余额一律 0**：历史课已经上完，给节数就是造假。弹层里给了勾选项
      `historySeedRemaining`「把历史合计当初始余额」，默认**关**，要一次定好余额才勾。
    - **幂等**：去重键 `studentId|date|course`（**不含金额、不含时刻**，见第 52 条），
      按「系统里已有几条」逐条消耗。
      `course` 用**归一后的 key**（见第 50 条），否则库里写「钢琴课」、文件写「钢琴」会当成两条再导一遍。
      重导同一份文件 → 全部跳过（`已存在（跳过）`），再导另一份是**叠加**不是覆盖。
    - **撤销**：流水带 `source: 'history'` + `batchId`；弹层里的「清空历史导入（N 条）」
      只删 `source === 'history'`，真实消课/退款一条不碰（新建的学员和课程包会保留，去学员页删）。
    - 两端同名同语义：`parseHistoryCsv` / `buildHistoryPlan` / `applyHistoryPlan` / `removeHistoryLogs` /
      `downloadHistoryTemplate`。预览和真正导入**共用同一个 `buildHistoryPlan` 结果**，
      不会出现"预览 42 条、实际导 45 条"。手机端刷新用 `refreshMobileAll()`（mobile.js **没有** `refreshView`）。
    - 核对 `tmp/history-import-check.mjs`（48 项）：H 入口 / I 解析预览 / J 落库明细 / K 重导幂等 /
      L 计入财务 / M 清空 / N 手机端 / P 无表头与空文件。出图 `tmp/history-import-shots.mjs` →
      `hist-d1-settings / d2-modal / d3-preview / d4-students / d5-detail / m1-preview.png`。

43. **加入时间 + 累计已上几节**（2026-10-18 第 4 轮，Jackson：「历史数据要导入一条加入时间，然后根据现有数据和历史数据，
    统计一共上过几节课」）
    - 用户选的口径：加入时间**从 CSV 加一列**进来；累计节数**显示在学员详情头部**（不做列表卡片、不做导入预览逐人）。
    - **加入时间是学员属性，不是课次属性**：CSV 里同一学员每行写一样，导入时按 `studentId` 取**最早那天**
      （`plan.joinDates`，Map）。落在 `student.joinDate`（`YYYY-MM-DD` 字符串），随 `saveData` 整份持久化。
    - **以文件为准（覆盖），不是只补空**：表格是这个字段的唯一来源，界面上没有别的编辑入口，
      只补空的话导错的日期就再也改不掉了。预览里写明「加入时间 N 人（M 人将更新）」，`M` 只统计
      已有值且与新值不同的人。
    - **加入时间解析失败只提醒、不废行**：`row.joinDateBad` 计数 → 预览 warn 里点出「N 行加入时间看不懂」。
      它只是附加信息，不该因为一个日期把整条已经上过的课（和钱）丢掉 —— 这点和「日期/金额看不懂要报错」故意不同。
    - **`joinDates` 用 `drafts` 而不是 `accepted` 生成**：该行课因去重被跳过时，带来的加入时间仍然有效，
      否则「清空历史后重导」会补不上日期。
    - 列位置：表头认别名（`加入时间/加入日期/入学时间/入学日期/报名时间/报名日期/开课日期`），顺序随意；
      无表头时按第 8 列读（模板里也放在最后，老文件 7 列不受影响）。
    - **「一共上过几节课」= 现有消课 + 历史导入**，不用另算：历史导入本来就落在 `checkInLogs` 里，
      `totalLoggedLessons` 一条求和就是全部。有历史课时把两段构成写明
      （`现有 X 节 + 历史 Y 节`；全是历史时写「全部为历史导入」）—— 2026-10-19 第 7 轮改成这个写法，
      Jackson 要的是「现有 + 历史 = 总共」，只说「含历史」看不出加法关系。
    - 展示位：渲染成 `[data-detail-life]` 一行（`2025-09-01 加入 · 累计已上 4 节（现有 1 节 + 历史 3 节）`），
      两端同构；没有加入时间又没消课时整行不渲染。退款不计入（`isRefundLog` 已在 `allLogs` 过滤）。
    - 核对 `history-import-check`（122 项）：Q 段解析与落库（含「看不懂不废行」「覆盖」「新建学员」）、
      R 段两个学员各自算各自的、S 段手机端同口径、X/Y 段现有学员不补课程包。

44. **历史导入模板改成「一个 Excel 两个工作表」**（2026-10-18 第 5 轮，Jackson：「模板改一下，学员一个分页，
    消课记录一个分页」）
    - 用户选的口径：**一个 .xlsx 两个工作表**（不是两个 CSV）；「学员」页只要 **姓名 + 加入时间**。
      CSV 天生装不下多个工作表，所以这轮把导入从「只读 CSV」升级成「能读 xlsx」。
    - **模板三个表**：`学员`（姓名 / 加入时间）、`消课记录`（日期 / 学员 / 课程 / 节数 / 金额 / 老师 / 备注）、
      `说明`（纯文字，导入时按表名跳过）。示例数据 1 + 2 + 1 节 = 4 条流水、2 个人。
    - **自写 xlsx 读写（无依赖）**，两端同一份 `xlsxRead` / `xlsxWrite`：
      - 读 = 解 ZIP（中央目录 + 兼容 data descriptor，大小以中央目录为准）→ **raw inflate**（bit 级
        canonical Huffman：固定/动态/存储三种块都实现了）→ 正则取 XML。
      - **日期单元格是「序列号 + 数字格式」**，必须查 `xl/styles.xml` 的 `cellXfs.numFmtId`
        （内置 14~22/45~47 等 + 自定义格式串里带 y/m/d）再按 1900/1904 基准换算，
        否则 2026-03-05 会读成 `46086`。1900 系统要处理那个不存在的 2/29（serial < 60 用 12-31 起算）。
      - 写 = 只打 STORE（不压缩），省掉 deflate 实现。`fills` 要给两个（none + gray125）、
        `cellStyles` 要有 Normal，否则 Excel 打开会提示"修复"。
    - **工作表分工**（`historyPickSheets`）：先按表名（消课|上课|记录 / 学员|学生|名单），
      认不到再看表头（有「节数」的是记录页、只有「姓名」的是名单页），**都不认才退回第一个表** ——
      所以「说明」页放第一也没事，用户把表改名成 Sheet1/Sheet2 也能用。
    - **名单是加入时间的权威来源**：同一人 `joinDate` 以「学员」页为准，**盖掉**消课记录里的行内值；
      老 CSV（第 8 列 `加入时间`）仍然兼容，行内值只在名单没写时生效。
    - **只有名单、没有消课记录也要能导**：这是合法输入（建学员本身有价值），
      预览显示「本次只导入学员名单，没有消课记录」，按钮不禁用。
    - ⚠️ **这类学员必须打 `noDefaultCourse: true`**：`normalizeStudent` 见到空 `courses` 会补
      「基础课程 10 节」，下次 `loadData` 又补一遍 —— 等于凭空造 10 节存量（财务虚高）。
      逃生口只由历史导入设置，其他入口不受影响。
    - 解析层重构：`parseHistoryCsv` 先切二维表，再走 `historyParseMatrix` —— **xlsx 和 CSV 共用同一套
      单元格→行的逻辑**，两条入口不会解析出不同结果。空行过滤但保留原始行号（报错说「第 8 行」仍准）。
    - 核对 `tmp/history-import-check.mjs`（102 项）：T 模板结构（用 node 的 zlib 自己解一遍 zip 验工作表名/表头）/
      U 模板原样导回（4 条 + 2 人 + 加入时间 + 重导幂等）/ V 只有名单、表名被改、真实日期单元格、
      说明页在前、坏文件提示 / W 手机端同口径。fixtures 在 `tmp/fixtures/*.xlsx`（openpyxl 生成，
      带真正的日期单元格）。**护栏自检**：删掉 `noDefaultCourse` 那行 → V7 立刻报红（补出「基础课程 10 节」）。
    - 测试侧两个坑：① `addInitScript` 每次导航都跑，`page.reload()` 会把 localStorage 重种一遍 →
      种子函数要先查标记位（否则"刷新后还在不在"这类断言必假红）。② reload 后引导层会重新挂上，
      要再摘一次 `syncGateOverlay/teacherLoginGate/modalSyncGate` 才能点设置页。

45. **历史流水按「老师名」归属，别再让无 teacherId 的流水算进所有老师**（2026-10-18 第 6 轮，Jackson 拿
    「淳艺音乐社」真账单来验，暴露出来的）。
    - 现象：历史导入只写 `teacherName`（没有 `teacherId`、`scheduleId` 也是空串），
      `teacherRelatedLog()` 旧写法 `return !sch || sch.teacherId === ...` 对无排课流水**恒 true** →
      财务页「查看视角」切到任何老师，都会把**全部**历史课算进他头上（手机上 `logRelatedToTeacher()` 同病）。
      实测：温沛愉 9 月一节没上，她视角却显示「上月整月 3.0 节」（那 3 节是任凌枫的）。
    - 口径：`teacherId` → 回退查排课 → **有 `teacherName` 就按名字在 `teachers` 里反查**（手机端直接比
      `teacherSession.name`）→ 连名字都没有（退款等）才维持原「算全校、不进任何老师」。
      顺序不能倒：名字兜底必须放在「查排课失败」之后，否则同名的两位老师会互串。
    - 影响面只在本月/上月课消与明细（`2954` / `2979` 两个调用点）；金额为 0 时只错节数与环比。
    - 回归 `tmp/finance-teacher-check.mjs` J1~J8（60 → 68）：3 节钢琴归欧阳、2 节乐理归陈、退款谁都不要；
      **护栏自检**：把名字兜底删掉 → J3/J4/J6/J7/J8 立刻报红（两位老师都显示 5.0 节）。
    - 校验真账单的脚本另行留在 `tmp/chunyi-validate.mjs`（桌面 15 断言）/ `chunyi-mobile.mjs` / `chunyi-teacher-scope.mjs`。

46. **云同步轮询必须走「版本号探测」，禁止再 setInterval 拉全量**（2026-10-18，Upstash 免费额度被打满停库）。
    - 事故：两端 `setInterval(pullFromCloudSync, 2000)` 每 2 秒 GET 整份快照；真数据（50 学员 + 876 条历史流水）
      快照 **278 KB** → 单标签页 **490 MB/小时**。Upstash 页面实测：**Bandwidth 10 GB / 10 GB 打满、库被暂停**，
      而 Commands 只有 7.8 万 / 50 万、Storage 516 KB / 250 MB —— 超的**只有带宽**，跟数据量无关。
    - 口径：写入时顺带 `SET {key}:ver = updatedAt`；前端每 **15 秒** GET `?meta=1` 只拿这十几字节，
      `ver > localStorage.edu_scheduler_last_sync_time` 才 `pullFromCloudSync()` 拉全量。
      `document.hidden` 时**一次请求都不发**，回前台立刻探一次；请求失败按 15→30→60…→300 秒指数退避。
    - 兼容两条：① 老服务端不认识 `meta` 会把整份快照吐回来 → 客户端当一次全量处理（不能空转）；
      ② 老库只有快照没有 ver → 服务端在 meta 分支里**自愈**（读一次全量取 `updatedAt` 再补 ver，只发生一次）。
      所以前后端可以不同时上线，但**两个都上线才算真省**。
    - **唯一后端是 `functions/api/sync.js` 的 `upstashDirect`**（CF Pages 生产环境已配 `UPSTASH_REST_URL/TOKEN`，
      `npx wrangler pages secret list --project-name lesson-mate` 可复验）。
      **2026-10-24 已把 Netlify / Vercel 两套旧函数连同 `netlify.toml` / `netlify/` / `.netlify/` /
      `_redirects` / `api/`（Vercel 版）全部删除** —— 起因：`lesson-mate.netlify.app` 居然还活着，
      页面停在 `app.js?v=11`（当时线上 v61），旧网址一打开就会用 9 月的老代码写真实数据（老口径
      `deductedLessons>1`、旧去重键），比多一个部署危险得多。
      现在 `sync.js` **没有转发分支**：env 缺失直接回 500 + 提示去哪配，不再静默退化成内存/转发；
      `ics.js` 缺凭据时回空日历。验证：`curl .../api/sync?key=no_such_key&meta=1` 回 {"v":""}
      （⚠️ 别用 `key=` 空串测：代码兜底成默认演示 key `school_demo_2026`，会返回它的版本号）。
      **服务端改动只需要 `wrangler pages deploy`。**
    - 回归：`tmp/sync-ver-check.mjs`（18 项，服务端单测 + 内存假 Upstash，不联网；S6 专测缺 env 回 500）、
      `tmp/sync-poll-check.mjs`（11 项，浏览器实测：34 秒内探测 2 次 / 全量 0 次 / 后台 0 请求 / 退避生效）。

47. **历史学员库 = 归档标记，不是删除**（2026-10-19，导入淳艺 49 人前先立的口径）。
    - 字段：`student.archived` / `archivedAt` / `archiveReason`（`结课` | `停课` | `历史导入`）。
      助手函数（两端同构）：`isArchivedSt` / `activeStudentsOf` / `archivedStudentsOf` / `setStudentArchived` /
      `toggleStudentArchive`。移回在读是**删字段**，不做软删除标记，导出与同步都不会留脏数据。
    - 入口：学员页顶部「在读 N / 历史学员 M」（一个历史学员都没有时自动隐藏）；历史卡片只显示
      加入时间 / 累计 N 节 / 最后一节课 / 归档原因；详情里第三颗按钮就是「移入历史库 ↔ 移回在读」。
    - **必须排除**：在读列表、待排课侧栏（`renderStudentList`）、排课选人（`renderFabStudentList` 与手机新建排课下拉）、
      `lowLessonRows`（课时预警）、欠课名单（`activeDebtors`）、财务的存量/续费预警（`relStudents` 取 active）。
    - **不能排除**：财务课消金额与明细（按 `checkInLogs` 算，历史学员当年交的钱必须照算）、学员详情
      （消课记录 / 累计节数 / 加入时间都还能看）、历史导入的去重键。
    - 历史导入弹层「新建的学员直接放进历史学员库」**默认勾选**，只影响**本次新建**的学员；
      匹配到系统里已有的学员时**不动**它的 archived 状态（否则会把在读的人误归档）。取消勾选可导进在读。
    - ⚠️ 坑：`let studentPageScope` 一开始写在 `renderPageStudents` 上方，初始化时 `refreshView()` 先跑到 →
      **TDZ 报错整页白屏**。所有页面级状态必须放文件顶部的状态声明区。手机端 `mobileStudentScope` 同理。
    - 回归：`tmp/archive-check.mjs`（37 项：在读/历史两个范围、预警与欠课排除、详情移入移回、导入默认归档、
      已有学员不被误改、手机端同口径）。护栏自检：把财务欠课改回 `debts.filter(...)` → 立刻报红。
    - 后续接「停课 / 结课」：按钮只需 `toggleStudentArchive(st, true)` + 自定义 `archiveReason`，不用另起一套结构。

48. **导入时文件里出现「现有学员」：只覆盖加入时间 + 累加已上，一个课程包都不补**（2026-10-19 第 8 轮，
    Jackson：「如果文件里有现有学员，只覆盖加入时间，以及用目前 lessonmate 上面的课时数加上历史消课数
    统计总共上课多少次。不要补充任何课程包」）
    - 匹配：按名字（`String(name).replace(/\s+/g, '')`，全角/半角空格一律忽略）。命中就复用原 `id`，不新建。
    - **只做两件事**：① `st.joinDate = date`（以文件为准覆盖，口径同第 43 条）；② 往 `checkInLogs` 追加
      `source:'history'` 流水 —— 于是「累计已上 = 现有 + 历史」自动成立，不用另存字段。
    - **不补课程包**：`buildHistoryPlan` 里 `plan.newCourses` 只收「`students` 里找不到的人」（= 本次新建），
      已有学员的课程名对不上任何包时只计数 `plan.noPackCourses`，预览写「N 门只记流水，不建课程包」。
      原因：余额 0 的包会撞进 `lowLessonRows`（`0 <= left <= 2` → 显示「已用完」）把预警刷满，
      而课程名往往只是同一科目的另一种写法（「钢琴」vs「钢琴课」）。
    - 历史流水的 `courseName` 允许没有对应课程包：`summaryCourseNames` 从 `courses` **和** `logs` 两边取名，
      所以总结图里照样出现；按课程看剩余时 `hasPack=false` → 显示 `—`（不拿 0 节骗人）。
      `syncAllDebts` 只遍历 `st.courses`，凭空多出来的课程名也不会生成欠课。
    - 余额不变（除勾「历史合计作初始余额」）。**那个开关只往已存在的包里加**；对不上包的分节数无处可放，
      `applyHistoryPlan` 返回 `seedDropped`，toast 里明说「N 节无处可放」，不静默吞。
    - 归档状态不动：`setStudentArchived` 只在 `plan.newStudents.forEach` 里调用，所以在读的仍是在读、
      已归档的仍在历史库，导入不会「复活」任何人。弹层勾选只作用于本次新建（第 47 条）。
    - 预览交代：`现有学员 N 人 · 只覆盖加入时间、累加已上节数`（`plan.existingInFile`，含只出现在名单页的人）。
    - 回归：`tmp/history-import-check.mjs` X 段（桌面 12 项）/ Y 段（手机 7 项）—— 课程包没被补、余额没动、
      加入时间被覆盖、3 条流水（含 2 条无包课程）照写、累计 4 节 = 现有 1 + 历史 3。
      护栏自检：把 `applyHistoryPlan` 里那段「给已有学员补包」加回去 → X4/X5/Y3 应报红。

49. **没填加入时间的老学员：「加入时间」用第一节课顶上来显示**（2026-10-19 第 9 轮，
    Jackson：「现有学员没有加入时间的，按照第一节课时间显示」）
    - 唯一入口 `joinDateOf(st)`（两端同构）：`st.joinDate || firstLessonDate(st.id) || ''`。
      `firstLessonDate` = 该学员**最早一条消课记录**的 `logDateText`（含历史导入；`isRefundLog` 排除）。
      渲染加入时间的地方一律走 `joinDateOf`，别再直接读 `st.joinDate`——否则详情和归档卡片会不一致。
    - **只显示，不写库**：`st.joinDate` 仍留空，等文件里带了日期再覆盖。派生值一旦落库，就再也分不清
      「真的加入时间」和「第一节课时间」。
    - 用到的地方：详情头部 `[data-detail-life]`（含日历图标的有无）、历史学员卡片的 meta。
    - ⚠️ 连带坑：详情头部那行因此**可能多出 `<i>` 子节点**（之前 joinDate 空时没有图标）。`log-detail-check`
      原来靠 `children.length >= 1` 找「累计 N 节」合计行，会被这行抢先命中 → A3/A4 报红。断言已改成跳过
      `[data-detail-life]`。
    - 回归：`history-import-check` Z 段（桌面 6 项）/ AA 段（手机 2 项）—— 有老流水但无 joinDate →
      显示最早那节；一条流水都没有 → 用导入的第一节；已有 joinDate → 优先用它；且 `joinDate` 字段仍为空。

50. **课程名归一：导入的「钢琴课」必须并进 LessonMate 的「钢琴」**（2026-10-19 第 10 轮，
    Jackson：「导入数据中的钢琴课和 Lessonmate 的钢琴没有合并在一起」）
    - 病根：历史表把课程写成「钢琴课/乐理课」，系统里叫「钢琴/乐理」。不归一的话同一个学生的同一门课
      会变成两门：财务「按课程」、课时总结图的课程列表、课程包、课时预警全部对不上。
    - `courseNameKey(name)`：**只去通用后缀** `课程|课时|小班|大班|一对一|1对1|课`（正则带 `$`），
      不动主干 —— 「钢琴陪练课」→「钢琴陪练」，绝不会并进「钢琴」。名字本身就叫「课」的返回原串，不归一成空。
    - `buildCourseCanon()`：同一 key 下出现最多的写法即规范名；**`courseTypes` 里的标准科目名按 1000 加权**，
      保证「钢琴」压过「钢琴课」，而不是人数多的一方赢。同分取更短的、再按字典序 —— 结果必须稳定，
      否则同一份文件今天落「钢琴」明天落「钢琴课」。
    - 解析顺序（`buildHistoryPlan` 里，**在 newCourses 与去重之前**）：该学员自己的课程包写法 →
      全局规范名 → 保留原样。所以已有「钢琴」包的人，他的「钢琴课」流水会挂回那个包。
    - **去重键的 course 也走 `courseNameKey`**（两侧都是）：老库里写「钢琴课」、文件里写「钢琴」时
      仍然是同一条，重导不会翻倍。
    - **归并工具补上了流水**：`collectCourseNameStats` 现在把 `checkInLogs[].courseName` 也算进来
      （否则只出现在流水里的名字根本进不了归并清单）；`applyCourseMerge` 会一起改流水，确认文案与 toast
      都写明「含历史导入的流水」。归并前 `pushUndo` 快照含 `checkInLogs`，可撤销。
    - 归并清单**预选目标**：`courseNameKey` 与某个标准科目同名时直接把下拉选好（钢琴课→钢琴），
      省得漏选一行又分叉。改名按钮那句「历史数据请用下面的归并处理」现在也真的能处理干净了。
    - 已经导入过的数据要**手动跑一次** 设置 → 课程类型 → 归并：导入时的归一只影响之后的导入，
      不会回头改库里的老流水（避免静默改账）。
    - 回归：`history-import-check` AB 段（桌面 11 项）/ AC 段（手机 4 项）：预览提示归一、
      老流水「钢琴课」被认成重复、落库统一「钢琴」、新建学员的包也叫「钢琴」、归并清单收录并预选、
      归并后老流水也变「钢琴」。`chunyi-validate` 17 项在归一后仍全绿（重导 876 条 0 可导）。

51. **课时总结图的课程名也要归一：不能再出现「钢琴」和「钢琴课」两门课**（2026-10-19 第 11 轮，
    Jackson：「还是不行，我生成总结图的时候还是有两个课名」）
    - 病根：第 50 条的归一只管**新导入**的流水，库里已有的老流水（导入功能上线前灌进去的）
      名字没被改过；而总结图的课程选项是 `课程包 ∪ 消课流水的 courseName` 原样去重，于是
      下拉里并排两个、图上 `subjectText` 也是「钢琴 3 节 · 钢琴课 2 节」。
    - 修法在**显示层**，不改库：
      - `summaryCanonOf(student)` 返回 `raw → 规范名` 的函数，优先级 = **该学员自己的课程包写法**
        → 全局 `buildCourseCanon()`（标准 `courseTypes` 加权 1000，所以「钢琴」压过「钢琴课」）→ 原名。
        和导入时的解析顺序一致，所以「剩余课时」一定落在同一个包上。
      - `summaryCourseNames(student, logs, canonOf)` 按 `courseNameKey` 去重，收进去的是规范名。
      - `buildSummaryRows(logs, canonOf)` 每行 `courseName` 也走 canonOf → 图里不出现混写。
      - 收窄过滤 `courseNameKey(l.courseName) === courseNameKey(course)`，否则选「钢琴」会漏掉
        「钢琴课」那几条（图上少几节，比多一门课更难发现）。
      - `buildSummaryMeta` 的 `packs` 按 key 匹配：否则包叫「钢琴课」、选项叫「钢琴」，
        剩余会变成 `—`（第 48 条那个「别拿 0 节骗人」的坑正好反过来）。
    - 归一后**只有一门课的学员不再显示「按课程」下拉**（`courseNames.length > 1` 判断），
      直接出全部 —— 这正是「钢琴课应该并进钢琴」的最终效果。
    - 两端同构（`js/mobile.js` 同名函数，元素 id 是 `mSummary*`）。
    - ⚠️ 显示层归一**不等于把库洗干净**：库里仍是两条记录，财务按课程、课程类型列表还是分开的。
      要彻底清账得跑 设置 →「历史课程名归并」→「开始归并」（清单会按 key 预选好目标）。
    - 回归：`lesson-summary-check` 48 → **55**（F 段桌面 5 项 / G 段手机 2 项，种子 stu_4 林小满 =
      包「钢琴」+ 流水 3 条「钢琴」2 条「钢琴课」2 条「声乐」）：下拉只 3 项、选钢琴出 5 行
      （3+2 合并）、选声乐只有 2 行、全部 7 行。护栏自检 = 把 `summaryCourseNames` 里的
      `const k = courseNameKey(raw)` 改回 `raw` → F1 立刻报红（下拉出现 4 项）。

52. **同一节课「打卡 + 历史表」都有时不能算两条：去重键去掉金额和时刻**（2026-10-19 第 12 轮，
    Jackson：「有一些消课是 LessonMate 和历史数据同时的，时期是同一天，但是可能时间会不一样，把它们合并」）
    - 现象：同一节课一边在 LessonMate 里打过卡（19:00、金额 200），另一边历史表也记了一笔
      （中午 12:00、金额列空）。日期一样、时刻和金额不一样，旧键 `studentId|date|course|金额(分)`
      认不出来 → 落成两条，节数翻倍（总结图、财务、累计已上都跟着虚高）。
    - 修法：`historyDedupKey(studentId, date, course)` —— **只认三样**，金额参数整个删掉，
      时刻本来就不进键（`logDateText` 只取日期）。
    - 为什么去掉金额也安全：去重是「**计数消耗**」不是「集合比对」。库里该键有 N 条，文件里同键第 M 条
      就检查 `M <= N` 才跳过。库里 2 条 / 文件 2 条 → 全消耗、导 0；库里 1 条 / 文件 2 条 → 导 1。
      一天两节、其中一节补课免费另一种收费，都不会被吞掉（`dup-log-check` B 段验证）。
    - ⚠️ 只改键**管不到已经导进来的**（那批重复还在库里）。所以要配一个清理入口：
      **设置 → 课程类型 → 重复消课合并 → 检查重复**（`collectDupLogGroups` / `applyDupLogMerge`）。
    - 清理判定必须保守：按 `studentId|date|courseNameKey` 分组，**只有组里既有真实打卡又有历史导入**才动；
      两条都是打卡、或两条都是历史导入的一律不碰（那可能是同一天真上了两节）。删的是历史那条
      （打卡有 `scheduleId` / 老师 / 金额，信息更全），一对一站配 `min(real, hist)`，多出来的历史照留。
      退款行（`isRefundLog`）不参与。`pushUndo` 快照含 `checkInLogs`，可撤销。
    - 入口两端都有（**同一套判定，别只改一端**）：电脑「设置 → 课程类型 → 重复消课合并」；
      手机「设置 → 课程类型 → 重复消课合并」（`btnMobileOpenDupLogMerge` → `modalMobileDupLogMerge`，
      实现是 `mCollectDupLogGroups` / `applyMobileDupLogMerge`，与桌面 `collectDupLogGroups` /
      `applyDupLogMerge` 逐行同构；删除后 `refreshMobileAll()` + `offerUndo`）。
      第 12 轮漏了手机端，Jackson 当场问「手机里没有这个重复消课合并吗」——以后新增清理/批量工具，
      默认两端一起加，不要再留「请去电脑上操作」的口子。
    - 回归：`tmp/dup-log-check.mjs` **37 项** —— A 段导入去重（4 行只导 1 条、金额不同仍判重复）、
      B 段一天两节不丢、C 段桌面清理（2 组删 2 条、全是历史/全是打卡都不动、撤销能找回）、
      D 段手机端导入同口径、E 段手机端清理入口 11 项（入口可见 / 2 组 2 条 / 清单日期 /
      删的是历史那条 / 打卡保留 / 撤销能找回 / 无 JS 报错）。
      护栏自检 = 把金额加回 `historyDedupKey` → A1/A2 报红。

53. **老师视角的排课归属：id 命中**或**名字命中**都算**（2026-10-22，Jackson：「温沛愉的排课怎么在
    手机端不显示」，追问后确认：他是**老师身份登录**在看课表日历）
    - 病根：手机端老师视角全部用 `s.teacherId === teacherSession.teacherId || s.assistantTeacherId === ...`
      严格比 id。只要排课的 id 对不上就整节消失，**管理员视角完全正常**，所以极难自查、也极容易
      被当成「数据丢了」。真实数据里有两类：
      ① 老师档案删过又重建 → 老排课留着旧 teacherId，`teacherName` 还是对的；
      ② 早期排课 / 历史导入来的课只写了 `teacherName`，压根没有 `teacherId`。
    - 修法：唯一入口 `schRelatedToTeacher(s, tid, tname)` + `teacherNameKey(n)`（去所有空格、去尾部「老师」）：
      `id` 命中返回 true，否则拿 `teacherName / assistantTeacherName` 跟老师名归一后比。
      **不许再写裸的 `s.teacherId === ...`**（已有 8 处全部替换：学员归属 `studentRelatedToTeacher`、
      课程归属 `courseRelatedToTeacher`、流水归属 `logRelatedToTeacher`、首页今日 `myToday`、
      首页概览 `inScope`、课表筛选 `filterByTeacher`、学员详情排课）。
      `filterByTeacher` 还要从 `teachers` 里取名字（筛选项是 id，不是会话），否则管理员筛选同样漏。
    - 代价：真正同名的两位老师会互相看到对方的课。机构里几乎不存在，宁可多显示也别漏课
      —— 漏课的排查成本远高于多看一眼。
    - 桌面端没有老师登录态，不受影响；`/api/ics` 本来就更宽（id / 助教 id / 名字三种都认），无需改。
    - 回归：`tmp/teacher-visible-check.mjs` **15 项** —— A 三档日历可见性、B/C 管理员按老师筛选、
      D 老师登录只看自己、E 脏数据（旧 teacherId / 无 teacherId / 名字写成「温沛愉老师」带空格）
      三节都能看到且别人的课仍不可见。护栏自检 = 把 `schRelatedToTeacher` 改回只比 id → E1/E3 报红
      （老师视角 0 节课），与线上故障现象完全一致。
    - ⚠️ 测试坑（又踩一次）：`addInitScript(fn)` 序列化后在页面执行，fixture 里**不能引用模块作用域的
      辅助函数**（这次是 `fmt`）→ `ReferenceError`，种子静默落空、表现为「一条课都没有」。
      另外 `boot()` 里写死 `addInitScript(fixture)` 时，新用例要记得把 fixture 作为参数传进去。
54. **学员三态：在读 / 短期停课 / 已结课**（2026-10-24，Jackson：「加入结课和短期停课功能」）
    - 口径（当场用 AskUserQuestion 定的，别自行改）：
      · **在读** `STUDENT_STATUS.ACTIVE` —— 参与待排课、课时预警、欠课催收。
      · **短期停课** `PAUSED` —— 仍是学员页成员（在读列表照样看得见、**照样能手动排课**、
        财务存量与课消金额照算），只是不进「待排课 / 课时预警(≤2) / 欠课名单」三个催办入口。
        可填预计恢复日：**填了到期自动回到在读**；留空 = 一直停到手动复课。
      · **已结课** `ENDED` —— **就是原来的「移入历史学员库」**（`archived=true` +
        `archivedAt=结课日期` + `archiveReason='结课'`）。没有第四种状态，别再造一个。
    - 字段：`paused` / `pausedAt` / `pausedUntil` / `pauseReason`（都在 `student` 上，云同步整包走，
      后端不用改）。结课时 `clearPauseFields()`，复课时 `clearArchiveFields()`。
    - 唯一写入点 `setStudentStatus(st, status, opts)`（两端同构）：结课走 `opts.date`，
      停课走 `opts.from / opts.until / opts.reason`。UI 层不许自己拼字段。
    - 助手：`isPausedSt` / `isActiveSt` / `studentStatusOf` / `studentStatusChip`（桌面）/
      `mobileStatusChip`（手机）/ `schedulableStudentsOf`。
      ⚠️ **`activeStudentsOf()` 语义没变**（= 未归档，**含停课**）—— 学员页「在读」列表要靠它；
      要「能催课的人」一律用 `schedulableStudentsOf()`，别在调用点自己写条件。
    - **`isPausedSt` 是计算态不是存储态**：`pausedUntil < today` 就当已恢复（兜底），
      同时 `expirePauses()` 在 `loadData` / `pullFromCloudSync` / `checkUrlSyncData` 三处把过期字段清掉
      （只删 paused 系列，幂等、不碰账），并弹一次「N 位学员停课到期」提示。
      顺序：`expirePauses()` → `migrateLessonUnits()` → `syncAllDebts()`。
    - 已接入的过滤点（两端都要，漏一处就变成「停课了还在催」）：
      `lowLessonRows`、`activeDebtors`、桌面侧栏 `unscheduled/low` 筛选、财务续费预警与欠课名单
      （含老师视角那个单独算的 `debtors`）、手机 `课时预警(≤2)` 筛选、手机首页/概览的预警数与欠费数、
      手机老师个人主页 `myLow`。**排课选人（桌面 FAB / 手机 `selectMobileStudent`）故意不排除**，
      只在下拉/列表里标注「停课中」。
    - UI：详情里第三个按钮由「移入历史库」改成**学员状态**（`detailStatusBtn` / `mDetailStatusBtn`，
      文案随状态走：在读 / 停课中 / 已结课），点开是 `modalStudentStatus`（桌面）/
      `modalMobileStudentStatus`（手机底部抽屉）三选一 + 日期 + 原因。
      列表卡片统一用 `studentStatusChip()` 打「⏸ 停课中 · 至 MM-DD」「已结课 · 日期」。
      历史学员库卡片上的「移回在读」保留（走 `setStudentStatus(st, ACTIVE)`）。
    - 回归：`tmp/student-status-check.mjs` **41 项** —— A 过期自动恢复（未到期 / 无恢复日不动）、
      B 侧栏待排课与预警、C 学员页全部列表与标签、D 顶部计数（停课算在读）、E 财务续费预警/欠课名单、
      F 详情按钮与徽章、G 复课立刻回预警、H 停课→结课（日期与原因）、I 排课选人仍可选并标注、
      J 结课→移回在读、K 手机端同口径。护栏自检三连：去掉 `lowLessonRows` 的停课判断 → E1 报红；
      去掉待排课的 `pausedSt` 判断 → B1 报红；`isPausedSt` 恒 `false` → 9 项报红。
    - ⚠️ 改这块必须同步改 `tmp/archive-check.mjs`（它以前点 `detailArchiveBtn`，现在走状态弹层）。
    - ⚠️ 测试坑：手机端「课时预警(≤2)」是 **toggle** 按钮，没有 `data-filter="all"`；
      退回全部要**再点一次**同一个按钮。
    - ⚠️ 测试坑：别只数 `[data-home-checkin]` 判断「课在不在」—— 那个按钮只在待上课/待消课渲染，
      课正在上（live）时变成普通徽章，按真实时钟跑会误判成丢课。

55. **排完补课要有「已排」状态：`isPendingMakeup` 不够，必须再看 `makeupPlanOf`**（2026-10-24，
    Jackson：「首页排补课后，没有完成排补课的状态显示」）
    - 根因：`isPendingMakeup(s)` 回答的是「**这账还完了吗**」——只要没上课（`!madeUpById`）它就恒 true，
      排了补课也一样。所以界面拿它当唯一依据时，排完还显示「请假待补 / 排补课」，等于没有完成状态。
    - 新增两个助手（两端同构，放在 `isMakeupDone` 旁边）：
      · `makeupPlanOf(src, list)` —— 找 `makeupOfId === src.id && status === SCHEDULE_STATUS.SCHEDULED`
        的补课课次，按 `date+startTime` 升序取第一节；没有就 `null`。
        ⚠️ **补课那节自己又请假（student_leave）不算已排** —— 那说明还是没补上，得再排。
        `completed` 时源课已经有 `madeUpById`，压根不进 pending，轮不到这个分支。
      · `makeupPlanLabel(plan)` —— 统一成 `MM/DD HH:MM`，清单/徽章/菜单共用一套措辞。
    - 「已排」用**青色 `#2E5D68`**（补课族），与「待补黄 `#FEA/#B98235`」「请假玫红」拉开；
      手机徽章类是 `.lm-tag-leavePlan`（`css/intercom-tokens.css`），桌面一律内联。
    - 接入点（漏一处就会自相矛盾）：
      · 手机 `buildStatusBadge`：`leavePend` 且已排 → 文案「已排补课」；
      · 桌面看板时间轴 `statusHtml`：已排 → 「已排补课」；日历角标 → `假·已排`（窄卡仍 `假!`）；
      · 首页/看板待补清单行：第二行改「已排补课 · MM/DD HH:MM」，圆点/文字转青色，
        行上带 `data-makeup-planned="1|0"`；
      · 标题计数：「已排 N 节 · 待排 M 节」（全排完写「全部已安排」）；
      · 操作菜单 `statusText`：「学员请假 · 已排补课 MM/DD HH:MM」；
      · 学员详情请假记录：「已排 MM/DD HH:MM」小标。
    - **按钮跟着变**：已排时把「排补课」换成「改期」，点开的是**那节补课课次**的编辑弹层
      （手机 `data-home-makeup-edit` → `openMobileScheduleModalForEdit(plan)`；
      桌面 `.dash-makeup-edit-btn` → `openScheduleModalForEdit(plan)`；菜单项 `data-act="makeupEdit"`）。
      再点「排补课」会多排一节，所以不能只是把文案改掉、按钮留着。
    - ⚠️ **顺手修掉的真 bug**：手机 `openMobileScheduleActionMenu` 的 `act === 'delete'` 回调原本只
      `renderCalendar(); renderMobileStudents();`，**漏了首页** → 删掉补课课次后首页还显示「已排补课」。
      改成 `refreshMobileAll()`（= 日历 + 学员 + 首页）。测试 `makeup-check` H4 专钉这一条。
    - 回归：`tmp/makeup-plan-check.mjs` **39 项** —— A 手机今日行、B 已排行、C 未排行、D 补课又请假、
      F 标题计数、G「改期」回填的是补课课次（标题必须是「修改课程排期」、隐藏域必须清空）、
      H 未排仍走「安排补课」、I–K 桌面时间轴 / 待补卡 / 月视图菜单。
      线上冒烟 `tmp/makeup-plan-live.mjs` 12 项。出图 `tmp/makeup-plan-shots.mjs`。
      护栏：`makeupPlanOf` 恒 `null` → **14 项报红**（A1/A2/A3/A4/B1/B2/B3/F1/F2/G1~G5）。
    - ⚠️ 旧断言要同步改：`tmp/makeup-check.mjs` G3 以前期望撤销消课后回到「请假待补」，
      现在补课课次仍在排期 → 正确结果是「已排补课」；新增 H4 钉「删掉补课课次才退回待补」。

56. **总结图的请假行：并进上课明细同一张卡，按日期混排**（2026-10-24 首版「多一张清单」→
    2026-10-25 Jackson：「请假记录并入上课记录同一张卡片，按照时间排序」）
    - 入口：桌面 `#summaryWithLeave`、手机 `#mSummaryWithLeave`，**默认不勾** —— 不勾时图上
      一个字都不多，高度仍是 `780+96n`（家长已经习惯那张卡，别擅自改版）。
    - 取数 `buildSummaryLeaveRows(studentId, { course, from, to, canonOf })`（两端同构）：
      · 只读 `schedules` 里 `status === 'student_leave'` 的课次；
      · 只受**课程 + 日期范围**约束 —— ⚠️ **「取多少节」绝不能拿来砍请假**，那个说的是消课条数；
      · `SUMMARY_MAX_ROWS = 40` 兜底：`rows` 截 40，`total` 返回**全量**（标题写「含请假 N 次」）；
      · 四态 `stateColor`：已补课 `#78716c` / 已排补课 `#2E5D68`（判 `makeupPlanOf`，见第 55 条）/
        待补课 `#B98235` / 不补课 `#a8a29e`。
    - **合并**在 `buildLessonSummaryCanvas(student, rows, meta, leaveRows)` 里做（第四参 = 请假行）：
      `items = rows(kind:'lesson') + leaveRows(kind:'leave')`，**按 `fullDate + clockText` 倒序**
      （最新在上）。勾了但没请假行 = 与不勾完全一样。
    - **图片高度（测试全靠它断言行数）**：`H = 780 + 96 × (n + m)`，m 已被 40 截断。
      不勾 = m 为 0 → 老的 `780+96n` 一字不差。**没有第二张卡了**，别再写成 `964+96(n+m)`。
    - 行版式：请假行在课程名后画「假」小标（`#fdf0e2`/`#B98235`），右列**代替节数/金额**给状态四色；
      上课行仍是「补课」青标（`#e8f2f4`/`#2E5D68`）+「N 节 / ¥…」。中列宽度按行类型让位
      （请假行右侧留 200px，上课行 170px，否则「已排补课」会压到课程名）。
    - 标题与抬头必须跟着改，否则自相矛盾：
      · 有请假行 → 标题「上课与请假」、右上「共 N 条 · 含请假 M 次」；
      · 副标题**只留科目汇总**（请假次数右上已写，别重复）；
      · `buildSummaryMeta` 的 `dates` **必须并入请假日期**，并追加「· 请假 M 次」——
        否则图上出现 07-01 那行、抬头却写「09-02 ~ 09-16」，家长只会觉得图错了。
      · 换条件（含勾选框）必须**收起旧预览**，`withLeaveBox` 要进 change 监听数组。
    - 回归 `tmp/lesson-summary-check.mjs` **80 项**，其中请假相关 24 项：
      · L1–L18 桌面：默认不勾 / 不勾高度不变 / 勾选收预览 / 四态着色按行号采样 / 取多少节不砍请假 /
        按课程收窄 / 日期范围收窄 / 请假在前上课在后（金额行判据）/ 取消勾选退回老尺寸；
      · N1 请假 42 条 → 只排 40 行；
      · R1–R6 手机端同构（尺寸与状态着色必须与桌面一致）。
    - ⚠️ **采样坑**：状态文字画在 Canvas 上、DOM 读不到 → `rowColors()` 按行号采样
      （x∈[800,992]、行中心 −24~+12，**窗口别把 midY+33 的金额行圈进来**）。
      **绝不能靠颜色判断「这行是上课还是请假」**：黑字抗锯齿灰会命中「不补课 `#a8a29e`」——
      用 `rowBottomInk()` 判右下角有没有金额行（上课行有、请假行空白）。
    - 护栏两条（都验过）：`withLeave` 恒 `false` → **10 项报红**（L6、L8–L15、N1）；
      去掉 `items.sort(...)` → **4 项报红**（L8/L9/L10/L15，全是顺序判据）。
    - 出图 `tmp/summary-leave-shots.mjs`（`lvsum-d1/d2`、`lvsum-m1/m2`、`summary-img-leave*.png`）。

57. **总结图 KPI 只有两格：不显示「本期课时费」合计**
    （2026-10-25，Jackson 澄清两次：先说「总结图不显示本期课时费」→ 先被我修成折算金额 →
    再说明「我的意思是去掉这个卡片，不要显示本期课时费」。**下次遇到「不显示 X」先问清是修对还是删掉**）
    - 最终口径：KPI 只剩 `本期上课` / `当前剩余课时` 两格，布局由 `cells.length` 驱动
      （`cellW = CW / cells.length`）。`meta.amountText` 与 `sumAmount` **已删除**，
      `grep -n "amountText\|sumAmount" js/` 搜不到才算干净。别再把它加回去。
    - 明细行右列的单节金额**保留** —— 家长要看的是「哪天上了几节」，不是这期一共收了多少钱。
    - 单行金额的来源 `summaryRowAmount(log, lessons, unitPrice)`（两端同构，紧跟 `buildSummaryRows`）：
      · `summaryMoneyOf(l.paymentAmount) > 0` → 就用它（收费当时的单价快照，最准，绝不改）；
      · 否则 `lessons × summaryUnitPriceOf(student, courseName)` 折算兜底；
      · 单价也是 0 → 行上不画金额，**别编数字**（赠课、没定价的课就该空着）。
    - `summaryMoneyOf` 要把 `"¥1,500"` / `"200元"` / `"1,200"` 解析成数字（历史导入、手填都会出现，
      `Number()` 直接吃会全变 0）；单价按 `courseNameKey` 归一（「钢琴」=「钢琴课」，见第 51 条）。
    - ⚠️ **改 KPI 格数会连带改坐标**：两格时格心 x = 300 / 780（`PAD=60`、`CW=960`、`cellW=480`），
      分隔线只剩 x=540 一条。测试里的 `KPI_CELL_X` 与 `kpiMidInk` 窗口必须同步改，
      否则采样位置全错但测试照样绿 —— 这是最容易骗过自己的地方。
    - 回归 `tmp/lesson-summary-check.mjs` **89 项**，KPI 相关 9 项：
      · M1/M2 两格都有内容；M3 `kpiMidInk()` 验 x≈540 一个字都没有（原第三格的位置）；
      · M4 流水没记金额的学员也不再出现「—」；M5/M6 明细行金额照旧（只去掉合计）；
      · MM1–MM3 手机端同构。
    - 护栏两条都验过：① `cells` 里加回「本期课时费」→ M3/M4/M6 红（mid 从 0 跳到 1465）；
      ② 把 `cellW = CW / 3`（格数变了布局没跟上）→ M2–M6 共 4 项红（右半格 width=0、mid 3647）。
    - 写这段测试的两个坑：① 预览图会盖住「生成图片」→ 重复生成必须走
      `page.evaluate(el => el.click())`；② 换学员前先点 `#btnCloseLessonSummary` 关掉上一张弹层。

58. **充值时「抵扣欠课」不能从充值节数里再减一次**（2026-10-25，Jackson：「学生本身欠课 1 节，
    充值了 10 节课，怎么还剩 8 节」）
    - 根因：**欠课是负余额的镜像，同一件事记了两处**。欠 1 节 = `course.remainingLessons === -1`
      + `debts` 里 `amount:1`（`executeCheckIn` 扣成负数时 `addDebt`，`syncAllDebts` 每次加载再按
      `max(0, -remaining)` 全量校准，两边永远等值）。旧 `purchaseCoursePack` 先
      `repayDebt(10)` 拿到 1，把节数减成 9，再 `remainingLessons += 9` 加到已经为 **-1** 的余额上
      → `-1 + 9 = 8`，那 1 节被扣了两次。欠 5 充 2 更极端：`-5 + 0 = -5`，**等于完全没充**。
    - 正确口径（`js/mobile.js` 一直是对的，桌面端照抄即可）：
      1. 充值**全额**加到余额（`-1 + 10 = 9`），不预先抵扣；
      2. 再 `syncDebtForCourse(studentId, courseName, 新余额)` 按新余额重算欠课 ——
         余额转正 → 欠课记录自动删除；仍为负 → 欠课收缩（欠 5 充 2 → 余 -3、欠 3）；
      3. `repaid = owedBefore - owedAfter` **只用来写提示文案**「(自动抵扣欠课 N 节)」。
    - `repayDebt()` 因此没有调用者了，**函数保留但禁止再把返回值从节数里减**（注释已写明）。
      别把它当成「充值时顺手还欠课」的工具 —— 它只核销 `debts`，不动余额。
    - 前提不变：`debts` 与负余额必须始终等值，靠 `loadData` / `pullFromCloudSync` / `checkUrlSyncData`
      三处的 `syncAllDebts()` 维护。所以「`debts` 有记录但余额 0」在运行期不存在，充值清账是安全的。
    - 回归 `tmp/recharge-debt-check.mjs` **22 项**（修前 4 红：D3=8 / D6=9 / D8=-5 / M4 跨端不一致）：
      D3 欠 1 充 10 → 9；D6 清账后再充 1 → 10（不再无端抵扣）；D8 欠 5 充 2 → -3 且欠课剩 3；
      D11 无欠课 2+10=12 老路径不回归；D14 新课程包不受影响；D15/D16 欠课名单该消失的消失、该留的留；
      M1–M5 手机端同构 + 两端逐条相等。
    - 定位充值入口的位置：桌面 `#studentListContainer .student-card` 里那个**只有图标**的
      `.btn-recharge-student`；手机是 `.btn-detail-mobile-student` → `#mDetailRechargeBtn`
      （手机学员卡 class 是 `lm-card`，不是 `student-card`）。

59. **周视图拖拽移课：拖的是「什么时候上」，不是「上多久」**（2026-10-27，Jackson：「课表日历增加拖拽移课」，
    补充「电脑端」）
    - ⚠️ **核心坑：拖拽代码早就有，但一直是「假成功」**。`renderCalendarGrid` 里课卡来自
      `layoutOverlapEvents()`，那个函数 `{...s}` 做了**浅拷贝**，`dragstart` 存进 `draggedSchedule`
      的就是拷贝 → 旧 drop 里 `draggedSchedule.date = ...` 改的是拷贝，localStorage 一个字都没变，
      toast 却照样说「已调整」。所以 `moveScheduleByDrag()` 第一步必须
      `schedules.find((s) => s.id === sch.id)` **回真实数组里那份**再改。
      以后凡是「从渲染结果反推要改哪条数据」的地方，都按 id 回查，别改传进来的对象。
    - 口径：
      · 只改 `date` + `startTime`，`durationMinutes` 原样跟着走（拖不改变课时长，也就不用碰 `endTime`——本项目课表只存开始时间 + 时长）；
      · **只有 `status === 'scheduled'` 能拖**：已消课的日期是财务与统计的依据，请假课牵着补课链路，
        两者的改期走课程菜单。卡片上有 `data-draggable="1|0"` 给测试断言，`dragstart` 里
        `preventDefault()` + 说明原因（静默拖不动会让人以为坏了）；
      · 撞课三维（学员 / 任课或陪练老师 / 课室），与 `detectScheduleConflicts` 同口径 —— **请假课不占资源，不算冲突**；
        时间重叠但人/室都不同 → 允许并存（并排上课是真实场景）；
      · 吸附 15 分钟，**用就近四舍五入而不是向下取整**：`832/780` 除不尽，落在 10:00 线上偏下 1px
        会被 floor 判成 09:45（本机实测过）。上限 20:45（日历只画到 21:00）；
      · 每次成功先 `pushUndo` + `offerUndo`（5 秒撤销）；原地松手（日期和开始时间都没变）**什么都不做**，
        不写数据、不弹 toast、不占撤销栈；
      · 拖排课卡 = move、拖学员卡到格子 = 新建，`dropEffect` 要分开设（旧版一律 `copy`，移动时光标是错的）。
    - 预览 `.drag-preview-slot`：高度 = 该课真实时长（旧版固定 60 分钟，90 分钟的课只画一半）；
      撞课位置加 `.is-blocked` 变红并**把原因写在格子里**，不用等松手才弹 toast。
    - 函数清单（都在 `renderCalendarGrid` 之前）：`canDragSchedule()` / `dragMoveConflictReason()` /
      `dragSnapAt()` / `moveScheduleByDrag()`。预览与落库共用 `dragSnapAt()` 一套换算，别各写一份。
    - 回归 `tmp/drag-move-check.mjs` **35 项**（本地与线上都 35/35），覆盖 A 可拖性 / B 真写库+撤销 /
      C1–C7 三种撞课 / D 请假不占资源 / E 已消课拖不动 / F 预览高度与标红 / G 原地松手·吸附·上限 / H 不抢 click。
      护栏两条都验过：① 退回浅拷贝（`const real = sch`）→ 6 红（B2/B4/B5/D1/G3/G4）；
      ② 关掉冲突检测（`const reason = ''`）→ 9 红（C1–C7 全红）。
    - 测试里模拟 HTML5 拖拽：`new DataTransfer()` + 对课卡/列依次 `dispatchEvent(new DragEvent(...))`，
      `dragover`/`drop` 都要带 `clientY: rect.top + 目标像素`。⚠️ `DragEvent` 的 `clientY` 会被取整到像素，
      `rect.top` 带小数时落点会偏 1px 以内 —— 已由「就近吸附」兜住，别指望测出亚像素精度。
    - 手机端**不做**（Jackson 明确只要电脑端）；手机日历的手势是左右滑动翻页，再塞拖拽会打架。

60. **充值记录：另开 `rechargeLogs`，绝不塞进 checkInLogs**（2026-10-28，Jackson：「增加充值记录」，
    追问后定：学员详情 + 财务页都要，且能撤销）
    - 数据层：新集合 `rechargeLogs`，localStorage 键 `edu_scheduler_recharge_logs_v2`。
      **故意不复用 checkInLogs** —— 那边是「课消流水」，财务页拿它算本月课消节数 / 课消价值 / 环比；
      充值属于**预收款**（课还没上），混进去会让 KPI 凭空变大。退款能进流水是因为它本身就是负向课消
      （`deductedLessons:0` + 负金额），充值没有这个对称性。
    - 字段：`id / studentId / studentName / courseName / lessons / unitPrice / amount / leftAfter /
      debtRepaid / checkInTime(UTC ISO) / date(本地 YYYY-MM-DD)`。
      金额 = `lessons × effectivePrice`，`effectivePrice = 弹层单价>0 ? 单价 : 课程包既有单价`；
      两边都没单价 → 记 0、界面显示「—」（不编数字）。`debtRepaid` 是这次顺带清掉的欠课节数。
    - ⚠️ 同步三处都要带（push payload / pullFromCloudSync / BroadcastChannel），且**远端缺这个键时必须保留本地**：
      `if (Array.isArray(remoteData.rechargeLogs)) ...`。别照抄 checkInLogs 的 `|| []` ——
      老快照（没有该字段）一拉就会把充值记录清空。
    - ⚠️ `pushUndo` 快照必须含 `rechargeLogs`。漏了的话「撤销充值」后余额回去了、记录却还在。
    - 撤销 `revertRechargeLog(logId)`：**扣回节数 → `syncDebtForCourse` 重算欠课 → 删记录** →
      `saveData/refreshView/offerUndo`。允许扣成负数（课已经上了，撤销后本来就该欠着）。
      禁止「只删记录、不退节数」——余额与充值历史会对不上。撤销本身还能再被 Toast 的「撤销」回滚。
    - 展示位置：
      · 学员详情「充值记录」块（最近 6 条 + 累计笔数/节数/金额，行上带「撤销」），放在欠课账之后、消课记录之前；
      · 财务页右栏「本月充值」卡：大字金额 + `N 笔 · M 节` + 最近 5 笔，明确标注「预收，不计入课消」，
        底下「全部充值记录」开弹层（全校倒序 + 撤销）；老师视角按 `teacherRelatedCourse` 过滤；
      · 手机端同构：详情块 + 财务页卡片（卡片直接列本月，不另开弹层）。
    - 「本月」用记录的**本地 `date`** 判断，别用 `checkInTime` 前缀（UTC，深夜充值会跨到前一天）。
    - 升级前的充值没有记录（当时压根没存），界面如实写「暂无充值记录（本次更新后的充值才会记流水）」。
    - ⚠️ 测试作用域坑：`tmp/recharge-debt-check.mjs` 的 D15 原本断言「财务页整页文本里没有张三」，
      而新增的「本月充值」卡会列出张三 → 改成只读 `#financeDebtCard`。**以后断言财务页别用整页全文匹配**。
    - 回归 `tmp/recharge-log-check.mjs` **49 项**（本地与线上都 49/49）；护栏两条：
      ① 不调 `recordRechargeLog` → 20 红；② 快照漏 `rechargeLogs` → 2 红（D6/E2）。
    - 版本 app.js?v=70 / mobile.js?v=84 / sw v132（样式没动）。

61. **「本月课消」按上课日期归月，不按点消课的时间戳**（2026-11-01，Jackson 拿看板截图问：
    「今天是1号，怎么今日消课8节，月消课有10节？」）
    - 根因两层，**同一个函数**：`checkInTime` 是「点消课那一刻」的 **UTC** ISO，旧口径一律
      `checkInTime.startsWith('YYYY-MM')`：
      · ① **补登**：今天点掉昨天/前天的课，流水整笔顶进本月（现场那 2 节就是这么来的）；
      · ② **时区**：本地 1 号 07:30 点的课，UTC 是上月最后一天 23:30 → 反被踢出本月。
      而「今日课程」那格数的是 `schedules` 里今天的课，两边根本不是一套账 → 1 号必然对不上。
    - 修法：统一走 `logLocalDate(l)`（app.js / mobile.js 各一份，**逐字一致**）：
      `l.date`（记录自带的本地日期，`recordCheckInLog` 写的就是 `schedule.date`）
      → 缺了才把 `checkInTime` 换算回本地再取日期 → 都没有返回 ''。
      **禁止**再出现 `checkInTime.slice(0,7)` / `.startsWith(monthPrefix)` 这类写法。
    - 改动点 6 处：看板「本月课消 + 本月收入」、看板上周柱状图（本来就是 `l.date`，改成走同一助手）、
      财务页本月流水 / 上月环比 `prevMonthLogs()`、财务看板 `updateFinancePanel`、手机财务页 / 手机 `prevMonthLogs()`。
    - 口径收益：补登不改月份、1 号早上也不丢课；「本月课消」与「今日课程-已消」在 1 号自然相等。
    - ⚠️ 顺手修掉两个月视图的旧坑（今天恰好暴露，month-gcal 5 红）：
      · `btnMonthView` 用 `new Date(currentWeekStart)` 取月 → 周游标的周一在上个月时（月初 + 今天不是周一）
        **月视图显示上月**。2026-11-01 是周日、周一是 10-26，点开看到的是 10 月。
        改成「今天在这周里就用今天，否则用周一」；
      · `btnMonthToday` 里写的 `getToday()` 在 app.js 里**从未定义**（那是 mobile.js 的函数）→ 点「今天」直接崩，改 `new Date()`。
    - 回归 `tmp/month-kpi-check.mjs` **16 项**（本地与线上都 16/16）：A 补登不进本月（看板 + 财务页 + 柱状图）、
      B 无 `date` 字段的老流水按本地时间归月、C 手机端同构。
      护栏两条：① 退回 `checkInTime` 前缀 → 9 红（A5–A9 / B1–B2 / C1–C2）；② 忽略 `l.date` 只换算时间戳 → 7 红。
    - 版本 app.js?v=71 / mobile.js?v=85 / sw v133。

62. **重复排课（每周 / 隔周）的生成逻辑一直是好的，缺的是可观测性**（2026-11-14，Jackson：
    「隔周排课不生效，还是会每个星期都排上」，追问确认为**手机端**操作）
    - 排查结论：`stepDays = rule === 'biweekly' ? 14 : 7` 从引入那天起就没错过，
      两端实测（桌面弹层 / 手机 `#btnMobileAddSchedule`）都是 14 天间隔、6 节、同 seriesId。
      **所以「隔周变每周」不是生成 bug**，来源只有两种：① 更早排的每周系列还在，与新隔周系列并存；
      ② 手机原生 select 是滚轮，拨错一格（每周 ↔ 隔周）无从发现 —— 旧提示只说「已排 N 节课（含首次）」，
      而每周 3 个月 = 11~13 节、隔周 = 6~7 节，不看数字根本分不出。
    - 本次改动（不改生成逻辑，只加可观测性）：
      · 提示改成「已按「隔周」排 6 节：2026-11-16 → 2027-01-25（每 14 天）」，
        `stepDays === 14 ? '隔周' : '每周'` + `每 N 天`，冲突跳过仍追加「N 节因冲突跳过」；
      · 选项文案补明白：桌面「隔周同一时间（每两周）」、手机「隔周（两周一次）」，value 不变（`biweekly`）。
    - ⚠️ 判「重复规则没生效」之前先看这个顺序：① 提示里的规则与每 N 天 → ② 日历上那节多余课的
      学员/时间是否与首节完全一致（一致=重复生成，不一致=以前排的别的课）→ ③ 两端 `schedules`
      是否被云同步拉回旧快照（`pullFromCloudSync` 是**整表覆盖**，多端同时开着时可能被旧数据顶掉）。
    - 回归 `tmp/repeat-rule-check.mjs` **22 项**（本地 + 线上）：A 桌面隔周（14 天/同系列/提示文案）、
      B 桌面每周对照（7 天）、C 手机隔周同构、D 结束后日期早于第二节只排 1 节、E 撞课跳过仍守节奏。
      护栏：把 `stepDays` 写死 7 → 9 红（A1 变 11 节、A2 gaps 全 7、C1/C2、E1/E3），
      正好复现用户看到的「每周都排上」。
    - 版本 app.js?v=72 / mobile.js?v=86 / sw v134。

63. **财务页「本月收入明细」每节显示的是上课时间，不是点消课的时刻**（2026-11-14，Jackson：
    「本月我的收入明细的每节时间按上课时间计，不按实际消课时间计」）
    - 旧写法：`(l.checkInTime || '').replace('T', ' ').slice(5, 16)` —— 这是 `checkInTime` 的 **UTC** 字符串，
      两个错叠在一起：① 比本地早 8 小时（本地 12:00 的课显示 04:00）；② 它是「点消课那一刻」，
      今天补登前天的课，时间列写着今天，看不出那节是哪天上的。
    - 新口径（两端逐字一致）：`logClassStamp(l)` = `{ date: logLocalDate(l), hm: 该课排课的 startTime }`
      · 日期**必须**走 `logLocalDate`（与归月同一份），优先 `l.date` 而不是排课的 `date` ——
        课后改期会把 `schedule.date` 改到新日期，流水 `date` 才是**实际上的那天**；
      · 钟点取 `schedules.find(s => s.id === l.scheduleId).startTime`；
      · **找不到排课**（排课被删 / 历史导入 / 退款没有 `scheduleId`）→ **只显示 `MM-DD`**，
        绝不退回 `checkInTime` 的钟点。历史导入的 `checkInTime` 是本地中午 12:00，显示出来就是假数据。
      · 两个薄壳：`logClassTimeText(l)`（渲染）、`logClassSortKey(l)`（排序）。
    - 明细倒序也改成按 `logClassSortKey`：旧排序用 `checkInTime`，补登的旧课会排到列表最上面。
    - 桌面表头 `时间` → `上课时间`（手机端是行内小字，不改）。
    - 回归 `tmp/finance-class-time-check.mjs` **20 项**（本地 + 线上）：A 桌面 5 行（有排课 / 历史导入 /
      排课已删 / 退款）、B 手机同构、C 课后改期时流水 `date` 优先于排课 `date`。
      护栏：① `logClassTimeText` 退回 `checkInTime` 切片 → 6 红（A2/A4/A6/A7/A8/C2，且复现 UTC 差 8 小时：
      本地 12:00 显示成 `11-10 04:00`）；② 排序退回 `checkInTime` → 2 红（A8/A9）。
    - 版本 app.js?v=73 / mobile.js?v=87 / sw v135。

64. **首页「未处理的消课」卡片**（2026-11-14，Jackson：「在首页增加一个卡片，显示当前未处理的消课」）
    - 口径（`unprocessedSchedules(scopeFn)`，电脑端 / 手机端**逐字一致**）：只认 `status === scheduled`
      （缺 status 的新建排课按 scheduled 算）、`date <= 今天`；
      往日的**一律算**（漏掉的正是最该补的）；今天的要**结束时间**已过才算。
    - ⚠️ 用结束时间 `startTime + durationMinutes`（缺省 45）而不是开始时间：
      正在上的那节不该被催成「未处理」。与今日时间轴的「待上」（`todayPending` = 今天所有 scheduled）
      刻意不重叠 —— 一个问「还有多少没上」，一个问「上完了还没点」。
    - 顺序：`date + startTime` **升序**（最老的排最前），二级页渲染时 `slice().reverse()`（新的在上）。
      ~~只铺 8 行 + 「另外还有 N 节」~~ 已于第 65 条废弃：首页不再铺明细，二级页全部铺开。
    - 交互：行内「消课」= `executeCheckIn`（带三态动画，`skipRefresh` + `refreshView` 与今日时间轴同一套）；
      点整行 = 打开课程菜单（`openScheduleActionMenu` / `openMobileScheduleActionMenu`），
      请假 / 改期 / 删除都在里面。**只给消课一个按钮等于把「学生其实请假了」的路堵死**。
    - 桌面是常驻入口卡（位置：今日时间轴那行之后、待补课卡之前），手机是数据看板第一格
      （`#homeCardPending`，取代了原来的「今天待消课」）；明细都在二级页，见第 65 条。
    - 回归 `tmp/pending-card-check.mjs`（项数见第 65 条）：A 桌面取数（含「正在上」不算）、行内消课落库、
      B 点行开菜单、C 手机同构、D 积压场景。
      护栏：① 改用开始时间判 → 6 红（A2/A7/A8/A9/A10/A11，会把正在上的「15:03 声乐·赵同学」催出来）；
      ② 排除往日 → 6 红（A2/A4/A8/A9/A10/D1）；③ 不判 status → 5 红（已消课/请假混进列表）；
      ④ 手机端改用开始时间 → 2 红（C1/C4）。
    - 版本 app.js?v=74 / mobile.js?v=88 / sw v136。

65. **「待处理课时」做成底部二级页面**（2026-11-14，Jackson：「把未处理页面做成一个二级页面，把今天待消课
    小卡片替换成待处理课时，点击这个小卡片后从底部滑出二级页面」）
    - 首页只留**一个入口**，明细全部挪进抽屉：
      · 电脑 `#dashPendingCard`：整宽入口卡（今日时间轴之后 / 待补课之前），标题「待处理课时」+
        右侧大数字 + 「节 · 待处理」+ `>` 箭头；副行「最早 MM/DD · 点击查看全部」/「全部处理完了 · 点开可回顾」。
        图标背景有 4 节时暖黄（`#FDF3E3`/`#B98235`），空态转青（`#e8f2f4`/`#2E5D68`）并换 `fa-circle-check`。
      · 手机 `#homeCardPending`：数据看板**第一格**（原来那格叫「今天待消课」）。口径不同 ——
        今天待消课只看今天且含还没上的课；待处理课时是「该处理的」（含往日漏掉的），
        今日没上的课在下面「今日课程」列表里看得到，信息不丢。首页**不再有** `#mobileHomeUnprocessed`。
    - 抽屉 `#modalPending`（电脑，`max-w-3xl` 贴底）/ `#modalMobilePending`（手机）：
      外壳盖 `hidden`，用 `showModal/hideModal`；面板带 `.lm-sheet.modal-box` → 复用 styles.css 的
      `translateY(100%)→0` 上滑（240ms）与 `.lm-modal-closing` 下滑（200ms），**不再叠 GSAP**。
      容器必须 `flex items-end` + 面板 `border-radius:24px 24px 0 0`（电脑端不引 mobile-theme.css，
      `.lm-sheet` 只给动效，圆角/阴影得自己写内联或 Tailwind）。
    - 渲染函数 `renderPendingSheet()` / `renderMobilePendingSheet()`：**不截断**（进来就是看全部），
      副标题「共 N 节 · 状态还是「待上课」，上课时间已过 · 最早 MM/DD」，空态给「没有待处理的消课」。
      行内「处理」= 课程菜单、「消课」= `executeCheckIn`（`skipRefresh` + 三态动画），点整行也开菜单。
    - ⚠️ 三个踩过的坑：
      ① 手机端**没有 `refreshView()`**（那是电脑端的），重渲染走 `refreshMobileAll()`；写错会让
         onDone 抛 ReferenceError、绿勾后列表不刷新（实测红 F10）。
      ② `inScope` 是 `renderMobileHome` 的**局部 const**，二级页渲染函数里访问不到 →
         自己在 `renderMobilePendingSheet` 里按同一口径重建 scopeFn（`isTeacherView()` + `schRelatedToTeacher`）。
      ③ 抽屉内容要在主视图重渲染时跟着刷，别停在旧数据：电脑在 `renderDashboard` 末尾
         `if (isPendingSheetOpen() && !dashBusy) renderPendingSheet()`（busy 时跳过，别打断绿勾动画）；
         手机在 `renderMobileHome` 末尾同构。
    - 回归 `tmp/pending-card-check.mjs` **47 项**：A 入口卡（标题/数字/首页不铺明细）、
      B 点开抽屉（贴底、宽度、行数、口径）、C 抽屉内消课落库 + 列表同步 + 点行开菜单 + ✕ 关闭、
      D 积压 15 节（小卡给数字、抽屉 15 行不截断）、E 空态、F 手机同构（含「今天待消课」已被替换）。
      护栏：① 抽屉改 `items-center` → 1 红（B9）；② 抽屉截 8 行 → 1 红（D4）；
      ③ 不跟着刷抽屉 → 1 红（C2）。
    - 版本 app.js?v=75 / mobile.js?v=89 / sw v137 / tailwind 重建。

66. **财务页明细要能翻到「往月补登的课」**（2026-11-15，Jackson：「有一个学生叫范昕甯消课后没有出现在
    财务页上的记录？」）
    - 不是没记流水。财务页明细只取 `logLocalDate(l).startsWith(monthPrefix)`，而归月一律按**上课日期**
      （第 61 条）。于是「今天点了上个月那节课」的补登在本月明细里天然不存在 —— 而财务页也没有任何
      入口能翻到它，看着就像消课没记上。（该学生多半是刚用「待处理课时」抽屉补点的往日课，见第 64/65 条。）
    - 口径不动：`本月课消 / 课消价值` 两个 KPI 仍只算本月，切明细视图**不影响**它们。
    - 明细表加切换：`financeLogShowAll`（电脑）/ `mobileFinanceLogAll`（手机，**声明放文件顶部**）。
      「查看全部」→ `allScopedLogs`（老师视角同样过滤退款与任职关系），最多渲染 `ALL_LOG_CAP = 300` 笔；
      统计口径跟着换成全部（`detailLogs / detailLessons / detailValue / detailRefund`）。
    - 全部视图里**不属于本月的行**：名字旁打「往月」标；时间走 `logClassTimeFull(l)`（**带年份**）——
      翻旧账时 `10-28` 到底是哪年不能靠猜。本月行仍用 `logClassTimeText`（MM-DD）。
    - 表底提示：`logCheckInMonth(l) === monthPrefix && !logLocalDate(l).startsWith(monthPrefix)`
      → 「另有 N 笔是本月补登的往月课（按上课日期归月）」，右侧「查看」直接切全部。只在**本月视图**出现。
    - 回归 `tmp/finance-all-logs-check.mjs` **27 项**（A 电脑 16 / B 手机 11，本地与线上都 27/27）：
      默认只有本月 2 笔 → 补登提示 → 切全部 4 笔（含「往月」标与完整日期）→ KPI 不变 → 回到本月。
      护栏：① 忽略切换（`detailLogs = monthLogs`）→ 10 红；② 不产补登提示 → 6 红；
      ③ 往月行不补年份 → 3 红（A11/A12/B9）。
    - 版本 app.js?v=76 / mobile.js?v=90 / sw v138。

67. **消课流水的老师归属：id 优先，名字只能垫底**（2026-11-15，Jackson：「有一个学生叫范昕甯消课后没有
    出现在财务页上的记录？」→「该学生上个月还有显示在我的收入明细，这个月内的消课通通没有」）
    - 真因（用机构码 `Zerowind` 从 `/api/sync` 拉的云端真数据钉死的，不是猜）：老师档案叫 **任凌枫**、
      **温沛愉**，但排课里的 `teacherName` 是**手写自由文本**，常写简称「任老师」「温老师」
      （11 月排课：任老师 14 条 / 任凌枫 30 条 / 温老师 5 条 / 温沛愉 63 条）。
      手机端 `logRelatedToTeacher` 旧写法是 `if (log.teacherId || log.teacherName) return 只比名字`
      → 「任老师」≠「任凌枫」→ 这两节课**判给谁都不是**，老师视角整月消失。
      范昕甯 11-07 / 11-14 两节都是「任老师」，而 10 月那几笔里混着「任凌枫」的 → 「上个月还有显示」。
      电脑端当时反而是对的（它先查排课 `teacherId`），所以这个 bug **只在手机老师登录时出现**。
    - 统一口径（两端逐字一致，**顺序不能动**）：
      ① 流水自带 `teacherId` / `assistantTeacherId` → 只认 id；
      ② 排课上的 `teacherId` / `assistantTeacherId` → 命中即真；都不命中但排课确实挂了 id →
         **名字再兜一次**（助教点的课，流水只记名字）；
      ③ 都没有 id 才比名字（历史导入的流水只有名字）；
      ④ 既无排课也无老师名（退款等）→ 仍返回 true（老师视角另外排除退款，见第 33 条）。
      名字比较一律走 `teacherNameHit()` / `teacherNameMatches()`：**去所有空格 + 去尾部「老师」**。
    - `recordCheckInLog` 顺手把 `teacherId / assistantTeacherId / assistantTeacherName` 一起写进流水 ——
      以后不用再靠名字猜，课后改派老师也不会把这笔课从原老师账上抹掉。**这是新流水才有的字段，
      老流水仍走 ② 查排课**，别在别处假设 `log.teacherId` 一定存在。
    - 真数据验证：任凌枫 11 月可见 12 → **16 笔**（4 笔「任老师」回来，范昕甯两节都在），
      温沛愉 23 笔不变（没串账）。
    - 回归 `tmp/teacher-log-attribution-check.mjs` **17 项**：A 手机老师视角（简称/全名/历史导入/
      不串账/全部视图的往月行）、B 另一位老师不串账、C 电脑端同口径、D 消课新流水带 `teacherId`。
      护栏：① 手机退回「有名字就只比名字」→ 7 红（A2/A4/A5/A6/A7/B2/B3，且复现「本月课消 2.0 节」）；
      ② 电脑端名字优先 → 1 红（C1）；③ `recordCheckInLog` 不写 teacherId → 1 红（D3）。
    - 版本 app.js?v=77 / mobile.js?v=91 / sw v139。

68. **老师名归一：简称一律改成档案全名（数据迁移，不是只改显示）**（2026-11-15，Jackson：
    「把任老师的数据统一归到任凌枫，温老师统一归到温沛愉」）
    - 第 67 条解决了「id vs 名字谁优先」，但**没解决简称本身对不上**：名字兜底是比较
      `去空格 + 去尾部「老师」`，于是「温老师」→「温」、「任老师」→「任」，和档案全名「温沛愉／任凌枫」
      永远不相等。只靠兜底，这批课永远判给谁都不是。
    - 云端真数据（机构码 `Zerowind`，2026-11-15）：`teachers` 只有两条档案（任凌枫 t_…642 / 温沛愉
      t_…837），但 `schedules` 里 80 条 `teacherName` 是简称（任老师 61 / 温老师 19 + 1 条助教位），
      `checkInLogs` 里 34 条是简称（任老师 26 / 温老师 8），其中**大量没有 `teacherId`**（历史导入）。
    - 唯一写入点 `migrateTeacherNames()`（两端逐字同构），幂等，只改「与档案不一致」的字段：
      ① 记录有 `teacherId` 且能对上档案 → `teacherName` 按档案覆盖（id 是准的，名字可能过时）；
      ② 没 id / id 已失效 → 名字归一后**唯一命中**某位老师（全等，或简称是唯一前缀）→ 补 id + 全名；
      ③ 命中不唯一（机构里同姓两位，如「任凌枫」「任晓」）→ **原样不动**，宁可留着也别乱认。
      覆盖 4 个字段：`schedules.teacherName / assistantTeacherName`、同名的流水两字段。
    - 调用点（必须都在 teachers 解析**之后**）：`loadData()`、`pullFromCloudSync()`、
      `checkUrlSyncData()`、`BroadcastChannel` 收到别的标签页数据时。漏了任何一处，别的入口就能把旧简称
      写回内存、再随下一次保存覆盖云端。
    - **迁移完要推一次云端**（`teacherNamesFixed > 0` → 延迟 2.5s `pushToCloudSync()`）：
      不推的话每台设备各迁各的（结果一样，但云端快照一直脏）。延迟是因为 `loadData` 早于
      `schoolSyncKey` 的 `let` 初始化，同步调用会撞 TDZ。
    - 手机端 `loadTeacherSession()` 里还要顺手校正会话名：`teacherSession` 是 PIN 登录时**快照存下**的
      `{teacherId, name, pin}`，档案改名后它不会自己变，财务页表头会一直显示「任老师」。注意
      `loadTeacherSession()` 在 `loadData()` **之后**调用（要靠已加载的 teachers 校验 PIN），
      所以校正写在这里能拿到归一后的档案名。
    - 回归 `tmp/teacher-name-unify-check.mjs` **26 项**：A 电脑端字段归一（含助教位、「温沛愉老师」带尾巴、
      档案外的人不动、其它字段/金额不动、财务页归属）；B 幂等（已归一数据再加载逐字节一致）；
      C 同姓两位不乱认；D 手机端同构 + 登录态名字刷新 + 页面不再出现简称。
      护栏：① 砍掉前缀兜底 → 4 红（A3/A4/A7/A8）；② 不唯一时硬认第一个 → 3 红（C1/C2/C3）。
    - 版本 app.js?v=78 / mobile.js?v=92 / sw v140。

69. **待处理课时：按钮尺寸要自己给全 + 「忽略」是可逆的**（2026-11-15，Jackson：
    「这些按钮变成这样了」+ 截图 +「另外加一个忽略按钮」）
    - **按钮塌陷真因**：`.lm-checkin-btn` 只管加载/完成三态动画的定位（`position:relative; overflow:hidden`），
      **尺寸全靠外部类**。电脑端写了 `px-3.5 py-1.5 rounded-full text-[11px] font-bold`，
      手机端抽屉只写了 `class="lm-checkin-btn"` + inline 背景 → 裸 button 塌成 24×16，
      和「处理」贴在一起、文字像被裁。修法：两枚都挂 **`.lm-mini-btn`**（26px 高 / pill / 11px 700 /
      `flex:none`），消课再叠 `.lm-checkin-btn` 跑动画。回归断言按钮**等高 26px**、
      消课宽度 ≥44、三枚依次不重叠、右边缘在卡片内 —— 少给尺寸类就红（A4/A5）。
    - ⚠️ **手机端 `button[aria-label]` 会被全局触控规则撑成 44×44**
      （`mobile-theme.css: button.icon-btn, button[aria-label] { min-width/min-height:44px }`）。
      文字按钮别再补 `aria-label`（文字本身就是标签），否则一枚 44 一枚 26，一行歪掉（A4 就是这么红的）。
    - **忽略语义**：只把这条从催办列表摘掉，**不动任何业务数据**（不消课、不扣课时、不改状态、不开欠课）。
      数据落 `s.pendingIgnored = true` / `s.pendingIgnoredAt`，`unprocessedSchedules()` 里
      `if (s.pendingIgnored) return false;` → 首页入口卡数字、抽屉行数自动跟着变。
      用于「这节课本来就不该点消课」（老数据、班级课、线下已结清）。
    - **必须可逆**：抽屉底部有折叠区「已忽略 N 节 · 点开可恢复」（两端同构），
      课程菜单里也有「恢复待处理提醒」/「忽略（不再提示待处理）」互斥项。
      不做恢复入口的话，误点一次就"永久消失"——被忽略的往往是两个月前的课，日历上根本翻不到。
    - 菜单里的「忽略」只在 `scheduled && (pendingIgnored || pendingExpired(s))` 时给：
      未来的课本来就不在列表里，给按钮只会让人以为点了会删课。
    - `revertScheduleStatus()`（撤销消课/请假 → 待上课）里要 `delete sch.pendingIgnored`：
      撤销的语义就是「这节要重新处理」，不清标记它不会回到列表。
    - `pendingExpired(s, todayStr)` 抽成单条判定（两端逐字一致），`unprocessedSchedules()` 复用它 +
      过滤 `pendingIgnored`。口径不变：**结束时间**（startTime + durationMinutes 缺省 45）已过。
    - 回归 `tmp/pending-ignore-check.mjs` **34 项**：A 排版几何（等高/不重叠/不出卡片/文字不被裁）；
      B 门行忽略后消失 + 数字变 + 不产生流水/不扣课时/状态不变；C 折叠区恢复 + 菜单里忽略；
      D 电脑端同口径；E 账目零影响。
      护栏：① 还原「消课按钮不挂 lm-mini-btn」→ 2 红（A4/A5，复现 24×16 裸按钮）；
      ② 去掉 `pendingIgnored` 过滤 → 3 红（B1/B2/C8）。
    - 版本 app.js?v=79 / mobile.js?v=94 / tailwind.css?v=12 / sw v142。

70. **工作台 · 外部收入：独立账本，绝不并进课消**（2026-11-25，Jackson：
    「增加一个工作台入口，并入 lessonmate，记录外部收入（演出/排练/伴奏活动）」）
    - 定位：课时以外的活动收入（演出 / 排练 / 伴奏），跟财务页**平级但不相干**。
      Jackson 明确选了「单独记账，不进 KPI」—— 财务页本月课消那几个数字一个字都不能被它影响。
    - **字段严格按他的 Notion 表 7 列**：`type` 类型 / `org` 单位 / `activity` 活动 /
      `amount` 金额 / `paid` 收款状态（true=已收，false=待收）/ `date`+`startTime` 开始时间 /
      `endDate`+`endTime` 结束时间。**别自作主张加备注、税后、分账**——列多了他会问「这哪来的」。
      内部字段只有 `id`（`ei_` 前缀）与 `createdAt`。
    - 独立集合 `edu_scheduler_external_incomes_v2`，照 `rechargeLogs` 的模式接 8 个点：
      顶部声明 / `loadData` / `pushToCloudSync` / `pullFromCloudSync`（**`Array.isArray` 判断，
      远端缺键保留本地**）/ `BroadcastChannel` / `saveDataLocalOnly` / `pushUndo`+`runUndo` /
      `exportScheduleData`。手机端还有 `msetExport`（设置页导出剪贴板）那一处。
    - **归月按开始日期** `date`（和课消 `logLocalDate` 同口径：看「这场是什么时候演的」）；
      收款状态只影响「待收 / 已收」两个数字，**不影响归月、不影响合计**。
    - `extMoney()` 与全站 `fmtMoney()` **故意不同**：`fmtMoney` 取整（¥800），外部收入常有
      「1200.5 这种报价」，所以整数不带小数、有零头保留两位（¥1200.50）。别顺手统一掉。
    - **跨天**：`endDate !== date` 就是跨天（22:00 → 次日 01:30）。表单里「同一天却结束早于开始」
      自动顺延到次日并用 toast 说明（`crossNoted`），不要静默改、也不要弹错误框让人反复试。
      显示上跨天文案放在**单位那一行**（`万达广场 · 跨天至 11/25`）：日期列只有 108px，
      多两个字就折成三行（第一版就是塞在时间段里，截图一看三条都变三行）。
    - **手输文本必须转义**：`activity` / `org` 是用户随手打的，插 innerHTML 前过 `extEsc()`。
      项目里其它地方（学员名等）是受控数据没转义，这里是唯一的例外，别当反模式删掉。
    - UI：电脑端左侧导航第 6 个 `nav-page-btn[data-page="workbench"]` + `section#pageWorkbench`
      （`PAGE_IDS` 要加，`switchPage` 里 `page === 'workbench'` 才渲染）；
      手机端底部导航第 6 格 `#navTabWork` + `#viewWorkbench`（`MOBILE_VIEWS` 要加）。
      ⚠️ 手机岛台 6 格必须给 `<nav class="lm-island is-6">`：`.nav-tab` 宽度是写死的 58px，
      6×58 在 375 屏上会顶出去，`is-6` 收到 50px / 9.5px。glider 宽度靠 `getBoundingClientRect`
      现读，不用跟着改。
    - KPI 四格：当月合计 / 已收 / 待收 / 平均每场（`data-ext-kpi="total|paid|unpaid|avg"`，
      回归按这个读数字）。筛选只影响列表，**不影响 KPI**。
    - 保存后把 `extMonthOffset` 挪到该记录所在月份，否则「存了却看不见」（记的是上个月的场次时必然踩）。
    - 回归 `tmp/workbench-check.mjs` **80 项**：A 入口与默认渲染 / B 记一笔（含隔离性：
      不写 checkInLogs、不写 rechargeLogs、不动课时余额）/ C 编辑不新增 / D 筛选 / E 归月不串月 /
      F 跨天顺延 / G 删除 / H 转义 + 云同步 payload 含 externalIncomes / I 手机端同构 + 6 格不溢出 /
      J 财务页看不到外部收入。
      护栏：① 外部收入顺手 push 进 checkInLogs → 1 红（B15）；② 去掉归月过滤 → 10 红；
      ③ 去掉 `extEsc` 转义 → 3 红；④ 去掉 `.lm-island.is-6` 收窄 → 1 红（I3，格宽 55.3）。
    - 版本 app.js?v=80 / mobile.js?v=95 / tokens v13 / styles v36 / mobile-theme v35 /
      tailwind v13 / sw v143。

71. **全站 24 小时制 + 工作台改以「单位/客户」为索引**（2026-11-25，Jackson：
    「lessonmate 全系统采用24小时制显示时间」「工作台以单位/客户做索引，为必填项，活动为可填字段」）

    **一、24 小时制**
    - **原生 `<input type="time">` 没法强制 24 小时**：它按**浏览器界面语言**渲染，英文环境是
      `07:30 PM`。实测给 input 加 `lang="zh-CN"` 在 `--lang=en-US` 的 Chrome 上依然 12 小时
      （宽度 98 vs 74，差的就是 AM/PM 那截）。属性、lang、CSS 都改不了 → 只能不用它。
    - 全站 6 个时间框（排课弹层电脑/手机各 1、工作台记账电脑/手机各 2）统一改成
      `<input type="text" data-time24>`，`initApp` / `initMobileApp` 里 `bindTime24All()` 统一挂行为：
      边打边补冒号（`1930` → `19:30`）、少打一位按整点收（`930` → `09:30`）、失焦补零。
    - 取数一律走 **`time24Value(elId)`**（内部 `time24Complete`），别直接读 `.value` ——
      用户可能只打了 `19` 就点保存，`'19'` 存进去整站排序/ICS 全乱。
    - `time24Typing` / `time24Complete` / `bindTime24` / `bindTime24All` / `time24Value`
      **两端逐字同构**，改一处必须同步另一处。
    - 手机端会弹键盘：`css/styles.css` 给 `input[data-time24]` 在 ≤767px 兜了 `font-size:16px`
      （低于 16px iOS 聚焦会放大整页）。
    - 注意 `type="date"` 仍然跟语言走（en-US 显示 `11/25/2026`），Jackson 这次只要求时间；
      要统一日期格式得另做，别顺手改。
    - 回归 `tmp/workbench-check.mjs` L 段 7 项：没有原生 time 控件 / 都是 text+data-time24 /
      连打 1930 → 19:30 / 少打一位 930 → 09:30 / 落库 HH:MM / 列表无 AM/PM。
      护栏：把 `#inputStartTime` 还原成 `type="time"` → L1/L2 红。

    **二、工作台以单位/客户为索引**
    - 表单顺序调成 **单位/客户（必填 \*）→ 金额 → 活动（选填）**；`saveExtIncomeForm` /
      `saveMobileExtForm` 里单位为空直接 toast 拦下（`if (!org)`），活动不再校验。
      ⚠️ 别把 `activity` 的必填校验加回来 —— Jackson 明确说活动是可填字段。
    - 列表**按单位分组**：`extGroupByOrg(list)`（两端同构）→ `{key, org, items, total, unpaid}`，
      组间按**金额从多到少**、金额相同按单位名；`org` 为空的（改动前的老数据）自成一组
      「（未填单位）」并**永远垫底**。
    - 组头：单位名 + `N 场` + 小计；`0 < unpaid < total` 时才额外标「待收 ¥x」（全待收时小计就等于待收，
      重复显示很吵）。行内**不再重复单位**（已在组头），主行是活动，活动为空显示灰色「未填活动」。
    - `extOrgText()` 已删，换成 **`extCrossText()`** 只回「跨天至 11/25」（单位上移到组头了）。
    - 单位改成必填索引后，同一家客户被写成两种写法会让分组裂开 → 表单里 `#extOrg` / `#mExtOrg`
      挂 `<datalist>`（`extFillDatalist` / `mExtFillDatalist`，候选来自已填过的值）。
    - 版本 app.js?v=81 / mobile.js?v=96 / styles v37 / tailwind v14 / sw v144。
      回归 `tmp/workbench-check.mjs` **102 项**（新增 A12–A16 分组、K1–K8 单位必填/活动选填）。
      护栏：去掉 `if (!org)` → K2/K3/K4 红；`extGroupByOrg` 换成平铺 → A10/A12/A13/A14/K1 红。

72. **工作台：一个单位一张卡，点开才铺明细**（2026-11-25，Jackson：「一个单位一个卡片，点进去再显示时间活动明细」）

    - 原来的「组头一行 + 明细平铺」信息太散，4 家单位就把首屏塞满。改成**单位卡**：
      卡面只有 `单位名 / N 场 · 收款状态 / 小计 / 折叠箭头`，点卡头在**卡内**铺出那一家的
      日期·类型·时间段·活动·金额·收款状态；再点一次收起。桌面 `xl:grid-cols-2` 两列，手机单列。
    - 展开状态是**页面级 Set**：`extOpenOrgs`（app.js 顶部）/ `mobileExtOpen`（mobile.js 顶部）。
      ⚠️ 必须放文件顶部声明区 —— 写在函数上方会 TDZ 白屏（AGENTS 47 同一个坑）。
      key 用 `extGroupByOrg` 给的 **`g.key`（原始单位名，空串=没填）**，别用显示名
      「（未填单位）」，否则没填单位的卡永远存不进 Set。`data-ext-group` / `data-mext-group`
      存的也是 key，卡面文案才显示「（未填单位）」。
    - **明细行仍在 DOM 里**（收起只是容器 `hidden`），所以 `[data-ext-row]` 计数/排序断言照旧可用；
      但 `innerText`、`getBoundingClientRect().height` 这类**可见性相关**断言必须先点开
      （回归里的 `dExpandAll` / `mExpandAll`）。「行在不在」≠「行看不看得见」，两个都要断。
    - **保存后自动展开那家**（`extOpenOrgs.add(saved.org)`）：卡片默认收起，不展开的话
      「记完了看不到刚记的那条」，Jackson 一定当 bug 报。
    - 卡面必须写**收款状态**：`unpaid > 0 → 待收 ¥x`（amber）/ `= 0 → 已收`（green）。
      原来「全待收时不标待收」是因为旁边还有小计对照，收起后卡面只剩这一行汇总，
      不标就分不出哪家欠钱 —— 别把这条例外逻辑搬回来。
    - 手机端卡片用 **`.lm-ext-unit`**（`css/intercom-tokens.css`），不是 `.lm-card`：
      `.lm-card:active` 会给整卡 `scale(0.98)`，展开后的长卡跟着缩一下很怪。
      电脑端不引 intercom-tokens.css，卡片用内联 tailwind 写。
    - 版本 app.js?v=82 / mobile.js?v=97 / intercom-tokens v6 / tailwind v15 / sw v145。
      回归 `tmp/workbench-check.mjs` **115 项**（新增 A10–A20 卡片行为、A15b/A15c 收款状态、
      B7b/I7b–I7f/I14b 手机端同构）。
      护栏：`const open = true`（默认全展开）→ A11/A12/A13/A17/A20/I7b/I7c 七红；
      去掉保存后 `add` → B7b/I14b 红。

73. **云同步推送失败必须能自愈**（2026-11-25，Jackson 报「云同步不行」，手机端弹「云同步不可用」）

    - 旧 `pushToCloudSync` 有两个真 bug，改同步代码前先看这里：
      1. **`edu_scheduler_last_sync_time` 在 POST 之前就写成本机 now**。推送一失败，本地时钟被推到未来，
         之后 `pullFromCloudSync` 里 `remoteData.updatedAt > localTime` 永远不成立 → **这台设备再也拉不到
         别处的改动**（表现就是「只有这台不动」）。现在这行只能在 `POST.ok` 之后执行。
      2. **失败后没有任何重试**，只能等用户下一次操作。手机 4G 一次 TLS 抖动就永久停在「仅本机」。
    - 结构改成 `pushToCloudSync()`（组装 payload + 广播本地其他标签页）→ `sendPendingPush()`
      （真正 fetch）→ 失败 `schedulePushRetry()`（4s → 8s → … 上限 60s）。
      待推快照存 `pendingPushPayload`，后一次覆盖前一次，所以重推带的永远是**最新**数据。
      **两端逐字同构**（app.js / mobile.js）。
    - **有待推数据时 `pullFromCloudSync` 直接 return**（`|| pendingPushPayload`）：否则云端旧快照会把
      刚改还没推上去的数据盖掉。重推成功清空后才恢复拉取。
    - `applySyncKey()` 里必须清空待推队列 + 定时器：换同步码时把上一把 key 的快照推给新机构 = 串数据。
    - 提示文案分两级：HTTP 4xx/5xx → 「云端拒绝了这次同步（服务端 N），数据已存本机」（重试无效，
      多为 Upstash 配额满 / 单个 value 超 1MB）；纯网络失败 → 「暂时没连上，已在本机保存，正在自动重试…」。
      **别再用旧文案**「云同步不可用：数据仅保存在本机。请通过部署后的网址访问」—— 手机上是 HTTPS 的，
      这句话纯误导。
    - 回归 `tmp/sync-retry-check.mjs` **21 项**（A 失败不推进时钟+退避重推 / B 待推时不被云端覆盖 /
      C 手机端同构 / D 服务端 500 文案带状态码）。
      护栏：把 `last_sync_time` 挪回 POST 前 → A2/A6/A9/A10/A11/B3 六红；
      去掉 `|| pendingPushPayload` → B1/B2/B3 三红（注意 B 段必须同时把 meta 版本号改大，否则轮询不发拉取，测不到守卫）；
      `schedulePushRetry` 直接 return → A8/A9/A10/C3/C4 五红。
    - 版本 app.js?v=83 / mobile.js?v=98 / sw v146。

74. **云同步自检面板 + 网络恢复即重推**（2026-11-25，Jackson 给同步码 `zerowind` 后查云端是空的）
    - 用户报「云同步不行」且 toast 只说「暂时没连上」时，光靠猜没用：后端实测完全正常
      （300KB / 800KB / 1.1MB 中文快照 POST 都 200，`/api/sync?meta=1` 正常）。
      设置页加「测试云同步」按钮（电脑 `#btnSyncDiag` / `#syncDiagOut`，手机 `#btnMobileSyncDiag` /
      `#mobileSyncDiagOut`），打出：站点 origin、同步码、网络、快照体积、待推状态、上次失败真实错误、
      读/写探测 HTTP 状态码。**点结果可复制**，方便发截图/文字。
    - ⚠️ 写探测必须用 **`同步码 + ':probe'`** 这个临时 key，绝不碰真实 key ——
      否则用户点一下自检就把真实快照覆盖成 `{probe:1}`，全库没了。护栏已验证：改用真实 key → A8/C4 红。
    - `lastPushError` / `lastPushAt` 记录每次失败的真实原因（含 `JSON.stringify` 抛错、
      `Failed to fetch`、服务端状态码），自检面板显示；不记 → B2 红。
    - `online` 事件立刻重推（清掉退避 timer），手机从电梯/地下室出来不用等 4~60s。去掉 → D3/D4 红。
    - `btnSaveSyncKey` 也改走 `applySyncKey()` 统一入口；`applySyncKey` 只在**同步码真的变了**时才清待推队列，
      重存同一个码不能丢掉还没推上去的数据。
    - 版本 app.js v84 / mobile.js v99 / tailwind v16 / sw v147；回归 `tmp/sync-diag-check.mjs` 20 项。

75. **工作台改为「按单位总结 · 全量不按月份」**（2026-11-25，Jackson：「按项目总结显示，一个项目会有一次或多次活动。不用按月份记录」；确认「项目」= 单位/客户）
    - 去掉两端月份导航（电脑 btnExtPrevMonth/extMonthLabel/…，手机 mExtPrevMonth/mExtMonthLabel），
      KPI 改「累计合计」，列表/KPI 全量取 `externalIncomes`，不再 `extIncomesOfMonth()`。
      **待收不管几月都直接显示** —— 用户就是在 11 月看不到 10 月记的宝瑶小学 ¥600 才提的。
    - 卡片维度仍是单位/客户（第 72 条），一单位一卡、点开铺多次活动明细；跨年记录在日期前补年份。
    - `extIncomesOfMonth/extMonthKey/extMonthOffset` 函数与状态保留（表单保存后挪月份游标无害），
      但**渲染层不许再用它们切片**；护栏证明退回按月份会红 18 项。
    - 回归 `tmp/workbench-check.mjs` **118 项**；版本 app v85 / mobile v100 / sw v148。

76. **工作台：先建项目，再在项目里记活动明细**（2026-11-26，Jackson：「改一些操作逻辑，先建立项目，再在项目里记活动明细」）
    - 新独立集合 `extProjects`（localStorage `edu_scheduler_ext_projects_v1`，字段 `id/name/org/note/createdAt`）；
      `externalIncomes` 增加 **`projectId`**。照 rechargeLogs 接齐 8 个同步点（loadData / push payload /
      pull 远端缺键保留本地 / BroadcastChannel / saveDataLocalOnly / pushUndo+runUndo / export / 手机 msetExport）。
    - 旧数据迁移 `migrateExtProjects()`：没有 projectId 的活动按「单位 + 活动名」归成一个项目。
      ⚠️ 迁移 ID 必须**确定性**（`extLegacyProjectId` 哈希 org+'|'+name）—— 两端各自迁移若用随机 id，
      同步后项目对不上。pull / broadcast 覆盖后也要再跑一次迁移。
    - 操作入口：工具栏只有「新建项目」（`btnExtAdd` 保留此 id 但改开项目表单）；建完项目**自动展开那张卡**，
      卡内有「记一场活动」（`data-ext-add` / `data-mext-add`）才打开活动表单。活动表单里单位/客户**只读**，
      取所属项目的 org；保存时从隐藏 `extProjectId` 取归属（`extOrg` 只读，别再从输入框取值）。
    - ⚠️ **空项目也要出卡**：`groups` 从 `extProjects` 构造（不是从有活动的 rows 分组），
      否则「建完项目看不到卡 → 没法记第一场活动」。筛选非 all 时只隐藏没有明细的卡。
      护栏：把空项目出卡去掉 → A14/B1–B5 等红。
    - 非空项目不能删（`count>0` 拦下并提示「先删掉活动再删项目」）；空项目可直接删。护栏 P9/P10 红。
    - 云同步 payload 必须带 `extProjects`；漏掉 → H7 红。
    - 手机卡头窄：副标题只写「待收 / 已收」，不写金额（金额在小计），否则长单位名会把状态截成「待收 ¥…」。
    - 回归 `tmp/workbench-check.mjs` **132 项**（新增 P1–P13 项目化流程；B/F/H/I/K/L 与
      `sync-retry-check` / `sync-diag-check` 的交互全部改成「先建项目再记活动」）；线上 BASE 复跑全绿。
    - 版本 app.js v86 / mobile.js v101 / tailwind v17 / sw v149。

77. **项目卡：客户在前、操作进抽屉、状态流转 + 默认金额**（2026-11-26，Jackson：「项目卡片活动名称和客户位置互换，
    右侧三个按钮移除，在卡片展开后增加一个下层抽屉菜单栏，设置编辑、完结、收款并归档三个按钮。
    新建的项目统一为进行中状态，直到点击完结，显示完成待收款。新增或编辑项目增加默认金额，之后记活动自动填入默认金额」）
    - **卡头换位**：第一行放「单位 / 客户」，第二行放「项目名 · N 场 · 项目状态 · 收款状态」。
      卡头整块只有一个 `data-ext-toggle` / `data-mext-toggle` 按钮，**右侧加号/编辑/删除三个按钮全部移除**。
      卡面仍保留 `待收 ¥x` / `已收` 口径（第 72 条），别因为换位把待收金额藏掉。
    - **下层抽屉菜单**：只在展开区显示，三按钮固定为 `编辑` / `完结` / `收款并归档`
      （`data-ext-project-edit|finish|archive`，手机端 `data-mext-*`）。原来的「记一场活动」保留在抽屉第一行。
      删除入口保留在**编辑项目弹层**里，别再放回卡头（P9/P10、P13 改从弹层点删除）。
    - **项目状态**写进 `extProjects.status`：`ongoing=进行中`（默认，老项目归一到它）→ 点完结 `done=完成待收款`
      → 点收款并归档 `archived=已归档`。唯一写入点 `setExtProjectStatus()`：完结只改 status；
      归档还要把该项目下所有活动 `paid=true`，统一 `pushUndo + saveData + 重渲染 + toast`。
      `done/archived` 的「完结」按钮 disabled；`archived` 的「收款并归档」disabled。
      ⚠️ `upsertExtProject()` 编辑时**必须保留原 status**，否则改个默认金额就把归档项目洗回进行中。
    - **默认金额**写进 `extProjects.defaultAmount`（ normalize 时非正数归 0）。项目表单两端新增输入框
      `extProjectDefaultAmount` / `mExtProjectDefaultAmount`；`openExtIncomeForm()` 新增活动时带入项目默认金额，
      编辑既有活动仍用它自己的金额。金额字段仍走 `Number` + 非负校验。
    - 回归 `tmp/workbench-check.mjs` **155 项**（新增 Q1–Q16 电脑端、Qm1–Qm7 手机端）。
      护栏验证：去默认金额带入 → Q10/Q11/Qm5/Qm6 四红；编辑不保 status → Q16 红；
      卡头换回旧顺序 → Q2/Q3/Q8 三红。
    - 版本 app.js v87 / mobile.js v102 / tailwind v18 / sw v150。

78. **工作台「记一场活动」取消结束日期，只留结束时间**（2026-11-26，Jackson：「在工作台新增活动里取消结束日期选项，保留结束时间」）
    - 两端活动表单（电脑 `modalExtIncome` / 手机 `modalMobileExtIncome`）去掉结束日期输入框
     （`extEndDate` / `mExtEndDate`）及「留空=当天」标注，只留 `extEndTime` / `mExtEndTime`。
    - 保存时 `endDate` 直接取开始日期，不再读表单、不再校验「结束日期不能早于开始日期」；
      删掉「开始日期改了、结束日期跟着走」的联动监听。跨天演出（22:00 → 次日 01:30）
      仍走原有自动顺延（结束时间早于开始时间 → 顺延一天并 toast 说明）。
    - 数据结构不动：`externalIncomes` 的 `endDate` 字段保留，归一化与「跨天至」显示照旧；
      旧记录的跨天 `endDate` 不受影响。重复排课的 `inputRepeatEndDate` 是另一功能，不动。
    - 版本 app.js v88 / mobile.js v103 / sw v151。

79. **项目加默认时间 / 默认活动名称 / 默认活动类型，记活动时自动带入；记活动页结束时间与开始时间对齐**（2026-11-26，Jackson）
    - 项目表单（新建/编辑共用）新增四项，紧跟默认金额：默认开始时间 + 默认结束时间（`data-time24` 输入，
      与活动表单同一套输入格式化）、默认活动名称（文本框 + 既有活动名下拉候选）、默认活动类型（与活动表单
      同构的四枚 chips：演出/排练/伴奏/其他）。全是选填，不填 = 不带入。
    - 数据：`extProjects` 新增 `defaultStartTime / defaultEndTime / defaultActivity / defaultType`，
      `normalizeExtProject()` 归一（时间走与活动同一正则 `HH:MM`、非法归空；类型不在四项内归 `演出`；
      老项目缺字段时默认空时间、空名称、类型 `演出`）。同步走整对象，八个同步点不用改。
    - 记活动：新建时类型/活动名称/金额/开始/结束时间全部取项目默认值；编辑既有活动仍用它自己的值。
      默认金额的口径不变。`setExtProjectStatus()` 只改 `status`，不经过归一化，默认值不受影响。
    - 记活动页对齐：上次去掉结束日期后，结束时间输入框顶到了行首、与开始时间错开；给两端结束时间框
      加 `ml-auto` 顶到行尾，与开始时间输入框右对齐。只改位置，不改取值与保存逻辑。
    - 版本 app.js v89 / mobile.js v104 / sw v152。

80. **项目卡下层菜单加「快速记」：一点按默认值记一场，日期 = 今天**（2026-11-26，Jackson）
    - 位置：项目卡展开后的下层菜单，「记一场活动」旁边（桌面 `data-ext-quick`，手机 `data-mext-quick`，
      桌面另有 title 提示「按项目默认值直接记一场，日期=今天」）。
    - 行为：不打开表单，直接按项目默认值建一条新活动——类型 / 活动名称 / 金额 / 开始 / 结束时间
      全部取项目默认值，日期取点击当天，收款状态默认待收。没设默认值的那项就留空（与表单带入同一口径）。
    - 跨天与表单保存同一口径：默认结束时间早于开始时间（如 22:00 → 01:30）时，结束日期自动顺延一天。
    - 记完把月份游标挪回本月、把这张卡展开，不然「记完了看不到那条」；操作前 `pushUndo('快速记活动')`，
      点错可撤销。toast 形如「已快速记入：钢琴伴奏 · 11-26 · ¥800」（无金额时不带金额段）。
    - 版本 app.js v90 / mobile.js v105 / sw v153。

81. **云同步 405 修复：部署脚本跑错了工作目录，Functions 一直没上线**（2026-11-26，Jackson 截图报障）
    - 现象：手机点「快速记」后 toast「云端拒绝了这次同步（服务端 405），数据已存本机」。
      查实 GET /api/sync 返回的是 index.html（200），不是 JSON——函数根本没部署。
    - 根因：`pages_deploy.py` 调 wrangler 时没设 cwd，wrangler 在 `$HOME` 下找不到 `./functions`，
      两次部署都只上了静态文件。/api/sync 无函数承接时 GET 走 SPA 回退回 index.html（200），
      POST 则被静态层回 405。之前两次部署后只验了状态码 200，没验 body，被回退页骗过去了。
    - 修复：脚本改成 `cwd=<部署目录>` 再跑 wrangler（`custom.cloudflare` 的脚本与 CONNECTOR.md 已记），
      重新部署（55243743），线上验证：GET meta 回 `{"v":"..."}`、POST 测试 key 成功、读回一致，
      /api/ics 也有函数响应。手机本机数据没丢，下次记一笔/改一笔就会把整份快照推上云。
    - 教训：以后部署完必须验函数返回 JSON 正文，不能只看状态码；AGENTS.md 里这条就是凭证。
    - 版本未变（代码没改，只修了部署脚本），仍是 app.js v90 / mobile.js v105 / sw v153。

82. **工作台按老师独立：项目归属老师，合计/列表/记账都按老师分**（2026-11-26，Jackson）
    - 数据：`extProjects` 新增 `teacherId`，`normalizeExtProject()` 归一（空 = 未归属），整对象同步不用改。
      活动不另加字段，归属跟项目走（`projectId`）。
    - 迁移：老项目没 `teacherId` → 一律归任凌枫（用户口径：现有数据是任凌枫老师的）。按名找老师，
      任凌枫 / 任凌楓 / 含“凌枫”/“凌楓”都算；找不到就先留空（各视角都可见，编辑项目时再补），
      绝不能因为找不到人就把数据藏起来。迁移挂在 `migrateExtProjects()` 后面三个调用点（加载/拉取/广播）。
    - 视角：工作台顶栏加「老师」下拉（与财务页「查看视角」同口径，各自独立，不复用）。合计/已收/待收/
      平均、项目卡、活动明细全部只算该老师的；全校视角卡片上标负责老师名，单老师视角不标。
      没归属的老项目在任何视角都可见；孤儿活动（所属项目已删）只在全校视角出现。
    - 记账：项目表单新增「负责老师」必填项。新建默认当前视角的老师（全校视角时留空必选）；
      编辑用项目自己的老师。手机端老师登录态（`teacherSession`）时视角强制只看自己、下拉不显示，
      新建项目也锁死是自己。老入口兜底自动建项目时，视角是某老师就归该老师，否则留空等迁移。
    - 版本 app.js v91 / mobile.js v106 / sw v154。

83. **「正在上课」只在今天才标：别的日期同一时间段的课也被标成正在上课**（2026-11-27，Jackson 报障）
    - 现象：当前时间 10:12，课表上其它日期 10:00 的课也显示「正在上课」。
    - 根因：手机端 `resolveStatusKey()`（`js/mobile.js`，状态判定唯一口径）里 `live` 分支只比
      时间段（`nowHM >= startTime && nowHM < endHM`），没看 `isToday`；而 `due`（待消课）分支
      早就用 `isToday` 守住了。调用方传的 `isToday` 本来就是对的（周/月档选中日清单按
      `calSelected === todayStr`，首页今日课固定 true），是判定函数自己漏了这一半条件。
    - 修法：`live` 分支同样加 `isToday` 守门；非今天的课落回 `todo`（待上课），与 `due` 的
      口径一致。桌面端没有「正在上课」徽章（月视图只分已消课/请假/待上课），不用改。
    - 2026-11-27 已推送部署：GitHub 提交 5e6717a（本地与远程 SHA 一致），Cloudflare 部署
      b155664e（含 Functions bundle）；线上验证：生产站 app.js?v=92、mobile.js?v=107、
      下发的 mobile.js 里有修复后的那行、GET /api/sync?meta=1 回 JSON、POST/GET 探针
      （key=test_probe_20261127）往返通过。教训：同步探针 POST 必须在 URL 里带 `?key=探针key`，
      key 只从 URL 取、不从 body 取——不带会写进默认 `school_demo_2026`（本次误写后已按
      11-26 查到的内容原样恢复：仅 1 位老师张老师 t1、其余为空，版本号 1789722824423）。

84. **启动强制拉取盖掉没推上去的本地数据：pending 守卫只在内存里，重启就没了**（2026-11-27，Jackson 报障）
    - 现象：这周新记的数据回退了，旧数据还在；手机上看，电脑没开过；同步码是自己创建的（不是默认码）。
      自检：上次推送「从未」（只反映当前会话）、云端版本 v=1795745418818（= 当天 10:10:18）、快照 551 KB。
    - 根因链：① 11-23–25 推送失败（405 时期）→ 这周的数据只存在手机本地，云端还是旧快照；
      ② 启动时 `pullFromCloudSync(true)` 强制拉取、不看版本号，把本地这周的数据盖掉；
      ③ 随后延迟推送又把盖掉后的状态推回云端，手机和云端都只剩旧数据。防「本地没推完」的
      `pendingPushPayload` 守卫只在内存里，重启就丢了 —— 启动拉取撞上的正是这个空档。
      10:10 那次云端写入就是手机盖掉后推回去的，在部署（10:14）之前，部署不是触发原因；
      探针也没有关系（用户的码不是默认码，没碰到他的云端数据）。
    - 修法（两端同语义）：localStorage 里加持久 dirty 旗 `edu_scheduler_dirty`。
      `pushToCloudSync` 立旗（与 `pendingPushPayload` 同一处）；推成功才倒旗（期间又改了就留着，
      与 pending 的「期间又改了就把新的留着」同一条件）；换同步码时清旗（旧码的未推数据绝不能
      拦住新码的拉取）；`pullFromCloudSync` 与 BroadcastChannel 接广播时都先看这面旗，有旗就让路。
      启动时改为「有旗先推、再拉」：`if (isSyncDirty()) pushToCloudSync();` 在强制拉取之前，
      推调用会同步把 pending 立起来，后面的拉取看到它就让路；推成功后 15 秒轮询自会拉新数据。
      自检「待推送」也改成看 `pendingPushPayload || isSyncDirty()`，重载后不再谎报「无」。
      入口/加码/换码处的强制拉取不动 —— 刚加入一把码本来就要拉取那把码的数据。
    - 核对：`/tmp/sync-dirty-check.mjs`（状态机模拟，5 项全过）：① 事故重演新代码本地保住、云端补齐；
      ② 同一事故改前代码一定丢数据（护栏自检）；③ 干净时别处新数据仍能拉下来；④ 重载后仍推失败时
      本地安全、旗立着等重试；⑤ 换码后旧旗清掉、新码拉取正常。
    - 版本 app.js v93 / mobile.js v108 / sw v156。
    - 版本 app.js v92 / mobile.js v107 / sw v155。

85. **待补清单每行加「取消补课」按钮（2026-11-30，Jackson）**
    - 入口：桌面看板待补卡（`#dashMakeupCard`）与手机首页待补卡（`#mobileHomeMakeup`），
      每行在「排补课 / 改期」旁再给一个玫红底 mini 按钮「取消补课」（`.lm-mini-btn` + 内联
      `#fff2f4/#d5304f`，沿用站内「待补课」玫红，不新增 CSS 类、不走 Tailwind 重生成）。
    - 语义：`cancelMakeup(scheduleId)`（两端各一份，同语义）。点一下 = 这节假不补了：
      ① 源课 `needMakeup = false`，从待补池消失；② **已排定的补课课次一并删掉**（只删
      `status === SCHEDULED` 的计划课；排课不扣课时、已排课无流水，删了不退课时，见第 38 条）。
      与既有的 `setNeedMakeup(false)`（「取消补课标记」）的区别：那个只清标记，留下的补课课次
      会继续挂在日历上，之后被消课还会把源课核销成「已补课」，与「不补了」矛盾。
    - 守卫：只接受请假态源课；已被核销（`madeUpById`）的拒绝并 toast 提示先撤销那节补课。
      一次 `pushUndo` 包住整件事（删计划课 + 清标记），可撤销；toast 报删了几节已排补课。
    - 版本 app.js v94 / mobile.js v109 / sw v157。

86. **「取消补课」从列表移到排补课表单标题栏（2026-11-30，Jackson：列表按钮太占位置）**
    - 列表恢复单按钮：待补卡每行只剩「排补课 / 改期」，`cancelMakeup()` 函数本身不动，
      只是触发点从列表按钮改成排补课表单标题栏的删除图标。
    - 图标：排课弹窗标题栏右上角、关闭 × 左侧，玫红垃圾桶 `fa-trash-can`（桌面 `#btnCancelMakeup` /
      手机 `#btnCancelMobileMakeup`，`title="取消补课"`）。只在「安排补课」模式显示
      （`openScheduleModalForNew` / `openMobileScheduleModalForNew` 里按 `preset` 切显隐）；
      编辑模式隐藏（改期表单删课走底部删除按钮，源课回待补，见第 22 条，不改口径）。
    - 点击走 `handleCancelMakeupFromModal` / `handleCancelMobileMakeupFromModal`：
      读隐藏域 `#inputMakeupOfId` / `#inputMobileMakeupOfId` 拿源课 id，
      **先关表单再调 `cancelMakeup(id)`**（toast 才不会被弹层盖住）。
      语义与第 85 条一致：清标记 + 已排补课课次一并删，已核销的仍拒绝。
    - 版本 app.js v95 / mobile.js v110 / sw v158。

87. **工作台「完结待收款」单独成栏，放在主列表下方，绿色 + 打勾图标**（2026-12-08，Jackson）
    - 口径：只有 `status === 'done'` 的项目进完结栏；进行中（ongoing）与已归档（archived）留在主列表。
      完结栏是「位置」不是「状态」—— 点「完结」后项目移入该栏，点「收款并归档」后状态变 archived，
      自然回到主列表（灰色已归档），不用另写迁移逻辑。KPI 与列表标题仍按全量算（标题数 = 主列表 + 完结栏）。
    - 栏目空时整块不渲染（不留空标题占位），与待补清单第 25 条同口径；主列表空时仍给空态块
      （有完结项目时写「暂无进行中的项目」，否则沿用旧文案）。
    - 绿色用站内「已收」同款 `#047857`：栏目标题（`fa-circle-check` + 「完结待收款」+ `N 个项目 · M 场`）
      与卡内状态文案（`fa-check` + 「完成待收款」）都是它；`extProjectStatusMeta` 的 done 配色
      由琥珀 `#b45309/#fffbeb` 改成绿 `#047857/#ecfdf5`（只影响项目卡，`sm.bg` 本来就没人用）。
    - 卡片模板与事件绑定两端各抽成一份共用：桌面 `projectCardHtml` / `bindProjectCardEvents`
     （`renderPageWorkbench` 内），手机 `mobileExtGroupHtml`（`renderMobileWorkbench` 内）。
      完结栏里的卡仍可点开/编辑/快速记/收款并归档（同一套 `data-ext-*` / `data-mext-*` 入口）；
      「完结」按钮在 done 态本来就是 disabled 的，保持。手机端靠 `box.onclick` 事件委托，
      完结卡在 `box` 内就自动生效，不用另绑。
    - 老师视角（第 82 条）继续生效：完结栏里的项目同样按当前老师视角过滤（`scopedProjects` 切出来的
      `groups` 再分栏），全校视角卡片上标负责老师名；`extOpenOrgs` / `mobileExtOpen` 的展开态
      跟着项目走，完结前后不丢失。
    - 版本 app.js v96 / mobile.js v111 / sw v159。核对脚本 `tmp/done-section-check.mjs`。

88. **往日的待上课课显示「待消课」，不是「待上课」**（2026-12-22，Jackson 报）
    - 症状：昨天的课没点消课，今天翻回去看徽章还是黑底「待上课」。
    - 根因：手机端 `resolveStatusKey` 只在 `isToday` 时才判 `due`（待消课），
      看别的日期一律落 `todo`；桌面端月视图右栏徽章 / 事件行 title / 两端课程菜单
      状态文案同样只分已消课/请假/待上课三态，没看日期。
    - 口径：**日期 < 今天且状态 scheduled = 待消课**（课已上完、就差点消课）；
      今天按结束时间判（与 `pendingExpired` 一致）；未来才是待上课。
      `pendingIgnored`（手动忽略催办）不影响徽章口径，只影响催办列表。
    - 修法：手机 `resolveStatusKey` 加 `s.date < todayStr0()` → `due`；
      桌面月视图右栏徽章、事件行 title、两端课程菜单状态文案走 `pendingExpired()` 判待消课
      （徽章黄底 `#FDE68A/#7C4A03`，与手机 `lm-tag-due` 同色）。
    - 版本 app.js v97 / mobile.js v112 / sw v160。
