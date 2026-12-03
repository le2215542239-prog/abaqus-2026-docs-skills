# Chapter 015: Progressive Damage and Failure / Damage and Failure for Fiber-Reinforced Composites

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Damage and Failure for Fiber-Reinforced Composites、Damage Initiation for Fiber-Reinforced Composites、Damage Evolution and Element Removal for Fiber-Reinforced Composites

## 核心要点
纤维增强复合材料渐进损伤：单向带 Hashin 与 LaRC05 判据、双向织物 ply fabric 判据，基于能量耗散的演化律与单元删除。层合板/织物复合材料结构的纤维断裂、屈曲扭结、基体开裂/压碎预测时查阅。

## 关键概念
- **单向复合材料**：弹性-脆性，损伤起始前无显著塑性，常忽略塑性；材料属性必须在局部坐标系给出，局部 1 向=纤维向（lamina 在 1-2 面）；未损伤响应用任一正交弹性定义（平面应力正交最方便）。
- **双向织物复合材料**：剪切响应由基体非线性主导（塑性+微裂纹刚度退化）；纤维向假定正交；必须用 **bilamina elasticity**（拉压不同模量）定义未损伤响应；区分拉伸/压缩纤维失效模式。
- **Hashin 判据（单向，两求解器）**：四种模式——fiber tension（σ₁₁≥0）、fiber compression（σ₁₁<0）、matrix tension、matrix compression；输入强度 Xᵀ、Xᶜ、Yᵀ、Yᶜ、Sᴸ、Sᵀ 及系数 α（剪切对纤维拉伸判据的贡献）；α=0 且特定形式得 Hashin-Rotem (1973)，α=0 得 Hashin (1980)；有效应力 σ̂=M_d·σ（M_d 损伤算子，含 d_f、d_m、d_s）。
- **LaRC05 判据（单向，仅 Standard，三维）**：Pinho et al. (2012)；四机制 matrix cracking（临界面角 α₀ 数值寻优）、fiber tension、fiber splitting、fiber kinking（纤维错位坐标系，φᶜ 与 ψ 联动寻优）；参数含断裂面角 α₀（默认 53°）、纵/横向剪切摩擦系数 ηᴸ、ηᵀ（未给时程序计算）；仅影响输出，演化仅在 XFEM 富集单元下支持。
- **Ply fabric 判据（双向，仅 Explicit）**：Johnson (2001)/Sokolinsky (2011) 各向异性损伤；五模式：4 个纤维失效（两向×拉压）+1 个基体剪切。
- **演化律**：基于能量耗散；特征长度 L 引入应力-位移关系缓解网格依赖；每模式给断裂能 G_c（对应应力-位移三角形面积）；损伤变量单调增长；部分损伤态卸载沿原点线往返。
- **损伤弹性矩阵**（Hashin）：C_d 由 d_f、d_m、d_s 三个标量损伤变量退化（d_f 由 d_ft/d_fc 按 σ̂₁₁ 符号激活，矩阵含 Macaulay bracket）；ply fabric 版由 d_f1、d_f2、d_s 退化，弹性常数按拉/压值内插。

## 命令与 API
- 单元限制：Hashin 与 ply fabric 限 plane stress 公式单元（plane stress、shell、continuum shell、membrane）；LaRC05 可用于 3D solid、plane stress、shell、solid shell、membrane。
- 输出：每判据一个输出变量，≥1.0 表示满足；未配演化律时仅输出不退化（可用来评估损伤倾向）。
- `VUCHARLENGTH`：自定义特征长度（Explicit）。
- viscous regularization：Hashin 模型可用以改善软化段收敛（Standard）。
- 失效后选项：默认删单元；可保留单元（见 ch014 同款 D_max 机制）。
- ply fabric 剪切损伤：d_s 随 ln(γ̄) 增长至最大值，参数 d_s^max、β_s。

## 常见误区
- **织物模型用普通正交弹性**：必须 bilamina（拉压不同模量）平面应力正交弹性，否则无法区分拉压失效。
- **局部坐标不沿纤维**：1 向（织物再加 2 向）必须对齐纤维，否则强度分量全错。
- **LaRC05 期望常规单元渐进退化**：常规单元仅评估判据输出；渐进退化仅在 XFEM 富集单元。
- **忽略网格依赖**：必须给各模式 G_c 走能量演化；勿用纯应力-应变软化。
- **单向模型配塑性**：单向复合材料弹性-脆性，塑性通常忽略。

## 要点速记
1. 单向带选 Hashin（壳类单元、两求解器）或 LaRC05（Standard、3D 实体、XFEM）。
2. 双向织物在 Explicit 用 ply fabric 判据+bilamina 弹性。
3. 每个失效模式单独给一个 G_c；强度（Xᵀ/Xᶜ/Yᵀ/Yᶜ/S）与弹性常数用标准 coupon 试验标定。
4. 判据不配演化律=只做失效指标输出（类似失效度量，ch004）。
5. Hashin 的 α 系数控制剪切对纤维拉伸判据的贡献，注意区分 1973/1980 版本。
6. 壳/膜单元特征长度=参考面特征长度（面积开方）。

## 关联
- **ch013**：渐进损伤总框架。
- **ch014**：延性金属损伤（演化律、删单元、特征长度机制同源）。
- **ch016**：多尺度（mean-field）纤维复合材料组分级损伤。
- **ch017**：广义各向异性失效准则（Tsai-Wu 等，仅判据无演化）。
- **ch004**：平面应力正交弹性与 bilamina 定义、失效度量。
- **外部概念**：XFEM、Hashin-Rotem、Pinho LaRC05、Macaulay bracket。
