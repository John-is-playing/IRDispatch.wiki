# 站台编辑器与地图选点 / Platform Editor & Map Picker

[中文](#中文) | [English](#english)

---

## 中文

### 站台编辑器

手持「站台编辑器」右键打开可视化地图 GUI（默认以玩家位置为中心）。

#### 地图渲染

- 逐方块渲染真实地形顶面贴图（草方块显示绿色顶面并应用群系染色；雪层/半砖/台阶/花草等轻透明方块按形状裁剪显示）。
- 水体/岩浆等流体使用流体静置贴图并保留水体群系染色。
- 床使用染色床垫与枕头贴图；头颅/玩家头像取对应皮肤正面裁剪显示。
- 缺贴图的方块回退为地图色，不会出现紫黑棋盘格。
- 当缩放 ≥0.75 像素/格 时叠加渲染 IR 真实轨道模型（俯视）。
- 缩放范围 0.25~128 像素/格，滚轮以鼠标位置为锚点。

#### 操作方式

- **左键**：在对应模式下点击选点（车站/站台区间选 A/B 两次点击，或设停车点）；
- **左键拖动**：平移地图（移动超过阈值按拖动处理，不误触选点）；
- **滚轮**：缩放；
- **右键/中键拖动**、WASD/方向键：平移；
- **C 键**：回到玩家位置；
- 工具栏：放大、缩小、**重置视图**（回到玩家位置并恢复默认缩放）；
- 悬停方块高亮并显示方块名与坐标（缩放极低时高亮保底 1 像素）。
- 界面随窗口宽高自适应，窄窗口工具栏改用短标签并裁剪提示文字。

#### 车站与站台管理

- 输入车站名点击「新建」创建车站；
- 选中车站可「重命名」「删除」「框选车站区间」；
- 选中车站后输入站台名点击「新建」创建站台；
- 选中站台可「重命名」「删除」「框选站台区间」「设停车点」；
- 所有数据修改由服务端校验 OP 权限等级 2 后保存并回发全量数据，多人可见；
- 站台配置完成后可设置最大同时停靠列车数（`maxTrains`，默认 1）。

### 地图选点器（调度台/排班表共用）

- 与站台编辑器使用同一套真实贴图地图与 IR 轨道渲染。
- 车站/站台显示染色范围框，**范围左上角有一个占地 1 个方块的白色方块**（随缩放缩放，最小 1 像素；低倍率下点击命中区自动扩大）。
- **只有点击白色方块才会选中，点击范围框本体无效**（防误触）。
- 车辆选择模式：地图上俯视渲染列车真实模型，白色方块位于列车中心（最小 2 像素），点击即选中该车辆并显示车次/车型提示。
- 左键拖动平移、滚轮缩放；自动对准最近车站或列车。
- **取消只使用 ESC 或「返回」按钮**，右键不执行任何操作。

### 提示

- 站台停车点是列车停稳的位置，建议放在轨道中心方块上；
- 站台区间同时用于占用检测、闭塞分区生成、装卸载/补给容器扫描，框选时应包含轨道旁的箱子/储罐。

---

## English

### Platform Editor

Right-click while holding the **Platform Editor** to open the visual map GUI (centered on the player by default).

#### Map Rendering

- Renders real per-block top textures (grass blocks show green tops with biome tinting; snow layers/slabs/stairs/plants are clipped to their shapes).
- Water/lava and other fluids use still-fluid textures with water biome tinting.
- Beds use dyed mattress/pillow textures; skulls/player heads show the front face of the skin.
- Blocks without textures fall back to map color instead of purple-black checkerboards.
- At zoom ≥0.75 px/block, real IR track models are overlaid top-down.
- Zoom range 0.25–128 px/block; the mouse position is the zoom anchor.

#### Controls

- **Left click**: pick points in the active mode (two clicks for A/B station/platform region, or set a stop point);
- **Left drag**: pan the map (movement above a threshold is treated as drag, not click);
- **Mouse wheel**: zoom;
- **Right/middle drag**, WASD/arrow keys: pan;
- **C key**: center on player;
- Toolbar: zoom in, zoom out, **Reset View** (player position + default zoom);
- Hover highlights the block and shows block name/coordinates (minimum 1px highlight at low zoom).
- Layout adapts to window size; narrow windows use short toolbar labels and trim hint text.

#### Station & Platform Management

- Enter a station name and click **New** to create a station;
- Select a station to **Rename**, **Delete** or **Box Station Region**;
- With a station selected, enter a platform name and click **New**;
- Select a platform to **Rename**, **Delete**, **Box Platform Region** or **Set Stop Point**;
- Changes are validated on the server with OP level 2 and broadcast to clients;
- Each platform can set the maximum simultaneous trains (`maxTrains`, default 1).

### Map Picker (shared by Dispatch Desk / Schedule Board)

- Uses the same real-texture map and IR track rendering as the Platform Editor.
- Stations/platforms show tinted range boxes; a **one-block white square sits at the top-left corner** of each range (scales with zoom, minimum 1px; click hit area expands at low zoom).
- **Only clicking the white square selects; clicking the range body does nothing** (prevents misclicks).
- Vehicle mode: renders the real train model top-down with the white square at the train center (minimum 2px); click to select and show tag/type hint.
- Left-drag to pan, mouse wheel to zoom; auto-centers on the nearest station or train.
- **Cancel only with ESC or the Back button**; right-click does nothing.

### Notes

- The stop point is where the train stops; placing it on the center track block is recommended.
- Platform regions are also used for occupancy checks, block section generation, and cargo/fuel container scanning — include nearby chests/tanks in the box.
