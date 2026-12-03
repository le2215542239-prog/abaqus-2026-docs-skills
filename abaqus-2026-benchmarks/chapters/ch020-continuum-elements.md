# Chapter 020: Element Tests / Continuum elements

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：空心圆柱扭转、悬臂梁几何非线性、CAXA/SAXA 悬臂梁、管道自重两点弯曲、Cook 膜

## 核心要点
本章考核连续体单元（实体/轴对称/带扭转轴对称/膜）在扭转、大变形弯曲与近不可压缩材料下的精度与收敛性，是选单元（减缩积分、非协调模式、hybrid、Fourier 轴对称）时的对照基准。

## 关键概念
- **CAXA / SAXA**：带扭转的轴对称连续体/壳单元，位移含 Fourier 展开；有限转动下截面在 r–z 面投影成椭圆，故至少需要二阶 Fourier 展开（含 ovalization）；只用一阶 Fourier 模式的单元不适用大转动。
- **hybrid 单元（H 后缀，如 CPE4H、C3D8H）**：混合公式，用于近不可压缩材料（超弹性）与极限载荷下的不可压缩塑性。
- **incompatible mode（CPS4I/C3D8I）**： assumed strain 公式，抗弯曲寄生剪切；CPS4R/C3D8R 配 enhanced hourglass control 时结果与之相当（两者同基于 assumed strain）。
- **B31OS/B32OS（开口截面梁）**：支持 ARBITRARY/GENERAL/I 截面，自由度 7 表示截面翘曲幅度。
- **slenderness ratio**：细长比增大数值难度加大；标准梁单元可到约 1000，更高须用 hybrid 梁。

## 模型设置与对比结论
- **空心圆柱扭转**：一端固支，内外径施加等量反向扭转；应力随半径二次变化，建议高应变梯度区加密；测全部带扭转轴对称实体单元；热膨胀系数设 0 以在稳态耦合温度-位移步中隔离机械解；另以单一 substructure 重算考核子结构。未做网格收敛研究。
- **悬臂梁几何非线性**：10 m 梁、管截面（外径 0.1 m/壁厚 0.01 m，细长比 100），E=100 MPa；横向载荷用 3 个梁单元，力矩载荷用 10（线性）或 20（二次）个；连续体对比件截面惯性矩与管截面一致。考核 CPS4I/C3D8I、CPS8/CPS8R/CPS6/CPS6M/C3D10/C3D10HS/C3D10M、CPS4/CPS4R/C3D8/C3D8R 及膜 M3D4R、壳 S4R、连续壳 SC8R。横向载荷用粗（1×10 一阶/1×5 二阶）细（1×20/1×10）两级网格；力矩载荷需 1×40 细网格——1×20 明显偏刚。C3D20/C3D20R 未测但预期与 CPS8/CPS8R 相当。
- **CAXA/SAXA 悬臂管**：100 单位长管（细长比 78.9），E=30×10⁶、ν=0.3；CAXA 二阶 10×1 网格、SAXA 一阶 20 单元；一阶 CAXA4n（n=2,3,4）因 shear locking 偏刚，CAXA4Rn（减缩积分+沙漏控制）准确得多；全积分一阶用 2×20、减缩积分用 4×40。
- **管道自重两点弯曲**：E=207 GPa、ν=0.3、重密度 0.15 MN/m³，重力沿 +x；CAXA 半模型：二阶 1×7 单元，一阶全积分加倍、减缩积分 4 倍；SAXA 二阶 7 单元、一阶 14 单元。
- **Cook 膜**：经典锥形板（左 44 mm/右 16 mm/间距 48 mm），左边缘固支、右边缘 1.0 N 剪切；近不可压缩 neo-Hookean（C10=0.4、D1=2.5e-4，参数符号按惯例整理，原文符号缺失），对标 Simo–Armero (1992) 与 Brink–Stein (1996)；全用 hybrid 单元（CPE3H/CPE6H/CPE6MH/CPE4H/CPE4IH/CPE4RH、C3D4H/C3D10H/C3D10MH/C3D8H/C3D8IH/C3D8RH）；每边 4/8/16/32 单元网格收敛序列，3D 固定厚度方向 2 层、厚 5 mm。

## 常见误区
- **一阶全积分轴对称单元（CAXA4n）**：剪切锁死导致响应偏刚，改用 CAXA4Rn。
- **近不可压缩材料不用 hybrid 单元**：普通单元体积锁死。
- **减缩积分不配 enhanced hourglass control**：一阶减缩单元弯曲精度无法保证。
- **力矩载荷下粗网格**：1×20 已明显偏刚，需 1×40 量级网格。

## 要点速记
1. 弯曲主导问题优先 incompatible mode 或带 enhanced hourglass control 的减缩积分单元。
2. 近不可压缩一律用 hybrid（H 后缀）单元。
3. 大转动轴对称用至少二阶 Fourier 的 CAXA/SAXA。
4. 细长比 >1000 换 hybrid 梁单元。
5. 单元选型以网格收敛序列（4/8/16/32）验证，不凭单网格结论。

## 关联
- **ch022**：结构单元（壳/膜）的同类性能考核（含线性弯曲对比）。
- **ch025**：超弹性材料拟合与考核（neo-Hookean/Ogden）。
- **外部概念**：剪切锁死、体积锁死、沙漏模式、Fourier 轴对称展开。
