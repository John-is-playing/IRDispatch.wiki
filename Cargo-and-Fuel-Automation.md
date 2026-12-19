# 装卸载与燃料补给 / Cargo & Fuel Automation

[中文](#中文) | [English](#english)

---

## 中文

### 物品装卸载

- 到站停稳后，在进入停站计时前执行本站的装卸载动作（每站执行一次）；
- 扫描站台区间内所有容器（支持 Forge `IItemHandler` 能力的方块，原版箱子自动适配）；
- 在站台容器与编组内所有货车车厢的货物槽位之间搬运；
- 动作带数量上限；过滤语法：
  - `*`：所有可匹配物品；
  - `minecraft:iron_ore`：完整物品 ID；
  - `iron_ore`：省略命名空间（默认 `minecraft`）；
  - `ore:oreIron`：矿词匹配。
- 设置方式：
  - 命令：`/irdispatch waybill action <车次号> <站序号(从1起)> <load|unload> <过滤> <数量>`；
  - 也可在排班表界面查看/编辑路线与停靠站。

### 燃料与蒸汽补给

- 到站执行 `fuel` 动作时，扫描站台区间内所有流体容器（IE 储罐、加油机或任意 `IFluidHandler` 方块），把可用液体抽入机车油舱/水箱；
- **柴油机车**：采用 IR 自身的燃料表判断（`BurnUtil`），默认包含 `diesel` / `biodiesel` / `biofuel` / `ethanol`，安装沉浸工程后其柴油/生物柴油可直接使用；修改 IR 燃料配置即可扩展，本模组不硬编码；
- **蒸汽机车**：
  - 自动向锅炉补水（按 IR 的水体判定）；
  - 补煤复用物品装载（`ore:coal`，只进入 IR 允许的燃料槽位）；
- **安全搬运**：先预演再实际转移，装不进去的液体回填给储罐，不会凭空消失或复制；
- 命令：`/irdispatch waybill action <车次号> <站序号> fuel * <mB>`（蒸汽/柴油通用，数量为毫桶上限）。

### 站台互锁

- 站台被占用时其它列车不会进入；占用/预约规则见 [自动调度与让行](Auto-Dispatch-and-Yielding) 与 [信号机与区间闭塞](Signals-and-Block-Sections)；
- 站台区间内的容器/储罐请保持在框选范围内，否则到站时无法扫描到。

### 当前限制

- 罐车车厢与站台储罐之间的流体装卸载（货运液体）当前版本尚未提供；`fuel` 动作只对机车油舱/水箱进行补给；
- `WAIT_REDSTONE`（发车条件）等运单动作尚未接入命令行/GUI。

---

## English

### Item Loading & Unloading

- Executed once per stop after arrival and before the dwell timer starts;
- Scans all containers in the platform region (any Forge `IItemHandler` capability; vanilla chests are wrapped automatically);
- Transfers items between station containers and all freight car cargo slots in the consist;
- Actions carry an amount limit; filter syntax:
  - `*`: all matching items;
  - `minecraft:iron_ore`: full item ID;
  - `iron_ore`: namespace omitted (defaults to `minecraft`);
  - `ore:oreIron`: ore dictionary match.
- Configuration:
  - Command: `/irdispatch waybill action <trainTag> <stopIndex(1-based)> <load|unload> <filter> <amount>`;
  - Routes and stops can also be viewed/edited in the Schedule Board GUI.

### Fuel & Steam Refill

- When a `fuel` action runs at a stop, all fluid containers in the platform region (IE tanks, fuel pumps or any `IFluidHandler`) are scanned and acceptable fluid is drawn into the locomotive's tank;
- **Diesel locomotives**: uses IR's own fuel table (`BurnUtil`), which by default includes `diesel` / `biodiesel` / `biofuel` / `ethanol`; Immersive Engineering diesel/biodiesel work directly; extend via IR's fuel config, no hardcoding in this mod;
- **Steam locomotives**:
  - automatically refills boiler water (using IR's water check);
  - coal refill reuses item loading (`ore:coal`, only accepted by IR fuel slots);
- **Safe transfer**: simulate first, then transfer; fluid that cannot fit is returned to the tank — no duplication or loss;
- Command: `/irdispatch waybill action <trainTag> <stopIndex> fuel * <mB>` (works for diesel and steam; amount is a millibucket cap).

### Platform Interlocking

- A train will not enter an occupied platform; see [Auto Dispatch & Yielding](Auto-Dispatch-and-Yielding) and [Signals & Block Sections](Signals-and-Block-Sections);
- Keep containers/tanks inside the boxed platform region so they can be scanned on arrival.

### Current Limitations

- Fluid cargo transfer between tank cars and station tanks is not provided in the current version; the `fuel` action only refills the locomotive's fuel/water tank;
- Other waybill actions such as `WAIT_REDSTONE` are not yet exposed via commands/GUI.
