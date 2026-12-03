# Chapter 027: Analysis Procedures and Techniques / Adjoint design sensitivity analysis

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Adjoint DSA for static procedures / frequency procedures / implicit transient dynamic procedures / combined Abaqus and fe-safe–based fatigue procedures

## 核心要点

本章验证 Abaqus/Standard 的伴随（adjoint）设计灵敏度分析：静力、频率、隐式瞬态动力、以及 Abaqus + fe-safe 联合疲劳流程的灵敏度。所有结果均与有限差分计算对比验证。

## 关键概念

- **Adjoint DSA**：伴随法灵敏度，设计变量多时比 direct DSA 高效。
- **Topology sensitivity**：拓扑灵敏度，设计变量为材料相对密度（relative material density），缩放本构属性、物理密度与应力松弛。
- **Sizing sensitivity**：尺寸灵敏度（壳厚、复合材料层厚与铺层角）。
- **Shape/bead sensitivity**：形状/加强筋灵敏度（节点位置）。
- **User-defined element design response**：用户自定义单元设计响应，用用户子程序 `UELEMDRESP` 定义（应力或塑性应变基础）。
- **Neuber / Glinka plasticity correction**：塑性修正因子型设计响应，材料数据以表格或 Ramberg-Osgood 模型定义。

## 命令与 API

- 静力：1 或 4 单元模型（弹性或弹塑性），集中/体载荷/温度加载；覆盖 general 步（几何线性/非线性、材料线性/非线性）与多 load case 的 linear perturbation 步。
- 频率：B31、C3D8；设计变量为相对密度、格构梁半径、节点形状；验证多特征频率灵敏度及含 model change 的模型。
- 隐式瞬态动力：CPS4、C3D8、S4；几何非线性 + 摩擦接触 + MPC；设计参数为相对密度或壳厚；设计响应在多个时间点定义。
- 疲劳联合流程：C3D10、S3（48 实体 + 8 壳单元）；Abaqus 线性摄动多 load case 的应力结果驱动 fe-safe 疲劳计算，得到疲劳设计响应及其对 stress tensor 分量的偏导；含 damage design response；用 `abaqus fetch` 提取示例文件。

## 验证结论

- 所有伴随灵敏度结果均与有限差分结果吻合。
- 静力页覆盖的响应类型：主应力与 signed von Mises 应力、Tsai-Wu 与 Hoffman 失效准则（UELEMDRESP）、Neuber/Glinka 塑性修正（表格与 Ramberg-Osgood 两种材料输入）、2D/轴对称（含 twist）/3D 的 regular、hybrid、modified、modified-hybrid 单元公式。

## 常见误区

- **忽略单元公式差异**：hybrid/modified/modified-hybrid 公式的拓扑灵敏度分别验证，不可混用结论。
- **疲劳灵敏度绕过 stress 偏导**：fe-safe 联合流程的灵敏度通过对应力张量分量的偏导传递。

## 要点速记

1. 伴随法灵敏度一律与有限差分对比验证。
2. 拓扑/尺寸/形状三类设计变量分别对应相对密度、厚度、节点位置。
3. 自定义响应用 UELEMDRESP 用户子程序。
4. 多 load case 线性摄动步支持伴随 DSA。
5. 疲劳灵敏度走 Abaqus 应力 → fe-safe → 偏导回传链路。

## 关联

- **ch026**：direct DSA；伴随法与直接法互补。
- **ch023**：频率伴随 DSA 支持 model change。
- **外部概念**：拓扑优化（SIMP）、伴随方程、疲劳寿命预测（fe-safe）。
