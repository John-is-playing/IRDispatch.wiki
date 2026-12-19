# 更新日志 / Changelog

[中文](#中文) | [English](#english)

---

## 中文

> 版本规则：每次更新都会提升版本号，并打对应 `vX.Y.Z` 标签发布。

### v0.1.0

**新增功能**
- 调度台：列车列表与状态、油门/制动输入框、换向、汽笛/铃开关、引擎开关、紧急制动、地图选站台、前往站台/取消自动、排班表入口。
- 调度排班表：按车次号管理路线，增删/排序停靠站，输入停站秒数与限速，通过不停、循环运行，一键启动/停止；自适应布局、滚动/翻页；地图选择站台与车辆；车辆绑定。
- 站台编辑器：真实地形贴图 + IR 轨道地图，框选车站/站台区间、设置停车点，新建/重命名/删除车站与站台（OP 等级 2）；流体、床、头颅正常渲染；缩放 0.25~128、平移、高亮、重置视图。
- 可视化地图选点器：范围左上角白色方块为唯一选择点；车辆模式俯视渲染列车模型、白方块位于列车中心；仅 ESC/返回取消。
- 区间闭塞与自动调度：手动信号机分区覆盖自动站台分区，分区与站台预约互锁；慢车让快车（站内待避优先、空闲站台临时改道、区间前等候）；站台占用自动同站换台；全站满位站前等待重试。
- 信号机/道口控制盒：SIGNAL/CROSSING 模式、半径与离开保持时间配置、红石 15 输出（红/绿两态）、ATP 红灯停车。
- 物品装卸载：站台容器 ↔ 货车车厢，支持 `*`/物品 ID/矿词过滤；机车燃料与蒸汽补给：柴油/生物柴油（遵循 IR 燃料表，支持 IE 燃油）、蒸汽水与煤；安全搬运不丢液。
- 热力自动控制：蒸汽按阶段管理气压/炉温/水量；柴油油温线性降功率、必要时自动熄火冷却与重启暖机；支持全局保护开关。
- 对外 Java API：列车查询/控制、车站站台查询/占用检查、运单启动/停止、前往站台。

**优化与修复**
- 速度环重写：近站蠕行、强制停车区、到达判定，消除停车点附近来回摆动；每车锁定行进方向修复环线来回蠕动；冲过停车点自动停稳折返；柴油机油门步进按 IR 档位，修复无法起步。
- 汽笛/铃支持再次点击停止。
- 修复极端长宽比布局、分页/滚动问题。
- 修复地图渲染：完整方块发灰、缩放/高亮错位、流体紫黑棋盘格、头颅/床无法显示。
- 统一站台/车站/车辆选择为可视化地图，避免长下拉框难找。

**已知限制**
- CC:T / OpenComputers 外设尚未接入；
- 罐车与站台储罐之间的流体货运装卸尚未提供（`fuel` 仅补给机车）；
- 每帧地图真实贴图在极低倍率下绘制量较大（无低倍率 LOD）；
- 闭塞检测基于几何走廊，复杂弯道/环线时机可能略有偏差。

---

## English

> Versioning: every update bumps the version number and pushes a matching `vX.Y.Z` tag for release.

### v0.1.0

**New Features**
- Dispatch Desk: train list/status, throttle/brake text inputs, reverser, horn/bell toggles, engine switch, emergency brake, map platform picker, Go to Platform / Cancel Auto, Schedule Board entry.
- Schedule Board: manage routes by train tag, add/remove/reorder stops, dwell seconds and speed limit inputs, pass-through and loop, one-click start/stop; responsive layout with scrolling/paging; map pickers for platforms and vehicles; vehicle binding.
- Platform Editor: real terrain textures + IR track map, box-select station/platform regions, set stop points, create/rename/delete stations and platforms (OP level 2); correct fluid/bed/skull rendering; zoom 0.25–128, pan, hover highlight, reset view.
- Visual Map Picker: one-block white square at the top-left of a range is the only selection point; vehicle mode renders the train model top-down with the white square at its center; cancel only with ESC/Back.
- Block Sections & Auto Dispatch: manual signal regions override auto platform sections, reservation interlocking; slow yields to fast (station hold first, free platform diversion, hold before section); automatic same-station platform switching; station-front waiting with retries when full.
- Signal / Crossing Box: SIGNAL/CROSSING modes, radius and release hold time configuration, redstone 15 output (red/green states), ATP stopping before red signals.
- Item loading/unloading: station containers ↔ freight cars, filters `*`/item ID/ore dictionary; locomotive fuel and steam refill: diesel/biodiesel (IR fuel table, supports IE fuels), steam water and coal; safe transfer without fluid duplication/loss.
- Thermal Automation: phase-based steam pressure/temperature/water management; diesel linear derating, auto shutdown/cooling and restart warm-up; global protection toggle.
- Public Java API: train query/control, station/platform query and occupancy check, waybill start/stop, go-to-platform.

**Improvements & Fixes**
- Rewritten speed governor: near-stop creep, forced stop zone and arrival check eliminate oscillation around stop points; per-train direction lock fixes loop creep; overshoot stop-and-reverse; diesel throttle stepping follows IR notches, fixing start failure.
- Horn/bell can be stopped by clicking again.
- Fixed extreme aspect ratio layout, paging and scrolling issues.
- Fixed map rendering: grey full blocks, zoom/highlight misalignment, purple-black checkerboard fluids, missing skulls/beds.
- Unified station/platform/vehicle selection to the visual map picker instead of long dropdowns.

**Known Limitations**
- CC:T / OpenComputers peripherals not yet integrated;
- Fluid cargo loading/unloading between tank cars and station tanks is not yet provided (`fuel` only refills locomotives);
- Per-frame real-texture map rendering is draw-heavy at extremely low zoom (no low-zoom LOD);
- Block detection is corridor-based; timing on complex curves/loops may deviate slightly.
