# 常见问题 / FAQ

[中文](#中文) | [English](#english)

---

## 中文

### 为什么创造模式物品栏外拿不到调度台/站台编辑器/信号机？
当前版本未提供生存模式合成配方，请在创造模式物品栏中获取。

### 右键调度台没有反应 / 列车列表为空
- 确认客户端与服务端都安装了本模组，以及 IR、UMC、TrackAPI 依赖版本匹配；
- 确认 IR 车辆已放置在已加载的区块内；
- 请查看服务端日志是否有异常，并确认是 0.1.0 及以上版本。

### 地图上点不中站台/车辆
- 只有点击**白色方块**才会选中：站台/车站选择点是范围**左上角**的白色方块；车辆选择点是**列车中心**的白色方块；
- 点击染色范围框本体无效（防误触）；
- 右键不执行取消，请使用 ESC 或「返回」按钮。

### 列车不动 / 不出发
按顺序检查：
1. 柴油机车需要引擎启动并暖机至油温 >75°C；蒸汽机车需要水量/煤并蓄压到最大气压的 70%；
2. 是否被热力保护限制（调度台可查看炉温/油温与 `[过热]`；`/irdispatch thermal` 查看模式）；
3. 前方是否有红灯信号机（ATP 会停车等待）或目标站台被占用（站前等待）；
4. 列车是否已在站内等待让行/停站计时。

### 蒸汽机车气压实不上去/炉温飙升
- 检查水量与煤；水量过低时炉温会快速升高并触发保护停车；
- 到站安排 `fuel` 动作自动补水补煤；
- 在调度台查看「锅炉压力 / 最大气压」与炉温。

### 鸣笛或铃无法关闭
使用调度台「汽笛 / 铃」开关按钮，按钮标签会变为「停笛 / 停铃」，再点一次即停止。

### 信号机不变红 / 红石不输出
- SIGNAL 模式必须绑定 A/B 区间：手持站台编辑器框选区间后，在信号机界面点击「绑定手持区间」或执行 `/irdispatch signal bind signal`；
- CROSSING 模式检查半径与离开保持时间是否设置正确；
- 若列车已处于区间内导致自动占用，ATP 会忽略自身触发的红灯。

### 车站/站台框选建议
站台区间同时用于占用检测、闭塞分区、装卸载与补给扫描，建议把轨道及旁边的箱子/储罐都框进去，并合理设置停车点。

### 地图卡顿
地图逐方块渲染真实贴图，极低缩放倍率下绘制量很大；放大到常用倍率即可缓解，当前按设计不做低倍率降采样。

### 公开仓库为什么没有源码？
本项目为闭源专有软件，源码不公开；公开仓库仅用于 Issues 与 Release 二进制下载。

---

## English

### Why can't I craft the Dispatch Desk / Platform Editor / Signal in survival?
No survival crafting recipes are included in the current version; obtain them from the creative inventory.

### Right-clicking the Dispatch Desk does nothing / train list is empty
- Make sure the mod is installed on both client and server, with matching IR, UMC and TrackAPI versions;
- Make sure IR vehicles exist in loaded chunks;
- Check server logs for errors and confirm version 0.1.0 or newer.

### Can't select platforms/vehicles on the map
- Only clicking the **white square** selects: for stations/platforms it is at the **top-left** of the range; for vehicles it is at the **train center**;
- Clicking the tinted range body does nothing (anti-misclick);
- Right-click does not cancel; use ESC or the Back button.

### Train won't move / depart
Check in order:
1. Diesel engines must be running and warmed up above 75°C; steam locomotives need water/coal and 70% of max pressure;
2. Thermal protection may be limiting it (check boiler temp / engine temp and `[Overheat]` on the Dispatch Desk; `/irdispatch thermal` for mode);
3. A red signal ahead (ATP stops and waits) or an occupied target platform (waits before the station);
4. The train may be dwelling/yielding at a station.

### Steam pressure won't build / temperature spikes
- Check water and coal; low water causes rapid temperature rise and protective stops;
- Add `fuel` actions at stations to refill water and coal automatically;
- Watch "boiler pressure / max pressure" and boiler temp on the Dispatch Desk.

### Horn or bell won't stop
Use the Dispatch Desk Horn/Bell toggle: the label changes to stop horn/bell; click again to stop.

### Signal stays green / no redstone output
- SIGNAL mode requires a bound A/B region: box a region with the Platform Editor, then click **Bind Held Region** in the signal GUI or run `/irdispatch signal bind signal`;
- Check radius and hold time for CROSSING mode;
- If a train is already inside the section causing the red, ATP ignores its own signal.

### Station/platform boxing tips
Platform regions are also used for occupancy checks, block sections, cargo and fuel scanning; include the track and nearby chests/tanks in the box and set a sensible stop point.

### Map lag
The map renders real textures per block; at extremely low zoom the draw load is high. Zoom in to normal levels to relieve it; no low-zoom downsampling by design.

### Why is there no source code in the public repository?
This is proprietary, closed-source software. The public repository is only for Issues and binary Releases.
