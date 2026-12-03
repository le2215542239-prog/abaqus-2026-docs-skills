# Chapter 009: Analysis Tests / Electromagnetic analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Eigenvalue analysis of a piezoelectric cube with various electrode configurations、Modal dynamic analysis for piezoelectric materials、Steady-state dynamic analysis for piezoelectric materials、TEAM 2/4/6/13、Induction heating of a cylindrical rod

## 核心要点
本章覆盖电磁类 benchmark：压电（piezoelectric）特征值/模态动力/稳态动力，以及 TEAM 系列低频电磁（涡流、非线性静磁）与感应加热。查"压电单元精度、电磁矢量势边界条件、涡流/Joule 热验证"时用本章。

## 关键概念
- **压电单元**：三维 C3D8E/C3D20E；轴对称 CAX3E/CAX4E/CAX6E/CAX8E/CAX8RE。
- **Resonant vs antiresonant 频率**：闭路（两电极电位均置 0）得谐振频率；开路（只置一面为 0，允许各电极不同电位）得反谐振频率。
- **Magnetic vector potential formulation**：低频电磁的求解形式；二维几何问题也须建单层单元的三维模型（二维公式只能表示 x/y 分量）。
- **对称面边界**：A 垂直于对称面 → 齐次 Dirichlet（A×n=0）；B/H 垂直于对称面 → 齐次 Neumann（H×n=0）。
- **域截断**：Abaqus 不支持 absorbing boundary condition，截断边界须远离导体，远场给齐次 Dirichlet 或以 surface current density 施加外场。
- **Skin depth**：δ=√(2/ωμ0μrσ)，决定导体表层网格需求。

## 各算例要点（考核对象 → 模型设置 → 对比结论/误差）

### Piezoelectric cube eigenvalue（压电立方体特征值）
- **考核对象**：PZT4 立方体（边长 20 mm）呼吸模态；全电极与部分电极（中心 10 mm 方块）两种配置，闭路/开路各取谐振与反谐振频率；与 Boucher et al.（FEA+实测）、Lerch、Ostergaard 对比。
- **模型设置**：电位分布对 x–y 面不对称，故建 1/4 模型（x–z、y–z 面对称）而非 1/8；C3D8E（128/1024 单元）与 C3D20E（16/128 单元）两级加密；用边界条件与方程约束只提取呼吸型模态。
- **误差水平**（全电极，谐振 Mode 1）：C3D8E/128 为 64.3 kHz，C3D20E/128 为 65.1 kHz，Boucher 实测 66.6 kHz、各 FEA 参考 65.7–67.0 kHz——Abaqus 与参考解吻合良好，粗网格已合理；二阶 16 单元即达 65.1 kHz。

### Piezoelectric modal dynamic（压电模态动力）
- 圆柱压电模型（16×CAX4E 或 4×CAX8E），eigendata 取自频率提取 restart 文件；顶面 100000 rad/s（15.9 kHz）正弦压力；前两题无阻尼对照 Mercer, Reddy & Eve(1987)，第三题加 Rayleigh modal damping 演示阻尼效应。

### Piezoelectric steady-state dynamic（压电稳态动力）
- 同圆柱模型，9 个输入文件覆盖 CAX3E/CAX4E/CAX6E/CAX8E/CAX8RE；modal-based 与 direct 稳态动力并行验证；ppzossd4.inp 分布电荷、ppzossd4a.inp 集中电荷**只能用 direct**（modal-based 过程不能正确把电荷载荷转为模态载荷）；subspace-based 稳态提取全部模态，结果与 direct 完全一致；统一激励频率 100000 rad/s 以便与模态动力结果互比。

### TEAM 2（长圆柱导体涡流，振荡磁场）
- magnetic vector potential 法；几何沿 z 不变但因二维公式限制建 z 向单单元三维模型；1/4 象限建模；对称面：x=0 面 A 沿 z 故齐次 Dirichlet（A=0），y=0 面 H 垂直故齐次 Neumann；无界域截断到远离导体的平行边界，远场平行面给非齐次 Dirichlet（A 投影恒定）、另一面齐次 Neumann。

### TEAM 4（FELIX 砖，衰减磁场涡流）
- **考核对象**：带矩形孔铝砖在指数衰减均匀磁场 Bz=B0·exp(−t/τ)（B0=0.1 T、τ=0.0119 s）中的环流与 Joule 热。
- **设置**：砖 0.1524×0.1016×0.0508 m，电阻率 3.94×10⁻⁸ Ω·m、μr=1；1/8 象限；对称面 Dirichlet/Neumann 组合；截断边界上外场以 surface current density 载荷施加；EMC3D8 单元，低频瞬态电磁分析 20 ms。
- **结论**：z 向磁通密度分布与总感应电流随时间曲线与 Kameari(1988) 发表结果吻合非常好。

### TEAM 6（球壳导体涡流）
- 导体球壳（a=0.05 m、b=0.055 m，σ=5×10⁸ S/m、μr=1）置于 50 Hz、B0=1 T 均匀时谐磁场；趋肤深度 δ≈3.18 mm < 壳厚 5 mm；1/8 象限；x=0/y=0 面 A 沿方位向故齐次 Dirichlet（A×n=0），z=0 面 H 垂直故齐次 Neumann（H×n=0）；关心涡流、Lorentz 力与 Joule 热。

### TEAM 13（三维非线性静磁）
- **考核对象**：直流线圈激励的两 U 形钢槽 + 钢板的非线性静磁场；钢 B–H 曲线取自 TEAM Problem 13 文献；1000 与 3000 A-turns 两种激励。
- **设置**：magnetic vector potential 静磁分析；半域建模，z=0 对称面齐次 Neumann，外边界齐次 Dirichlet。
- **结论**：钢板/槽内平均磁通密度（路径 A–B、C–D、E–F）与空气中磁通密度（路径 1–2）均与实验结果吻合良好。

### Induction heating of a cylindrical rod（感应加热）
- **考核对象**：环绕线圈（内径 0.09 m、外径 0.11 m、厚 0.02 m，J0=10⁷ A/m²、50 Hz 方位向电流）在圆棒（a=0.05 m、L=0.5 m、σ=10⁷ S/m）中感应涡流与 Joule 热；趋肤深度 22.5 mm < 半径。
- **设置**：1/8 象限；截断边界远离线圈、全部齐次 Dirichlet（A 远场≈0）；EMC3D8 与 EMC3D4 两种单元。
- **结论**：电场方位向分量实部/虚部与 Bowler & Theodoulidis(2005) 解析解吻合很好（截断误差小）；Joule 热因趋肤效应集中于表面、且靠近线圈的中部大于端部。

## 常见误区
- **压电电荷载荷用 modal-based 稳态动力**：电荷载荷不能正确转为模态载荷，必须用 direct（或取全部模态的 subspace）。
- **电磁二维问题用二维网格**：矢量势二维公式只含 x/y 分量，z 向不变问题须建单层三维网格。
- **截断边界太近或类型错**：无吸收边界；对称面 Dirichlet/Neumann 判错会直接得到错误场型。
- **忽略趋肤深度选网格**：δ 小于构件尺寸时表层须细化。

## 要点速记
1. 压电谐振=电极闭路（电位置 0），反谐振=开路（一面置 0）。
2. 压电分析链：frequency extraction → restart eigendata → modal dynamic / steady-state。
3. 低频电磁统一用 magnetic vector potential 公式 + EMC3D8/EMC3D4。
4. 对称面：A 垂直面 → Dirichlet；B 垂直面 → Neumann。
5. 无界域截断到远场，Dirichlet A=0 或 surface current density 施加外场。

## 关联
- **ch005**：modal dynamic / steady-state dynamic 过程通用说明。
- **ch007**：Joule 热的传热耦合背景。
- **外部概念**：TEAM benchmark 体系（compumag.org）；PZT4 压电材料参数；Mie-Grüneisen 之外的电磁-热耦合。
