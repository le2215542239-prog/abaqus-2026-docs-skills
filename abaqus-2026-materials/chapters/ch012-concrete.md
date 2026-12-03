# Chapter 012: Inelastic Mechanical Properties / Concrete

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Concrete Smeared Cracking、Cracking Model for Concrete、Concrete Damaged Plasticity、Permanent Set in Rubberlike Materials、Plasticity Model for Superelastic Materials、Plasticity Model for Bidirectional Fabric-Reinforced Composite Materials、Paperboard Material Model

## 核心要点
混凝土三模型（Standard 弥散裂缝、Explicit 脆性开裂、两求解器通用的混凝土损伤塑性）+ 四个专类塑性模型（橡胶永久变形、超弹材料塑性、双向织物复合材料剪切塑性、纸板模型）。低围压混凝土结构及专类材料永久变形建模时查阅。

## 关键概念
- **Smeared cracking（Standard）**：受压主导的等向硬化屈服面 + 独立 crack detection surface（p–q 线性关系）；裂缝方向存储、不可恢复（可开闭），每点最多 3 条（平面应力 2、单轴 1）；裂后用 oriented damaged elasticity；tension stiffening 必需（模拟钢筋-混凝土荷载传递），可用后破坏应力-应变关系或断裂能准则；不能用局部 orientation；单调应变、低围压（<4–5 倍单轴抗压强度）。
- **Brittle cracking（Explicit）**：Rankine 判据（最大主拉应力超抗拉强度）；固定正交裂缝，压缩恒为线弹性；含 Mode I（拉伸软化）与 Mode II（剪切软化/retention）行为；可选脆性失效删单元；适合脆性主导、压缩失效不重要的问题（陶瓷、脆性岩石亦可）。
- **Concrete damaged plasticity（两求解器）**：标量（各向同性）损伤 + 非关联多硬化塑性；两个硬化变量 ε̃_t^pl、ε̃_c^pl（拉/压等效塑性应变）；损伤变量 d_t、d_c∈[0,1] 使弹性刚度退化；循环加载刚度回复（unilateral effect，拉转压时压刚度恢复）；可率相关；Standard 可配黏塑正则化改善软化段收敛；可按失效准则删单元。
- **Permanent set**：填充橡胶循环后残余变形；各向同性硬化 Mises 塑性+关联流动；F 乘法分解 F=Fᵉ·F^p（弹性部分为超弹性）；率/时间效应忽略，加卸载同路径。
- **超弹材料塑性**：NiTi 完全相变后马氏体呈弹塑性（Drucker-Prager 屈服+非关联流动）；初始屈服应力=奥氏体→马氏体相变完成应力；相变应力随塑性应变下降——表格给定或用 `USUPERELASHARDMOD`（Standard）/`VUSUPERELASHARDMOD`（Explicit）。
- **双向织物复合材料剪切塑性**：基体面内剪切塑性与两纤维向解耦；屈服 σ_y(ε̄^pl, ε̇^pl) 可分离；硬化表格或 Johnson-Cook 律；率相关用 Cowper-Symonds 或 Johnson-Cook 形式。
- **纸板模型（2025 FD01）**：高度正交各向异性（MD/CD/ZD），面内与面外解耦；Xia (2002) 屈服准则，6 个子面（MD 拉、CD 拉、正剪、MD 压、CD 压、负剪），指数 2k（正偶数）控制角部光滑；须配面内外解耦的正交线弹性；ZD 压缩弹塑性（含孔隙比 e₀）；面外剪切塑性。

## 命令与 API
- 混凝土损伤塑性输入：拉/压应力-非弹性应变数据（程序自动转应力-塑性应变）；刚度回复参数控制循环行为；失效删单元选项。
- 弥散裂缝：tension stiffening 两法（postfailure stress-strain / fracture energy criterion）。
- 纸板：`*PAPERBOARD PLASTICITY`、`*PAPERBOARD THICKNESS COMPRESSION ELASTIC/PLASTIC`、`*PAPERBOARD TRANSVERSE SHEAR PLASTICITY`（见 ch002 组合表）。

## 常见误区
- **少筋混凝土用应力-应变软化致网格敏感**：网格加密裂缝带变窄、结果不收敛；改用断裂能准则。
- **smeared cracking 配局部 orientation**：不支持。
- **brittle cracking 用于压缩破碎主导**：该模型压缩恒弹性，压缩失效重要时用 damaged plasticity。
- **smeared cracking/brittle cracking 用于循环加载**：smeared 限单调应变；循环用 damaged plasticity。
- **纸板模型配普通正交弹性**：必须面内外解耦（ν 面内-面外耦合为零）的正交线弹性。

## 要点速记
1. 单调加载低配筋混凝土 Standard 用 smeared cracking；Explicit 拉伸开裂主导用 brittle cracking。
2. 循环/动态或需刚度回复用 concrete damaged plasticity。
3. tension stiffening 是 smeared 模型的必需输入——同时承担裂缝软化与粘结滑移模拟。
4. 橡胶残余变形用 permanent set（超弹性+Mises 塑性乘法分解），可与 Mullins 联用。
5. 纸板压痕/折痕（creasing）用纸板模型三组件：面内、ZD、面外剪切。
6. 混凝土围压高时三模型均不适用（设计限低围压）。

## 关联
- **ch009**：混凝土模型选型总览。
- **ch006**：Mullins 效应（与 permanent set 联用）。
- **ch008**：超弹性（无塑性版）、PRF 各向同性硬化特例=permanent set。
- **ch013–015**：渐进损伤框架（混凝土损伤塑性外的另一损伤途径）。
- **外部概念**：rebar 钢筋、断裂能准则、Xia 屈服准则、Nitinol。
