# 更新日志 / Changelog

[中文](#中文) | [English](#english)

---

## 中文

> 版本规则：每次更新都会提升版本号，并打对应 `vX.Y.Z` 标签发布。

### v0.2.4

**新增功能**
- 线路网导航（先导航再通行）：把已加载的 IR 轨道构建成轨道拓扑图（端点合并成关节、轨段为边），任务启动与每次到站先在图上寻路再出发；无路径**提前报错**并取消任务。
- 道岔与转车台自动为列车通路：路径经过道岔时提前把对应道岔控制盒切换到直行/转弯（输出保留到下一次请求）；列车停上路径中的转车台后自动把转台旋转到**下一路径方向**再继续。
- 区块自动加载/卸载：运行中列车沿规划路径前方强制加载区块，通过后释放（类似机械动力火车的做法）。

**优化与修复**
- 修复「正常直线也会取消任务」：旧的直线距离无进度判定不再作为主要依据，仅放宽为兜底（约 60 秒 / 128 格）。
- 柴油油温自适应：120~142°C 区间按温度趋势**逐档**收油门（仍在上升→降低一档；不上升/开始下降→保持），降到 120°C 以下恢复速度环控制；≥142°C 才自动熄火冷却，105°C 自动重启。
- 「前往站台」寻路失败会向玩家报错，而不是静默无反应。

### v0.2.3

**新增功能**
- 道岔控制盒（方块）：紧贴 IR 道岔分支轨道方块放置，通过红石 15 走 IR 原生通道控制道岔（有红石=转弯，无红石=直行）；放置时校验相邻 IR 轨道及其道岔归属，无效放置自动退回并提示。
- 道岔控制盒三种模式：直行 / 转弯 / 自动（自动路线翻转红石，输出保留到下一次请求）；右击方块打开配置界面；控制需要 OP 权限等级 2。
- 便携式调度台（物品）：手持右键直接打开调度台界面，与放置式调度台同一 UI。

**优化与修复**
- 调度台岔路控制与地图选点改为选择**道岔控制盒**，选中后可用「直行」「转弯」「自动」按钮控制并显示模式与红石输出状态；控制时自动清除 IR 道岔旧的强制状态（switchForced=NONE），保证红石通道生效。
- 自动路线岔路控制改为翻转道岔控制盒红石输出，不再直接写 IR 强制状态。
- 修复油温与节流阀打架：热力保护只输出状态（停车 / 油门上限 / 滑行），由速度环作为油门与制动的唯一写入者统一执行，消除两套控制每 tick 互相覆盖。

### v0.2.2

**新增功能**
- 掉头重构为调度排班表中的**独立操作项**：可与停靠站一起添加、上移 / 下移 / 删除，例如「A站停靠 → 掉头 → B站停靠」；启动路线前会校验每个掉头项已选择位置。
- 指定位置掉头（主方案）：在排班表选中掉头项后打开地图选掉头点，地图自动高亮这一段起点（上一停靠停车点）与终点（下一停靠停车点）；列车到达后停稳并切换换向器（前进/后退取反），随后自动继续下一项。
- 转车台掉头（次级方案，效率较低）：掉头项可切换为「转车台」方式；地图渲染 IR 转车台并在转台中心显示白色选择方块；列车开上转车台停稳后自动请求转台旋转 180°，旋转完成后继续下一项。

**优化与修复**
- 修复此前设置的掉头点在启动「前往站台」或启动排班表时被新任务重置、导致仍提示「不掉头无法到达」的问题。
- 移除调度台旧的「地图选掉头点」按钮，掉头配置统一集中到排班表；无法到达检测与报错停车取消任务行为保留并更新提示。

### v0.2.1

**新增功能**
- 所有地图界面（调度台 / 排班表地图选点器、站台编辑器）统一俯视渲染 IR 列车真实模型。
- 无法到达检测：持续行驶约 30 秒且行驶超过 64 格仍无明显靠近目标时广播报错、停车并取消当前任务（释放站台 / 区间预约并停止对应运单）。
- 地图指定掉头点（旧版入口，已在 v0.2.2 改为排班表掉头操作项）：调度台选中列车后在地图铁路位置选点，列车到点停稳并切换换向器后继续前往目标。

**优化与修复**
- 进入地图默认以玩家为中心，不再自动跳到最近目标（可用「重置视图」回到玩家）。
- 停车算法改为按剩余距离与当前速度计算制动距离（v²/(2a)），进入制动距离后一次拉满制动并保持到停稳，消除刹车与油门来回交替；热力保护期间调度引擎不再与速度环争抢油门 / 制动。

### v0.2.0

**新增功能**
- 调度台岔路控制：在地图上点击 IR 轨道道岔节点位置的白方块选择岔路，可手动「直行」「转弯」「自动」并显示强制状态与当前生效方向（修改需要 OP 权限等级 2）。
- 自动路线岔路控制：自动调度 / 运单列车接近前方 IR 道岔时，按当前目标方向与道岔直行轴的夹角自动选择直行或转弯；通过后约 3 秒恢复为「自动」；玩家手动强制的岔路优先。
- 区间占用自动限速：前方 80 格内闭塞分区被其它列车占用或预约时，自动调度列车限速降至配置值（默认 25 km/h，0 为禁用）；新增命令 `/irdispatch section speedlimit [km/h]` 与配置 `section.occupancySpeedLimitKmh`。

---

## English

> Versioning: every update bumps the version number and pushes a matching `vX.Y.Z` tag for release.

### v0.2.4

**New Features**
- Rail-network navigation (navigate first, then travel): loaded IR track is built into a track topology graph (endpoints merged into junctions, rails as edges); tasks plan a route on the graph before departing and re-plan at every stop. No path cancels the task **in advance** with an error.
- Switches and turntables now clear the way automatically: when the route passes a switch, the linked Switch Control Box is pre-set to Straight/Turn (output kept until the next request); when a train stops on a turntable on its route, the table rotates to align with the **next path direction** before continuing.
- Automatic chunk load/unload: running trains force-load chunks ahead of the planned route and release them once passed (similar to Create's trains).

**Improvements & Fixes**
- Fixed trains being cancelled on perfectly straight track: the old straight-line no-progress check is no longer the primary logic and is only kept as a relaxed fallback (~60 s / 128 blocks).
- Adaptive diesel temperature control: within 120–142°C the throttle is stepped down **notch by notch** while the temperature keeps rising, held once it stops rising/falls, and normal control resumes below 120°C; the engine is only shut down at ≥142°C with auto-restart at 105°C.
- "Go to Platform" now reports the error when route planning fails instead of doing nothing.

### v0.2.3

**New Features**
- Switch Control Box (block): place it against an IR switch branch track block and it drives the turnout through IR's native redstone channel (powered = TURN, unpowered = STRAIGHT); placement validates the adjacent IR rail and its switch membership, and invalid placements are reverted automatically.
- Three modes for the box: Straight / Turn / Auto (the automatic route flips the redstone; the output is kept until the next request); right-click the block to open its config screen; control requires OP level 2.
- Portable Dispatch Desk (item): right-click while holding it to open the dispatch desk UI, same screen as the placed block.

**Improvements & Fixes**
- Dispatch Desk switch control and map picking now target **Switch Control Boxes**, with Straight/Turn/Auto buttons and mode/redstone status shown; controlling clears the IR switch's old forced state (switchForced=NONE) so the redstone channel takes effect.
- Automatic route switch control now flips the box's redstone output instead of writing IR forced states directly.
- Fixed oil temperature fighting the throttle: thermal protection only outputs state (hold / throttle cap / coast) and the speed governor is the single writer for throttle and brake.

### v0.2.2

**New Features**
- Turnarounds are now independent items in the Schedule Board: add, reorder and delete them alongside stops, e.g. "Stop at A → Turnaround → Stop at B"; starting a route validates that every turnaround item has a chosen position.
- Turnaround Point (primary): select the turnaround item and pick the point on the map; the map automatically highlights this segment's start (previous stop point) and end (next stop point). The train stops, flips its reverser (forward/backward), and continues to the next item automatically.
- Turntable turnaround (secondary, slower): switch the item's mode to Turntable; the map renders IR turntables with a white selection square at the table center. The train stops on the turntable, the table is automatically rotated 180°, and the route continues after rotation.

**Improvements & Fixes**
- Fixed previously set turnaround points being reset when starting Go-to-Platform or starting a waybill (which caused "unreachable without turnaround" despite a set point).
- Removed the old Dispatch Desk "Pick Turnaround Point on Map" button; turnaround configuration now lives entirely in the Schedule Board. Unreachable detection and error/stop/cancel behavior are retained with updated messages.

### v0.2.1

**New Features**
- All map screens (Dispatch Desk / Schedule Board map picker and Platform Editor) now render IR rolling stock models top-down.
- Unreachable detection: moving for about 30 seconds and over 64 blocks without meaningful progress toward the target broadcasts an error, stops the train and cancels the current task (releasing platform/block reservations and stopping the waybill).
- Map-selected turnaround point (old entry point, replaced by the Schedule Board turnaround item in v0.2.2): select a train in the Dispatch Desk and click a railway position on the map; the train stops there, flips its reverser and resumes toward the target.

**Improvements & Fixes**
- Opening a map now centers on the player by default instead of jumping to the nearest target ("Reset View" returns to the player).
- Stopping now computes braking distance from current speed and remaining distance (v²/(2a)), applies full train brake once and holds it until stopped; thermal protection no longer fights the speed governor during holds.

### v0.2.0

**New Features**
- Dispatch Desk switch control: click the white square at an IR track switch node on the map to select it, then use Straight, Turn or Auto with forced state and current effective direction shown (OP level 2 required to change).
- Automatic route switch control: auto-dispatched/waybill trains approaching an IR switch choose Straight or Turn by comparing the current target direction with the switch's straight axis; switches return to Auto about 3 seconds after passing; manually forced switches take priority.
- Automatic section occupancy speed limit: when a block section ahead (within 80 blocks) is occupied or reserved by another train, the train's speed limit is reduced to a configured value (default 25 km/h, 0 disables); new command `/irdispatch section speedlimit [km/h]` and config `section.occupancySpeedLimitKmh`.
