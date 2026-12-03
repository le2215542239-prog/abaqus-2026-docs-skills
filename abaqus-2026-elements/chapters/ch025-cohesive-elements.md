# Chapter 025: Special-Purpose Elements / Cohesive Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Cohesive Elements、Choosing a Cohesive Element、Modeling with Cohesive Elements、初始几何、Continuum/Traction-Separation 本构、Gap 流体（Darcy→Poiseuille）、热对流/热相互作用、Slurry 输运、2D/3D/轴对称单元库

## 核心要点
内聚力单元模拟胶粘层、粘接界面脱粘（cohesive zone）、垫圈与岩石/水力压裂。本章是单元参考的重点章：三类本构假设、损伤起始/演化准则、孔压流体与浆液输运、单元库命名与自由度。

## 关键概念
- **三类本构响应**：① continuum 方法（有限厚度胶层，用常规材料模型，真应力/真应变；3D 假设 1 个厚度方向正应变 + 2 个横向剪应变，膜应变为零）；② traction-separation 方法（近零厚度界面，nominal 应力/应变，损伤前线性弹性 penalty 刚度，纯压缩不损伤）；③ uniaxial stress state（垫圈/侧向无约束小胶块，仅厚度方向正应力非零，可用任何一维单元材料模型如 hyperelastic/foam）。
- **命名规则**：COH<维><节点数>，如 COH2D4（4 节点 2D）、COH3D8；孔压单元加 P 且中面多一层节点（COH2D4P 为 6 节点）；Darcy→Poiseuille 过渡单元前缀改 COD（如 COD2D4P）；T=温度耦合、PT=温度-孔压、C=浆液浓度、Q=温度-浆液-孔压；(S)=仅 Standard。
- **厚度方向**：默认沿第三（3D）/第二（2D/轴对称）等参方向堆叠顶底面；COH3D6 只能第三方向；可用 stack direction 覆盖。单元特征长度 = 本构厚度。
- **本构厚度默认值**：continuum 默认由节点坐标算；traction-separation 默认 1.0（使 nominal 应变 = 分离位移，刚度应给 K=E/T₀、密度给 ρ=ρ̄·T₀ 的"单位面积"解释）；uniaxial 无默认必须显式选。
- **连接方式**：共享节点 / tie 约束 / MPC TIE/PIN / 接触。顶面与底面至少一面被约束，否则出现奇异膜变形模式。垫圈一侧 tie、另一侧接触可避免拉应力。

## 损伤建模（traction-separation）
- **起始准则**（纯压缩不触发，Macaulay 括号 ⟨·⟩）：最大名义应力 MAXS、最大名义应变 MAXE、二次名义应力 QUADS、二次名义应变 QUADE；各自有输出变量（≥1 表示满足）；只给起始不给演化时仅作输出评估。Explicit 中起始准则可依赖有效分离速率。
- **演化**：标量损伤 D 从 0 单调到 1；t = (1−D)·t̄。指定方式：有效位移（失效位移 δf 相对起始位移 δ0，线性/指数/表格软化）或断裂能 G（曲线下的面积）；混合模式依赖：能量法（G_S/G_T、G_T 分量）或牵引力法；能量法分非累积（LEFM 适用）与累积两种。解析混合模式准则：**Power Law**（(G_n/G_nC)^a+(G_s/G_sC)^a+(G_t/G_tC)^a=1）与 **Benzeggagh-Kenane (BK)**（G_nC+(G_sC−G_nC){G_S/G_T}^η，要求两个剪切方向临界能相等）。
- **单元删除**：默认 D 达 Dmax（默认 1）且无压缩点则删除单元（孔压单元除外）；可选择保留单元（拉剪刚度保持 (1−Dmax) 退化，仍能抗侵彻）。Explicit 建议用 section controls 把体粘性系数置零。
- **稳定性辅助**：可定义非耦合线弹性横向剪切响应（不受损伤）增强损伤后稳定性；Standard 中软化可用粘性正则化（粘性退化变量 Dv，松弛时间参数）或 automatic stabilization。

## Gap 流体与热（孔压内聚力单元）
- **切向流**：Newtonian（Reynolds 方程 k_t=d³/12μ）、power law、Bingham、Herschel-Bulkley；Darcy→Poiseuille 过渡（COD 单元）：损伤前 Darcy（q = −(k·d/γ)·∇p），损伤后 Poiseuille 缝流；gap opening d = T_cur − T_orig + d₀，d₀ 默认 0.002（数值稳健用）。
- **法向流（leakoff）**：流体漏失系数定义中面与邻面间压差-流量关系，可依赖温度/场变量或 UFLUIDLEAKOFF（可模拟滤饼 fouling）。
- **浆液输运（Standard）**：支撑剂-载液混合物的连续性、重力+壁面阻力沉降（可用 USETTLING 自定义）、gap/粒径比默认须 >1 才激活浆流；最多 4 种流体；浆液浓度为自由度 31。
- **热相互作用（Standard，温度-位移耦合单元）**：gap conductance q = k(θA−θB)（k 可为分离 d 的表格，数据从零分离开始，末点后 k=0；或 GAPCON）；gap radiation q = C·F[(θA−θZ)⁴−(θB−θZ)⁴]，需给绝对零度与 Stefan-Boltzmann 常数；辐射强非对称，建议非对称求解器。热对流与 gap 流体流动联立（对流系数 h 顶底面同值）。

## 参考表（单元库）

| 单元 | 节点 | 自由度 | 说明 |
| --- | --- | --- | --- |
| COH2D4 / COH3D6 / COH3D8 / COHAX4 | 4 / 6 / 8 / 4 | 位移 | 位移型基本单元 |
| COH2D4P / COH3D6P / COH3D8P / COHAX4P | 6 / 9 / 12 / 6 | 位移+8（中面仅 8） | 孔压 |
| COD2D4P / COD3D6P / COD3D8P / CODAX4P | 同上 | 同上 | 孔压 + Darcy→Poiseuille |
| COH2D4T / COH3D6T / COH3D8T / COHAX4T | 4 / 6 / 8 / 4 | 位移+11 | 温度-位移 |
| COD2D4PT / CODAX4PT 等 | 6 | 1,2,8,11 | 温度-孔压 |
| COD2D4C / CODAX4C 等 | 6 | 顶底面 1,2,8；中面 1,2,8,31 | 浆液浓度 |
| COD2D4Q 等 | 6 | +11 | 温度-浆液-孔压 |

中面节点的位移自由度 1, 2（3）受顶底面约束。二维单元需给出平面外厚度（默认 1.0）。输出：continuum/uniaxial 用真应力应变；traction-separation 输出名义值（E/LE/NE 为名义应变，ER 为名义应变率）；应力分量 S22 为厚度方向正应力（2D/轴对称）。

## 常见误区
- **几何厚度≈0 时指望节点坐标算本构厚度**：traction-separation 默认厚度 1.0 正是为此；continuum 时过薄会算不准，应直接指定常厚度。
- **过大 penalty 刚度**：Explicit 恶化稳定步长、Standard 病态；推荐 K ≈ 邻近单元等效刚度关系（保持峰值强度与断裂能不变即可）。
- **删除单元后忘记接触**：单元删除后不再抗侵彻，需预先在相邻面间定义接触（或利用 Explicit general contact 的失效激活机制）。
- **Standard 软化不收敛**：用粘性正则化或 automatic stabilization。
- **厚度方向定义错误**：内聚力单元厚度/面内行为不同，务必核对 stack direction。

## 要点速记
1. 有限厚胶层用 continuum；零厚界面用 traction-separation；垫圈/点焊用 uniaxial。
2. 厚度方向只用一层单元。
3. traction-separation 的刚度按 K=E/T₀ 解释，密度按单位面积给。
4. 混合模式断裂优先 Power Law 或 BK 准则。
5. Explicit 稳定步长不够时优先 mass scaling，必要时降刚度（保持峰值强度与断裂能）。
6. 孔压裂隙流用 COD 单元获得 Darcy→Poiseuille 过渡。

## 关联
- **ch034**：专用垫圈单元（压力-闭合行为）。
- **ch002**：Section Controls（体粘性控制）。
- **外部概念**：Camanho & Davila (2002)、Benzeggagh-Kenane 准则、水力压裂、UMAT/VUMAT、GAPCON、UFLUIDLEAKOFF、USETTLING。
