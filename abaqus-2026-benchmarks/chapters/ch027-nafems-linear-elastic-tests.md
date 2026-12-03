# Chapter 27: NAFEMS Benchmarks / Standard benchmarks: linear elastic tests

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：LE1–LE11（NAFEMS TNSB Rev.3 "The Standard NAFEMS Benchmarks", 1990 标准线弹性测试）

## 核心要点
本章是 NAFEMS 标准线弹性基准（LE1–LE11），用于考核各类单元（平面应力、壳、轴对称、实体）在有解析/参考解的静力问题上的精度。选择单元类型或评估网格收敛性时查阅。

## 关键概念
- **NAFEMS TNSB Rev.3**：英国国家有限元方法与标准局 1990 年发布的标准基准集，每题给出 target solution。
- **括号内百分比**：结果表中括号内为相对参考解的百分比误差。
- **共同材料参数**：E = 210 GPa、ν = 0.3（LE3 例外：E = 68.25 GPa）；Explicit 算例含密度 7800 kg/m³，加载速率控制为准静态。
- **考核方式**：每题用 coarse / fine 两级网格对比，体现单元收敛行为。

## 各测试考核对象与结论

### LE1 椭圆膜平面应力（CPS3/CPS4/CPS4I/CPS4R/CPS6/CPS6M/CPS8/CPS8R）
- 目标：D 点切向边缘应力 92.7 MPa（外边缘 BC 施加 10 MPa 均布外压）。
- 结论：**应力集中类问题中，低阶完全积分单元明显优于减缩积分**。CPS4R 粗网格 −56%；CPS6/CPS8 细网格达 1%/0.12%；Explicit 需 very fine 网格才到 −6%~−8%。

### LE2 圆柱壳弯曲 patch test（S 系壳 + SC6R/SC8R + STRI）
- 目标：E 点外表面切向应力 60 MPa（t = 0.01 m，DC 边施加 1000/unit length 法向边缘弯矩，AB 边固支）。
- 结论：30° 弧段单单元网格太粗（误差普遍 2%–40%）；**把弧角细化为 10° 后几乎所有单元达 0%–1%**。S4R/S4R5、SC8R 表现最佳。

### LE3 半球壳点载荷（壳 + SAXA12/SAXA22）
- 目标：A 点位移 0.185 mm（2 kN 径向集中力，A 向外、C 向内）。
- 结论：S4R、S4R5、S8R5、S9R5、STRI3 细网格误差 ≤2.7%；SAXA 单元因对称性只有 Mode 4 Fourier 项起作用，无法进一步环向加密。SC8R 用 `STACK DIRECTION=ORIENTATION`（球坐标定义厚度方向）与节点连线定义结果一致。

### LE4 轴对称双曲壳内压（SAX1/SAX2/SAXA11/SAXA21）
- 目标：K 点中面经向应力 −50.0 MPa、环向应力 50.0 MPa（1 MPa 内压）。
- 结论：所有单元误差 ≤3.3%；SAXA11 壳截面用 Gauss 积分。

### LE5 Z 形截面悬臂（壳 + B31OS/B32OS 梁）
- 目标：A 点中面轴向应力 −108 MPa（x=10 处施加 1.2 MN·m 扭矩，以两缘各 0.6 MN 分布剪力施加）。
- 结论：S4/S8R/S8R5/S9R5/STRI65/B31OS/B32OS 粗网格即达 2% 内；S3、S4R、STRI3 收敛慢（粗网格 −53%~−78%，细化后仍 −10% 左右）。

### LE6 斜板法向压力（S4R/S4RS/S4RSW/S8R5/S9R5）
- 目标：E 点下表面最大主应力 0.802 MPa。
- 结论：斜网格敏感性强；Explicit S4RS/S4RSW 8×8 网格达 0.01%–0.17%，S8R5/S9R5 细网格 +7.5%。壳单元歪斜敏感性另见 "Skew sensitivity of shell elements"。

### LE7–LE9 轴对称压力容器/壳（SAX1/SAX2）
- LE7：D 点外表面轴向应力目标 25.9 MPa，误差 ≤1%。
- LE8：D 点外表面环向应力目标 94.5 MPa，误差 4%–6%（不随网格显著改善）。
- LE9（仅 SAX2）：C 点外表面轴向应力目标 −319.9 MPa，细网格 −1.6%。

### LE10 厚板受压（C3D20/C3D20R/C3D10/C3D10HS/C3D10M）
- 目标：D 点直接应力 5.38 MPa（上表面 1.0 MPa 压力）。
- 结论：细网格后各单元误差 2%–9%；C3D10/C3D10M 粗网格反而更准（粗网格 4 个单元交汇于考核点，节点平均后更准；细网格外推精度下降）。Explicit 压力 0.4 s 斜坡加载保证准静态；与 Standard 在 D 点附近积分点应力对比 −3.79 vs −3.70 MPa（粗网格）。

### LE11 实体圆柱/锥/球温度加载（C3D20/C3D20R）
- 目标：A 点直接应力 −105 MPa；径向+轴向线性温度梯度，用 **user subroutine UTEMP** 施加；热膨胀系数 2.3E−4/°C。
- 结论：细网格 C3D20 达 −1.7%，C3D20R −5.1%。

## 常见误区
- **应力集中问题用低阶减缩积分单元**：LE1 显示 CPS4R 粗网格误差 −56%，此类问题优先选完全积分或二阶单元。
- **单单元覆盖大弧段**：LE2 的 30° 弧段单单元无法捕捉曲率，必须细化到约 10°。
- **期待 Explicit 节点应力外推**：Explicit 不提供积分点结果向节点外推，LE10 只能改用邻近积分点值对比。
- **网格细化必然单调改善**：LE10 中 C3D10/C3D10M 粗网格因多点平均反而更准，细化后节点外推精度反而下降。

## 要点速记
1. 每题先确认 target solution 的考核点与应力/位移分量，再对表读误差。
2. 线弹性应力集中问题优先用完全积分或二阶单元（CPS6/CPS8/S8R 系列）。
3. 曲率区域网格尺寸按弧角控制（≤10°/单元是 LE2 的经验值）。
4. Explicit 做静态基准时须斜坡缓慢加载，确认惯性效应可忽略（准静态）。
5. 温度场解析分布用 UTEMP 施加（LE11 模式）。
6. 结果评估看 coarse→fine 的收敛趋势，而非单一网格的偶然吻合。

## 关联
- **ch022**：Skew sensitivity of shell elements、twisted beam 等壳单元考核（LE6 歪斜敏感性交叉引用）。
- **ch020**：Continuum elements 测试（C3D 系列单元行为）。
- **ch036**：NAFEMS 3DNLG 几何非线性测试（同一基准体系的非线性部分）。
