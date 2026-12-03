# Chapter 22: Mass Diffusion and Soils Analyses / Soils analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Plane strain consolidation；Calculation of phreatic surface in an earth dam；Axisymmetric simulation of an oil well；Analysis of a pipeline buried in soil；Hydraulically induced fracture in a wellbore；Permafrost thawing–pipeline interaction

## 核心要点

本章覆盖岩土（soils）耦合孔隙流体扩散-应力分析的典型例题：条基固结、土坝浸润面、油井注汽-抽油沉降、断层错动下埋地管道、水力压裂、冻土融沉-管道相互作用。做孔隙压力/固结/管土相互作用/水力压裂问题时查阅。

## 关键概念

- **孔隙压力单元**：二阶减缩积分带孔压单元（`CPE8RP`、`CAX8RP`、`C3D8RP`）是主流选择——减缩积分对二阶单元几乎总是更准更省；远场用无限元（`CINPE5R`、`CINAX5R`）。
- **网格渐变 MPC**：渐变网格处位移用 QUADRATIC MPC 强制抛物线协调，孔压用 P LINEAR MPC 强制线性插值，否则出现不协调。
- **固结初始步长**：时间步与网格/材料特征时间耦合；过小的步长只产生虚假振荡。油井例题最小初始步长取 1 天。
- **总孔压表述**：Abaqus 用 total pore pressure；重力以 BZ 分布载荷（而非 GRAV）定义时，输出孔压为超出静水压力的 excess pore pressure。
- **排水边界（drainage-only flow, QnD）**：浸润面与自由排水面相交时，以流速-孔压比例关系近似满足饱和区零孔压；渗流系数取特征值 k/(γw·c) 的约 10⁵ 倍（本例 10⁻¹ m³/N·s）。
- **部分饱和流**：浸润面以上负孔压代表毛细张力；饱和度-毛细压力关系在 absorption/exsorption 行为中定义。
- **PSI 管土相互作用单元**：`PSI24`（二维）/`PSI34`（三维），一侧共享管道单元（`PIPE21/PIPE31`）节点，另一侧代表远场地表并施加地面运动；本构按 force/unit length 定义。
- **水力压裂**：孔压黏聚单元 `COH3D8P`（traction-separation + quadratic traction 起裂 + 混合模式能量演化）+ 流体管单元模拟井筒流动；缝内牛顿流体切向/法向流，leakoff 系数可步依赖（`UFLUIDLEAKOFF`）。
- **冻土融沉耦合**：温度-孔压-位移全耦合单元 `C3D8RPT`（土）/`C3D8RT`（管），冻/融态刚度与渗透率差几个量级（黏土 E：冻 1.03×10¹¹ Pa → 融 6.89×10⁵ Pa）。

## 命令与 API

| 用途 | keyword / 单元 / 子程序 |
| --- | --- |
| 地应力平衡步 | `*GEOSTATIC`（初始地应力场 + 孔压分布） |
| 固结分析 | `*SOILS`（瞬态固结步） |
| 初始场 | `SIGINI`、`UPOREP`、`VOIDRI` 用户子程序（应力/孔压/孔隙比） |
| 排水边界 | 孔压流定义中用 QnD（drainage-only）类型标签 |
| PSI 单元 | `*PIPE-SOIL INTERACTION`，方向可不对称，极限力/单位长度 |
| 水力压裂流体 | 流体管单元 + connector；阀门用 `UFLUIDCONNECTORVALVE`，leakoff 用 `UFLUIDLEAKOFF` |
| 求解控制 | `*CONTROLS` 指定非默认 time average pore fluid flux 初值（低流速问题必做，否则连续性方程被当线性一步通过） |
| 无限域 | `CINPE5R` / `CINAX5R` 无限元 |

## 代码示例

```text
*STEP
*GEOSTATIC
...
*STEP
*SOILS, CONSOLIDATION
1.0, <总时长>          ! 初始步长≥特征时间(本例1天)
*CONTROLS, PARAMETERS=FIELD, FIELD=PORE FLUID PRESSURE
..., <非默认平均孔流>    ! 防止孔压增量被误判线性
```
- **说明**：固结类问题的标准骨架——先 `*GEOSTATIC` 平衡地应力，再 `*SOILS` 固结步；低流速问题必须用 `*CONTROLS` 覆写孔流收敛基准，否则连续性方程在首次迭代即被误判满足。

## 参考表

| 例题 | 问题类型 | 建模要点 | 结果要点 |
| --- | --- | --- | --- |
| 平面应变固结 | 半无限条基固结 | `CPE8RP` + `CINPE5R` 无限元；QUADRATIC/P LINEAR MPC | 与 Gibson et al. (1970) 解吻合 |
| 土坝浸润面 | 渗流（位移固定） | 上下游总孔压边界；QnD 排水边界；部分饱和 | 浸润面为零孔压轨迹；毛细区负压 |
| 油井注汽抽油 | 轴对称耦合扩散-位移+蠕变 | `CAX8RP`+`CINAX5R`；Drucker-Prager/Cap 塑性 + Singh-Mitchell 蠕变；5 步：地应力→蠕变平衡→注汽→抽油(−1.2 MPa)→5 年固结 | 地表沉降 0.13 m，泵吸上方最大错位 0.24 m；5 年采油 3.135 亿桶 |
| 埋地管道断层 | 管土相互作用 | `PIPE21`+`PSI24`；断层两侧 `R2D2` 刚性面转角施加 ±0.76 m 错动；对照解用 `JOINTC` 非线性弹簧 | 断层处管道应力集中；PSI 与 JOINTC 结果对比验证 |
| 水力压裂 | 孔压黏聚+井筒流 | `C3D8RP` 岩层 + `COH3D8P` 裂缝 + 流体管；2.4 m³/min 泵注 20 min；四步含 proppant 固定缝开度与 100 天生产 | 裂缝避开高应力下页岩但侵入上页岩；产量提升 >100 倍 |
| 冻土融沉管道 | 温度-孔压-位移耦合 | 顺序法（传热→固结）对比全耦合法（`C3D8RPT`）；管内 20°C 对流、地表 ±5°C 正弦季节温度；潜热相变 | 耦合分析温度更高（计孔流携热）、位移峰值更低——可用于更经济的非保守设计 |

## 常见误区

- **初始步长盲目取小**：固结/扩散问题中过小步长只产生虚假振荡，按特征时间准则取初始步长。
- **单位制混用致病态**：耦合扩散-位移方程两场的数值量级差太多会病态；油井例题选 in-lb-day 单位制。
- **忘记非对称求解器**：Drucker-Prager 非关联流动使刚度阵非对称，必须启用 unsymmetric storage/solution 才能保证收敛。
- **接触+耦合单元混用**：`C3D8RPT` 类耦合温度-孔压单元不支持接触，界面只能共节点。
- **漏设孔流求解控制**：低流速问题不设 `*CONTROLS` 会使孔压场退化。

## 要点速记

1. 岩土二阶单元优先减缩积分（`CPE8RP/CAX8RP/C3D8RP`），远场配无限元。
2. 分析流程以 `*GEOSTATIC` 起步，再接 `*SOILS` 固结步。
3. 渐变网格交界处位移/孔压分别用 QUADRATIC 与 P LINEAR MPC 保持协调。
4. 自由排水面用 QnD drainage-only 边界近似零孔压。
5. 管土相互作用用 PSI 单元；水力压裂用 COH3D8P + 流体管 + 专用子程序。
6. 冻土问题全耦合 `C3D8RPT` 计及孔流携热，结果比顺序法更接近真实且更经济。

## 关联

- **ch021**：质量扩散与固结同属扩散型瞬态分析，初始步长准则相通。
- **ch002**：井筒冲蚀（sand production）例题涉及同类孔隙介质塑性。
- **外部概念**：Biot 固结理论、Drucker-Prager/Cap 模型、JKR 之外的岩土塑性、permafrost thaw bulb。
