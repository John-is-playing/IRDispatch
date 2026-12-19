# IRDispatch — Releases & Issue Tracker

[中文](#中文) | [English](#english)

---

## 中文

本仓库**仅用于提交 Issues 与获取正式版本（Release）**。

> **本模组为闭源专有项目**：源代码不公开，本仓库不包含任何源代码，也禁止以任何方式外放、传播或公开源码。

### 下载与安装

1. 打开本仓库的 **Releases** 页面，下载最新版本的 `IRDispatch-<版本>.jar`。
2. 将 jar 放入 `.minecraft/mods/`（客户端与服务端都需要）。
3. 需要同时安装：
   - Minecraft **1.12.2** + Forge（14.23.5.2846 及以上）
   - Immersive Railroading（1.12.2-forge-1.10.0 及以上）
   - UniversalModCore、TrackAPI

### 功能简介

- 调度台与调度排班表：手动控制列车、路线编排、站台自动停靠、自动装卸载与燃料补给。
- 站台编辑器与可视化地图选点器：真实地形与轨道地图，范围左上角白色方块为选择点。
- 区间闭塞与自动调度：信号机/道口控制盒红石输出、ATP 红灯停车、慢车让快车、站台自动分配。
- 岔路控制：道岔控制盒紧贴 IR 道岔分支轨道放置，走 IR 原生红石通道控制（有红石=转弯，无红石=直行）；调度台地图选点与自动路线均控制该盒子，右击可配置直行/转弯/自动（输出保留到下一次请求）。
- 便携式调度台：手持右键直接打开调度台界面。
- 线路网导航：已加载 IR 轨道构建成拓扑图，任务先寻路再出发，无路径提前报错；道岔与转车台在路径上自动切换状态为列车通路（转车台对齐下一路径方向）。
- 区块自动加载：运行中列车沿路径前方自动加载区块，通过后卸载。
- 柴油油温自适应：120~142°C 按温度趋势逐档收油门，<120°C 恢复，≥142°C 才熄火；热力保护只输出状态，由速度环统一执行油门/制动。
- 区间占用自动限速：前方闭塞区间被其它列车占用或预约时，自动调度列车限速降低到配置值（默认 25 km/h，可配置/禁用）。
- 热力自动控制：蒸汽机车锅炉气压/炉温/水量管理，柴油机车油温降功率与自动熄火冷却。
- 地图与停车改进：所有地图界面俯视渲染列车模型，进入地图默认以玩家为中心；按制动距离一次制动到位，热力保护与自动导航不再互相争抢油门/制动。
- 无法到达与掉头操作项：持续无进度判定不可达时广播报错、停车并取消任务；掉头在排班表中作为独立操作项添加，支持地图选掉头点（到达切换换向器）与地图选转车台（次级方案，列车停稳后转台旋转 180°），选点时地图高亮前后停靠点。
- 排班表掉头项：独立操作项可上移/下移/删除，指定位置（主方案）或转车台（次级方案，较慢）；地图选择转车台时渲染转车台并在中心显示白色选择方块，无功或超时自动报错并取消任务。

完整使用说明与命令列表见：`README.md`（本仓库）或随正式版本附带的使用文档。

### 提交 Issue

请通过本仓库的 **Issues** 页面提交，并尽量附上：

- 游戏日志（`logs/latest.log` 或崩溃报告）
- 复现步骤与预期行为
- IR 版本、Forge 版本、其他相关模组版本
- 问题现象截图（如界面/渲染问题）

### 配置

`config/irdispatch.cfg`

| 配置项 | 默认 | 说明 |
|---|---|---|
| `thermal.globalProtection` | `false` | 是否对所有机车（含手动驾驶）启用热力安全保护 |
| `section.occupancySpeedLimitKmh` | `25` | 前方闭塞区间被其它列车占用/预约时自动调度列车的自动限速（km/h），`0` 为禁用 |

### 版权声明

本项目为闭源专有软件，保留所有权利。仅允许通过本仓库 Releases 获取未修改的正式二进制版本；禁止反编译、传播源码或再分发源码。详见 `LICENSE`。

---

## English

This repository is used **only for submitting Issues and obtaining official Releases**.

> **Proprietary, closed-source project**: the source code is not public. This
> repository contains no source code; disclosing, sharing, or publishing the
> source in any form is prohibited.

### Download & Installation

1. Open the **Releases** page of this repository and download the latest `IRDispatch-<version>.jar`.
2. Put the jar into `.minecraft/mods/` (required on both client and server).
3. Install the following dependencies:
   - Minecraft **1.12.2** + Forge (14.23.5.2846 or newer)
   - Immersive Railroading (1.12.2-forge-1.10.0 or newer)
   - UniversalModCore, TrackAPI

### Feature Overview

- Dispatch Desk & Schedule Board: manual train control, route planning, automatic platform stops, cargo and fuel automation.
- Platform Editor & Visual Map Picker: real terrain and track map with one-block white selection squares at the top-left of each range.
- Block Sections & Auto Dispatch: signal/crossing redstone outputs, ATP stopping before red signals, slow-yields-to-fast scheduling, automatic platform assignment.
- Switch Control: a Switch Control Box placed against an IR switch branch track drives the turnout via IR's native redstone channel (powered = Turn, unpowered = Straight); the Dispatch Desk map picker and the automatic route control the box, right-click to configure Straight / Turn / Auto (output kept until the next request).
- Portable Dispatch Desk: right-click while holding it to open the dispatch desk UI.
- Thermal Automation: steam boiler pressure/temperature/water management; diesel temperature derating and automatic shutdown/cooling — thermal protection only outputs state and the speed governor applies throttle/brake uniformly, no more fighting.
- Automatic Section Occupancy Speed Limit: when a block section ahead is occupied or reserved by another train, the auto-dispatched train's speed limit is reduced to a configurable value (default 25 km/h, can be disabled).
- Thermal Automation: steam boiler pressure/temperature/water management; diesel temperature derating and automatic shutdown/cooling.
- Map & Stopping Improvements: all map screens render train models top-down and open centered on the player; braking-distance one-shot stops; thermal protection and auto navigation no longer fight over throttle/brake.
- Unreachable Detection & Turnaround Items: no-progress detection reports an error, stops the train and cancels the task; turnarounds are independent items in the Schedule Board with map-picked turnaround points (flips reverser on arrival) or turntables (secondary, slower: the train stops and the table rotates 180°), and the map highlights the previous/next stop points while picking.
- Schedule Board Turnaround Items: add/reorder/delete independent turnaround items; choose Turnaround Point (primary) or Turntable (secondary, slower); turntable selection renders turntables on the map with a white selection square at the center; failures or timeouts report an error and cancel the task.

See `README.md` in this repository or the documentation shipped with the release for full usage and commands.

### Submitting Issues

Please use the **Issues** page and include when possible:

- Game log (`logs/latest.log` or crash report)
- Reproduction steps and expected behavior
- Versions of IR, Forge and other related mods
- Screenshots for UI/rendering issues

### Configuration

`config/irdispatch.cfg`

| Key | Default | Description |
|---|---|---|
| `thermal.globalProtection` | `false` | Enable thermal safety protection for all locomotives including manual driving |
| `section.occupancySpeedLimitKmh` | `25` | Speed limit (km/h) applied to auto-dispatched trains when a block section ahead is occupied/reserved by another train; `0` disables |

### License

Proprietary, closed-source software. All rights reserved. Only unmodified official binary releases from this repository's Releases page may be obtained; decompiling or redistributing the source is prohibited. See `LICENSE`.
