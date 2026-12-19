# 自动调度与让行 / Auto Dispatch & Yielding

[中文](#中文) | [English](#english)

---

## 中文

### 自动停靠与速度控制

- 列车按目标停车点方向自动设置换向器：方向不符时先制动停稳再切换，不会在行驶中硬切；
- 制动曲线按目标距离与限速计算，取二者较小值；油门/制动带迟滞；
- **近站蠕行**：距停车点约 10 格内限速 5 km/h；
- **强制停车区**：约 1.8 格内切油门 + 满制动；
- **到达判定**：约 2.0 格内且速度 ≤0.4 km/h 判到达；
- 冲过停车点时会先停稳再折返；
- 每车锁定行进方向，环线/弯道上不会因几何方向翻转而反复换向（靠近停车点且停稳后才重新对位）；
- 柴油机车在任务开始前自动启机并暖机（热力保护主动熄火冷却期间不强行重启）。

### 前往站台（单次任务）

- 在调度台选中列车与站台后点击「前往站台」；
- 目标站台被占用/被预约时，自动改用同站空闲且未被预约的站台；
- 全站无空位时在站前等待并周期性重试；
- 任务完成、取消或列车消失时释放全部预约。

### 运单跑站

按停靠站顺序自动运行：前往 → 到达 → 执行本站动作（装卸载/补给）→ 停站计时 → 发车下一站。
- `pass`（通过不停）：不减速停车，直接进入下一站；
- `loop`（循环运行）：到最后一站后回到第一站；
- 停站时间为 0 且非通过时立即发车；
- 运单按车次号（IR 实体 tag）绑定列车。

### 慢车让快车

- 同向进路上，若后方列车（快车）的实际速度或计划限速比前方列车（慢车）高出 5 km/h 且在前方约 80 格、朝向阈值内，触发让行；同一编组不互判；带约 3 秒宽限防抖；
- **慢车待避优先级**：
  1. 站内待避：原定站台可用时进站延长停站等待（不计入停站时间）；
  2. 临时改道：自动挑选附近（半径约 96 格）空闲站台停靠，到达后等待快车通过；
  3. 区间前等候：附近无可用站台时在区间前制动等候；
- 快车通过后，慢车自动解除临时待避并恢复原运单目标；若当前不处于让行状态，临时改道会被取消；
- 所有等待/让行期间同样接受热力自动控制与 ATP 红灯停车。

### 互锁与避碰

- 目标站台被其它列车占用且列车距站台 80 格内时，在进站前全制动等待，占用解除后自动继续；
- 占用判定基于编组内所有车辆实体（不只车头）；
- 区间闭塞与站台预约见 [信号机与区间闭塞](Signals-and-Block-Sections)。

### 注意事项

- 闭塞判定基于几何走廊（没有轨道拓扑图），复杂弯道/环线上的识别时机可能与实际线路略有偏差；
- 建议为车站/站台框选完整区间并设置多个站台，以提高自动换台与待避成功率。

---

## English

### Auto Stopping & Speed Control

- The reverser is set automatically toward the stop point; if the direction differs, the train first brakes to a stop before switching;
- Braking curves use the minimum of distance-based and speed-limit-based targets, with throttle/brake hysteresis;
- **Near-stop creep**: limited to 5 km/h within about 10 blocks of the stop;
- **Forced stop zone**: throttle cut + full brake within about 1.8 blocks;
- **Arrival check**: within about 2.0 blocks and speed ≤0.4 km/h;
- Overshooting the stop brakes to a stop and then reverses back;
- Travel direction is locked per train, preventing back-and-forth reverser flips on loops/curves (re-alignment only when close to the stop and stopped);
- Diesel engines are started and warmed up before a task; thermal-protection shutdown is not overridden.

### Go to Platform (one-shot task)

- Select a train and platform on the Dispatch Desk and click **Go to Platform**;
- If the target platform is occupied/reserved, a free unreserved platform at the same station is assigned automatically;
- If the whole station is full, the train waits before the station and retries periodically;
- All reservations are released on finish, cancel or if the train disappears.

### Waybill Operation

Runs stops in order: travel → arrive → run stop actions (load/unload/refuel) → dwell timer → depart to next stop.
- `pass`: no stop, proceed directly to the next stop;
- `loop`: after the last stop, return to the first stop;
- Dwell time 0 (non-pass) departs immediately;
- Waybills are bound to trains by train tag (IR entity tag).

### Slow Yields to Fast

- On the same direction of travel, if a following train (fast) has an actual or planned speed at least 5 km/h higher than the leading train (slow), within about 80 blocks ahead and direction thresholds, a yield is triggered; trains in the same consist are ignored; a ~3 second grace period prevents flapping;
- **Slow train yield priority**:
  1. Hold at the station: if the scheduled platform is available, extend the dwell (not counted toward dwell time);
  2. Temporary diversion: pick a nearby free platform (radius about 96 blocks), dwell there and wait for the fast train to pass;
  3. Hold before the section: brake and wait before the section if no platform is available;
- After the fast train passes, the slow train clears the temporary diversion and resumes its waybill target; if not yielding, any temporary diversion is cancelled;
- Thermal automation and ATP red-signal stopping remain active during all waits/yields.

### Interlocking & Collision Avoidance

- If the target platform is occupied by another train and the train is within 80 blocks, it waits with full brake until the platform clears;
- Occupancy checks all vehicle entities in the consist, not just the locomotive;
- See [Signals & Block Sections](Signals-and-Block-Sections) for reservations and block sections.

### Notes

- Block detection is corridor-based (no track topology graph); timing around complex curves/loops may deviate slightly from actual geometry;
- Boxing complete station/platform regions and providing multiple platforms improves automatic switching and yielding success.
