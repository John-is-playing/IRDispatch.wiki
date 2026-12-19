# 热力自动控制 / Thermal Automation

[中文](#中文) | [English](#english)

---

## 中文

自动控制系统在速度环/调度控制之后执行，**安全优先覆盖**油门与制动指令。默认只作用于自动调度/运单列车，可切换为全局保护。

### 蒸汽机车（按运行阶段动态管理）

| 项目 | 阈值与行为 |
|---|---|
| 停稳起步蓄压 | 停稳时锅炉气压低于最大气压的 **70%** → 保持制动、油门清零，禁止牵引，达到后放行 |
| 运行工作带 | 维持约 **45%~98%** 最大气压 |
| 低压限牵引 | 气压低于 **45%** → 限制油门（保留 25% 防失速） |
| 低压停车 | 气压低于 **25%** → 拉满制动停车等待蓄压 |
| 高压限牵引 | 接近 **98%** → 限制牵引，避免泄压阀持续浪费水 |
| 炉温保护 | ≥**135°C** 限制牵引；≥**145°C** 强制停车 |
| 水量保护 | ≤**30%** 限制牵引；≤**20%** 强制停车（低水量是炉温飙升/爆炸主因） |
| 停车保温 | 停车阶段仅维持最低 30% 气压要求，保持制动等待 |

### 柴油机车（降功率优先 + 必要时熄火）

| 油温 | 行为 |
|---|---|
| ≥ **120°C** | 线性降功率：120°C→正常，140°C→油门降为 0 |
| ≥ **140°C** | 油门限制为 0 |
| ≥ **142°C** | 自动关闭引擎冷却 |
| ≤ **105°C** | 自动重新启动引擎 |
| 重启后 | 油温 ≤ **75°C** 时只怠速升温、禁止牵引；>75°C 后允许牵引 |
| 保护熄火期间 | 速度环不会强行重新启机 |

### 作用范围与配置

- 默认：仅 `DispatchEngine` 管理的自动调度/运单列车生效（等红灯、站台等待、让行待避、停站期间同样持续保护）；
- 全局保护：配置文件 `config/irdispatch.cfg` 中 `thermal.globalProtection=true`，或使用命令 `/irdispatch thermal global on|off` 切换并保存；开启后包含玩家手动驾驶的机车，安全优先覆盖其油门/制动/启停；
- 命令 `/irdispatch thermal` 查看当前模式与阈值摘要；
- 调度台右侧显示蒸汽机「锅炉压力 / 最大气压」与「炉温 °C」、柴油机「油温 °C」与红色 `[过热]` 标记。

### 注意事项

- 蒸汽保护基于 IR 锅炉机制：水量过低时炉温会快速上升，因此观察水量并及时在站台安排 `fuel` 补给同样重要；
- 当前阈值是内置常量；如果实际手感需要调整（如起步蓄压过慢），请通过 Issues 反馈具体场景。

---

## English

Thermal automation runs after the speed governor / dispatch control and **overrides throttle and brake commands with safety first**. It protects auto-dispatched/waybill trains by default and can be switched to global protection.

### Steam Locomotives (phase-based management)

| Item | Threshold & behavior |
|---|---|
| Pre-start pressure | While stopped, boiler pressure below **70%** of max → hold brake, zero throttle, no traction; releases once reached |
| Running band | Maintain about **45%–98%** of max pressure |
| Low pressure throttle limit | Below **45%** → throttle limited (25% preserved to avoid stalling) |
| Low pressure stop | Below **25%** → full brake, wait for pressure to rebuild |
| High pressure limit | Near **98%** → limit traction to avoid wasting water through the relief valve |
| Boiler temperature | ≥**135°C** limits throttle; ≥**145°C** forces a stop |
| Water level | ≤**30%** limits throttle; ≤**20%** forces a stop (low water is the main cause of runaway temperature/explosion) |
| Stopped keep-warm | While stopped, only the 30% minimum pressure is required, brakes held |

### Diesel Locomotives (derate first, shut down when necessary)

| Engine temperature | Behavior |
|---|---|
| ≥ **120°C** | Linear derating: 120°C→normal, 140°C→zero throttle |
| ≥ **140°C** | Throttle limited to 0 |
| ≥ **142°C** | Engine shuts down automatically to cool |
| ≤ **105°C** | Engine restarts automatically |
| After restart | At ≤ **75°C** only idles to warm up, no traction; traction allowed above 75°C |
| While protection-stopped | The speed governor will not force-restart the engine |

### Scope & Configuration

- Default: applies only to trains managed by the dispatcher/waybills (stays active during red-signal waits, platform waits, yield holds and station dwell);
- Global protection: set `thermal.globalProtection=true` in `config/irdispatch.cfg` or run `/irdispatch thermal global on|off` (persisted); includes manually driven locomotives, overriding throttle/brake/engine commands with safety first;
- `/irdispatch thermal` shows the current mode and threshold summary;
- The Dispatch Desk shows steam "boiler pressure / max pressure" and "boiler temp °C", and diesel "engine temp °C" with a red `[Overheat]` marker.

### Notes

- Steam protection follows IR's boiler mechanics: low water causes rapid temperature rise, so watch water level and schedule `fuel` refills at stations;
- Thresholds are built-in constants for now; if they feel too strict/loose in practice, report the scenario via Issues.
