# Chapter 001: 前言与更新说明

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Interactions Guide、What's New

## 核心要点
本章是本册导言：说明 Abaqus 提供了多种接触定义途径（Abaqus/Standard 与 Abaqus/Explicit 各自的接触途径，优劣不同），并汇总 2024 GA → 2026 GA 各版本在接触/相互作用方面的新特性。当你需要确认某功能从哪个版本开始可用、或需要快速了解本册范围时查本章。

## 关键概念
- **Abaqus Interactions Guide**：描述 Abaqus 接触与相互作用模型的官方指南，属于 Abaqus 文档集的一部分，PDF 版可从指南首页下载。
- **接触定义途径**：Abaqus/Standard 与 Abaqus/Explicit 各自提供多种接触建模方式（general contact、contact pair、接触单元等），每种途径各有优势与局限。
- **What's New 版本节奏**：GA（General Availability，每年 11 月）+ FD01–FD04 功能递送版（每年 2/4/6/8 月）；部分 FD 版无接触增强。

## 命令与 API
本章为概览性内容，无命令签名；涉及的新特性均关联到以下 keyword（详见后续章节）：
- `*CONTACT CONTROLS ASSIGNMENT`：控制 beam/shell 接触面表示方式（2026 GA、2025 FD01 新特性均通过它配置）。
- `*SURFACE BEHAVIOR`：no separation 压-过盈关系（2025 FD01 起 Explicit 可单独使用，不再强制搭配 rough friction）。
- `*SURFACE PROPERTY`、`*SURFACE PROPERTY ASSIGNMENT`、`*WEAR SURFACE PROPERTIES`：接触磨损（Archard 方程）属性定义。
- `*STEP CYCLING`、`*STEP CYCLING CONTROL`：磨损分析的步循环（2025 GA）。
- `*ADAPTIVE MESH`：ALE 自适应网格与磨损联合（2024 FD03）。

## 参考表：版本新特性速查（接触相关）

| 版本 | 新特性 | 要点 |
|---|---|---|
| 2026 GA | Beam 圆形截面接触面表示（Standard） | 可配置内部生成表面单元表示圆截面 beam/pipe 的接触面；梁端建模更精确、输出更细 |
| 2025 FD04 | 无增强 | — |
| 2025 FD03 | Steady-State Transport 中的接触磨损（Standard） | 直接在稳态输送分析中指定 surface wear properties，自动算磨损率并输出总磨损距离；替代 UMESHMOTION 方案 |
| 2025 FD01 | Explicit 中 no separation 接触 | general contact 中可单独定义 no separation（接触后法向不分离、切向可滑），无需 rough friction；但滑出接触面边缘时仍会分离 |
| 2025 FD01 | Shell 周边接触面表示（Standard） | 内部生成沿 shell perimeter 的表面单元并向内延伸一行，保证参考面连续 |
| 2025 FD01 | 非圆截面 beam 接触默认真实几何（Standard） | 默认按真实截面生成接触面；可用 `*CONTACT CONTROLS ASSIGNMENT` 回退旧行为 |
| 2025 FD01 | PDF 指南每版更新 | 随 HTML 版同步更新 |
| 2025 GA | 磨损步循环（Step Cycling） | 每个模拟循环代表一批物理循环，批大小随当前磨损率演化；磨损系数按批大小缩放 |
| 2024 FD03 | ALE 支持磨损（Explicit） | 磨损距离大（与单元尺寸同量级）时用 ALE 保持网格质量并反映几何侵蚀 |
| 2024 FD02 | Explicit cohesive contact 性能提升 | 缩放默认 contact penalty stiffness 同时缩放 cohesive stiffness；大模型提速约 12–13% |
| 2024 FD02 | Explicit 接触磨损 | 基于 Archard 方程，仅限 general contact + 实体单元；磨损距离仅进入穿透计算，不改几何 |
| 2024 FD02 | 参考螺纹几何可用性 | small-sliding general contact 的 reference thread geometry 可指定在任一面上（不再限定 secondary surface） |
| 2024 FD01 | Standard 接触磨损（Archard） | 磨损距离作为接触算法节点偏移，CWEAR 输出；磨损与接触应力双向耦合 |
| 2024 GA | 无增强 | — |

## 常见误区
- **假设旧版支持新功能**：wear（Standard 2024 FD01 / Explicit 2024 FD02）、no separation 独立使用（Explicit 2025 FD01）等均有明确版本门槛，查实现前先看本表。
- **Explicit 磨损忽略几何变化**：2024 FD02 的实现仅把磨损距离作为穿透计算偏移，不更新底层单元几何；磨损量大时需配合 ALE（2024 FD03+）。
- **Beam 接触表示新旧默认不同**：Standard 2025 FD01 起默认用真实非圆截面；复现旧结果需显式回退。

## 要点速记
1. 先用本表确认目标功能的最低版本，再查对应章节细节。
2. 磨损类问题优先查 ch007（Contact Wear）+ 本表版本门槛。
3. Beam/shell 接触面表示的配置统一走 `*CONTACT CONTROLS ASSIGNMENT`。
4. Explicit 的 no separation 不等于 tie：滑出对面边缘仍会失去接触。
5. PDF 版指南从 2025 FD01 起每版同步更新。

## 关联
- **ch003 / ch005**：general contact（Standard/Explicit）是多数新特性的载体。
- **ch007**：机械接触属性（摩擦、磨损、cohesive、no separation 等）详细模型。
- **外部概念**：Archard 磨损方程、ALE 自适应网格、steady-state transport（轮胎磨损）。
