# Chapter 023: Analysis Procedures and Techniques / Model change

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Stress/displacement model change: static / dynamic / general tests / Heat transfer model change: steady state / Coupled temperature-displacement model change: steady state / Contact model change / Acoustic model change: steady state / Pore-thermal model change

## 核心要点

本章验证 Abaqus/Standard 的 model change（单元删除/再激活）能力：静力（弹性/超弹性/塑性）、动力、通用再激活测试，以及热传导、耦合温-位移、接触、声学、孔压-热单元的稳态 model change。用于确认删除/再激活过程的应力重置、刚度/质量变化与历史继承行为。

## 关键概念

- **Element removal / reactivation**：分析步中删除单元（释放载荷）并可在后续步再激活；再激活可 strain free 或 with strain。
- **Strain-free reactivation**：在当前构型下无应变再激活，单元属性（截面积/厚度）重置为分析开始时的值；不重置初始构型。
- **Reactivation with strain**：带应变再激活，不重置初始构型，此前施加的单元载荷自动再激活。
- **Annealed reactivation**：再激活单元未经历硬化（塑性算例中表现为只有新激活单元屈服）。
- **DCOUP2D**：distributing coupling 单元，也可删除/再激活。

## 命令与 API

- 静力：弹性（E=4.064385×10⁶, ν=0.451566）、超弹性（56.00×10⁴ / 14.00×10⁴ / 1.43×10⁻⁷）、弹塑性（E=3.0×10⁶, ν=0.3，屈服应力 0.15×10⁵→0.60×10⁵）；压缩 0.1 单位 → 删除中部单元 2–4、7–9 → 节点复位 → 再激活并压到 x=5.1。
- 动力：CPS4；悬臂梁删单元改频率（一阶频率在解析解 2% 内）；弹簧-质量块系统删单元后质量变 1/4，周期与解析解吻合（Steps 2/4/6）。
- 热传导：DC2D4、DS3；左面 θ=0，右面 film（sink 100, h=1.0）→ 删除 2/3 → 再激活，新 sink 200。
- 耦合温-位移：5.0×2.0 模型；轴对称内半径 Ri=105（保证环向应变近似均匀以便与解析解比较）；轴对称位移需乘 (1+ν) 因子。
- 声学：AC 系列+ACIN 无限元；左面压力=1，右面 plane-wave radiation；删一半模型后辐射条件自动施加到新外边界；两步均给出一维 Helmholtz 理论解。
- 孔压-热：C3D8PT/C3D8RPT；顶面孔压 10、表面压力 2、温度 100；中心单元分步删除/添加。
- 接触：ISL21A 特殊接触单元与接触对，滑块算例中删除/添加。

## 参考表

通用再激活测试的 13 步流程（要点）：

| 步 | 操作 |
|---|---|
| 1 | 将 test body 变形为与未变形 reference body 相同形状（结构单元需同时转法线） |
| 2 | 删除 test body |
| 3 | 无应变再激活（属性重置，初始构型与参考体一致） |
| 4 | 两体施加相同单元载荷，变形应一致 |
| 5 | 再删 test body（单元载荷自动随之移除） |
| 6 | 带应变再激活（载荷自动恢复），此后两体结果恒一致 |
| 7 | 施加热载荷 |
| 8–13 | 频率提取、模态瞬态、mode-based / direct / subspace 稳态动力、direct-integration 非线性瞬态动力 |

第二组测试（文件名后缀 `_dl`）前 4 步相同，之后测试各单元类型的分布载荷选项。第三组测试初始条件（void ratio、kinematic shift tensor 等）：第一步即删除，初始条件在无应变再激活后保留。

## 验证结论

- 静力：所有模型结果与理论值吻合。Step 1 均匀轴向应变 ln(4.9/5.0) = −2.0203×10⁻²；Step 2 未删除单元应力应变归零；Step 4 应变 ln(5.1/4.9) = 4.0005×10⁻²。平面应力/桁架单元因厚度在 Step 1 改变而删除时不恢复，再激活单元轴向刚度不同，应变分为 4.07×10⁻² / 3.92×10⁻² / 3.99×10⁻² 三档（预期行为）。
- `pmce_cpe4_sp.inp`：Step 4 只有再激活单元屈服（退火效应），塑性应变约 −1.76×10⁻⁴。
- 通用测试：无需对照解析解，判据是第二步后 test body 与 reference body 行为完全一致——所有测试单元均满足。
- 热传导/耦合温-位移/声学/孔压-热：第一、三步结果与理论值吻合；线性单元位移与理论有偏差但合理（耦合温-位移）。

## 常见误区

- **以为删除会恢复厚度**：平面应力/桁架单元厚度变化在删除时保留，再激活单元与原单元轴向刚度不同。
- **期待带应变再激活重置构型**：with-strain 再激活不重置初始构型，用于"焊接已变形部件"类场景。
- **频率提取特征向量不足**：成对相同体的特征值成对出现，须提取足够特征向量以均等表示每对体。

## 要点速记

1. 删除单元会释放其载荷与应力；单元载荷随删除自动移除、随再激活自动恢复。
2. strain-free 再激活把单元属性重置为分析初始值，with-strain 不重置构型。
3. 动力 model change 用频率/周期与解析解对比验证。
4. 稳态声学删除后辐射边界自动落到新外边界。
5. 接触对与 ISL 单元也可在分析中途删除/添加。

## 关联

- **ch017**：AM 单元激活是 model change 的工艺化应用。
- **ch021**：submodeling 与 model change 同属局部分析技术。
- **外部概念**：单元生死（element birth/death）、焊接/开挖仿真。
