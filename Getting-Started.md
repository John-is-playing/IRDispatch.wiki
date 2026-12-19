# 快速开始 / Getting Started

[中文](#中文) | [English](#english)

---

## 中文

### 运行环境

| 项目 | 要求 |
|---|---|
| Minecraft | 1.12.2 |
| Forge | 14.23.5.2846 及以上（开发目标 14.23.5.2847，兼容 2860/2864） |
| Immersive Railroading | 1.12.2-forge-1.10.0 及以上 |
| UniversalModCore | IR 的运行依赖 |
| TrackAPI | IR 的运行依赖 |
| 安装位置 | 客户端与服务端均需安装 |

### 安装

1. 在 [Releases](https://github.com/John-is-playing/IRDispatch/releases) 下载最新 `IRDispatch-<版本>.jar`。
2. 放入客户端与服务端的 `mods/` 目录。
3. 安装上述依赖模组并启动游戏。

### 可获得物品

- **调度台**（方块）
- **便携式调度台**（物品，手持右键直接打开调度台界面）
- **站台编辑器**（物品）
- **区间信号机**（方块，可在 SIGNAL / CROSSING 模式间切换）
- **道岔控制盒**（方块，紧贴 IR 道岔分支轨道放置，用红石走 IR 原生通道控制道岔）

当前版本未提供生存模式合成配方，可在创造模式物品栏中获取（或由整合包/服务器管理员发放）。

完整功能与操作流程见 [使用指南](Usage-Guide)。

### 第一次调度流程

1. **创建车站/站台**：手持「站台编辑器」右键打开可视化地图：
   - 输入车站名 → 「新建」；
   - 选中车站可「框选车站区间」（在图上点两次选 A/B）；
   - 输入站台名 → 「新建」；
   - 选中站台 →「框选站台区间」→「设停车点」在图上点击轨道方块。
2. **让列车前往站台**：放置「调度台」并右键：
   - 点击站台选择按钮，在地图上点击站台范围左上角的**白色方块**；
   - 选中列车，点击「前往站台」。列车会自动换向、加速、按制动曲线进站停靠。
3. **编排路线**：在调度台点击「排班表」：
   - 新建路线（输入车次号，或地图选择车辆自动生成/沿用）；
   - 添加停靠站（地图选站台），设置停站秒数、限速、通过不停、循环；
   - 绑定车辆后点击「启动」。
4. **信号与道口**：放置「区间信号机」，右键配置模式与区间/半径；区间占用时输出红石信号 15。
5. **道岔控制**：在道岔分支轨道旁紧贴放置「道岔控制盒」，右键选择直行 / 转弯 / 自动（有红石=转弯，无红石=直行）。

### 常用命令（OP 等级 2）

```text
/irdispatch settag <车次号>                     给 16 格内最近的车辆设置车次号
/irdispatch waybill create <车次号>
/irdispatch waybill addstop <车次号> <车站> <站台> [停站秒数] [pass]
/irdispatch waybill action <车次号> <站序号(从1起)> <load|unload|fuel> <过滤> <数量>
/irdispatch waybill start <车次号>
/irdispatch thermal                            查看热力自动控制模式
```

完整命令与配置见 [命令与配置](Commands-and-Configuration)。

---

## English

### Requirements

| Item | Requirement |
|---|---|
| Minecraft | 1.12.2 |
| Forge | 14.23.5.2846 or newer (built against 14.23.5.2847, compatible with 2860/2864) |
| Immersive Railroading | 1.12.2-forge-1.10.0 or newer |
| UniversalModCore | Required by IR |
| TrackAPI | Required by IR |
| Installation | Required on both client and server |

### Installation

1. Download the latest `IRDispatch-<version>.jar` from [Releases](https://github.com/John-is-playing/IRDispatch/releases).
2. Put it into the `mods/` folder on both client and server.
3. Install the dependencies listed above and launch the game.

### Obtainable Items

- **Dispatch Desk** (block)
- **Portable Dispatch Desk** (item; right-click while holding it to open the dispatch desk UI)
- **Platform Editor** (item)
- **Block Signal** (block; can switch between SIGNAL and CROSSING modes)
- **Switch Control Box** (block; place against an IR switch branch track, drives the turnout via IR's native redstone channel)

No survival crafting recipes are provided in the current version; obtain them from the creative inventory (or via modpack/server administration).

See the [Usage Guide](Usage-Guide) for the full feature walkthrough.

### First Dispatch Walkthrough

1. **Create station/platform**: right-click with the Platform Editor to open the visual map:
   - enter a station name → **New**;
   - select the station and **Box Station Region** (click A/B on the map);
   - enter a platform name → **New**;
   - select the platform → **Box Platform Region** → **Set Stop Point** and click a track block on the map.
2. **Send a train to a platform**: place a Dispatch Desk and right-click:
   - click the platform picker button and click the **white square** at the top-left of the platform range on the map;
   - select the train and click **Go to Platform**. The train reverses as needed, accelerates, brakes on a curve and stops precisely.
3. **Plan routes**: click **Schedule Board** on the Dispatch Desk:
   - create a route (enter a train tag, or pick a vehicle on the map to reuse/generate one);
   - add stops (pick platforms on the map), set dwell seconds, speed limit, pass-through and loop;
   - bind the vehicle and click **Start**.
4. **Signals & crossings**: place a Block Signal and right-click to configure mode and region/radius; occupied sections output redstone 15.
5. **Switch control**: place a Switch Control Box directly against an IR switch branch track and right-click to pick Straight / Turn / Auto (powered = turn, unpowered = straight).

### Common Commands (OP level 2)

```text
/irdispatch settag <trainTag>                    set tag of nearest train within 16 blocks
/irdispatch waybill create <trainTag>
/irdispatch waybill addstop <trainTag> <station> <platform> [dwellSeconds] [pass]
/irdispatch waybill action <trainTag> <stopIndex(1-based)> <load|unload|fuel> <filter> <amount>
/irdispatch waybill start <trainTag>
/irdispatch thermal                            show thermal automation mode
```

See [Commands & Configuration](Commands-and-Configuration) for the full list.
