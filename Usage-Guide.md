# 使用指南 / Usage Guide

[中文](#中文) | [English](#english)

---

## 中文

本指南按实际操作顺序介绍 IRDispatch 的全部功能：从建立车站站台，到编排路线、控制道岔、装卸补给，再到热力保护与线路网导航。

### 1. 安装与依赖

| 项目 | 要求 |
|---|---|
| Minecraft | 1.12.2 |
| Forge | 14.23.5.2846 及以上 |
| Immersive Railroading | 1.12.2-forge-1.10.0 及以上 |
| UniversalModCore | IR 的运行依赖 |
| TrackAPI | IR 的运行依赖 |

客户端与服务端都要安装本模组 jar（见 [Releases](https://github.com/John-is-playing/IRDispatch/releases)）。

### 2. 可用方块与物品

| 名称 | 类型 | 说明 |
|---|---|---|
| 调度台 | 方块 | 右击打开调度台界面 |
| 便携式调度台 | 物品 | 手持右键直接打开调度台界面（无需放置方块） |
| 站台编辑器 | 物品 | 右击打开可视化地图，用于框选车站 / 站台区间与设置停车点 |
| 区间信号机 | 方块 | 可切换 SIGNAL（区间信号）/ CROSSING（道口控制盒）两种模式 |
| 道岔控制盒 | 方块 | 紧贴 IR 道岔分支轨道放置，用红石走 IR 原生通道控制道岔 |

当前版本未提供生存模式合成配方，可在创造模式物品栏获取，或由服务器管理员发放。

### 3. 建立车站与站台

1. 手持**站台编辑器**右键打开可视化地图（真实地形贴图 + IR 轨道模型）。
2. 输入车站名 → 「新建」；选中车站 → 「框选车站区间」→ 在地图上点两次选 A / B 点。
3. 输入站台名 → 「新建」；选中站台 → 「框选站台区间」→「设停车点」→ 在地图上点击轨道方块。
4. 一个车站可以包含多个站台；每个站台需要各自的区间与停车点。

地图操作：左键拖动平移、滚轮缩放（0.25~128 像素/格）、「重置视图」回到玩家位置；**只有点击范围左上角的白色方块才会选中**，点击范围框本体无效；ESC 或「返回」取消。

### 4. 调度台：手动控制与单次任务

右键调度台（或手持便携式调度台右键）打开界面：

- **左侧列车清单**：点击选中车辆，右侧显示速度、油门、制动、换向、锅炉 / 油温、载货、汽笛 / 铃等状态。
- **手动控制**：油门 / 制动用输入框填写（0~1）；「前进 / 空挡 / 后退」切换换向器；「汽笛」「铃」为开关按钮（再次点击关闭）；「引擎开关」「紧急制动」。
- **地图选择站台**：点击后在地图上点站台范围左上角的白方块选站台。
- **前往站台**：选中列车后点击，列车自动换向、加速、按制动距离一次拉满制动进站停靠；找不到路径时会提示原因并取消任务。
- **取消自动**：取消该列车的自动任务并释放站台 / 区间预约。

### 5. 调度排班表：编排路线

调度台右上角「排班表」打开。界面随窗口自适应，路线列表与停靠表支持滚轮与右侧翻页箭头。

| 操作 | 步骤 |
|---|---|
| 新建路线 | 「新建路线」→ 输入车次号，或先「地图选择车辆」自动生成 / 沿用车次号 |
| 绑定车辆 | 选中路线 → 「地图选择车辆」→ 「绑定所选车辆」（车次号写入 IR 车辆的 tag） |
| 添加停靠 | 「地图选择站台」→ 「添加停靠」；选中某站可设置停站秒数、限速、通过开关 |
| 调整顺序 | 选中停靠行 → 「上移」/「下移」/「删除停靠」 |
| 运行 | 「启动」/「停止」；「循环」开关决定跑完一圈后是否回到第一站 |

**掉头操作项**：需要列车换向时，在停靠序列中插入独立的掉头项（例如「A站停靠 → 掉头 → B站停靠」）。

- 「添加掉头」新增一个掉头项，默认方式为**指定位置**（主方案）。
- 「方式: 指定位置 / 转车台(次级)」切换掉头方式；切换方式后需要重新选择位置。
- 「地图选掉头点」：地图会高亮这一段的**起点（上一停靠停车点）**与**终点（下一停靠停车点）**，在铁路上点击选择位置；列车到达后停稳并切换换向器（前进 / 后退取反），随后自动执行下一项。
- 「地图选转车台」：地图渲染 IR 转车台并在转台中心显示白色选择方块；列车开上转车台停稳后自动把转台旋转 180°（次级方案，效率较低）。

启动路线前会校验每个掉头项是否已选择位置，未选择的会提示。

### 6. 道岔控制盒

IR 原生的道岔是**二值红石通道**：有红石 = 转弯，无红石 = 直行。本模组的**道岔控制盒**用红石 15 走这条原生通道。

1. 把道岔控制盒放在**紧贴 IR 道岔分支轨道方块**的位置（侧面 / 上面 / 下面皆可）。放置时会校验相邻轨道是否属于道岔分支，位置不对会自动退回并提示。
2. 右击方块打开配置界面：
   - **直行**：不输出红石 → 道岔保持直行；
   - **转弯**：输出红石 15 → 道岔转为转弯；
   - **自动**：由自动路线按规划路径翻转红石，**输出保留到下一次请求**。
3. 调度台「地图选道岔盒」可在地图上点选控制盒（白色方块），再用「直行 / 转弯 / 自动」按钮远程控制，并显示当前模式与红石输出状态（需要 OP 权限等级 2）。

控制道岔控制盒时会自动把该 IR 道岔旧的强制状态清回自动，保证红石通道生效。

### 7. 信号机与道口控制盒

1. 放置**区间信号机**，右键切换模式：
   - **SIGNAL（区间信号机）**：绑定区间（手持站台编辑器先框选 A / B）后，区间被列车占用时输出红石 15，自动调度列车会在红灯前停车；
   - **CROSSING（道口控制盒）**：设置触发半径与离开保持时间，列车进入半径即输出红石 15，用于驱动玩家自建或其它模组的道闸、灯、铃。
2. 区间占用自动限速：前方闭塞区间被其它列车占用或预约时，自动调度列车的限速会降到配置值（默认 25 km/h，0 为禁用）。

### 8. 装卸载与能源补给

在排班表的停靠项上可添加动作：

- **装货 / 卸货**：站台容器 ↔ 货车车厢，过滤支持 `*`、物品 ID、矿词 `ore:xxx`；
- **加油 / 加水**：柴油机车按 IR 燃料表补油（支持 IE 燃油、生物柴油等），蒸汽机车补水与煤。

站台会自动分配：目标站台被占用时改到同站空闲站台；全站满位时在站前等待并周期重试。

### 9. 热力自动控制

热力保护只输出状态（要求停车 / 油门上限 / 滑行），由速度环作为油门与制动的唯一写入者统一执行，因此不会出现油门与制动互相拉扯。

- **蒸汽机车**：停稳起步前蓄压到最大气压的 70%；运行中低于 45% 限牵引、低于 25% 制动等待蓄压；炉温 ≥135°C 限牵引、≥145°C 强制停车；水量 ≤30% 限牵引、≤20% 强制停车。
- **柴油机车**：油温 ≥120°C 进入自适应区间 —— 只要温度仍在上升就**逐档收油门**，不再上升或开始下降时保持当前档位；降到 120°C 以下恢复正常控制；≥142°C 才自动熄火冷却，≤105°C 自动重启，暖机到 75°C 以上才允许牵引。
- 默认只作用于自动调度 / 运单列车；可用 `/irdispatch thermal global on|off` 或配置切换为全局保护（包含手动驾驶机车，安全优先）。

### 10. 线路网导航与自动通路

- **先导航再通行**：任务启动与每次到站都会先在轨道拓扑图上寻路，找到路径才出发；**没有路径会提前报错**并取消任务，而不是让列车盲目开出去。
- **道岔自动为列车通路**：路径经过道岔时，会提前把对应道岔控制盒切到需要的方向。
- **转车台自动为列车通路**：列车停上路径中的转车台后，自动把转台旋转到与**下一段路径方向**对齐再继续。
- **区块自动加载**：运行中列车沿规划路径前方自动加载区块，通过后释放，无需玩家手动加载。
- **兜底检测**：若长时间（约 60 秒 / 128 格）无法接近当前目标，仍会报错停车并取消任务（轨道被破坏或改动时触发）。

### 11. 命令速查（OP 权限等级 2）

```text
/irdispatch settag <车次号>                          给 16 格内最近的车辆设置车次号
/irdispatch station create <名字> | list | remove <名字>
/irdispatch platform add <车站> <站台名>              需手持站台编辑器并已框选区间
/irdispatch platform stop <车站> <站台名>             看向轨道方块设置停车点
/irdispatch platform list | remove <车站> <站台名>
/irdispatch waybill create <车次号>
/irdispatch waybill addstop <车次号> <车站> <站台> [停站秒数] [pass]
/irdispatch waybill action <车次号> <站序号(从1起)> <load|unload|fuel> <过滤> <数量>
/irdispatch waybill list | start <车次号> | stop <车次号> | remove <车次号>
/irdispatch signal bind signal                        对着信号机执行，区间取手持站台编辑器 A/B
/irdispatch signal bind crossing [半径]               对着信号机执行，设为道口模式
/irdispatch thermal [status] | global <on|off>
/irdispatch section speedlimit [km/h]                 查看/设置区间占用自动限速（0=禁用）
```

### 12. 配置项

配置文件位于 `config/irdispatch.cfg`：

| 键 | 默认 | 说明 |
|---|---|---|
| `thermal.globalProtection` | false | 是否对所有机车（含手动驾驶）启用热力安全保护 |
| `section.occupancySpeedLimitKmh` | 25.0 | 区间被占用时自动调度列车的限速（0 禁用） |

### 13. 常见问题

- **放上道岔控制盒就被退回**：必须紧贴 IR 道岔分支轨道方块，且相邻轨道要属于道岔分支。
- **道岔不切换**：确认道岔的 `switchForced` 没有被其它工具固定（控制盒控制会自动清除）；IR 道岔本身有方向性，从反方向进入即使状态正确也可能不拐弯。
- **提示无法到达**：线路网只覆盖已加载的轨道，前方区块太远时可能搜不到路径；列车靠近后重试即可。
- **排班表启动了但车不动**：检查车辆是否已绑定车次号、引擎是否已启动、燃料是否充足。

更详细的问题排查见 [常见问题](FAQ)。

---

## English

This guide walks through IRDispatch feature by feature, in the order you actually use it: creating stations and platforms, planning routes, controlling switches, cargo and fuel automation, thermal protection, and rail-network navigation.

### 1. Installation & Requirements

| Item | Requirement |
|---|---|
| Minecraft | 1.12.2 |
| Forge | 14.23.5.2846 or newer |
| Immersive Railroading | 1.12.2-forge-1.10.0 or newer |
| UniversalModCore | Required by IR |
| TrackAPI | Required by IR |

Install the mod jar on both client and server (see [Releases](https://github.com/John-is-playing/IRDispatch/releases)).

### 2. Blocks & Items

| Name | Type | Description |
|---|---|---|
| Dispatch Desk | block | Right-click to open the dispatch desk screen |
| Portable Dispatch Desk | item | Right-click while holding it to open the dispatch desk screen — no block needed |
| Platform Editor | item | Right-click to open the visual map for boxing station/platform regions and setting stop points |
| Block Signal | block | Switches between SIGNAL (section signal) and CROSSING (crossing box) modes |
| Switch Control Box | block | Place against an IR switch branch track; drives the turnout through IR's native redstone channel |

No survival crafting recipes are provided; obtain them from the creative inventory or via server administration.

### 3. Creating Stations & Platforms

1. Right-click with the **Platform Editor** to open the visual map (real terrain textures + IR track models).
2. Enter a station name → **New**; select the station → **Box Station Region** → click A/B on the map.
3. Enter a platform name → **New**; select the platform → **Box Platform Region** → **Set Stop Point** → click a track block on the map.
4. A station may contain several platforms; each needs its own region and stop point.

Map controls: left-drag to pan, mouse wheel to zoom (0.25–128 px per block), **Reset View** returns to the player. **Only clicking the white square at the top-left of a range selects it** — clicking the range body does nothing. ESC or **Back** cancels.

### 4. Dispatch Desk: Manual Control & Single Tasks

Right-click the dispatch desk (or hold the Portable Dispatch Desk and right-click):

- **Train list** on the left; the right panel shows speed, throttle, brake, reverser, boiler/oil temperature, cargo, horn/bell state.
- **Manual control**: throttle and brake are text inputs (0–1); **Forward / Neutral / Reverse** set the reverser; **Horn** and **Bell** are toggles (click again to stop); **Engine Switch** and **Emergency Brake**.
- **Map platform picker**: click the button, then click the white square at the top-left of the platform range.
- **Go to Platform**: select a train and click it; the train reverses as needed, accelerates, brakes once on the computed braking distance and stops precisely. If no path exists, the reason is reported and the task is cancelled.
- **Cancel Auto**: cancels the train's automatic task and releases platform/block reservations.

### 5. Schedule Board: Planning Routes

Open **Schedule Board** at the top-right of the dispatch desk. The layout adapts to the window; both the route list and the stop table scroll and page with the mouse wheel and the arrows on the right.

| Task | Steps |
|---|---|
| New route | **New Route** → enter a train tag, or pick a vehicle on the map to generate/reuse one |
| Bind vehicle | Select the route → **Pick Vehicle on Map** → **Bind Selected Vehicle** (the tag is written to the IR vehicle) |
| Add stop | **Pick Platform on Map** → **Add Stop**; select a stop to set dwell seconds, speed limit and pass-through |
| Reorder | Select a stop row → **Up** / **Down** / **Delete Stop** |
| Run | **Start** / **Stop**; the **Loop** toggle decides whether the route wraps around |

**Turnaround items**: when a train has to change direction, insert an independent turnaround item into the stop sequence (e.g. "Stop at A → Turnaround → Stop at B").

- **Add Turnaround** inserts a turnaround item, defaulting to **Turnaround Point** (primary mode).
- **Mode: Turnaround Point / Turntable (secondary)** switches the mode; you must pick the position again after switching.
- **Pick Turnaround Point on Map** highlights this segment's **start (previous stop point)** and **end (next stop point)**; click a position on the track. The train stops there, flips its reverser (forward/backward) and continues with the next item automatically.
- **Pick Turntable on Map** renders IR turntables with a white selection square at the table center; the train stops on the turntable and the table is rotated 180° automatically (secondary mode, slower).

Starting a route validates that every turnaround item has a chosen position.

### 6. Switch Control Box

IR's native turnout control is a **binary redstone channel**: powered = turn, unpowered = straight. The **Switch Control Box** uses redstone 15 on that native channel.

1. Place the box directly **against an IR switch branch track block** (side, top or bottom). Placement validates that the adjacent rail belongs to a switch branch; invalid placements are reverted with a message.
2. Right-click the block:
   - **Straight**: no redstone → the turnout stays straight;
   - **Turn**: redstone 15 → the turnout turns;
   - **Auto**: the automatic route flips the redstone according to the planned route; **the output is kept until the next request**.
3. The Dispatch Desk's **Pick Switch Box on Map** selects a box on the map (white square), and the **Straight / Turn / Auto** buttons control it remotely, showing the current mode and redstone output (OP level 2 required).

Controlling a box also clears the IR switch's old forced state so the redstone channel takes effect.

### 7. Signals & Crossing Boxes

1. Place a **Block Signal** and right-click to switch mode:
   - **SIGNAL**: bind a region (hold the Platform Editor and box A/B first); while the region is occupied the block outputs redstone 15 and dispatched trains stop before the red signal;
   - **CROSSING**: set trigger radius and release hold time; a train entering the radius outputs redstone 15 to drive your own barrier, light or bell.
2. Automatic section occupancy speed limit: when a block section ahead is occupied or reserved by another train, dispatched trains are limited to the configured value (default 25 km/h, 0 disables).

### 8. Cargo & Fuel Automation

Add actions to a stop in the schedule board:

- **Load / Unload**: station containers ↔ freight cars; filters support `*`, item IDs and ore dictionary entries (`ore:xxx`);
- **Fuel**: diesel locomotives are refuelled per IR's fuel table (IE fuels, biodiesel, …), steam locomotives get water and coal.

Platforms are assigned automatically: if the target platform is occupied another free platform at the same station is used; if the whole station is full the train waits in front of it and retries.

### 9. Thermal Automation

Thermal protection only outputs state (hold / throttle cap / coast); the speed governor is the single writer for throttle and brake, so throttle and brake never fight each other.

- **Steam locomotives**: build pressure to 70% of max before starting from rest; while running, throttle is limited below 45% and the train brakes to wait for pressure below 25%; boiler temperature ≥135°C limits throttle, ≥145°C forces a stop; water ≤30% limits throttle, ≤20% forces a stop.
- **Diesel locomotives**: at ≥120°C the engine enters an adaptive range — while the temperature keeps rising the throttle is stepped **down notch by notch**, and held once it stops rising or starts falling; below 120°C normal control resumes; only at ≥142°C the engine is shut down for cooling, with auto-restart at ≤105°C and traction allowed only above 75°C.
- Applies to auto-dispatched/waybill trains by default; switch to global protection (including manually driven locomotives, safety first) via `/irdispatch thermal global on|off` or the config.

### 10. Rail-Network Navigation & Automatic Clearing

- **Navigate first, then travel**: tasks plan a route on the track topology graph before departing and re-plan at every stop; **no path is reported in advance** and the task is cancelled instead of letting the train drive off blindly.
- **Switches clear the way**: when the route passes a switch, the linked Switch Control Box is pre-set to the required direction.
- **Turntables clear the way**: when a train stops on a turntable on its route, the table is rotated to align with the **next path direction** before continuing.
- **Automatic chunk loading**: running trains force-load chunks ahead of the planned route and release them once passed — no manual loading needed.
- **Fallback check**: if the train still cannot get closer to its current target for a long time (~60 s / 128 blocks), the task is reported, stopped and cancelled (e.g. the track was broken or changed).

### 11. Command Reference (OP level 2)

```text
/irdispatch settag <trainTag>                          set tag of nearest train within 16 blocks
/irdispatch station create <name> | list | remove <name>
/irdispatch platform add <station> <platform>           requires the Platform Editor with a boxed region
/irdispatch platform stop <station> <platform>          set the stop point by looking at a track block
/irdispatch platform list | remove <station> <platform>
/irdispatch waybill create <trainTag>
/irdispatch waybill addstop <trainTag> <station> <platform> [dwellSeconds] [pass]
/irdispatch waybill action <trainTag> <stopIndex(1-based)> <load|unload|fuel> <filter> <amount>
/irdispatch waybill list | start <trainTag> | stop <trainTag> | remove <trainTag>
/irdispatch signal bind signal                          look at a signal; region from the held Platform Editor A/B
/irdispatch signal bind crossing [radius]               look at a signal; switch to crossing mode
/irdispatch thermal [status] | global <on|off>
/irdispatch section speedlimit [km/h]                   view/set the section occupancy speed limit (0 disables)
```

### 12. Configuration

The config file lives at `config/irdispatch.cfg`:

| Key | Default | Description |
|---|---|---|
| `thermal.globalProtection` | false | Enable thermal safety protection for all locomotives (including manual driving) |
| `section.occupancySpeedLimitKmh` | 25.0 | Speed limit for dispatched trains when a section ahead is occupied (0 disables) |

### 13. Troubleshooting

- **The Switch Control Box is reverted when placed**: it must touch an IR switch branch track block, and that rail must belong to a switch branch.
- **The switch does not flip**: make sure the switch's forced state is not fixed by another tool (controlling the box clears it automatically); IR turnouts are directional, so entering from the wrong side may not turn even with the correct state.
- **"Unreachable" is reported**: the network only covers loaded track, so a route beyond the loaded area may not be found; retry once the train gets closer.
- **A started route does not move**: check that the vehicle is bound to the train tag, the engine is started and there is fuel.

See [FAQ](FAQ) for more troubleshooting.
