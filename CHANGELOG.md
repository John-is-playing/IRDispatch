# Changelog / 更新日志

## v0.1.0

### 中文
- 首个正式版本。
- 调度台与调度排班表：列车状态查看、手动控制、路线编排（站台/车辆地图选择）、自适应滚动与翻页。
- 站台编辑器与可视化地图选点器：真实地形贴图与 IR 轨道渲染，范围左上角白色方块选择点，列车模型俯视渲染与中心选点。
- 区间闭塞与自动调度：纯手动信号机分区覆盖自动站台分区并预约互锁，慢车让快车（站内待避优先、区间前等候），站台占用自动同站换台。
- 信号机/道口控制盒：右击配置模式、半径与保持时间，红石 15 输出与 ATP 红灯停车。
- 物品/流体装卸载与柴油/蒸汽自动补给。
- 热力自动控制：蒸汽气压/炉温/水量分阶段管理，柴油油温降功率、必要时熄火冷却与自动重启暖机。
- 中英双语 README 与闭源声明。

### English
- First official release.
- Dispatch Desk and Schedule Board: train status, manual control, route planning with map-based platform/vehicle selection, responsive scrolling and paging.
- Platform Editor and Visual Map Picker: real terrain textures and IR track rendering, one-block white selection squares at range top-left, top-down train model rendering with center selection point.
- Block Sections and Auto Dispatch: manual signal regions override auto platform sections with reservation interlocking; slow trains yield to fast trains (station hold first, then before-section hold); automatic same-station platform reassignment when occupied.
- Signal / Crossing Boxes: right-click configuration of mode, radius and hold time; redstone 15 output and ATP stopping before red signals.
- Item/fluid loading/unloading and automatic diesel/steam refueling.
- Thermal Automation: phased steam pressure/temperature/water management; diesel derating, shutdown/cooling when necessary and automatic restart with warm-up.
- Bilingual README and closed-source license notice.
