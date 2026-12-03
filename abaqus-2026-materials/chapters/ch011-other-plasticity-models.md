# Chapter 011: Inelastic Mechanical Properties / Other Plasticity Models

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Extended Drucker-Prager Models、Modified Drucker-Prager/Cap Model、Soft Rock Plasticity Model、Mohr-Coulomb Plasticity、Critical State (Clay) Plasticity Model、Crushable Foam Plasticity Models、Fabric Material Behavior、Jointed Material Model

## 核心要点
压力相关与地质/泡沫/织物类塑性模型：扩展 Drucker-Prager 三屈服面、D-P/Cap、软岩、Mohr-Coulomb、临界状态黏土、可压溃泡沫、机织物与节理材料。岩土工程、颗粒/聚合物摩擦材料、吸能泡沫、气囊织物建模时查阅。

## 关键概念
- **扩展 Drucker-Prager**：摩擦类材料（土、岩石、聚合物），压缩屈服强度>拉伸；屈服面按子午面形状分 linear / hyperbolic / general exponent 三种；linear 模型偏量面可非圆（K 控制三轴拉/压屈服比），双曲与指数型偏量面为 Mises 圆、子午面双曲流动势（一般非关联）；等向硬化/软化；可率相关（聚合物 0.1–100/s）；Standard 中 linear 型可配蠕变。
- **D-P/Cap**：D-P 剪切失效段（理想塑性）+椭圆 cap 段；cap 随体积非弹性应变硬化（压实硬化、剪胀软化）；硬化律为静水压缩屈服应力 p_b(ε_vol^in) 分段线性；Standard 双蠕变机制：cohesion（剪切区）与 consolidation（cap 区）。
- **Mohr-Coulomb**：经典直线子午面+不规则六边形偏量截面，但流动势完全光滑（子午面双曲线+Menétrey-Willam 偏量截面）；φ=0 退化 Tresca；可选 Rankine tension cutoff；等向 cohesion 硬化；不含率相关。
- **Clay（临界状态）**：三不变量屈服+关联流动+体积非弹性应变硬化；M=临界状态线斜率，β（湿侧椭圆修正），K=三轴拉/压流应力比（0.778≤K≤1 保凸）；硬化可分段线性或 Standard 指数律（配多孔弹性+各向同性屈服）；可选静水拉伸硬化；可配正则化缓解网格依赖。
- **软岩塑性**：Crook et al. (2006)；非关联流动（Standard 需非对称求解）；屈服面随压力从圆角三角形过渡到圆形；可配正则化。
- **Crushable foam**：偏量面 Mises 圆+子午面椭圆；volumetric hardening（椭圆演化由体积压实塑性应变驱动，静水拉伸固定点 p_t 通常取初始静水压缩屈服的 5–10%）与 isotropic hardening（Deshpande-Fleck，自相似演化，静水拉压同响应）；形状参数 k、p_t/p_c⁰ 须满足约束否则报错；单调加载。
- **Fabric（Explicit）**：fill/warp 两纱向非正交随变形；名义应力由纱向名义应变与夹角变化（剪切）定义；试验数据模型假定两向独立、剪切与正向独立，可分别给加载/卸载曲线（非线性弹性、损伤弹性、弹塑性残余）；`VFABRIC` 子程序建复杂模型；压缩褶皱仅以 smeared 方式捕捉；弯曲与面内压缩刚度可忽略。
- **Jointed material（Standard）**：高密度平行节理系抹平为连续滑移系；法向应力转拉时节理张开、法向刚度瞬零（应力判据张开、应变判据闭合）；张开节理剪切由 shear retention 参数控制；主要适用于压应力为主。

## 命令与 API
- D-P 硬化等效应力可选单轴压缩/单轴拉伸/剪切（cohesion）屈服应力，对应等效塑性应变率定义不同。
- Mohr-Coulomb 输出：SP1/SP2/SP3 对应主应力（单元试验校核用）。
- D-P/Cap：K 为中间主应力依赖参数，K=1 时偏量面为 Mises 圆（Standard 默认、Explicit 唯一）；凸性要求 0.778≤K≤1。
- 各向异性屈服面类模型（D-P linear、clay K 值）必须校核凸性条件。

## 常见误区
- **用 linear D-P 拟合 Mohr-Coulomb 数据**：linear 模型无法贴近 Mohr-Coulomb，需转换参数；拉应力显著时改用 hyperbolic 模型并备静水拉伸数据。
- **D-P/Cap 失效面区用于大应力反转**：失效面区仅单调加载合理；cap 区可承受大反转。
- **非关联流动模型忘开非对称求解**：Standard 中软岩等非关联模型刚度矩阵非对称。
- **应变软化/局部化不做正则化**：clay、软岩模型建议配正则化以缓解网格依赖。
- **crushable foam 用于循环加载**：短时事件理想化为塑性，单调加载适用。
- **jointed material 用于拉应力区/低围压**：节理反复开闭导致数值困难。

## 要点速记
1. 有凝聚力+摩擦角数据选 linear D-P 或 Mohr-Coulomb；有三轴拉压数据选 hyperbolic/exponent。
2. 需要压实帽盖与剪胀控制选 D-P/Cap；饱和黏土选 clay 临界状态。
3. 泡沫吸能选 crushable foam（volumetric 或 isotropic hardening 按静水拉伸行为取舍）。
4. 气囊/帆布选 fabric（试验数据或 VFABRIC），注意限 Explicit。
5. 层状沉积岩压应力工况选 jointed material，配各向同性线弹性。
6. 率相关屈服可用于 D-P 与 crushable foam，不可用于 Mohr-Coulomb。

## 关联
- **ch009**：非弹性总览与硬化数据规则。
- **ch010**：率相关屈服细节、金属类模型。
- **ch004**：多孔弹性（clay 指数硬化的搭档）。
- **ch014**：D-P 可组合的渐进损伤。
- **外部概念**：Orientations、Menétrey-Willam 截面、Deshpande-Fleck 金属泡沫、VFABRIC。
