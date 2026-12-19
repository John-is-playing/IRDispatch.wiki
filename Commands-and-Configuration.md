# 命令与配置 / Commands & Configuration

[中文](#中文) | [English](#english)

---

## 中文

所有 `/irdispatch` 命令需要 **OP 权限等级 2**，且需要在游戏内由玩家执行。

### 车站与站台

```text
/irdispatch station create <车站>          新建车站
/irdispatch station list                   列出所有车站
/irdispatch station remove <车站>          删除车站
/irdispatch platform add <车站> <站台>     用手持站台编辑器当前 A/B 框选区间新建站台
/irdispatch platform stop <车站> <站台>    将停车点设为当前视线所指方块
/irdispatch platform list                  列出车站与站台
/irdispatch platform remove <车站> <站台>  删除站台
```

### 车次号

```text
/irdispatch settag <车次号>                把 16 格内最近一辆 IR 车辆的车次号(tag)设为该值
```

### 运单

```text
/irdispatch waybill create <车次号>
/irdispatch waybill addstop <车次号> <车站> <站台> [停站秒数] [pass]
/irdispatch waybill action <车次号> <站序号(从1起)> <load|unload|fuel> <过滤> <数量>
/irdispatch waybill list
/irdispatch waybill start <车次号>
/irdispatch waybill stop <车次号>
/irdispatch waybill remove <车次号>
```

- `停站秒数`：整数秒，默认 0；
- `pass`：达速通过不停站；
- 动作过滤：`*` / `物品ID` / `ore:矿词`；
- `fuel` 动作用于机车柴油/水补给，数量为 mB 上限；
- 站序号从 1 开始。

### 信号机

```text
/irdispatch signal bind signal             手持站台编辑器框选区间后对信号机执行：绑定 SIGNAL 区间
/irdispatch signal bind crossing <半径>    把信号机设为 CROSSING 模式并设置触发半径
```

### 热力控制

```text
/irdispatch thermal                        查看热力自动控制模式与阈值摘要
/irdispatch thermal global <on|off>        切换全局热力保护（含手动驾驶）并持久化
```

### 配置文件

路径：`config/irdispatch.cfg`

| 配置项 | 默认 | 说明 |
|---|---|---|
| `thermal.globalProtection` | `false` | `false`：仅自动调度/运单列车启用热力安全保护；`true`：所有机车（含玩家手动驾驶）启用热力安全保护 |

数据文件位于存档目录：

- `world/data/irdispatch_stations.dat`（车站、站台与停车点）
- `world/data/irdispatch_waybills.dat`（运单/路线）

---

## English

All `/irdispatch` commands require **OP level 2** and must be run in-game by a player.

### Stations & Platforms

```text
/irdispatch station create <station>          create a station
/irdispatch station list                      list all stations
/irdispatch station remove <station>          delete a station
/irdispatch platform add <station> <platform> create a platform from the held editor's A/B box
/irdispatch platform stop <station> <platform> set stop point to the targeted block
/irdispatch platform list                     list stations and platforms
/irdispatch platform remove <station> <platform> delete a platform
```

### Train Tag

```text
/irdispatch settag <trainTag>                 set the tag of the nearest IR vehicle within 16 blocks
```

### Waybills

```text
/irdispatch waybill create <trainTag>
/irdispatch waybill addstop <trainTag> <station> <platform> [dwellSeconds] [pass]
/irdispatch waybill action <trainTag> <stopIndex(1-based)> <load|unload|fuel> <filter> <amount>
/irdispatch waybill list
/irdispatch waybill start <trainTag>
/irdispatch waybill stop <trainTag>
/irdispatch waybill remove <trainTag>
```

- `dwellSeconds`: integer seconds, default 0;
- `pass`: pass through without stopping;
- Action filter: `*` / item ID / `ore:name`;
- `fuel` refills the locomotive with diesel/water; amount is a millibucket cap;
- Stop indices start at 1.

### Signals

```text
/irdispatch signal bind signal                 run on a signal with a boxed region held: bind SIGNAL region
/irdispatch signal bind crossing <radius>      set CROSSING mode and trigger radius
```

### Thermal Control

```text
/irdispatch thermal                            show thermal automation mode and thresholds
/irdispatch thermal global <on|off>            toggle global thermal protection (includes manual driving) and save
```

### Configuration

Path: `config/irdispatch.cfg`

| Key | Default | Description |
|---|---|---|
| `thermal.globalProtection` | `false` | `false`: thermal protection for auto-dispatched/waybill trains only; `true`: all locomotives including manual driving |

World data files:

- `world/data/irdispatch_stations.dat` (stations, platforms, stop points)
- `world/data/irdispatch_waybills.dat` (waybills/routes)
