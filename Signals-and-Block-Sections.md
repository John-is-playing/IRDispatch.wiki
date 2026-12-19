# 信号机与区间闭塞 / Signals & Block Sections

[中文](#中文) | [English](#english)

---

## 中文

### 区间信号机 / 道口控制盒

「区间信号机」是同一个方块，可在两种模式间切换：

| 模式 | 作用 |
|---|---|
| **SIGNAL（区间信号）** | 按手持站台编辑器框选的 A/B 区间判断占用，占用时输出红石信号 15，并切换红/绿方块状态 |
| **CROSSING（道口控制）** | 按水平半径判断列车接近，进入范围即输出红石信号 15，离开后延迟释放 |

#### 配置方式

- 右键信号机方块打开配置界面：
  - 切换 SIGNAL / CROSSING 模式；
  - 输入框设置道口触发半径；输入框设置离开保持时间（tick）；
  - 点击「应用数值」提交。
- 绑定区间（SIGNAL 模式）：
  - 手持「站台编辑器」框选 A/B 区间后，在信号机配置界面点击「绑定手持区间」；
  - 或执行命令 `/irdispatch signal bind signal`（需先框选区间）；
  - 需要 OP 权限等级 2。
- 命令兼容：`/irdispatch signal bind crossing <半径>` 可直接设置道口模式与半径。

#### 输出与行为

- 占用时输出**弱/强红石 15**，可直接驱动原版红石灯、门、其他模组的道闸/警铃/信号灯；本模组不新增栏杆方块。
- 道口模式离开范围后保持 `holdTicks`（默认 40 tick = 2 秒）再松开，避免车尾刚过就抬杆。
- 每 4 tick 检测一次占用，带水平半径与采样高度范围判定。
- 状态同步到客户端（方块红/绿两态贴图）。
- 手动信号机输出红石的同时参与列车 ATP 与闭塞判定。

### ATP 红灯停车

- 自动调度列车（前往站台 / 运单运行）在前方约 ±37°、80 格内发现红灯信号机时，按制动曲线停到信号机前等待；
- 红灯解除后自动继续运行；
- 若列车已处于区间内（自身占用导致红灯），会自动忽略该信号，避免自触发停车。

### 区间闭塞

- **手动分区**：SIGNAL 模式信号机绑定的 A/B 区间作为闭塞分区；覆盖范围内自动生成的站台分区会被跳过，避免重复；
- **自动分区**：其余按已配置站台区间自动生成（未框选时按停车点扩展约 1.5 格）；
- 分区与站台都有**预约互锁**：同一时刻只允许一辆列车占用/预约；
- 列车在以下情况释放预约：到达终点、停站完成、任务取消、停止运单、车辆消失；
- 预约表按维度维护，每 20 tick 或车站/站台数据变化时重建分区缓存。

更详细的自动调度规则见 [自动调度与让行](Auto-Dispatch-and-Yielding)。

---

## English

### Block Signal / Crossing Box

The **Block Signal** is one block with two switchable modes:

| Mode | Behavior |
|---|---|
| **SIGNAL** | Judges occupancy by the A/B region bound with the Platform Editor; outputs redstone 15 while occupied and toggles red/green block states |
| **CROSSING** | Detects trains within a horizontal radius; outputs redstone 15 on approach and releases after a hold delay on departure |

#### Configuration

- Right-click the signal block to open its config GUI:
  - switch SIGNAL / CROSSING mode;
  - set crossing trigger radius and release hold time (ticks) with text inputs;
  - click **Apply** to submit.
- Binding a region (SIGNAL mode):
  - box an A/B region with the Platform Editor, then click **Bind Held Region** in the signal GUI;
  - or run `/irdispatch signal bind signal` with a boxed region;
  - requires OP level 2.
- Command compatibility: `/irdispatch signal bind crossing <radius>` sets CROSSING mode and radius directly.

#### Output & Behavior

- Occupied output is **weak/strong redstone 15**, able to drive vanilla lamps/doors and other mods' barriers/bells/signals; no barrier block is added by this mod.
- In CROSSING mode the output stays for `holdTicks` (default 40 ticks = 2 seconds) after the train leaves, avoiding premature barrier release.
- Occupancy is checked every 4 ticks with horizontal radius and vertical sampling.
- State is synchronized to clients (red/green blockstate textures).
- Manual signals also participate in train ATP and block section logic.

### ATP Stopping at Red Signals

- Auto-dispatched trains (Go to Platform / waybill runs) brake on a curve and stop before a red signal detected within about ±37° and 80 blocks ahead;
- They resume automatically once the signal clears;
- If the train is already inside the occupied section (causing the red itself), that signal is ignored to avoid self-triggered stops.

### Block Sections

- **Manual sections**: A/B regions bound to SIGNAL-mode signals act as block sections; auto-generated platform sections inside them are skipped to avoid duplicates;
- **Automatic sections**: other sections are generated from configured platform regions (or the stop point expanded by about 1.5 blocks when unboxed);
- Sections and platforms use **reservation interlocking**: only one train may occupy/reserve a section or platform at a time;
- Reservations are released when a train arrives, finishes dwelling, is cancelled, stops its waybill, or disappears;
- Reservations are tracked per dimension; the section cache is rebuilt every 20 ticks or when station/platform data changes.

See [Auto Dispatch & Yielding](Auto-Dispatch-and-Yielding) for the dispatching rules built on top of this.
