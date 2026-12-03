# Chapter 026: Analysis Procedures and Techniques / Direct design sensitivity analysis

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：DSA for continuum elements / structural elements / special-purpose elements / elastic materials / contact / DSA controls

## 核心要点

本章验证 Abaqus/Design 的直接设计灵敏度分析（DSA）：连续体、结构（膜/壳）、垫片等特殊单元、弹性材料与接触的响应灵敏度。判据均为与 overall finite difference（总体有限差分）结果对比。

## 关键概念

- **DSA（design sensitivity analysis）**：计算响应对设计参数的导数。
- **Total vs. incremental DSA formulation**：总量式与增量式两种 DSA 公式，几何线性/非线性算例均分别验证。
- **Sizing parameters**：尺寸类设计参数（材料属性、厚度）。
- **Shape parameters**：形状类设计参数（节点坐标）。
- **Overall finite difference**：灵敏度验证基准——整体有限差分。

## 命令与 API

- 连续体 DSA：静力步为主，另含 static perturbation 与 frequency 步；验证静力位移灵敏度与频率步特征值灵敏度。
- 结构单元：膜/壳，两单元模型（弹性或复合材料），每测试至少 1 个材料参数 + 1 个节点坐标，适当时加厚度参数。
- 特殊单元（垫片）：GK2D2/GK2D2N、GKPS4/4N/6/6N、GKAX2/2N/4/4N/6/6N、GKPE4/6、GK3D2/2N/4L/4LN/8/8N/6/6N/18/18N/12M/12MN；几何非线性，垫片夹于连续体单元之间，设计参数控制垫片截面属性。
- 弹性材料：CPE4I、CAX4、C3D8、S4R；各向同性弹性（几何线性、含温度依赖）、超弹性 Ogden 与 polynomial（几何非线性、系数输入）、hyperfoam；材料系数为主设计参数；验证单元/节点响应灵敏度及选定算例的特征值/特征频率灵敏度。
- 接触：C3D8、C3D10M、CPE4、CPE6M、S4R；可变形体与刚性面（解析与离散刚性面）；small-sliding 无摩擦，finite-sliding 用 Coulomb 摩擦（μ=0.2）；二维/三维一阶实体 + 超弹性；设计参数为影响从面形状的参数与摩擦系数；验证 CPRESS 与 CDISP 灵敏度；全部用 incremental DSA。
- DSA controls：验证 DSA 控制行为、输出变量、不支持单元的处理与 restart。

## 验证结论

- 所有页面的响应灵敏度均与 overall finite difference 结果（或手算）吻合。
- 接触 DSA：方块（4–8 单元）一端固定、另一端刚性压头按指定位移压入；CPRESS/CDISP 灵敏度验证通过。

## 常见误区

- **只用一种 DSA 公式下结论**：total 与 incremental 公式行为不同，本章对两者分别验证。
- **在不支持的单元上开 DSA**：controls 页面专门验证不支持单元的处理行为。

## 要点速记

1. DSA 灵敏度验证基准是 overall finite difference。
2. 设计参数分 sizing（材料/厚度）与 shape（节点坐标）两类，均应覆盖。
3. 接触灵敏度用 CPRESS/CDISP 输出验证，摩擦系数也可作设计参数。
4. 材料 DSA 覆盖弹性、Ogden/polynomial 超弹性与 hyperfoam。
5. 频率步验证特征值/特征频率灵敏度。

## 关联

- **ch027**：adjoint DSA——设计参数多时用伴随法更高效。
- **外部概念**：设计灵敏度、形状优化、有限差分验证。
