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
- 热力自动控制：蒸汽机车锅炉气压/炉温/水量管理，柴油机车油温降功率与自动熄火冷却。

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
- Thermal Automation: steam boiler pressure/temperature/water management; diesel temperature derating and automatic shutdown/cooling.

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

### License

Proprietary, closed-source software. All rights reserved. Only unmodified official binary releases from this repository's Releases page may be obtained; decompiling or redistributing the source is prohibited. See `LICENSE`.
