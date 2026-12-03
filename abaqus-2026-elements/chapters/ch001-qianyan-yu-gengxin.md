# Chapter 001: 前言与更新说明

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Elements Guide（总览）、What's New

## 核心要点
本册介绍 Abaqus 单元库——求解各类问题的核心工具集。每个单元由五个方面的行为特征刻画，并有唯一单元名（如 `T2D2`、`S4R`、`C3D8I`、`C3D8R`），单元名即编码了这五方面。查单元选型、行为定义前先读本章；查版本新增功能用 What's New 部分。

## 关键概念
- **单元名（element name）**：唯一标识，编码单元的五方面行为特征（族、维度、自由度/公式、节点数/积分等）。例：`T2D2`、`S4R`、`C3D8I`、`C3D8R`。
- **Element Definition**：定义单元的入口概念（详见 Abaqus 文档 Element Definition 章节）。
- **PDF 版本**：自 2025 FD01 起，各指南 PDF 随每次 HTML 版本发布同步更新（此前仅 GA 版更新）；可从各指南总览页下载。

## 命令与 API
- `*NORMAL`：节点法向定义 keyword，与梁法向强制功能相关。
- `*SURFACE SECTION`：表面截面定义 keyword，2025 FD01 起可定义常截面厚度。

## What's New 要点（按版本）
- **2026 GA（2025-11）**：新增带非协调模式与温度自由度的耦合温度-位移单元——Abaqus/Standard 的 `C3D8IT`、`C3D8IHT`，Abaqus/Explicit 的 `C3D8IT`。兼有温度 DOF 与非协调模式，适合弯曲变形结构的耦合热-应力分析。
- **2025 FD01（2025-01）**：
  - 空间梁可强制节点法向严格按用户指定，不被默认规则自动反转（通过 *NORMAL 相关选项）。
  - 表面单元（surface elements）可在 *SURFACE SECTION 中定义常截面厚度；厚度仅影响接触计算，不影响 rebar 层等其它计算。
  - Abaqus/Explicit 中 `C3D10` 单元支持几何线性分析（用于 Living Heart 预载分析获得更准确初始应力）。
- **2024 FD03（2024-06）**：全积分线性单元的弯曲稳定化（bending stabilization）可控制激活与强度，适用于 hyperelastic、hyperfoam、low-density foam 及用户自定义材料，改善大弯曲变形下的收敛性（对整体响应影响小）。
- **2024 FD01（2024-02）**：`SLIPRING` 连接器可由 Abaqus/Standard 在分析开始时计算接触角并在分析中更新，提高带-滑轮摩擦计算精度（此前假设常值或零）。
- 其余版本（2025 FD02–FD04、2025 GA、2024 GA/FD02/FD04）：无单元增强。

## 单元选型关联（来自 What's New）
| 场景 | 推荐 | 不推荐 |
| --- | --- | --- |
| 弯曲变形结构的耦合热-应力 | `C3D8IT`（Standard/Explicit）、`C3D8IHT`（Standard） | `C3D8I`（无温度 DOF）、`C3D8T`（弯曲时过硬、易剪切锁死） |

## 常见误区
- **用 `C3D8I` 做热分析**：`C3D8I` 无温度自由度，不能用于传热分析；需温度 DOF 且要非协调模式时选 `C3D8IT`/`C3D8IHT`。
- **依赖默认梁法向**：某些规则场景下 Abaqus 会默认反转 n2 法向，导致模型不同区域法向不连续；2025 FD01 起应显式强制法向。
- **表面单元不指定厚度又用于接触**：用户自定义表面单元默认零厚度，接触时建议指定厚度。

## 要点速记
1. 单元名本身就是规格说明，看到 `C3D8IT` 即知：3D 连续体、8 节点、非协调模式、带温度 DOF。
2. 耦合热-应力弯曲问题优先用新的 `C3D8IT`/`C3D8IHT`，不要用 `C3D8T`。
3. 查最新单元能力变化先看 What's New，再看对应单元库章节。
4. 下载 PDF 版本从各指南总览页获取，2025 FD01 起随版本同步更新。

## 关联
- **ch003**：`C3D8IT`、`C3D8IHT`、`C3D10` 所在的三维实体单元库。
- **ch008**：梁单元截面法向（*NORMAL 关联）。
- **ch038**：表面单元厚度定义（*SURFACE SECTION）。
- **ch019/020**：SLIPRING 连接类型。
