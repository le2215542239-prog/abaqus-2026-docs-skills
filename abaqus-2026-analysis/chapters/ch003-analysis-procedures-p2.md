# Chapter 003: Analysis Procedures（2/5）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Response Spectrum、Random Response、Steady-State Transport、Heat Transfer Procedures、Uncoupled Heat Transfer、Fully Coupled Thermal-Stress、Adiabatic、Electromagnetic Procedures、Piezoelectric、Coupled Thermal-Electrical、Thermal-Electrical-Structural、Eddy Current、Magnetostatic、Electrochemical Procedures、Coupled Thermal-Electrochemical、Thermal-Electrochemical-Structural（含 Pore Pressure）、Solid Electrodes / Aging / Solid Electrolytes in Batteries、ABQ_EChem_LMB_*、ABQ_EChemPET_Arrhenius/CubicSplineC2

## 核心要点
本章覆盖响应谱/随机响应、稳态传输（滚动）、热传导、热-力/热-电/电磁耦合，以及电池电化学分析过程。当进行地震谱分析、随机振动、轮胎滚动、热管理或锂电池多物理场仿真时查阅。

## 关键概念
- **Response spectrum analysis**：用位移/速度/加速度谱估计结构峰值线性响应（地震）；线性扰动过程，需先做特征值提取；模态不足时可用 missing mass 方法补充惯性。
- **Random response analysis**：对平稳各态历经的随机激励求响应变量的功率谱密度（PSD）与 RMS 值；激励由 cross-spectral density (CSD) 矩阵定义；分布式载荷固定占用 load case 1。
- **Steady-state transport**：混合 Lagrangian/Eulerian（旋转刚体运动用 Eulerian 描述、变形用 Lagrangian），把稳态滚动接触转为纯空间问题；仅三维、轴对称或周期几何；支持 pass-by-pass 准稳态技术。
- **Porous electrode theory（Newman）**：宏观均质化固/液两相叠加 + 微观球形粒子锂离子扩散的多尺度公式，电池充放电建模的主流框架。
- **Butler-Volmer kinetics**：电荷转移反应电流 j = j₀[exp(αₐFη/RT) − exp(−α_cFη/RT)]；过电位 η = φ_s − φ_e − U_OCP。

## 命令与 API
**热分析过程（Abaqus/Standard）**：
- Uncoupled heat transfer：传导 + 强迫对流 + 边界辐射（含 cavity radiation）；瞬态/稳态、线性/非线性；潜热会引入强非线性。
- Fully coupled thermal-stress（coupled temperature-displacement）：Newton 法精确实现（默认，非对称 Jacobian，二次收敛）或近似实现（忽略非对角子块，解耦求解，每次迭代省约 2 倍）；Abaqus/Standard 忽略惯性；不含 cavity radiation（可用 average-temperature radiation）。
- Adiabatic analysis：温升在积分点直接算（r_pl = η̄ σ:ε̇_pl，需给 density、specific heat、inelastic heat fraction）；温度不是自由度、不考虑传导；Abaqus/Standard 仅 Mises 各向同性硬化，Explicit 含 Hill。

**电/磁过程**：
- Piezoelectric：电位为自由度（dof 9），共轭为电荷；D_i = d^E_ij·ε_j + ε̄_ij·E_j；特征值提取中每个不连通的压电区域至少一个节点需约束电位。
- Coupled thermal-electrical（Joule heating）：方程非对称，自动调用非对称求解器；弱耦合可分离求解（默认对称方案）。
- Fully coupled thermal-electrical-structural：三自由度场同时求解；含压阻（piezoresistive）效应；典型应用点焊。
- Eddy current：解低频 Maxwell 方程（忽略位移电流）；支持 time-harmonic 与 transient；全区域用电磁单元、全区域给磁导率；输出 Joule 热耗散与磁体力强度可顺序耦合驱动后续热/应力分析。
- Magnetostatic：仅静磁场；电磁单元用 edge-based 插值（自由度不挂在节点上，影响边界条件施加）；外边界需离关注区域数个特征长度。

**电池电化学过程**：
- Coupled thermal-electrochemical：解温度、固/液相电位、电解液离子浓度、固相粒子浓度；可给电能/电化学能转化为热的比例。
- Fully coupled thermal-electrochemical-structural：再加位移；粒子肿胀 eigenstrain 影响力学场。
- …–Pore pressure：再加孔隙流体压力与电解液对流（monolithic solve = 孔压扩散-位移 + 热-电化学-结构的耦合）。
- Aging 机制：SEI 生成/生长、裂纹内 SEI 生长、孔隙率下降、析锂（anode）、正极溶解（cathode）；通过修改 Butler-Volmer 界面电流进入 Newman 框架。

## 代码示例
```text
PARAMETER TABLE TYPE, NAME="ABQ_EChem_LMB_Arrhenius", PARAMETERS=2
 FLOAT, 0.0, "", , ,
 FLOAT, 0.0, "", , ,
```
- **说明**：定义锂电池金属负极建模中 Arrhenius 温差修正系数（2 个浮点参数），放入 table collection。类似地 `ABQ_EChemPET_Arrhenius`（2 参数，放材料定义）；`ABQ_EChemPET_CubicSplineC2` 把材料曲线表示为等间隔三次样条，数据行按需重复覆盖全区间。文档页中参数物理意义表在提取文本中缺失，需查原页面。

## 参考表
**本章涉及的电池 table 类型**（摘录）：

| Table 类型 | 种类 | 用途 |
|---|---|---|
| `ABQ_EChem_LMB_Arrhenius` | parameter (2) | 固态电极 Arrhenius 温差系数 |
| `ABQ_EChem_LMB_ButlerVolmerInterf` | parameter (9) | 界面 Butler-Volmer 参数 |
| `ABQ_EChem_LMB_Interface_PowerLoss` | parameter (2) | 界面 Joule 热与熵产热分数（必须包含） |
| `ABQ_EChem_LMB_CurrXchgDens_Tabular` | property (1×1) | 交换电流密度表 |
| `ABQ_EChem_LMB_dUdTEntropy_Tabular` | property (1×1) | OCP 随温度变化 dU/dT |
| `ABQ_EChem_LMB_OCPTabular` | property (1×1) | 开路电位表（材料定义中） |
| `ABQ_EChemPET_CubicSplineC2` | parameter | 材料曲线三次样条（必须包含） |

## 常见误区
- **响应谱用于强非线性激励**：谱分析是线性扰动过程，激励强到引发非线性时不适用。
- **在绝热分析中期望温度输出**：绝热分析温度不是自由度；需要后续热扩散分析才能研究冷却。
- **压电特征值提取不约束电位**：介电部分奇异，每个不连通压电区域必须至少约束一个节点的 dof 9。
- **忽略固态电池无微观模拟**：固态电池不执行 microscale 模拟，界面反应用 surface-based loads/interactions 建模。
- **谱/随机分析省略足够的模态**：截断不足导致质量缺失；响应谱可用 missing mass，随机响应对模态数同样敏感。

## 要点速记
1. 地震初设用响应谱，随机振动用 random response（输出 PSD/RMS），确定谐响应用 steady-state dynamic。
2. 滚动接触用 steady-state transport，只需在接触区加密网格。
3. 热应力双向强耦合才用 fully coupled；单向依赖用顺序耦合省成本。
4. 涡流分析输出可直接作为后续热/应力分析的预定义场（顺序耦合）。
5. 电池充放电首选 coupled thermal-electrochemical；力学效应显著时再升级 fully coupled 变体。

## 关联
- **ch002**：线性扰动/特征值提取是谱、随机、稳态动态的前置；求解器选择同样适用。
- **ch004–ch006**：其余 `ABQ_EChemPET_*` / `ABQ_EChemSET_*` 参数表与属性表类型参考。
- **ch013**：顺序耦合预定义场与场映射。
- **外部概念**：Newman porous electrode theory、Bruggeman 修正、C-rate。
