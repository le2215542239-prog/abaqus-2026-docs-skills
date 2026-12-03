# Chapter 001: 前言与更新说明

> 来源：Abaqus Constraints Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Constraints Guide（概览）、What's New

## 核心要点
本章列出 Abaqus 可定义的全部约束类型，并汇总 2024–2026 各版本在约束方面的更新（主要集中在 Explicit distributing coupling 行为）。选择约束类型前先读本概览确定适用机制。

## 关键概念
Abaqus 的约束体系（kinematic constraints）包括：
- **Linear constraint equations**：线性多点约束方程（自由度间线性关系）。
- **Multi-point constraints (MPC)**：节点间线性或非线性约束（内建类型库）。
- **Kinematic coupling constraints**（仅 Abaqus/Standard）：逐节点指定受约束自由度的耦合。
- **Surface-based tie constraints**：把两个表面绑在一起。
- **Surface-based coupling constraints**：把表面上一组节点耦合到一个参考节点（含 kinematic 与 distributing 两种）。
- **Shell-to-solid coupling**：三维壳网格的边表面与三维实体网格的表面耦合。
- **Mesh-independent fasteners**：网格独立紧固件（如点焊）绑定两个或多个表面。
- **Embedded elements**：嵌入"宿主"单元组的单元。
- **Element end release**（仅 Standard）：释放梁单元一端的局部转动自由度。

## 命令与 API
| 约束 | 主要 keyword |
| --- | --- |
| 线性方程约束 | `*EQUATION` |
| 通用多点约束 | `*MPC` |
| 运动耦合 | `*KINEMATIC COUPLING` |
| 绑扎 | `*TIE` |
| 耦合 | `*COUPLING`（配 `*KINEMATIC` / `*DISTRIBUTING`） |
| 壳-实体耦合 | `*SHELL TO SOLID COUPLING` |
| 紧固件 | `*FASTENER` 系列 |
| 嵌入单元 | `*EMBEDDED ELEMENT` |
| 端部释放 | `*RELEASE` |

（各 keyword 精确语法见 ch002–ch004 对应主题页与 keyword 参考。）

## 参考表
**What's New（约束相关）：**

| 版本 | 更新 |
| --- | --- |
| 2026 GA / 2025 FD02–FD04 / 2025 GA / 2024 GA | 无增强 |
| 2025 FD01 | Explicit distributing coupling：参考节点转动与 cloud 节点耦合方式自动判定——cloud 节点接近共线时纳入 cloud 节点转动（此前 Explicit 只耦合 cloud 节点平动，共线时形不成有效约束）；Standard 已有此能力；可用 `*DISTRIBUTING` 设置控制；PDF 指南自该版起随 HTML 逐版更新 |
| 2024 FD01 | Explicit 默认把"cloud 节点只关联单一单元 facet 且参考节点不是 connector 节点"的 distributing coupling 自动转换为 tie constraint——避免重叠 coupling 引入人工质量；约束系数略有差异（静力等效但局部反力分布不同，示例：单力下 RF3 由 0.65/0.25/0.25/−0.15 变为 0.81/0.09/0.09/0.01）；可关闭转换；官方推荐用 connector 单元建模柔顺从紧固件而非六面体"nugget" |

## 常见误区
- **Explicit 中用六面体块当紧固件连两个 distributing coupling**：会产生重叠 coupling 与人工质量；2024 FD01 起默认转 tie，但更推荐 connector 单元方案。
- **cloud 节点共线还指望旧行为**：旧版 Explicit 此时参考节点转动耦合无效；新版自动纳入转动项，但不需要时纳入会增加计算量——按需显式控制。

## 要点速记
1. 选约束先看是否需要逐自由度控制（kinematic coupling）、传力加权分配（distributing coupling）还是刚性跟随（tie/MPC）。
2. Explicit 与 Standard 的 coupling 行为在 2025 FD01 后对齐了共线情形处理，但默认项选择仍需人工判断。
3. 约束重叠（overconstraint）是常见错误来源，检查方法见 ch004（Overconstraint Checks）。
4. 本册分章：ch002 运动约束总论与执行规则；ch003 方程/MPC/运动耦合；ch004 面基约束（tie/coupling/shell-to-solid/fastener/embedded/release/过约束检查）。

## 关联
- **ch002**：kinematic constraint 执行方式与重叠约束规则。
- **ch003 / ch004**：各类约束的详细定义。
- **外部概念**：About Connectors（柔顺从紧固连接）；*DISTRIBUTING keyword 参考。
