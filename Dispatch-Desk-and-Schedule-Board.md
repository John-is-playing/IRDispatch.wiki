# 调度台与排班表 / Dispatch Desk & Schedule Board

[中文](#中文) | [English](#english)

---

## 中文

### 调度台

放置「调度台」方块后右键打开 GUI。

#### 列车列表与手动控制

- 左侧为世界内所有 IR 车辆列表（显示车次号与车型），点击选中。
- 右侧显示选中车辆状态：车次、车型、速度、油门、换向、列车制动、制动缸、质量、燃料/水量；
  - 蒸汽机车显示「锅炉压力 / 最大气压 psi」与「炉温 °C」，炉温 ≥135°C 变红提示；
  - 柴油机车显示「油温 °C」与运转状态，过热时显示红色 `[过热]`。
- 手动控制：
  - **油门**：输入框 0~1（支持小数），回车或点「应用」提交；
  - **制动**：输入框 0~1，回车或点「应用」提交；
  - **换向**：前进 / 空挡 / 后退 三挡按钮；
  - **汽笛 / 铃**：开关按钮（标签随状态切换为「停笛/停铃」，再次点击停止）；
  - **引擎开关**（柴油机车）：开/关；
  - **紧急制动**：立即施加紧急制动。

#### 前往站台

- 点击站台选择按钮打开**可视化地图选点器**（见 [站台编辑器与地图选点](Platform-Editor-and-Map-Picker)）；
- 选择站台后点击「前往站台」，列车自动前往并停靠；
- 「取消自动」会释放任务与所有站台/区间预约。

#### 排班表入口

点击「排班表」打开调度排班表 GUI。

### 排班表

- **路线列表**：按车次号管理路线；支持新建路线（输入车次号或地图选择车辆）与删除路线。
- **停靠站表格**：添加停靠站（站台通过地图选择）、删除、上移/下移停靠站。
- **单站设置**：
  - 停站秒数：输入框（回车或「应用」提交）；
  - 区间限速：输入框（km/h）；
  - 通过不停：开关（pass）；
  - 循环运行：开关。
- **启动 / 停止**：启动后列车按顺序自动跑站；停止会取消自动任务并释放预约。
- **车辆绑定**：
  - 新建路线时若已用地图选中车辆，可自动沿用/生成车次号并写入车辆 IR tag；
  - 已有路线可点击「绑定所选车辆」，将该车辆 tag 设为路线车次号（其它车上的同名 tag 会被清理，保证唯一）。
- **界面操作**：路线列表与停靠表支持鼠标滚轮滚动、右侧上下翻页箭头、PageUp/PageDown 与当前范围显示；窗口大小变化时自动调整布局。

### 提示

- 手动驾驶时若开启全局热力保护（配置 `thermal.globalProtection=true`），热力安全控制会按安全优先覆盖油门/制动/启停指令。
- 自动调度列车始终接受热力自动控制，详见 [热力自动控制](Thermal-Automation)。

---

## English

### Dispatch Desk

Place the **Dispatch Desk** block and right-click it to open the GUI.

#### Train List & Manual Control

- The left side lists all IR rolling stock in the world (tag and type); click to select.
- The right side shows the selected train: tag, type, speed, throttle, reverser, train brake, brake cylinder, weight, fuel/water;
  - Steam locomotives show "boiler pressure / max pressure psi" and "boiler temp °C"; temp ≥135°C turns red;
  - Diesel locomotives show "engine temp °C" and running state, with a red `[Overheat]` marker when overheated.
- Manual controls:
  - **Throttle**: text input 0–1 (decimals allowed), Enter or **Apply**;
  - **Brake**: text input 0–1, Enter or **Apply**;
  - **Reverser**: Forward / Neutral / Reverse buttons;
  - **Horn / Bell**: toggle buttons (label changes to stop horn/bell; click again to stop);
  - **Engine** (diesel): on/off;
  - **Emergency Brake**: applies emergency brake immediately.

#### Go to Platform

- Click the platform picker button to open the **visual map picker** (see [Platform Editor & Map Picker](Platform-Editor-and-Map-Picker));
- After picking a platform, click **Go to Platform**; the train travels and stops automatically;
- **Cancel Auto** removes the task and releases all platform/section reservations.

#### Schedule Board Entry

Click **Schedule Board** to open the route planner GUI.

### Schedule Board

- **Route list**: manage routes by train tag; create a route (type a tag or pick a vehicle on the map) or remove a route.
- **Stop table**: add stops (platform picked on the map), remove, move stops up/down.
- **Per-stop settings**:
  - Dwell seconds: text input (Enter or **Apply**);
  - Section speed limit: text input (km/h);
  - Pass-through: toggle (pass);
  - Loop: toggle.
- **Start / Stop**: starting runs the route stop by stop; stopping cancels the auto task and releases reservations.
- **Vehicle binding**:
  - When creating a route with a vehicle picked on the map, the tag is reused/generated and written to the vehicle's IR tag;
  - For existing routes, **Bind Selected Vehicle** sets that vehicle's tag to the route tag (duplicate tags on other vehicles are cleared to keep it unique).
- **UI**: route list and stop table support mouse wheel scrolling, page up/down arrows, PageUp/PageDown and a visible page range; layout adapts to window size.

### Notes

- In global thermal protection mode (`thermal.globalProtection=true`), thermal safety may override manual throttle/brake/engine commands (safety first).
- Auto-dispatched trains are always subject to thermal automation; see [Thermal Automation](Thermal-Automation).
