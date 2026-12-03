# Chapter 007: Element Verification / Patch tests

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Membrane patch test、3D solid、Cylindrical、Axisymmetric、Axisymmetric with twist、Plate bending、Beam、Heat transfer、Thermal-electrical、Acoustic patch tests

## 核心要点

本章是 patch test（分片试验）方法在各单元族上的具体实现：非规则单元片边界施加常应变/常梯度解析场，检查内部计算点是否精确再现。评估单元收敛质量或排查单元结果异常时查本章。

## 关键概念

- **常应变边界位移场**（3D 实体）：ux=10⁻³(2x+y+z)/2，uy=10⁻³(x+2y+z)/2，uz=10⁻³(x+y+2z)/2 —— 对应常应变 εx=εy=εz=10⁻³、γxy=γyz=γxz=10⁻³。
- **应变度量差异**：壳单元用 Green's strain（大位移大转动、小应变），其余单元（含 finite-strain shells）用 logarithmic strain（大应变）；这是手算参考解差异的主因之一。
- **截面积更新假设**：plane strain 与普通壳单元厚度不变；plane stress、membrane、finite-strain shell 按体积不变更新厚度——影响应力输出与边载荷计算（"Original" vs "New" 截面）。
- **三步通用流程**（应力类）：Step 1 常应变扰动步；Step 2 NLGEOM 均布压力（刚体运动约束）；Step 3 在未变形几何坐标上重施加常应变场（Standard 用 perturbation 步，Explicit 用速度边界条件），检验加载状态下的扰动响应。Explicit 在 Step 1 后插入"卸载回零"中间步，且 Step 3 结果须减去前步值得到扰动量。
- **平衡体力 BZNU**：轴对称/圆柱单元为维持常剪应力 400 并满足平衡，须在用户子程序 DLOAD 中定义非均匀体力 BZNU=−400/r（r 为积分点半径；提取文本中公式排版缺失，按文字描述保留）。

## 各单元族要点与关键数字

### 三维实体单元（C3D 全系 + CSS8）
- 材料 E=1.0×10⁶、ν=0.25。
- 参考解：Step 1 σx=σy=σz=2000、σxy=σyz=σxz=400；Step 2（压力 10000）σx=σy=σz=10000、ε=5.0×10⁻³；Step 3 σ=1990、τ=398.0、ε=9.95×10⁻⁴。
- **例外**：C3D27R/C3D27RH 不精确——其 14 点特殊减缩积分（Gaussian 2×2×2 会留过多运动模式）使刚度矩阵不能精确再现常应变场；其余全部精确。

### 轴对称（CAX 全系）与带扭转（CGAX 全系）
- CAX：Step 1 边界位移 10⁻³r/10⁻³z + BZNU；Step 2 改为 10⁻²r/10⁻²z；Step 3 在变形几何上重施加 10⁻³r/10⁻³z + BZNU。CGAX 多一步：Step 1 先在 CD 面施加每单位长度 0.01 的扭转（扭曲 1.0×10⁻²），材料附加 conductivity=4.85×10⁻⁴。
- 全部单元精确。

### 圆柱单元（CCL12/CCL24/CCL24R）
- 同 CAX 的位移场 + BZNU 体力；全部精确。

### 膜/壳 patch test（平面应力、平面应变、膜、壳、finite-strain 壳）
- 手算解因应变度量与截面假设不同而异；参考表（边载 10⁻³ 量级）：plane strain/Log/Original 10000→6.25；plane stress/Log/New 10153→7.62；membrane 10076→7.56；shell/Green's/Original 9926→7.44；F.S. shell 10076→7.56。

### 板弯曲 patch test（S3/S4/S8R/STRI 族）
- 厚度 t=0.001；边界条件含法向转角（10⁻³ 量级二次场）；参考应力 0.6667、0.20。
- **S8R 例外**：单元形状为菱形（rhombic）时通过，一般四边形不通过 patch test；其余全部精确。

### 梁 patch test（B21–B33 全系 + PIPE）
- A=0.01、E=30×10⁶、ν=0.3。
- Step 1 端部线性位移场（轴向应变 0.01+0.01x）：轴力 3000、端部位移 1.1×10⁻¹；Step 2（NLGEOM，自由端集中力 3000）：位移 1.005×10⁻¹；Step 3 扰动：轴力 2970。Explicit 用 smooth step 幅值、t=1.0 含几何非线性。

### 热传导 patch test
- 网格与对应应力单元相同（轴对称热单元用更大半径）；边界温度场 T=C0+C1x+C2y+C3z（线性，常梯度→常通量）；Explicit 总时长 20 以达稳态。

### 热电 patch test（DC…E 全系）
- 网格同热单元；温度与电势均取线性场（常梯度）；全部精确。

### 声学 patch test（AC 全系）
- 用 steady-state dynamic 程序、小频率 0.01 Hz（Explicit 用长时瞬态逼近稳态）；边界声压（DOF 8）按线性场 P=C0+C1x+… 指定。
- Abaqus 不能输出声压梯度，改为对比内部节点声压 P 与解析值；全部精确。

## 常见误区

- **手算参考解直接搬用**：膜/壳 patch 的手算解依赖应变度量与厚度假设，必须与单元实现一致。
- **S8R 一般四边形下期待通过板弯曲 patch test**：已知例外，只有菱形网格通过。
- **C3D27R/C3D27RH 期待精确常应变**：14 点减缩积分固有缺陷，属已知例外。
- **Explicit 扰动步直接读应力**：Explicit 无 perturbation 步，须用后步减前步获得扰动量。
- **轴对称常剪应力场不加 BZNU**：无平衡体力时不满足平衡方程，结果错误。

## 要点速记

1. 3D 常应变场用 ux=10⁻³(2x+y+z)/2 形式的线性边界位移。
2. 三步法：常应变扰动 → NLGEOM 压力 → 加载态扰动，覆盖几何非线性验证。
3. 已知例外：C3D27R(H)、S8R 一般四边形板弯曲——文档明确列出。
4. 热/热电/声场把"常应变"换成常温度/电势/声压梯度，同一思想。
5. 声学用 0.01 Hz steady-state dynamic 近似静压梯度场。
6. 轴对称/圆柱单元常剪应力场需 DLOAD 定义 BZNU=−400/r。

## 关联

- **ch002**：patch test 方法论总纲（收敛充要条件、片定义）。
- **ch003**：无约束单元片特征值测试复用本章网格。
- **ch006**：载荷选项验证用同一族网格。
- **外部概念**：Irons patch test、减缩积分运动模式。
