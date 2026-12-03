# Chapter 030: Analysis Procedures and Techniques / Co-simulation

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Fluid-structure interaction of a cantilever beam inside a channel / Abaqus/Standard to Abaqus/Explicit co-simulation

## 核心要点

本章验证联合仿真（co-simulation）：(1) Abaqus/Standard 与 FLUENT 单向耦合的流固耦合（FSI）悬臂梁；(2) Abaqus/Standard 与 Abaqus/Explicit 之间 lockstep 联合仿真。用于确认跨求解器/第三方代码的数据交换与数值稳定性。

## 关键概念

- **Unidirectional coupling**：单向耦合——FLUENT 计算流体压力并传给 Abaqus，结构变形不回传流体。
- **Lockstep co-simulation**：lockstep 方法下 Standard 与 Explicit 以相同时间增量同步推进各自解。
- **MpCCI project file**：联合仿真的项目/配置文件（Abaqus-FLUENT 耦合用）；Abaqus-Abaqus 用 `_config.xml` 配置文件。
- **Fluid-structure interface**：通过 surface definition 定义流固界面。
- **Fully developed flow**：充分发展流，由 FLUENT UDF（`fsi_channel_2d.c` / `fsi_channel_3d.c`）指定。

## 命令与 API

- FSI 结构单元：CPS4I（incompatible mode 平面应力，梁长向 100 单元、厚向 4 单元）。
- Abaqus↔Abaqus co-simulation 单元：B31、C3D8I、C3D8、C3D4、S4R、T3D2；每算例三件文件：`_std.inp`、`_xpl.inp`、`_config.xml`，另有全 Explicit 参考 `*_fullxpl.inp`。
- 交换量：法向表面压力与集中力（FSI）；位移/力（Standard-Explicit）。

## 验证结论

- **FSI 悬臂梁**：梁长 1 m、厚 0.01 m；上/下通道高 0.02/0.04 m；流体 ρ=1000 kg/m³、μ=0.001 kg/(m·s)；上/下通道 Reynolds 数 250/354；出口零表压；结构 E=1.09 GPa、ν=0.3。解析上各通道压力线性分布，悬臂梁在三角分布压力下变形，两通道结果可线性叠加。FLUENT 算未变形梁的流场（arrow 1）→ 压力送 Abaqus（arrow 2）→ Abaqus 第一增量算变形（arrow 3）。数值与解析结果可对比（吻合）。
- **Standard-Explicit lockstep**：长 20 截面 1×1 的梁，Standard 段固支、Explicit 段端部横向激励；线弹性大变形动力；各单元组合（含 Standard 侧 C3D4/Explicit 侧 C3D8 的异网格组合）结果与全 Explicit 参考解总体吻合良好。

## 常见误区

- **单位不一致**：Abaqus 不限定单位制，但必须与第三方代码（FLUENT）单位一致。
- **把单向耦合当双向**：本 FSI 验证仅单向——流体场基于未变形梁计算。

## 要点速记

1. FSI 界面对象用 surface 定义；四边形流体单元的面压力优于三角形。
2. 单向耦合验证以解析解（线性压力分布 + 悬臂梁三角载荷挠度叠加）为基准。
3. lockstep 联合仿真两侧用相同时间增量推进。
4. 每个 Abaqus-Abaqus co-simulation 需 std/xpl 两个 inp 加一个 config.xml。
5. 异单元/异网格（C3D4↔C3D8）耦合界面也在验证范围内。

## 关联

- **ch022**：声学-结构耦合属另一类多场耦合。
- **外部概念**：MpCCI 耦合中间件、FSI 分区耦合、CFD（FLUENT）。
