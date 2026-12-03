# Chapter 021: Analysis Procedures and Techniques / Submodeling

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：General submodeling / 2D·3D·cylindrical·axisymmetric(+twist) continuum submodeling / membrane / shell / surface element / heat transfer / coupled temperature-displacement / pore pressure / piezoelectric / acoustic / shell-to-solid / gasket / miscellaneous submodeling tests

## 核心要点

本章系统验证 Abaqus/Standard 与 Abaqus/Explicit 的 submodeling（子模型）能力：全局模型粗算、局部细化子模型由全局结果驱动。覆盖几乎所有单元类别与物理场。查此章确认子模型插值、驱动边界与分析步组合的适用性。

## 关键概念

- **Driven nodes**：子模型边界上由全局模型结果驱动的节点，其变量幅值从全局分析输出插值得到。
- **General submodeling**：全局模型用梁/壳、子模型用壳/实体的跨单元类型子模型（如 `GlobalSkinStringer.inp` + `SkinStringerSubmodelBeamShell.inp`；`GbStoS.inp` 全局半实体半壳经 shell-to-solid coupling 连接，子模型 `SubStoS.inp` 全实体）。
- **Shell-to-solid submodeling**：壳全局模型 → 实体子模型（S3R/S4/S4R/S8R/STRI3 全局，C3D8I/C3D20R 子模型）。
- **`*SUBMODEL, GLOBAL ELSET`**：指定全局单元集，限定驱动变量插值来源。
- **TIMESCALE parameter**：当全局与子模型分析步时间不同时（如 Explicit 准静态 → Standard 静力），缩放驱动节点时间变量以匹配子模型步时间。
- **Cross-procedure submodeling**：全局与子模型可用不同求解器/过程（Explicit↔Standard、静力↔动力、应力↔耦合温-位移）。

## 命令与 API

各物理场测试单元：

| 子模型类别 | 单元 |
|---|---|
| 2D 连续体 | CPE3/4/4H/4R/6/6M/8/8H/8R, CPS3/4/4R/6/6M/8, CPEG3/4/6/6M/8 |
| 3D 连续体 | C3D4/5/6/8/8R/10/10HS/10M/15/20/27, SC6R/SC8R |
| 轴对称 | CAX3/4I/4R/6/6M/8H/8R；带 twist：CGAX4R/4/6M/6MH/8H |
| 圆柱单元 | CCL9/12/18/24 |
| 壳 | S3/3R/3RS/4/4R/4RS/4RSW/8R, STRI3 |
| 膜/表面 | M3D3/4/4R/6/8R；SFM3D3/4/6/8R |
| 垫片 | GK3D6/6T/8/8T, GKAX4, GKPE4, GKPS4 |
| 压电 | C3D8E, CPE8E, CPS8E |
| 孔压 | C3D8PH/8PT/10MP/20P/20RP, CAX4RP/6MP/8P/8RP, CPE4P/6MP/8P/8RP |
| 热传导 | DC2D4, CPE4RT, CPS4RT（Explicit） |
| 耦合温-位移 | C3D8(T/HT/RHT/RT), C3D20 系, CAX/CGAX/CPE/CPEG/CPS 的 T/HT 系 |
| 声学 | AC2D/AC3D/ACAX 系列 |

典型输入文件对：`pgc24dfs.inp`（热传导全局）/`psc24df1.inp`（子模型）；`submproc_g_quasi2static_xpl.inp`（TIMESCALE 全局）/`submproc_s_quasi2static_std.inp`（子模型）。

## 验证结论

- 各类算例中，所有驱动变量（位移、声压、电势、温度、孔压等）的幅值均在全局分析输出中被正确识别并施加到子模型驱动节点；子模型与全局模型响应一致。
- 轴对称：右面压力 −1.0×10⁶；带 twist 算例 step II 顶面扭转 0.01 rad。
- 声学：管道一端吸收边界、另一端加载，子模型网格更密且驱动节点落在全局单元边界上；线性全局模型角节点声压 1.0，顶部阻抗边界（压力-位移比例系数 2.3323×10⁻³）；体积模量 1.42176×10⁵、密度 1.293。
- 孔压：soils consolidation 过程，右面分布流量 0.002、sink 孔压 14.7；非轴对称模型孔压沿 x 线性变化、轴对称模型沿 r 对数变化，子模型与全局等值线吻合。
- 垫片：上刚性面下移并旋转产生空间变化应力，子模型应力分布与全局一致。
- 膜/表面单元：驱动变量插值正确，但由于指定位移/集中力图案被移到子模型物理位置，两模型应力场不一致（预期行为）。
- misc：TIMESCALE 参数在步时间不同时正确缩放幅值曲线；不同求解器组合（Explicit 全局→Standard 子模型等）结果吻合。
- 提取异常：`submodelcoupledtemp.htm` 页面的提取文本只剩输入文件列表（C3D8T/C3D20T/CAX/CGAX/CPE/CPEG/CPS 各 T/HT 变体的全局-子模型 inp 对），正文描述缺失。

## 常见误区

- **多层壳共享切割面**：全局模型部分区域厚度方向有两层壳时，一般需用多个子模型确保驱动节点归属正确的全局单元。
- **期待膜/面子模型应力场与全局一致**：载荷图案映射到子模型物理位置后应力场不必一致，只验证驱动变量插值。
- **跨过程直接驱动不设 TIMESCALE**：步时间不同时必须用 TIMESCALE 或 TYPE=SURFACE 参数调整。

## 要点速记

1. 全局模型输出请求必须覆盖子模型驱动节点，否则无法插值。
2. 同一维度的不同单元类型可互为全局/子模型（声学页明确支持）。
3. Explicit 全局与 Standard 子模型互相驱动均可，用 TIMESCALE 对齐时间。
4. 准静态 Explicit 子模型用 smooth step 幅值加载。
5. 孔压子模型驱动自由度 1、2、8（位移+孔压）。
6. 温度效应较小时可用应力全局模型驱动耦合温-位移子模型。

## 关联

- **ch016**：substructuring（子结构）与子模型是两种互补的降阶/局部细化技术。
- **ch023**：model change 与子模型同属局部分析技术。
- **外部概念**：Saint-Venant 原理（切割边界远离关注区）、网格收敛。
