# Chapter 004: Element Verification / Simple load tests（1/2）

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Membrane loading of plane stress/strain/membrane/shell elements、Generalized plane strain、Three-dimensional solid elements、Axisymmetric solid elements、Axisymmetric with twist、Cylindrical elements、Piezoelectric loading、Love-Kirchhoff beams and shells、Shear flexible beams and shells I/II、Initial curvature、Normal definitions、Constant curvature test、Section forces for shells、Composite shell sections、Cantilever sandwich beam、Thermal stress in a cylindrical shell、Variable thickness shells、Shell offset、Axisymmetric membrane、Cylindrical membrane、Beam elements and section types、Beam added inertia、Beam fluid inertia、Beam with end moment

## 核心要点

本章是"简单载荷"单元验证的第一半：在单单元或小模型上施加解析可解的膜/压/弯/扭/热载荷，把数值解与精确解或文献解对比。需要确认某单元族在基本载荷下是否精确、或找基准输入文件时查本章。

## 共性模式

- **统一材料**：绝大多数算例用 linear elastic，Young's modulus E=30×10⁶，Poisson's ratio ν=0.3；耦合温度-位移单元补 dummy 热属性。
- **统一载荷量级**：分布压力 1000/length（二维）或 1000/area（三维），剪应力 −1000；高阶单元加 Step 2 线性变化静水压力（顶 0 → 底 1000/area）。
- **判定标准**：除明确注明的例外（modified tetrahedron、一阶直边单元）外，"All elements yield exact solutions"。
- **减缩积分单元可能有附加边界条件**以消除 hourglass。

## 各组算例要点

### 二维膜加载（plane stress/strain、membrane、shell）
Step 1 各边分布压力+等效集中剪力；每个积分点 σxx=σyy=σxy=−1000，plane strain 还有 σzz=−600。generalized plane strain 的结果取决于参考节点约束：低阶单元约束成 plane strain 等价，高阶单元不约束则等价 plane stress。

### 三维实体单元（C3D 全系 + CSS8）
各面 1000/area 压力 + 三向剪应力 −1000。C3D27R/C3D27RH 用 21 节点（无 midface 节点，与其无接触用途一致）得到精确解；**C3D20RH 除外**：modified tetrahedron 公式用分片线性插值，不能精确捕捉线性梯度场，但随网格加密收敛到精确解。section output（.fil/.dat）输出 y-z 截面累积力：Step 1 各局部方向 2000，Step 2 法向变为 3000。

### 广义平面应变（CPEG 全系）
参考节点施加 0.01 面外位移（Step 1）与 0.01 rad 相对转角（Step 2）。Step 1 全部精确；Step 2 二阶四边形、一阶非协调元（CPEG4I）、二次三角形精确（应力 1.500×10⁵、参考应变 5.000×10⁻³），modified 三角形接近精确，其余偏刚（如 CPEG4 应力 1.131×10⁵）。

### 轴对称与带扭转轴对称（CAX、CGAX）
CAX 各面均布压力全部精确；CGAX 顶面施加等效分布力矩 M=6042，全部单元复现解析解。截面累积量在局部截面系中输出（CD 面面积 3.142）。

### 圆柱单元（CCL9/12/18/24 系列）
四种工况（集中/分布/面分布/集中载荷）× 弹性与 hyperelastic（polynomial N=2）× 线性与非线性分析。结果与对应轴对称单元（CCL9↔CAX3、CCL12↔CAX4、CCL18↔CAX6、CCL24↔CAX8）差异 <2%。输入文件命名 `ecc<型><材料><步><工况>`，如 ecc9gfs1a.inp。

### 压电单元加载（CPS/CPE/CAX/C3D…E）
无压电耦合、各向同性介电常数 1.0×10⁻³。载荷：压力 1000 + 分布电荷 1000/length（或 /area），节点集中电荷抵消分布电荷（顶面除外）。参考解：应力 −1000，plane strain ε=−1.7333×10⁻⁵/−8.6667×10⁻⁵，电通量 0/−1000，电势梯度 0/−1.0×10⁶。全部精确。

### 梁与壳系列
- **Love-Kirchhoff**（B23/B33/STRI3/STRI65）：梁精确；STRI3 横向位移 0.01412、STRI65 0.01464（非精确但文献值）。
- **Shear flexible I/II**（B21/B31 系列 + S4/S8R + PIPE）：故意把弯曲惯性矩取 1×10⁶ 以隔离纯剪切模式；梁壳全部精确。管单元对 Timoshenko 理论解 2.792×10⁻⁵/2.194×10⁻³，线性管 2.093×10⁻³、二次管 2.106×10⁻³。Explicit 用单位密度、单位时间、smooth step 拟静态加载与静力结果一致。
- **Initial curvature**：以两端法向方向余弦定义初曲率；参考解为 20 个 B33。一阶单元单单元网格给出直梁解（如 B21 1.6667×10⁻⁵、0.0），加密后达 2.1715×10⁻⁵/1.4343×10⁻⁴；二阶单元单单元即精确。
- **Normal definitions**：框架结构验证用户指定法向；B21 系 5.098×10⁻⁵ 与解析一致，B23/B33 为 6.662×10⁻³（解析 6.667×10⁻³），PIPE 系 2.166×10⁻³（解析 2.199×10⁻³）。Explicit 管单元结果接近 Standard。
- **Constant curvature test**：壳单元承受力矩组合，解析位移 −12.48；各单元 −12.496…−12.555（S8R 单单元网格 hourglass，须用 2 单元网格）。
- **Section forces / Composite shell**：两层层合（90°/0°）复合壳截面对照 general shell section 直接输入截面刚度矩阵，二者等价，应力合力精确（Moment=−1.0(10.0−x)）。Explicit 中 S4R/S4RS/S4RSW 六种复合定义方式结果一致；orientation 不影响 section force 输出（始终在默认壳系）。
- **Cantilever sandwich beam**：面板 E=1.0×10⁷、芯层 LAMINA 横向剪切模量 1.0×10⁴；Plantema 解析解：自由端挠度 5.5684、固端最大弯应力 3.7275×10⁵；各单元挠度 5.55–5.56，应力 3.51–3.64×10⁵。
- **Thermal stress in a cylindrical shell**：内外壁 200°C/100°C，Standard 稳态、Explicit 瞬态（固体元 0.4 s、壳元 0.06 s + mass scaling 达稳态）；解析解为 Timoshenko《Theory of Plates and Shells》第 15 章对数温度分布与热应力公式。
- **Variable thickness shells and membranes**：楔形板/柱（厚 3→1），E=1000、ν=0；所有数值解与解析解最大误差约 1%。
- **Shell offset**：单单元板（10×1×0.2）偏置半厚度，端部转角 −0.1；与等效无偏置 composite + general section 模型对比验证；另有半圆柱悬臂弯曲算例（R=5、L=20）。
- **Axisymmetric/cylindrical membrane**（MAX/MGAX/MCL）：初始应力场 0.001、热膨胀系数 10⁻⁷，orientation 算例纤维与轴向成 4°，轴力引起扭转与剪应变；MCL 用圆柱变换便于在局部径向/环向/轴向定义边界与载荷。
- **Beam elements and section types**：长 75 悬臂梁、5 单元，横向载荷 25 + 绕 x 轴力矩 25（三维）；覆盖 Arbitrary/Box/Channel/Circular/Elbow/General/Hat/Hexagonal/I/L/Nonlinear General/Pipe/Rectangular/Trapezoidal 截面。所有问题静定，section forces 验证正确。参考解示例：实心圆截面端部位移 9.325×10⁻²、1.865×10⁻³（Step 1）、6.466×10⁻⁵（Step 2）。
- **Beam added inertia**：对比 isotropic 与 exact rotary inertia 公式（direct-integration implicit dynamic vs modal dynamic）；additional inertia 允许在截面指定位置按单位梁长加质量/转动惯量，质心偏移产生平动-转动质量耦合，可用 MASS+ROTARYI+BEAM MPC 等效验证。
- **Beam fluid inertia**：Timoshenko 梁流体惯性（B21/B22/B31/B32）；b21_circ_bfi.inp 与用 additional inertia 加等效质量的 b21_circ_bai.inp 结果一致（仅激励方向可比）；Explicit 与 Standard 瞬态结果吻合。
- **Beam with end moment**（实为 follower force 算例，CPE4R/CPE6M/C3D10M，Explicit）：两悬臂梁端部力偶——Beam 1 follower force（力矩与转角无关）、Beam 2 非跟随力；实体单元节点无转动自由度，需借 BEAM 型 MPC 引入转动自由度以实现 follower force。

## 常见误区

- **用一阶单元单单元网格验证初曲率**：一阶单元无法捕捉初曲率，给出直梁解；需加密或改用二阶单元。
- **期待 C3D20RH 精确再现线性梯度场**：modified 公式分片线性插值决定了它只能随加密收敛。
- **S8R 单单元常曲率测试**：发生 hourglass，必须用至少 2 单元网格。
- **在实体单元节点上直接施加 follower force**：实体节点只有平动自由度，必须通过 BEAM MPC 引入转动自由度。

## 要点速记

1. 简单载荷测试的基准材料是 E=30×10⁶、ν=0.3，基准压力量级 1000。
2. 高阶单元统一加 Step 2 静水压力梯度检验线性场再现能力。
3. "Exact solution" 是默认期望；例外（modified tetra、一阶初曲率）文档明确标注。
4. Explicit 验证用 smooth step 拟静态加载与 Standard 静力结果对照。
5. 截面累积量（section output）在局部截面系中输出，可用于面力校核。
6. 找具体单元的基准 inp：用 `abaqus fetch` 按文档列出的文件名提取。

## 关联

- **ch005**：Simple load tests 第二半（深梁、框架、gasket、cohesive 等）。
- **ch006**：Element loading options——同族单元的加载选项系统化验证。
- **ch003**：本章模型网格常用于特征值验证。
- **外部概念**：Timoshenko 梁理论、Plantema 夹层板解、patch test。
