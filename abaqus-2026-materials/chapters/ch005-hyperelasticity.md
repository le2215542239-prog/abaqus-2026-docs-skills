# Chapter 005: Elastic Mechanical Properties / Hyperelasticity

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Hyperelastic Behavior of Rubberlike Materials、Hyperelastic Behavior in Elastomeric Foams、Anisotropic Hyperelastic Behavior

## 核心要点
本章覆盖三类大应变弹性模型：近不可压缩橡胶类材料的各向同性超弹性、可压缩弹性泡沫的 hyperfoam 模型、以及各向异性超弹性（Fung / Holzapfel-Gasser-Ogden / Holzapfel-Ogden / Kaliske-Schmidt）。选应变能势形式、用试验数据标定系数、处理可压缩性与稳定性时查阅。

## 关键概念
- **应变能势 U**：超弹性以单位参考体积应变能定义；Abaqus 各向同性形式写为偏量+体积可分离 U=U_dev+U_vol。有限应变应用，必须考虑几何非线性。
- **可压缩性判据**：用初始体积/剪切模量比 K₀/μ₀（与 ν 对应）判断。Standard 中 ν>0.495（K₀/μ₀>100）必须用 hybrid 实体单元；Explicit 无不可压缩约束机制，默认 K₀/μ₀=20（ν=0.475），自定义时建议 ≤100。
- **Drucker 稳定性**：要求切线刚度正定；Abaqus 对前三种变形模式自动检查。
- **试验数据标定**：最小二乘最小化名义应力相对误差；可用 uniaxial / equibiaxial / planar / volumetric（hyperfoam 另加 simple shear）至多四类试验；多项式 N≤2；Ogden/Van der Waals/Arruda-Boyce 用非线性最小二乘。
- **等效试验**（不可压缩）：单轴拉伸≡等双轴压缩；单轴压缩≡等双轴拉伸；平面拉伸≡平面压缩。
- **瞬时 vs 长期响应**：试验时间远短于特征松弛时间→瞬时；远长于→长期（默认）。

## 命令与 API
- 各向同性应变能势：Arruda-Boyce、Hencky（Kirchhoff 应力与对数应变线性，参数 μ、K；不支持试验数据）、Marlow（仅用试验数据精确定义）、Mooney-Rivlin、Neo-Hookean、Ogden、Polynomial、Reduced Polynomial、Yeoh、Valanis-Landel、Van der Waals。
- 用户子程序：Standard `UHYPER`（不变量导数）/`UHYPER_STRETCH`（Valanis-Landel 形式）；Explicit `VUHYPER`（减缩应力状态元素假定不可压）。
- 数据平滑：Savitzky-Golay 方法，默认 n=3 点移动窗口，默认不启用。
- hyperfoam：`N, μᵢ, αᵢ, βᵢ`，βᵢ 控制可压缩性，νᵢ=βᵢ/(αᵢ−βᵢ)；βᵢ=0（默认）→有效 ν=0；N≤6 项；有效 ν>0.45 时应改用超弹性模型。
- 各向异性超弹性：用户子程序 Standard `UANISOHYPER_STRAIN` / `UANISOHYPER_INV`，Explicit `VUANISOHYPER_STRAIN` / `VUANISOHYPER_INV`（Explicit 仅允许近不可压）。

## 参考表

| 数据条件 | 推荐形式 |
| --- | --- |
| 多种试验数据（至少单轴+等双轴） | Ogden、Van der Waals（拟合最准） |
| 有限数据 | Arruda-Boyce、Van der Waals、Yeoh、reduced polynomial |
| 仅单轴数据 | Marlow、Valanis-Landel |
| 仅等双轴/平面数据 | Marlow |
| 有限应变替代各向同性线弹性 | Hencky |

| 各向异性形式 | 适用 | 关键参数 |
| --- | --- | --- |
| Generalized Fung | 软组织（唯象）；应变基 | bᵢⱼₖₗ 张量：全各向异性 21 个、正交 9 个 |
| Holzapfel-Gasser-Ogden | 动脉壁（分散胶原纤维） | N≤3 纤维族、色散参数 κ（0=完全取向，1/3=各向同性）；纤维只承拉（Macauley bracket） |
| Holzapfel-Ogden | 被动心肌（正交） | 纤维/片层方向；可设 linearization stretch λ*≥1.1 防指数溢出 |
| Kaliske-Schmidt | 增强聚合物/生物材料 | 1–2 纤维族 |

## 代码示例
```text
试验数据输入约定：
- 应变给 nominal strain；单轴/双轴/平面试验给 nominal stress；体积试验给 pressure
- 压缩应力/应变为负值
- 单轴/双轴/平面数据按名义应变升序；体积数据按体积比降序
- 多批材料不可混用：所有试样须来自同一批次
```
- **说明**：planar 数据对 (general) polynomial、Ogden 及 Van der Waals 的 β 不能唯一确定系数，必须与单轴和/或双轴数据联合；Marlow 偏量部分必须有试验数据。

## 常见误区
- **高度约束橡胶用 Explicit**：如 O 形圈密封，默认 K₀/μ₀=20 过软且难获准确结果；K₀/μ₀>100 引入高频噪声并迫使极小时间增量。
- **只用单轴数据拟合 Ogden/多项式**：单变形模式拟合在大应变下不稳，必须用多种试验；必要时去掉对第二不变量的依赖。
- **ν=0 时 Dᵢ≠0**：Dᵢ=0 时所有 C 必须为 0（Standard 视为完全不可压，Explicit 按 ν=0.475 处理）。
- **超弹性/泡沫配非各向同性热膨胀**：只允许 isotropic thermal expansion。
- **试验数据不平滑**：Marlow 精确复现数据，噪声会原样进入模型，导致收敛困难——用平滑算法。
- **hyperfoam 用于近不可压材料**：有效 ν>0.45 时改用 hyperelastic。

## 要点速记
1. 各向同性超弹性假设贯穿变形历史——各向异性大应变用 anisotropic hyperelastic。
2. Standard 近不可压用 hybrid 单元；Explicit 必须人为给可压缩性。
3. 数据覆盖实际加载的名义应变范围，且拉压机制不同（泡沫压缩屈曲/拉伸取向）时选对应试验。
4. 各向异性模型必须定义优选方向（strain-based 用局部 orientation，参考构型中正交；invariant-based 用纤维族向量，初态可不正交）。
5. 横向应变数据可替代体积试验；两者都给时共同用于可压缩性标定。
6. 温度相关系数：先对简单输入做 data check 拟合各温度系数，再直接输入正式分析。

## 关联
- **ch006**：Mullins 效应/泡沫应力软化（叠加在超弹性上）。
- **ch007**：与各向异性超弹性组合的时域黏弹性（黏弹性部分各向同性）。
- **ch008**：PRF 框架、low-density foam（Explicit 率相关泡沫）。
- **ch004**：小应变各向异性线弹性（<2–5% 应变时替代）。
- **外部概念**：Orientations、Drucker stability、Spencer 不变量理论。
