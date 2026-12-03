# Chapter 004: Elastic Mechanical Properties / Linear Elasticity

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Linear Elastic Behavior、No Compression or No Tension、Plane Stress Orthotropic Failure Measures、Plasticity Corrections、Elastic Behavior of Porous Materials、Hypoelastic Behavior

## 核心要点
本章覆盖 Abaqus 各类小应变弹性模型：线弹性（各向同性/正交/横观各向同性/全各向异性）、cohesive traction-separation 弹性、no compression/no tension、平面应力正交失效度量、Neuber/Glinka 塑性修正、多孔材料对数弹性与亚弹性（hypoelastic）。选弹性常数输入方式、校核稳定性条件时查阅。

## 关键概念
- **线弹性总律**：σ = D:εᵉˡ（σ 为 Cauchy 应力，D 为四阶弹性张量，εᵉˡ 为对数弹性应变）；弹性应变须 <5%，各向异性必须配合局部 orientation。
- **稳定性（Drucker stability）**：D 必须正定。各向同性要求 E>0、G>0、−1<ν<0.5；ν>0.495（即 E/K>100）时 Standard 中必须用 hybrid 实体单元，否则报错（可用 nonhybrid incompressible 诊断降为警告）。
- **正交弹性**：用工程常数（E₁,E₂,E₃,ν₁₂,ν₁₃,ν₂₃,G₁₂,G₁₃,G₂₃）或 9 个刚度系数 D 定义；νᵢⱼ≠νⱼᵢ，关系 νᵢⱼ/Eᵢ=νⱼᵢ/Eⱼ。横观各向同性假定 2-3 平面为各向同性面，独立常数 5 个。
- **平面应力正交**：只需 E₁,E₂,ν₁₂,G₁₂,G₁₃,G₂₃；Standard 按不可压缩假设计算面外应变。Explicit 支持拉压不同模量的 bilamina 弹性。
- **全各向异性**：21 个独立刚度参数；Explicit 中不支持 truss/rebar/pipe/beam 单元；可压缩各向异性弹性勿配二阶 hybrid 实体单元。
- **短纤维复合弹性**：基于二阶取向张量与 closure approximation；推荐 ORF（orthotropic fitted）或 ORE closure；局部坐标轴须与取向张量主方向对齐。
- **黏弹性材料的弹性**：可定义为瞬时（instantaneous）或长期（long-term，默认）响应。

## 命令与 API
- `*ELASTIC, TYPE=...`：ISOTROPIC / ENGINEERING CONSTANTS / ORTHOTROPIC / ANISOTROPIC / TRACTION / COUPLED TRACTION / SHEAR（EOS 偏量响应）等。
- `*NO COMPRESSION` / `*NO TENSION`：仅修饰线弹性，把压/拉主应力置零；Standard 中（除 truss/beam 外）不形成精确刚度，收敛可能慢；Explicit 可设主应力 cutoff（默认 10⁻⁴×膨胀波模量）。
- `*COHESIVE OFFSET=USER` + 用户子程序 `UCOHESIVEOFFSET`：定义法向分离 offset（防止裂缝闭合，如水力压裂支撑剂）。
- `*TRANSVERSE SHEAR`：为壳/梁指定横向剪切模量（仅分析开始时生效）。
- 失效度量输出：`CFAILURE`（除 Yamada-Sun 外全部理论）；Standard 历史输出 `MSTRS`、`TSAIH`、`TSAIW`、`YAMADASUN`、`AZZIT`、`MSTRN`。
- 塑性修正输出：`NBSEQ/NBEEQ/NBPEEQ`（Neuber）、`GKSEQ/GKEEQ/GKPEEQ`（Glinka）。
- `UHYPEL`：亚弹性用户子程序（温度相关时必须）。

## 参考表

| 失效理论 | 准则要点 | 备注 |
| --- | --- | --- |
| Maximum Stress | 各分量分别不超拉/压/剪限值 | 平行四边形包络 |
| Tsai-Hill | 二次交互准则，按拉/压选用 Xt/Xc、Yt/Yc | 分段椭圆 |
| Tsai-Wu | 含 F₁₂ 交叉项；σ*（等双轴破坏应力）或 F₁₂ 必给其一，默认 F₁₂*=0 | 完整椭圆 |
| Azzi-Tsai-Hill | Tsai-Hill 交叉项取绝对值 | 仅 σ₁σ₂ 异号时不同 |
| Yamada-Sun | 2025 FD03 新增应力型准则 | CFAILURE 不含，用 YAMADASUN |
| Maximum Strain | 应变版最大准则 | 输入拉/压/剪应变限值 |

失效指数 R≥1 表示失效；失效度量仅后处理输出，不引起材料退化。多孔对数弹性：体积响应 dJᵉˡ 与 ln p 成正比，参数为对数体积模量 κ、初始孔隙比 e₀、弹性抗拉强度 pₜ；剪切可给 G（不随压实变化）或 ν（剪切刚度随压实增大）。

## 代码示例
```text
Plasticity corrections（Standard，纯弹性解的后处理）：
- 塑性响应定义三选一：Ramberg-Osgood 系数 / 硬化表 / Mises 弹塑性材料定义
- 仅请求 NBSEQ 等输出变量即触发；不影响线弹性解
```
- **说明**：Neuber 假定弹性解与弹塑性解的应力-应变乘积相等（Neuber 双曲线交点）；Glinka（ESED 法）假定缺口局部应变能密度相同，通常给出更小的应力应变。

## 常见误区
- **大弹性应变仍用线弹性**：弹性应变可能 >5% 时必须改用超弹性。
- **ν→0.5 不用 hybrid 单元**：Standard 报错、Explicit 出现高频噪声且稳定时间增量过小（plane stress/membrane/shell/beam/truss 除外）。
- **no compression/no tension 用于 general section 壳梁**：不支持预积分 general section；模型可能失稳，可叠加小模量单元提供人工刚度。
- **hypoelastic 组合其他行为**：只能单独使用，不能与黏弹性或任何非弹性模型组合；仅适合单调加载路径。
- **塑性修正当作真实塑性解**：仅适用于塑性局限于小区域的情形；一般分析步中 Mises 弹塑性材料不做修正（仅 static perturbation）。

## 要点速记
1. 各向异性必须定义局部 orientation，且主轴与材料主轴对齐。
2. 选工程常数或直接刚度 D 两路线之一，稳定性不等式先行校核。
3. 不可压缩（ν>0.495）用 hybrid 单元；可压缩各向异性勿配二阶 hybrid。
4. 失效度量（CFAILURE 等）只是指标，不退化材料；要渐进损伤看 ch015。
5. Explicit 的 no tension/no compression 用 cutoff 抑制低幅振荡应力。
6. 孔隙材料体积非线性用对数多孔弹性（κ、e₀、pₜ 三参数）。

## 关联
- **ch003**：弹性模型选型总览。
- **ch005**：大弹性应变改用超弹性。
- **ch007**：黏弹性的瞬时/长期弹性定义。
- **ch015**：纤维复合材料渐进损伤（失效度量的替代）。
- **外部概念**：Orientations、Distribution Definition、UCOHESIVEOFFSET、UHYPEL。
