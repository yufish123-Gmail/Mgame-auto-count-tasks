# Mgame 自动加次数任务 · Agent 接手指南

维护 Windows 上的手机辅助程序。程序通过 ADB 读取已授权安卓真机的界面，根据任务进度完成浏览、游玩、听书和短剧任务，并核对领币次数。面向使用者的步骤见 [使用手册](README.md)，阶段规则和实测记录见 [交接说明](交接说明.md)。

开始工作时先读 [项目状态](项目状态.md)，核对最近回测、证据路径和待验证项。

本项目生成的计划、日志、截图及其他临时文件均保存在仓库目录内。计划用 `.planning/`，运行证据用 `runs/`。

## 接手后先做什么

1. 在仓库根目录检查 `git status --short --branch` 和 `git log -1`，同步前核对并保留本地修改。用 `adb devices -l` 确认手机在线，核对已解锁、1080×2400 竖屏和应用当前画面。只有一台已授权真机时程序会自行选择，多台时用 `-Serial` 指定。
2. 有历史截图时先用 `-Image <截图路径>` 离线检查。手机停在「我的」「领币页」或「加次数」时，可先运行下方的只读命令。只读模式只识别当前画面，屏幕之外的任务不在预览结果里。
3. 用户要求真机回测时，按当前任务状态续跑。优先通过程序保存的截图和日志判断执行效果。当前结论以 [项目状态](项目状态.md) 中的日期和证据为准。

```powershell
# 识别当前画面
powershell -NoProfile -ExecutionPolicy Bypass -File .\run.ps1

# 单独回测听书
powershell -NoProfile -ExecutionPolicy Bypass -File .\run.ps1 -Task listen30 -Execute

# 单独回测跳转登录 APP 领奖励，也可双击跳转登录APP领奖励.cmd
powershell -NoProfile -ExecutionPolicy Bypass -File .\run.ps1 -Task appjump -Execute

# 依次执行八个日常阶段
powershell -NoProfile -ExecutionPolicy Bypass -File .\run.ps1 -Task all -Execute

# 单独导航到游戏中心
powershell -NoProfile -ExecutionPolicy Bypass -File .\run.ps1 -OpenGameCenter
```

## 当前项目记忆

12 月 13 日 **8 个日常阶段全部结算**，次数 **100 → 228**。从首次启动到末轮扫描 **35 分 42 秒**，比上次快 55 秒，当天少 1 项 60 秒游戏。首页底栏适配后按 8/15 续跑优惠，10 秒浏览补扫已清除待验证记录，6 项全部到账。[12 月 13 日回测](项目状态.md#2026-12-13-真机效率回测)

同日独立 APP 跳转 **8/8**，用时 **3 分 24 秒**，次数 **228 → 247**。末图 `runs/20261213-005048-562699/screen-010-stage-end.jpg`。

12 月 12 日 **8 个日常阶段全部结算**，页面次数 **201 → 332**。含续跑共 **36 分 37 秒**，比 12 月 11 日长 1 分 40 秒。两天同为 8 项 60 秒游戏，当天阶段耗时降至 726.3 秒。优先关注优惠活动新弹窗耗时和 10 秒浏览领奖停在原次数的场景。[12 月 12 日回测](项目状态.md#2026-12-12-真机效率回测)

同日独立 APP 跳转完成 **8/8**，用时 **3 分 47 秒**，次数 **332 → 351**。本轮多出头条极速版且已核对到账。末图 `runs/20261212-094013-148817/screen-010-stage-end.jpg`。

12 月 11 日单进程 **34 分 57 秒**，**8 个日常阶段全部结算**，领币次数 **132 → 261**。比前一天长 2 分 24 秒，60 秒游戏由 6 项增至 8 项且发生界面恢复。相同轮数的好物和优惠活动耗时缩短。当天浏览识别和游戏退出优化已用截图回放及离线测试核对，主跑进程使用启动时的版本。[12 月 11 日回测](项目状态.md#2026-12-11-真机效率回测)

同日独立 APP 跳转 **7/7**，用时 **3 分 08 秒**，领币次数 **261 → 278**。猫耳 FM 本轮 +5 已核对到账，使用默认启动确认策略。最终截图为 `runs/20261211-010258-730296/screen-009-stage-end.jpg`。

12 月 10 日 **8 个日常阶段全部结算**，从首次启动到末轮扫描耗时 **32 分 33 秒**，最终 **337 次**。首轮中止后重新启动，程序随后独立执行。「浏览页面」首段被系统启动提示打断，末尾补扫切换广告后完成 5/5。相比 12 月 8 日完整回测快 36 秒，任务量有差异。记录整轮效率时保留恢复耗时、实际结算量和可比阶段数据。[12 月 10 日回测](项目状态.md#2026-12-10-真机效率回测) · [12 月 9 日回测及补跑](项目状态.md#2026-12-09-真机效率回测)

同日独立 APP 跳转结算 **6/7**，用时 **3 分 04 秒**，次数增至 **349**。剩余猫耳 FM +5 受到系统启动确认影响。复查以 `app_jump_progress`、`app_start_declined` 和最后截图为准。[独立任务证据](项目状态.md#2026-12-10-真机效率回测)

- **从游戏中心和新版书库返回**。`resume_browsing` 在已知前台活动中确认「玩游戏」「最近在玩」「好游推荐」后返回任务入口，记录 `resume-game-center`。`leave_novel_audio` 使用新版书库标题模板定位页面，再确认暂停键。两条路径均已真机验证。
- **从兑换商城返回**。`resume_browsing` 在 `MSCActivity` 中核对「兑换记录」「我能兑换的」「价格排序」后调用 `recover_mgame_main`。12 月 5 日真机记录 `resume-exchange-store`，并成功沿「我的 → 领币页 → 加次数」进入任务列表。
- **进任务列表前的切页**。`tap_verified` 可接收 `next_states`。入口快照短时不可识别时，最多复查 3 秒。已确认目标状态时记录 `entry_already_open` 并继续。12 月 10 日首轮在领币页与任务列表之间停止，该现场保存在 `runs/20261210-005815-186774/`，复查分支已通过离线回归。
- **橙色销量榜**。`is_ranked_promo` 先判断顶部色块，再用两处裁剪复核「销量榜」和「趋势榜」。沿用榜单计时结束复拍确认的规则。正样本为 `runs/20261210-005940-831222/screen-072-ad-recovery.jpg`，两张非榜单截图回放均被排除。
- **游戏版本弹窗**。`return_game60_panel` 在已确认小游戏前台时匹配新版弹窗文字。如果命中，沿用从主界面恢复的路径，回任务列表核对原任务。`screen-119-game-exit-control.jpg` 和 `screen-120-game-restore.jpg` 已做离线识别，正常游戏与任务列表截图均被排除。
- **小米启动应用弹窗**。`dismiss_app_start_prompt` 只处理 `ConfirmStartActivity`，从截图复核标题和按钮，点击唯一的「拒绝」并记录 `app_start_declined`。后续仍以列表进度和到账为准。离线回放确认了文字和位置，待带此修复的进程在真机重现弹窗时核对返回和结算。
- **游戏退出等待**。`return_game60_panel` 在按系统返回满 3 秒、前台仍为游戏容器且右上角退出模板高置信度匹配时提前点退出。其他画面继续走原等待和退场流程。以 `game60_back` 到 `game60_exit_tap` 配对计量，12 月 5 日 9 次平均 9.0 秒，12 月 6 日 11 次平均 5.5 秒。同轮游戏与插屏会影响用时。
- **腾讯视频广告页**。`close_ad_webview` 新增腾讯视频品牌模板，必须同时确认 `AD_WEBVIEW` 和可见 X，再在结算轮询内退出。以 `ad_webview_closed` 的 `ad-web-qqlive` 核对命中，奖励看后续结算。12 月 6 日取证 `runs/20261206-002310-258470/screen-060-ad-recovery.jpg`，截图回放和离线回归已通过。
- **重复浏览连续受阻**。`finish_task` 在同一轮连续两次关闭受阻广告且进度未增加时最多重开应用一次，记录 `browse_round_restarting`，重新读取同一任务进度。12 月 8 日在 3/5 真机触发并自动续跑至 5/5。全量任务耗尽该轮尝试时可延后阶段一次，该分支已通过离线测试。
- **多组重复浏览补扫**。全量流程中已延后的浏览组补扫未结算时，记录 `stage_unsettled` 和现场截图，继续其它待补扫组。最后集中报出未结算项。12 月 9 日原进程停在第一组补扫，本次修复已通过离线回归。
- **优惠活动落地判断**。`wait_for_page` 在等待落地时遇到已确认的系统启动提示，会拒绝提示并触发原有进度复核。真机记录 `app_start_declined` 后进入该轮的恢复路径。MRN 店铺的导航裁剪覆盖新版标签位置，使用真机截图回放确认识别。
- **月付与游戏退出**。关闭月付浮层后，`leave_browse10_month` 在新版活动中核对底页标题再返回。`resume_browsing` 也能从同一底页续跑，12 月 7 日真机已从 297 次续领至 299 次。时尚百货城在复杂背景上的白色退出标识由 `game60_exit_capsule` 追加白色轮廓匹配，现场截图回放通过。
- **跳转登录 APP**。`app_jump_cards` 分列识别 APP 名称并在同列匹配按钮。总数以 `app_jump_progress` 读取的页面为准。12 月 6 日书旗小说真机命中 `app_jump_waiting_for_startup`，开屏结束后重新计 10 秒，随后领取 +2 并核对到 7/7。纯黑等待分支通过离线验证。现场见 `runs/20261206-005857-116686/screen-008-app-jump-startup-ad.jpg`。
- **APP 名称 OCR 复用**。`app_jump_cards` 复用同一运行中上一次识别结果，条件是两列名称裁剪像素完全一致。按钮状态和坐标每次从新截图匹配。12 月 7 日日志 `runs/20261207-011906-624031/events.jsonl` 记录 20 次 `ocr_reused` 的 `app-jump-cards.png`。最终截图是同目录的 `screen-009-stage-end.jpg`。
- **APP 进度 OCR 复用**。`app_jump_progress` 仅在进度裁剪像素完全一致时复用上一次有效读数。识别结果不唯一或不合法时清除缓存，下一次重新调用 OCR。12 月 8 日真机日志 `runs/20261208-075132-249659/events.jsonl` 中，`ocr_reused` 的 `app-jump-progress.png` 出现 8 次，名称复用 20 次。最终截图为同目录的 `screen-009-stage-end.jpg`。
- **APP 启动确认**。`visit_app_jump` 遇到可识别的启动提示时执行系统弹窗的「拒绝」，记录 `app_jump_app_lock`，继续复查列表。12 月 9 日在 `runs/20261209-005115-026397` 实测遍历七个入口，均停在启动确认，进度 0/7。弹窗刚显示时最多追加一次复拍，等待分支通过离线验证。
- **本次启动确认授权**。明确获得处理对应应用的许可时，执行 `run.ps1 -Execute -Task appjump -AllowAppLaunch`，同样适用于 `page` 和 `goods`。只有系统启动确认、来源为美团且目标在该任务允许的名单内时，才选择「始终允许」。用 `app_start_allowed` 核对点击，用目标前台和后续任务进度核对计时与结算。上午补跑先用临时脚本验证授权流程，整合后的正式开关以离线回归与现场截图回放验证。
- **好物站内应用商店**。在好物广告跳转后的等待中，`browse_external` 用前台 `AD_WEBVIEW` 和应用商店标题识别站内落地。计时结束后复核页面和关闭键。12 月 8 日现场三次进了该页后等待外部应用超时，见 `runs/20261208-071817-862790` 中的 `screen-027-ad-recovery.jpg`、`screen-038-ad-recovery.jpg` 和 `screen-045-ad-recovery.jpg`。新增分支通过截图回放和离线测试，待同版式真机触发。
- **画中画遮挡**。12 月 4 日芒果 TV 的浮窗挡住「浏览页面领奖励」进度和按钮，首段停在 4/5。用户关闭浮窗后，常用入口按进度续跑到 5/5。重现时核对 `stopped` 和对应截图中的遮挡范围。[画中画现场记录](项目状态.md#2026-12-04-真机效率回测)
- **广告落地和退出**。`browse_external` 已真机验证微信画布广告活动的精确匹配、计时、返回和 +3 结算。`dismiss_ad` 在新截图已识别到奖励或任务列表时直接交回调用方，记录 `ad_changed_before_dismiss`。确认同一前台广告的关闭键持续被遮挡时，保存截图后使用一次系统返回，记录 `ad_dismiss_back`。启动活动向目标页切换期间的短间隔重新识别已通过离线测试。
- **空白广告页和应用商店提示**。`close_ad_webview` 核对广告活动、空白内容区和关闭键模板，并在点击前复核前台活动。12 月 1 日出现 `ad_webview_closed` 的 `ad-web-blank`，随后核对好物 4/10 并跑到 10/10。`wait_for_page` 在等待结算时对已确认的 `MARKET_AD_CARD` 保存 `settling-market-card` 截图并尝试返回一次。这一分支已做离线回归，待相同提示再次出现时验证。
- **直播退出**。`close_promo_live` 按当前截图优先关闭可见的关注浮层或商品层，再退出直播间。11 月 30 日真机记录 `live_close_tapped` 的 `follow_popup` 和 `room`，返回后从 3/15 续跑。`templates/live_products_close.png` 对应的 `products` 分支已用故障截图回放，待真机验证点击后返回和到账。
- **读数与结算复查**。`timed_count` 优先用 `count-digits.png` 匹配领币次数，歧义时回退到 Windows OCR。12 月 4 日记录 52 次 `reward_count_digits_matched`。`read_progress` 在常用处理失败后尝试识别深色笔画，同一任务的裁剪像素完全相同时才复用。奖励弹窗消失后，列表若仍显示上一轮，`finish_task` 记录 `round_progress_recheck` 并短时复拍。进度和领币次数仍未增加时才转入阶段恢复。该分支待同样延迟再次出现时做真机验证。
- **游戏回退与补跑**。`return_game60_panel` 确认回到首页活动时，走「我的 → 领币页 → 加次数」，记录 `game60_return_via_main`。12 月 4 日已验证这条路径返回并到账。`finish_games` 在后台计时后查找同一任务行。仍显示「去完成」时记录 `game60_settlement_recheck`，等待 5 秒并复拍，确认仍可执行才前台补跑。下轮触发时用 `game60_confirmed` 核对结果。
- **待验证与真实到账**。10 秒浏览首次触发验证时保存截图和任务行，记录 `timed_verification_deferred`。同一次执行中补扫时跳过该行的「去完成」。只有同一行实际领取并核对增量后才从待验证记录移除。12 月 1 日真机只出现一次「小象超市专属福利」验证，补扫领到 4 项其他奖励。最后的 `timed_verification_pending` 显示 `pending=1`，退出码 2。现场为 `runs/20261201-001646-679103/screen-104-verification-required.jpg`。
- **回测和取证**。以 `task_complete`、`game60_confirmed` 和 `timed_confirmed` 核对到账。连续播放另看 `timed_media_completed`。12 月 13 日核对了两种媒体前台连续计时和到账，日常末轮截图为 `runs/20261213-002633-417248/screen-109-stage-end.jpg`。改动后用项目 `.venv` 跑 `python -m unittest discover -s tests -q` 和 `python -m py_compile coin_helper.py tests/test_automation.py`，并检查 `git diff --check`。当前 99 项离线测试通过。

## 改哪里、怎么验证

- [coin_helper.py](coin_helper.py) 中的 `run_stages` 固定顺序。三个重复浏览任务在 `finish_task`，60 秒游戏在 `finish_games`，其余计时任务在 `finish_browse10` 和 `timed_media`。启动参数由 [run.ps1](run.ps1) 转发，界面模板在 `templates/`，Windows OCR 在 `read-progress.ps1`。
- 独立的 `appjump` 由 `-Task appjump` 显式启动。`visit_app_jump` 确认目标包名进入前台后连续计时 10 秒，中断则重新计时。返回后，`finish_app_jump` 核对「可领取」及页面显示的已完成项数和总数。暂无可用入口时最多等待并刷新两次，记录 `app_jump_settlement_wait`。当本轮已确认有效停留且刷新后仍无可用入口时，阶段最多重开 Mgame 一次，保留本轮已尝试的入口并记录 `app_jump_restart_mgame`。`app_jump_visit_elapsed` 记录计时，实际结算以 `app_jump_result` 和 `app_jump_progress` 为准。[真机回测记录](项目状态.md)
- 保留原任务的识别依据。浏览奖励按小字匹配。同一行出现下单奖励时，只处理浏览部分。短剧和听书在播放页计时。领奖前核对同一行的「可领奖」，领奖后核对实际次数增加。
- 遇到陌生页面时，用当前截图和前台活动确认页面类型与退出控件。若卡在广告或其他应用，先等当前运行停止，再用 `-ReturnMgame` 返回 Mgame 主界面。重新进入「加次数」后按实际进度续跑。
- 每次运行查看 `runs/<运行编号>/events.jsonl`。用 `stage_started` 找到出错阶段，用 `stopped` 或 `ad_recovery` 看原因。日志里的 `screenshot` 事件指向程序保存的截图，`screenshot_unavailable` 表示该画面未能保存。以 `task_complete`、`game60_confirmed` 或 `timed_confirmed` 结合截图核对结算。`stage_finished` 的 `elapsed_seconds` 可用于比较同阶段耗时，该事件也可能表示扫描后跳过。
- 提交前检查 `git diff --check`。代码有变化时先跑 Python 语法检查，再验证改动涉及的阶段。回测报告写明完成进度、实际到账次数、人工介入和日志路径。保留提交所需的局部模板，运行日志、完整截图和本机环境由 `.gitignore` 排除。

## 优化日志

### 2026-12-13

- `open_profile_from_main` 核对已确认主活动的最左底栏「首页」或「推荐」，同时定位右侧「我的」。实际续跑日志已记录 `recovery_profile_tab_tapped` 并回到 8/15 的优惠活动。
- `is_ranked_promo` 对紫色销量榜用紧裁剪再读标题，`is_store_detail` 在深色横幅覆盖宽裁剪时保留窄导航裁剪。`runs/20261213-001450-312393/` 的 `screen-076-ad-recovery.jpg`、`screen-078-ad-recovery.jpg`、`screen-084-ad-recovery.jpg` 和 `screen-093-stopped.jpg` 已通过正反例回放。
- `open_game_center` 先在已确认的游戏中心容器核对新版桌面入口弹窗的标题与 X，再确认首屏。匹配标题而找不到关闭键时仍按 OCR 核对旧版「不需要」。新版弹窗与正常首屏均用游戏中心项目保存的 12 月 12 日截图回放过。

### 2026-12-12

- `browse_external` 对已核对并关闭的启动提示使用 `app-start-declined` 单张截图。未识别的应用锁仍记录 `app-lock`。`wait_for_page` 在结算恢复前再核对 `APP_LOCK` 是否仍在前台，避免重开时覆盖已返回的奖励页。回归覆盖两条路径。
- 优惠活动的验证弹窗由已知验证容器和匹配的关闭键共同确认。程序保存 `promo-verification-dismissed`，仅关闭并返回。滑块、文字和图形验证的 4 张截图都通过 X 模板回放。
- `is_lowprice_promo` 兼容网页和小游戏前台组件，计时结束再确认标题。明确的好物广告网页错误沿用既有退出恢复。游戏券层由 `game60_coupon_close` 用标题和按钮成对识别。
- 10 秒浏览的原领取请求超时且余额未变时，由 `finish_browse10` 进入一次复查。`tap_browse10_row` 必须在新截图匹配原任务、领奖状态、奖励额和原次数才会重新点，日志为 `timed_claim_retried`。最终仍以 `timed_confirmed` 和次数增量为准。

### 2026-12-11

- `browse_external` 使用同一次前台组件查询判断应用和页面。默认策略仅为 `page` 和 `goods` 识别已打开的 `com.dragon.read.pages.main.MainFragmentActivity`。遇到其他活动或系统弹窗仍走原有恢复和授权规则。
- 复查广告入口时用 `landing` 及其后续 `confirmed` 或 `task_complete` 核对结果。误判样本见 `runs/20261211-002723-058672/screen-008-ad-recovery.jpg`，当时前台确认为番茄免费小说书城。
- 「暂不支持参与活动」提示由 `wait_for_page` 在优惠活动小游戏容器中识别，保存 `promo-activity-restricted` 并交给现有返回流程，随后由列表核对进度。取证见 `screen-091-ad-recovery.jpg`，同目录的正常优惠页及游戏页均未命中模板。
- `return_game60_panel` 同时识别「天降好运」标题和「我知道啦」才关闭券层。单次退出最多点击一次，保存 `game-coupon-dismissed`。`game60_update_ready` 补充「新版本已经准备好」提示，使用既有主界面恢复。截图回放为 `screen-108-game-restore.jpg`、`screen-139-game-restore.jpg`、`screen-149-game-exit-control.jpg`，均在同一运行目录。

### 2026-12-10

- 使用短时复查处理入口已打开时的页面状态变化。检查 `entry_already_open` 和后续阶段事件来区分正常续跑与阶段恢复。
- 以榜单标题和标签共同确认新增版式。只有在明确启用 `-AllowAppLaunch` 且确认美团发起时，才匹配快手极速版的启动提示。

### 2026-11-27

- `confirm_browse10_review_exit` 统一正常返回和续跑的评审团退场路径。模板未命中时，核对页面标题和「确认要离开吗」，再在弹窗左侧确认「确认离开」。识别到首页「开始评审」后只发送返回键。超时抛出 `LandingUnconfirmed`，交给已有的任务或阶段恢复。
- `read_ocr(..., reuse=True)` 用于评审团的弹窗标题、按钮和首页三个固定裁剪。缓存只保留当前运行中同名文件的上一次识别。输出模式和像素均相同才复用，并记录 `ocr_reused`。用依据现场截图还原的画面和原始裁剪回放三轮，启动 OCR 次数从 9 降至 3，用时从 6.02 秒降至 1.83 秒。此数据只涵盖重复识别。
- `browse10_landing` 识别两种已见的验证界面，记录 `verification_required`。`run_stages` 可把 10 秒浏览后置一次，随后 `finish_browse10` 暂缓需验证的「去完成」，处理其他可执行行。若同一行后来出现「可领奖」，只有 `timed_confirmed` 核对到账才撤销待验证状态。扫完仍有待验证行时记录 `timed_verification_pending`，流程保持未完成。
- 11 月 27 日现场已验证阶段后置、评审团弹窗识别和首页返回。新增的 OCR 复用、超时恢复、同阶段待验证处理已通过离线验证。42 项回归通过，下一轮真机重点核对 `ocr_reused`、实际待验证项和整体恢复耗时。历史运行证据见 [项目状态](项目状态.md#2026-11-27-真机效率回测)。

### 2026-11-26

- `Vision` 先确认优惠活动标题，再在同一行匹配「浏览 5 秒得 +3」的小字和按钮。`browse_one` 从点击前的同一帧读取时长，传给站内落地页计时。日志中的 `landing.duration=7` 表示 5 秒要求加 2 秒余量。普通优惠广告弹窗仍按 10 秒要求留足时间，全屏广告沿用各版式的计时规则。
- `finish_games` 在后台计时后先找同一游戏的「可领奖」。仍找不到时，只有重新核对到同一行的「去完成」才补跑一次前台。检查 `game60_foreground_retry`、`game60_foreground_started` 和 `game60_timer_elapsed` 的 `mode=foreground`，最终用 `game60_confirmed` 核对 +3。前台组件切换时不记录计时完成。
- 本轮通过程序单独前台补跑百货城，70 秒后核对 112 → 115。日常入口从后台失败自动切换到前台的完整路径仍待回测。微博已加入好物广告落地页列表，尚待该广告再次出现时验证新识别分支。
- 8 个阶段分段结算，最终 140 次，总耗时 37 分 02 秒。比较耗时时保留首次启动、恢复与续跑之间的时间，并核对当天任务数量。37 项离线测试通过，日志目录和最终截图见 [项目状态](项目状态.md#2026-11-26-真机效率回测)。

### 2026-11-22

优化以 Python 程序自主执行和恢复为主。直接入口为 `python coin_helper.py --execute --task all`，也兼容既有 `run.ps1` 和 CMD 入口。解释器需安装 requirements.txt 中的依赖。本机已创建项目 `.venv` 并安装依赖，可用 `.\.venv\Scripts\python.exe` 直接执行或由启动器自动选取。11 月 21 日使用的相邻环境路径保留作历史记录。

- `run_stages` 对 `ForegroundChanged`、`CaptureUnavailable`、`LandingUnconfirmed`、`CountUnreadable` 增加阶段级恢复。每阶段最多执行 3 次，恢复时记录 `stage_recovery` 的 `attempt` 和 `reason`，保存截图后调用 `recover_mgame_main`，重新执行当前阶段并读取实际进度。此前阶段不会重新运行。内部原有按轮、按任务重试仍存在，各自遵守现有上限。
- `stage_finished.recoveries` 是阶段级恢复次数，结合 `elapsed_seconds` 对比效率。达到第三次失败、恢复主界面失败或其他停止条件时，会沿正常入口记录 `stopped` 并以退出码 2 退出。到账不符的普通 `Stop` 不会由阶段恢复自动重试。
- `wait_for_page` 的结算等待最多关闭 3 层已识别 WebView，每次成功匹配关闭后刷新等待截止时间。即使关闭无效，次数也有上限。
- 外部浏览、10 秒浏览、游戏桌面计时和媒体播放在确认目标后设定单调时钟截止时间，将取证截图耗时纳入等待。游戏只等待剩余时长。媒体结束前再次核对前台组件。后续比较耗时时应同时核对真实等待区间与奖励证据。
- 离线 `--image` 模式对所有任务统一调用 `check_size`，尺寸不符会返回错误，避免计时任务预览误报 0 项。

发布前执行 `python -m unittest discover -s tests -v`，以及 `git diff --check` 和 Python 编译。测试模拟阶段恢复、错误类型、已处理阶段跳过、广告页关闭上限、截图耗时与计时中断，不连接手机。用现场截图补查直播退出和听书签到浮层定位。此次优化尚未完整真机回测，下一轮继续验证听书完整播放和无需重启的整条流程，并对比约 43 分钟的历史整轮用时。

### 2026-11-21

本次真机回测从同步的 `e1215b2` 开始，首段与续跑合计约 43 分钟。浏览页面 5/5、好物 10/10、优惠活动 15/15；60 秒游戏 7 项，各 +3；浏览 10 秒 5 项，各 +2；20 秒游戏 4 项，依次 +1、+2、+2、+1；听书和短剧各 +2。最终截图为 229 次。首次运行在直播退出时中断，Agent 修改程序后重启一次全流程，随后按实际进度跳过已完成阶段，正常退出。

- 首段日志为 `runs/20261121-002049-919055/events.jsonl`，包含前三项浏览的进度和直播停止原因。完整现场图 `live-exit-diagnostic.png` 可用于退出键回归。
- 直播单独恢复记录为 `runs/20261121-003144-068178`。续跑日志为 `runs/20261121-003152-345517/events.jsonl`，以 `all_stages_finished` 和退出码 0 结束。最终次数截图为 `screen-097-stage-end.jpg`。
- 听书现场 `screen-090-ad-recovery.jpg` 显示签到浮层下移。该轮未确认播放，自动恢复后平台显示可领奖，已核对 225 → 227。短剧有 `timed_media_started` 的连续 62 秒计时，到账 227 → 229。

本次启动通过 `-Python` 指定相邻项目的环境。本地可复用以下命令，先运行预览，再按用户授权执行任务。

```powershell
$python = (Resolve-Path '..\Mgame-FCash-auto-tasks\.venv\Scripts\python.exe').Path
powershell -NoProfile -ExecutionPolicy Bypass -File .\run.ps1 -Python $python
powershell -NoProfile -ExecutionPolicy Bypass -File .\run.ps1 -Python $python -Task all -Execute
```

后续优化在真机任务已完成后做离线回归。

- `Vision.match(..., white_mask=True)` 复用模板匹配和候选唯一性检查，以 220 的阈值提取白色控件。直播仍先使用原灰度模板，失败后在固定右上角区域以 0.94 匹配白色 X。点击前复核直播组件，识别失败抛 `LandingUnconfirmed`，由 `finish_task` 已有的最多四次尝试恢复和核对进度。
- 直播点击记为 `live_close_tapped`。该事件只证明已发送点击，退出结果结合后续前台组件和结算确认。
- 听书签到标题搜索范围扩展至 y=475～700，关闭键纵向区域由匹配到的标题决定。已识别浮层但找不到关闭键时，明确记录失败并转入有限恢复流程。点击前检查阅读器组件，`novel-popup-close-attempt` 保存现场，`novel_popup_close_tapped` 记录点击。
- `novel_playback_confirmed` 表示看到了暂停控件，`timed_media_started` 表示开始等待，新增 `timed_media_completed` 表示前台计时循环完整结束。`timed_confirmed` 继续只记录到账。旧日志可能没有新事件，回看历史时按当时版本解释。

下次任务重置后优先跑 `-Task listen30 -Execute`，核对关闭签到浮层、播放确认、连续 32 秒、退出及 +2 到账。直播恢复调整和听书浮层调整均需补下一轮真机覆盖。手机操作沿用程序执行，Agent 根据保存截图修改后续跑。

### 2026-11-20

- `finish_task` 在每轮按进度确认，末轮才额外读取次数。若末轮恢复后已找不到任务行，先确认完整扫描过列表，再核对次数增量，用 `final_row_removed` 记录证据。普通轮次可用 `progress` 和 `task_complete` 核对。
- `Phone.frame` 对短暂无图做有限重试。应用锁导致的前台切换交给已有广告恢复流程，先用 `ad_recovery` 截图判断落地页，再核对实际进度。
- `confirm_reward_count` 统一 60 秒游戏和其他计时奖励的到账判断。用 `reward_count_retry` 中的 `expected`、`observed` 和 `attempt` 对照独立编号的 OCR 图片。末轮浏览的行消失校验仍按该阶段自己的奖励核对。
- `open_game_center` 复用 Windows OCR 的坐标输出。用 `navigation-ocr-*.png` 对照 `game_center_link_tapped`、`game_center_desktop_prompt_tapped`、`game_center_ready`。只有首页标题和栏目均识别到，且桌面入口提示已消失，才记录就绪。两条手机流程按顺序接力。
- 11 月 20 日真机分段跑完 8 个阶段，最终次数 261。听书直接结算 +2，仍需验证插屏恢复后完整播放。后续整理以历史截图和模拟流程验证，下一次真机重置时重点核对单次全流程、末轮恢复和听书计时。
