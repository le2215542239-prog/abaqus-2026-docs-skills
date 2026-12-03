# Chapter 032: Analysis Procedures and Techniques / Discrete particle methods

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Discrete element method analysis / Particle generator / Lumped kinetic molecular method

## 核心要点

本章验证 Abaqus/Explicit 离散粒子方法：DEM 颗粒接触（Hertz 法向/切向、JKR 黏着）、particle generator（颗粒生成器的粒径分布与质量流率）、lumped kinetic molecular（LKM）气体方法。基准为解析解（Hertz 接触、Chung & Ooi 2011 benchmark）与 UPM 对照。

## 关键概念

- **PD3D**：离散颗粒单元，颗粒建模为球；刚性平面用刚化 S4R 壳单元模拟。
- **Hertzian contact with friction**：非黏着接触，以 tabular pressure-overclosure 关系施加；离散单元接触面积为 1，故实际输入为由 Hertz 关系计算的 force-penetration 数据；刚性平面用大半径+大模量近似。
- **JKR / shifted JKR adhesion**：黏着接触模型，表面能 50.0 J/m²；pull-off 力与分离距离有解析值。
- **Particle generator**：颗粒生成器，按指定概率密度函数（PDF）在入口面生成颗粒，控制单位面积质量流率。
- **Truncated PDF**：截断分布（normal / log-normal 带最小/最大半径截断）。
- **LKM（lumped kinetic molecular method）**：集总分子动理论气体法，与 UPM（uniform pressure method）对照验证生成气体的质量、平均压力与温度；用于气囊 inflator 仿真（fluid cavity、gas species、fluid inflator properties）。

## 命令与 API

- 接触：Abaqus/Explicit general contact；无接触阻尼 → 法向恢复系数 1.0，摩擦是唯一耗能机制。
- 七个 DEM 基准测试：

| Test | 内容 | 考核功能 | 摩擦系数 |
|---|---|---|---|
| 1 | 两相同球对心弹性碰撞 | 球-球法向 | 0.35 |
| 2 | 球与刚性面法向碰撞 | 球-面法向 | 0.00 |
| 3 | 定法向速度斜碰撞刚性面 | 球-面切向 | 0.30 |
| 4 | 同速反向旋转两球对碰 | 球-球切向 | 0.40 |
| 5 | 不同球不同速度对碰 | 球-球切向 | 0.40 |
| 6 | 两球法向黏着 | JKR | 0.0 |
| 7 | 两球法向黏着 | shifted JKR | 0.0 |

- Particle generator：4 个生成器 PG1–PG4，入口面 7 mm × 7 mm，入口速度 1000 mm/s，每个最多 20000 颗粒，质量流率 5.0×10⁻⁸ t/(mm²·s) 持续 0.02 s；PDF 类型：PG1 截断正态（mean 0.01 mm）、PG2 截断对数正态（mean 0.25 mm）、PG3 均匀、PG4 分段线性。分析用 direct user time increment 1.0×10⁻⁴ s。

## 验证结论

- Test 1（玻璃/石灰石）：接触时长、最大侵入量、最大接触力与解析吻合——玻璃 40.85 vs 40.34 µs、274.87 vs 274.11 µm、10741.3 vs 10696.9 N；石灰石 54.65 vs 54.20 µs、369.06 vs 368.30 µm、7130.2 vs 7108.1 N。
- Test 2（铝/镁合金对刚性面）：时长 732 vs 731.59 µs（铝）、767 vs 766.99 µs（镁）；力与侵入量几乎精确。
- Test 3/5：归一化反弹角与碰后角速度曲线显示——初始切向速度低于阈值时 sticking，超过后 slipping，与解析一致。
- Test 4：两球等速反向旋转 → 无相对滑移、无摩擦耗能，碰后角速度等于初始值。
- Test 6/7：JKR 与 shifted JKR 的 pull-off 力均为 −0.589 N；分离距离分别为 −0.0044174 mm 与 −0.0097687 mm，数值与解析一致。自动时间增量版本也验证。
- Particle generator：生成的 PDF 在平均意义上符合指定 PDF（差异源于候选粒径拒绝机制与颗粒数有限）；PG1/3/4 耗尽 20000 颗粒上限后流率分别在 0.004/0.0085/0.0138 s 归零；PG2 仅生成 8048 颗粒，流率仅平均意义吻合（离散性 + 大粒径）。
- LKM：生成气体经历四个阶段；质量、平均压力、平均温度与 UPM 结果紧密吻合。

## 常见误区

- **期待 PG 流率逐点精确**：颗粒生成的离散性使质量流率只在平均意义上吻合（尤其大粒径对数正态）。
- **加接触阻尼后仍套用本基准**：本组测试恢复系数 1.0（无阻尼），改阻尼会改变结果。
- **忽视截断**：normal/log-normal PDF 在颗粒生成器中是截断分布，解析对照须用截断曲线。

## 要点速记

1. DEM 接触用 Hertz force-penetration 表格施加于 general contact。
2. 刚性面 = 刚化 S4R + Hertz 关系中的大半径/大模量近似。
3. 黏着用 JKR/shifted JKR，验证 pull-off 力与分离距离。
4. 颗粒生成器验证两指标：粒径 PDF 与单位面积质量流率。
5. LKM 气体法以 UPM 为对照基准（质量/压力/温度三量）。

## 关联

- **ch004/5**：刚化壳单元与接触基础。
- **外部概念**：DEM（离散元）、Hertz 接触理论、JKR 黏着理论、气囊充气仿真。
