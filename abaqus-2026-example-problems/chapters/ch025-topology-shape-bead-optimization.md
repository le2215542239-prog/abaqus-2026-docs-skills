# Chapter 25: Structural Optimization Analyses / Topology, shape, and bead optimization analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Topology optimization of an automotive control arm；Shape optimization of a connecting rod；Bead optimization of a plate

## 核心要点

本章三个例题覆盖 Tosca/Optimization 模块的三种优化类型：控制臂拓扑优化（topology）、连杆形状优化（shape）、简支板加强筋优化（bead）。做结构轻量化、应力均衡、钣金加强筋设计时查阅。

## 关键概念

- **拓扑优化（topology optimization）**：修改设计区单元的材料属性（等效删除/添加单元）直至最优；本章用 condition-based 算法。
- **形状优化（shape optimization）**：仅微调设计区表面节点位置，用于设计后期外形基本定型时；必须启用 mesh smoothing 保证单元质量。
- **加强筋优化（bead optimization）**：壳单元节点沿法向移动增大惯性矩，提高刚度/特征频率，钣金冲压易实现，不增重。
- **设计响应（design response）**：如设计区应变能总和/最大值、体积、bead 高度；是目标与约束的输入。
- **目标函数（objective function）**：最小化应变能总和 ≡ 最大化刚度（compliance 倒数为 stiffness）；形状优化中可取各步最大 von Mises 应力的较大者再最小化（min-max）。
- **几何限制（geometric restriction）**：demold control（拔模方向，保证可锻/可铸、无倒扣）、frozen area（冻结区不参与优化）；边界条件节点默认自动冻结。
- **设计区（design area）**：夹具与载荷作用区必须排除在外，其单元属性不变。

## 命令与 API（Optimization 模块概念对应）

| 概念 | 说明 |
| --- | --- |
| Optimization task | topology / shape / bead，指定算法（condition-based） |
| Design area | 单元集合，边界/载荷区排除 |
| Design response | 应变能（sum/max）、体积、von Mises 最大值、bead 高度 |
| Objective | minimize strain energy / minimize max von Mises |
| Constraint | 体积分数（57%）、体积不变、bead 高度上限（20 mm） |
| Geometric restriction | demold control（±x 方向）、frozen area |
| Bead 参数 | bead width（60 mm）、bead height 约束（20 mm） |
| Mesh smoothing | 形状优化中保持单元质量 |

## 代码示例（配置要点伪代码）

```text
Topology task (condition-based):
  design area    = 控制臂中部单元集
  response1      = sum(strain energy)      -> objective: minimize
  response2      = volume                  -> constraint: = 57% 初始体积
  restrictions   = demold control(锻造拔模) + frozen area(上臂)

Shape task:
  responses      = 每步 max von Mises + volume
  objective      = minimize 两步中较大的 max von Mises
  constraint     = volume 不变
  restriction    = demold control ±x（铸造）

Bead task:
  objective      = minimize max strain energy
  constraint     = bead height ≤ 20 mm, bead width = 60 mm
```
- **说明**：三类任务的"响应-目标-约束-几何限制"配置骨架；对应 Abaqus/CAE Optimization 模块或 Tosca 界面操作。

## 参考表

| 例题 | 类型 | 模型 | 载荷 | 目标/约束 | 几何限制 |
| --- | --- | --- | --- | --- | --- |
| 控制臂 | 拓扑 | `C3D10` 半对称 orphan mesh | 下轴承心 70 kN(x)/−70 kN(y) | 最小化应变能和；体积 ≤57% | 锻造 demold + frozen area |
| 连杆 | 形状 | `C3D4`，两载荷步（25 kN 拉 / −2 kN+1.75 kN+转角 0.004 rad） | 大小端中心节点 | 最小化最大 von Mises；体积不变 | 铸造 demold ±x |
| 简支板 | 加强筋 | 600×600×1.5 mm 壳，Simpson 5 点 | 中心分区压力 1.0 | 最小化最大应变能；bead 高 ≤20 mm、宽 60 mm | 边界节点默认冻结 |

## 常见误区

- **载荷/夹具区纳入设计区**：会导致优化删除承载路径，必须排除或冻结。
- **形状优化不开 mesh smoothing**：表面节点移动后单元畸变，最终网格不可用。
- **拓扑优化不设制造约束**：结果可能含倒扣/不可锻结构，demold control 是落地关键。
- **混淆应变能和与最大值**：总和对应整体刚度，最大值对应局部柔度热点，目标选择要与设计意图一致。

## 要点速记

1. 先定设计区并排除夹具/载荷区，再配响应-目标-约束。
2. 最小化应变能和 ≡ 最大化刚度；应力均衡用 min-max von Mises。
3. 可制造性用 demold/frozen 几何限制在优化阶段就锁定。
4. 钣金加强筋优先 bead 优化：不增重、易冲压。
5. 形状优化务必启用 mesh smoothing。

## 关联

- **ch026**：尺寸优化（sizing）与本章同属 Optimization 模块。
- **ch027**：设计灵敏度分析（DSA）为优化提供梯度信息。
- **外部概念**：SIMP 拓扑优化思想、拔模约束、min-max 优化、钣金加强筋工艺。
