# Chapter 23: Acoustic and Shock and Abaqus/Aqua Analyses / Acoustic and shock analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Fully and sequentially coupled acoustic-structural analysis of a muffler；Coupled acoustic-structural analysis of a speaker；Analysis of a speaker using Abaqus-Dymola co-simulation；Response of a submerged cylinder to an underwater explosion shock wave；Convergence studies for shock analyses using shell elements；UNDEX analysis of a detailed submarine model；Coupled acoustic-structural analysis of a pick-up truck；Long-duration response of a submerged cylinder to an underwater explosion；Deformation of a sandwich plate under CONWEP blast loading

## 核心要点

本章覆盖声-结构耦合与冲击载荷两大类：消声器/扬声器/皮卡驾驶室的声学分析（全耦合、顺序耦合、子结构、协同仿真），以及水下爆炸（UNDEX）与 CONWEP 空爆加载的结构瞬态响应。做声学包、爆炸冲击、流固耦合冲击时查阅。

## 关键概念

- **声学单元**：`AC3D8/AC3D6/AC3D4`（一阶）、`AC3D10/AC3D20`（二阶）、`AC3D8R`（Explicit 减缩积分）；声学无限元 `ACIN3D4` 替代外边界阻抗条件。
- **声-结构耦合**：面基 `*TIE` 约束连接结构与声学域（声学网格更粗时声学面作主面）；子模型流程中用 `ASI8` 声学界面单元把全局壳位移转为声学边界条件。
- **吸收/辐射边界**：球面/柱面/平面波阻抗边界可组合使用，边界需斜率连续；辐射边界距声源至少 1/4 波长。Enhanced（source-based）阻抗可使外边界距离减半。
- **网格准则**：每波长 ≥6 节点；UNDEX 例题中 1500 Hz 时外边界播种 0.10 m（9.7 单元/波长）、湿表面 0.04 m（24.4 单元/波长）。
- **入射波加载（incident wave）**：散射波表述（默认，流体自由度只解散射分量）与总波表述（非线性流体/空穴时用）；需 source point 与 standoff point，standoff 点绝不能位于结构内部或后方。
- **Geers-Hunter 气泡模型**：`*AMPLITUDE` 的 bubble 类型定义 UNDEX 气泡压力史与迁移，独立积分（预处理），配 incident wave reflection 定义自由液面"软"反射。
- **CONWEP 空爆**：模型级用 incident wave interaction property + CONWEP charge property，步级用 incident wave interaction；仅需 TNT 当量与 standoff 距离。
- **附加质量效应**：低频下流体给湿表面增加有效质量（例题中圆柱 N=2 椭圆化模态从真空 330 Hz 降到约 170 Hz）；高频下流体表现为辐射阻尼。
- **协同仿真**：Abaqus/Explicit 物理模型与 Dymola 系统级逻辑模型经 sensor/actuator（Real Input/Output 接口）时域耦合。

## 命令与 API

| 用途 | keyword / 单元 |
| --- | --- |
| 稳态动力学 | direct-solution / mode-based / subspace-based steady-state dynamic（子空间法约快 20 倍） |
| 入射波 | `*INCIDENT WAVE` + `*INCIDENT WAVE INTERACTION`；CONWEP 用 charge property |
| 气泡 | `*AMPLITUDE, DEFINITION=BUBBLE`（Geers-Hunter） |
| 反射面 | incident wave reflection（软面=零总压） |
| 体积阻力 | 声学介质 volumetric drag（消声器填充材料 1.2 N·s/m⁴ 量级） |
| 用户子程序 | `UAMP/VUAMP`（幅值交互）、`VUHARD`（应变率硬化）、`VDLOAD`（自定义载荷） |
| 能量校核 | `ALLWK` 总功 vs `ALLPD` 塑性耗散；`ALLAE` 人工能应远小于 `ALLIE` |

## 代码示例

```text
abaqus fetch job=EMsystem_cosim_white_noise.fmu
abaqus fetch job=EMsystem_cosim_frequency.fmu
abaqus job=undex_beam_section_front        ! 生成 jobname.bsp 梁截面
abaqus job=undex_driver_xpl                ! 驱动文件 + 一组 *.inp include
```
- **说明**：协同仿真例题用 `abaqus fetch` 取 Dymola FMU；潜艇 UNDEX 例题先跑 13 个梁截面属性生成作业，再用驱动 inp 装配总模型（1.2M 节点、5.1M 单元）。

## 参考表

| 例题 | 问题类型 | 建模要点 | 结果要点 |
| --- | --- | --- | --- |
| 消声器 | 全耦合/顺序耦合声学 | 10° 楔形三维代替轴对称（子模型限制）；壳裸频 172 Hz → 耦合系统 180 Hz | 全耦合与顺序耦合扫频 179–181 Hz 一致 |
| 扬声器 | 声-结构 + 子结构 | `AC3D8/AC3D6` 内空气 + `S4R/S3R`；子结构保留 800 Hz 内全部特征模态 | 子结构法大幅加速强迫响应 |
| 扬声器协同仿真 | Abaqus-Dymola | 振膜 `S3R/S4R`+`C3D8R`，声学 `AC3D4`；电磁路 R=5 Ω、L=5×10⁻⁵ H、耦合因子 3.14159 N/A | 2000 Hz 信号响应保真；白噪声扫可闻频段 |
| 圆柱 UNDEX | 水下爆炸冲击 | `S4R` 壳 + `AC3D4` 外流体；半径比 6.0 外边界（附加质量误差约 6%）；mass-proportional damping 近似水动力损失 | 应变史与 Kwon-Fox 实验吻合，峰值估计偏保守 |
| 壳单元冲击收敛研究 | 网格收敛方法学 | 参考解 h=0.025 m；h=0.05 m 加速度误差仅 1.1%；预滤波信号（sine-Butterworth）或延长上升沿降低粗网格噪声 | 上升沿平滑（×20）比滤波更有效（9% vs 32% 误差） |
| 潜艇 UNDEX | 大型结构降阶 | BeTSSi 模型；兴趣区精细 + 其余 B31 梁（网格化截面）+ 运动耦合 | 6 ms 内冲击加速峰值约 8 km/s²，位移漂移约 10 mm |
| 皮卡驾驶室声学 | 稳态动力学对比 | 35–120 Hz、200 采样点；模态法/子空间法/direct 对比 | 子空间法比 direct 快约 20 倍；diffuse field 激励使舱内压力更均匀 |
| 长时 UNDEX | 气泡脉动 | Geers-Hunter 100 kg 装药、65 m 深度、气泡模拟截断 0.6 s | 气泡迁移沿 z 轴，含自由面软反射 |
| 夹层板 CONWEP | 空爆大变形 | 1/4 对称；Johnson-Cook（A=400 MPa、B=1500 MPa、n=0.4、C=0.045）；蜂窝芯 `S4R`+板 `C3D8R`，tie 模拟焊缝 | 与 Dharmasena 实验对比；高载荷差异源于实验边界非理想固支 |

## 常见误区

- **standoff 点放错**：绝不能位于结构内部或结构背爆侧之后，否则载荷相位错误。
- **外边界太近**：低频附加质量需要足够大的流体外边界（圆柱半径比 6 对应约 6% 误差）；用 source-based 阻抗可减半。
- **信号不过滤就加密网格**：粗网格直接施加未滤波 KF 信号产生剧烈噪声；资源有限时先预滤波或延长上升沿。
- **顺序耦合子模型漏指定全局单元集**：ASI8 节点若不指定驱动它的全局壳单元集，Abaqus 可能错用内部声学单元驱动声压。
- **消声器用轴对称壳做子模型**：Abaqus 限制轴对称壳子模型，需改用窄幅三维楔形。

## 要点速记

1. 声学网格每波长 ≥6 节点；辐射边界离声源 ≥1/4 波长。
2. 声-结构耦合用 `*TIE`，粗声学面作主面。
3. UNDEX 默认散射波表述；空穴/非线性流体改总波表述。
4. CONWEP 仅需装药量与 standoff，单 `*DYNAMIC, EXPLICIT` 步即可。
5. 用 ALLAE≪ALLIE 与 ALLWK/ALLPD 对比校验显式解可信度。
6. 大模型用"兴趣区精细 + 梁单元简化 + 运动耦合"降本。
7. 频率域声学优先考虑子空间投影法提速。

## 关联

- **ch009**：模态法/子空间法稳态动力学与刹车啸叫同属频域分析。
- **ch024**：Abaqus/Aqua 的海工载荷（波流）与本章 UNDEX 同属流体环境载荷。
- **外部概念**：CONWEP 经验公式、Geers-Hunter 气泡动力学、声压级 SPL、Nyquist 频率。
