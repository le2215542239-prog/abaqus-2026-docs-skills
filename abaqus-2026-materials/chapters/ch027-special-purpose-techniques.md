# Chapter 027: Special-Purpose Material Modeling Techniques

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Special-Purpose Material Modeling Techniques；Modeling the Cure Process in Thermosetting Polymers；Modeling Metallurgical Phase Transformations

## 核心要点
本章介绍特殊用途材料建模技术：基于内置用户材料/用户场机制的固化（cure）模型与冶金相变框架（增材制造/热处理），以及 Living Heart 心脏组织模型入口。这些功能通过特定的 material user type 标签 + 参数/属性表激活，而非普通 keyword。

## 关键概念
- **Material user type**：特殊用途模型各有独立 user type 标签：`CARDIAC_INITSTRESS_HYBRID`（心脏预应力力学分析）、`CARDIAC_TISSUE`（电分析）、`CARDIAC_TISSUE_HYBRID`（心跳力学分析，均见 Living Heart Model Guide）、`PHASE_TRANSFORMATION`（冶金相变）。
- **固化模型（旧版 special-purpose 方式）**：材料名必须以 `ABQ_CURE_MATERIAL` 开头，须含用户定义 eigenstrain（`*EIGENSTRAIN, USER`），参数/属性表类型以 `ABQ_Cure` 开头；至少分配 3 个 SDV；类型定义文件用 `abaqus fetch job=ABQ_Cure_types.inp` 获取。**注意**：ch022 的专用固化选项（`*CURE KINETICS` 等）更通用，官方建议优先使用并取代本节方式。
- **冶金相变框架**：面向增材制造与传统热处理；追踪 原料(raw)→液态→固态（RLS）物理状态、固相相变、晶粒形貌与晶粒尺寸；内部以 USDFLD 实现；类型定义文件 `abaqus fetch job=ABQ_phase_trans_types.inp`。

## 命令与 API

### 固化模型要点
- 固化度 α（0→1，不可逆）；动力学：Kamal 方程或转化率表格（α̇ 为 α、温度、场变量函数）。
- 不给 α₀ 或 m 时固化度全程为零；最大转化率可为温度函数（默认 1）。
- 放热 q̈ = ρ·H_R·α̇；收缩应变率形式，系数四种形式：volumetric/isotropic/orthotropic/anisotropic（后两者须局部取向）；收缩以 eigenstrain 进入本构（类似热应变从总变形中扣除）。
- 力学属性随固化度演化：场变量关联 α，材料数据按场变量定义。
- SDV 约定：SDV1=ALPHA（固化度）、SDV2=ALPHAR（转化率）、SDV3=DALPHARDT（转化率对温度导数）；输出 `SDV1–SDV3` 与 `EEIG`（固化收缩应变）。
- 单元：仅同时含位移与温度节点自由度的三维、平面应变、轴对称实体单元。
- 输入骨架：`*INCLUDE, INPUT=ABQ_Cure_types.inp` → `*MATERIAL, NAME="ABQ_CURE_MATERIAL_xxx"` → `*EIGENSTRAIN, USER` → `*PARAMETER TABLE, TYPE="ABQ_Cure_ReactionKinetics_Kamal"` 等 → `*DEPVAR`（3 个）。

### 冶金相变框架要点
- **RLS 状态**：固相线–液相线温度区间内发生原料/液/固转变；可重熔。
- **固相相变**：父相→子相，体积分数变化与当前体积分数成正比；可按温度速率和/或温度区间设定触发条件（两者都给则须同时满足）。
- **扩散型转变**：等温 JMA（Johnson-Mehl-Avrami）动力学（速率常数 k、Avrami 指数 n、母相平衡相对体积分数）；非等温用扩展 JMA（每时间步视为小等温步 +  fictitious time 等效）；k、n 可由 TTT 图起始/完成曲线标定；可逆转变有反向形式。
- **马氏体转变（非扩散）**：Koistinen-Marburger (KM) 模型，仅依赖温度（Ms 起始温度与转变系数 α_KM 可由 TTT 图水平线标定）；Abaqus 对其微分形式用 backward Euler 积分；仅当母相初始体积分数高于保留量时发生。
- **晶粒形貌**：凝固图（solidification map）由热梯度 G 与凝固速率 R 判定等轴/柱状/混合。**晶粒尺寸**：抛物线生长律（初晶粒尺寸、材料生长常数、气体常数、绝对零度）。
- **冶金状态材料属性**：用场变量表征物理状态、各固相体积分数比、柱状晶体积分数、晶粒尺寸，材料数据按场变量表格定义；用 `ABQ_PHASE_TRANS_FieldVariables` 参数表分配场变量。
- SDV 约定：SDV1=RLS（−1 原料 / 0 液 / +1 固，中间值为混合）、SDV2=FGRAINCOLUMNAR（柱状晶分数，液态时 −1）、SDV3=GRAINSIZE、SDV4 起为各固相体积分数 FPHASE_i（顺序同 `ABQ_PHASE_TRANS_SolidPhases` 表，可自定义标签如 FPHASE_ALPHA）；后续 SDV 为相变工作区。SDV 总数至少由固相数与相变数决定，且不得被其他用户子程序覆盖。
- 初始条件：通过对 SDV 赋初值设定（如 SDV1=−1 表示初始原料）。

## 参考表
| User type 标签 | 用途 |
|---|---|
| `CARDIAC_INITSTRESS_HYBRID` | 心脏组织预应力力学分析 |
| `CARDIAC_TISSUE` | 心脏组织电分析 |
| `CARDIAC_TISSUE_HYBRID` | 心跳力学分析 |
| `PHASE_TRANSFORMATION` | 冶金相变 |

## 常见误区
- **混用新旧固化建模**：`*CURE KINETICS`（ch022）与 `ABQ_CURE_MATERIAL` 特殊用途机制是两套实现，新方式更通用；不要在同一材料中混用。
- **相变框架 SDV 分配不足或被覆盖**：SDV 数由固相/相变表决定，工作区 SDV 被其他子程序占用会静默出错。
- **相变触发条件**：同时给温度速率与温度区间时两者是 AND 关系。
- **忘记 include 类型定义文件**：两套框架都必须先 `abaqus fetch` 并 include 对应 types.inp。

## 要点速记
1. 特殊用途模型 = user type 标签 + `ABQ_*` 参数/属性表 + SDV 约定，不是普通 keyword 路径。
2. 新做固化分析优先用 ch022 的专用选项；旧 `ABQ_CURE_MATERIAL` 机制保持兼容。
3. 相变框架动力学二选一：TTT 图或直接标定 JMA/KM 系数。
4. 用场变量把冶金状态（RLS、相比例、晶粒）映射到材料属性表。
5. SDV1–3 在两套框架中含义固定，输出前核对标签。

## 关联
- **ch022**：新版固化建模（推荐路径）。
- **ch028 / ch029**：`ABQ_Cure_*` 与 `ABQ_PHASE_TRANS_*` 全部参数表/属性表类型参考。
- **ch026**：USDFLD/UMAT 用户子程序机制（这些框架的底层）。
- **外部概念**：JMA 动力学、Koistinen-Marburger 方程、TTT 图、SLM 增材制造。
