# Chapter 007: Static Stress/Displacement Analyses / Import analyses

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Springback of two-dimensional draw bending（Numisheet'93 二维拉弯回弹）、Deep drawing of a square box（方盒深拉深）

## 核心要点

本章演示成形仿真的标准工作流：**Abaqus/Explicit 算成形步 → import 到 Abaqus/Standard 算回弹**。核心问题是参考构型（reference configuration）更新与否的选择、import 步中人工应力的自动平衡、以及不同接触公式对壳厚的处理差异。做"成形 + 回弹"接力分析、或需要在 Explicit 与 Standard 之间传递结果时查本章。

## 关键概念

- **import analysis**：把 Explicit 分析结束时刻的变形网格与材料状态（应力、塑性应变、厚度等）传入 Standard 继续分析；详见 "Transferring Results between Abaqus/Explicit and Abaqus/Standard"。
- **人工应力平衡**：回弹步开始时 Abaqus/Standard 自动施加一个与导入应力状态平衡的人工应力，并在步内逐渐撤除；步末位移即回弹量，应力即残余应力状态。
- **更新参考构型（update reference configuration）**：更新后，变形后构型成为新参考构型——后处理直接显示回弹位移，适合看回弹本身；不更新时位移是相对原始构型的总量，适合与全 Standard 分析做连续位移对比。
- **显式成形提速**：物理冲头速度 ~1 m/s 远低于钢中波速 ~5000 m/s，人工提速到 10/30/100 m/s 惯性仍不主导；但率相关材料不能提速，只能改用 mass scaling。
- **壳厚处理**：general contact 默认不考虑壳厚变化（需在 surface property assignment 中计入减薄）；surface-to-surface 计**原始**厚度；node-to-surface 不计厚度，需用 softened（指数型）pressure-overclosure 近似。

## 命令与 API

- import 分析两类用法：`*IMPORT`（更新/不更新参考构型，由设置决定）。
- Explicit 成形步加载技巧：压边力用 smooth step 幅值渐入减惯性；冲头速度用三角形 smooth-step 幅值（首尾零速度、峰值居中）。
- Standard 回弹步边界：抑制刚体运动（如固定盒中心节点 z 向）+ 对称条件；不再定义任何接触。
- 监控输出：STH（当前壳厚）、PEEQ、冲头反力/位移历史。
- 例题背景：Numisheet'93 二维拉弯 benchmark（三种材料 × 两种压边力共 6 题之一）；材料用 Hill 各向异性屈服准则（R11=1.0、R22=1.0402、R33=1.24897、R12=1.07895）。

## 代码示例

本章无脚本代码示例；两个例题均为 .inp 输入文件（用 `abaqus fetch` 获取）。

- **说明**：import 分析的关键不在脚本而在流程顺序——Explicit 成形作业必须先完成并写出结果，Standard 回弹作业 import 其结果。

## 参考表

| 案例 | 求解器/接触 | 要点 | 结果 |
| --- | --- | --- | --- |
| 2D 拉弯成形 | Explicit，175 个一阶壳（单行） | 压边力 2.45 kN + 5 kg 质量；μ=0.144；冲头下行 70 mm | 回弹量大且基频低，Explicit 直接算回弹太慢 → import |
| 2D 拉弯回弹 | Standard import | 人工应力步内渐撤；nlgeom 打开 | 步末位移=回弹，应力=残余应力 |
| 方盒 Case 1a–1c | Explicit：general contact / kinematic 接触对 / penalty 接触对 | 冲头 36 mm/0.0036 s（≈10 m/s）；压边 22.87 kN | 三种接触公式结果一致性好 |
| 方盒 Case 2a | Standard import，不更新参考构型 | 位移为相对原始构型总量 | 便于与全 Standard 对比 |
| 方盒 Case 2b/2c | Standard import，更新参考构型 | 位移相对成形末构型；2c 为细网格 | 便于直接显示回弹 |
| 方盒 Case 3a | Standard 全程，surface-to-surface | 无双面壳面→顶/底各建一个单面面；接触稳定化 + 自适应自动稳定 | 与 Explicit 结果最接近 |
| 方盒 Case 3b | Standard 全程，node-to-surface | softened pressure-overclosure 近似壳厚 | 厚度与 Explicit 仅差 ~4% |

方盒成形物理结论：盒角由拉伸（stretching）成形、侧壁由拉深（drawing）成形，侧壁出现对角剪切带导致壁厚不均；在盒边中部加拉延筋（drawbead）、放松角部约束有望改善质量。回弹量小：外缘角部下坠 ~0.35 mm、侧壁上升 ~0.26 mm，6 个增量收敛。

## 常见误区

- **回弹也在 Explicit 里硬算**：柔性件基频低，准静态回弹要极长仿真时间；import 到 Standard 用静力步才是正解。
- **import 后还保留接触定义**：回弹步只需刚体/对称边界，接触已随工具移除而消失。
- **提速成形用于率相关材料**：人工提速改变惯性水平但不改变材料率响应的时间尺度；率相关材料必须用 mass scaling。
- **忽略壳厚的接触公式混搭**：general contact 默认不计减薄，node-to-surface 完全不计厚度——与 surface-to-surface 结果对比前先确认厚度处理方式。
- **误解两种 import 的位移输出**：更新参考构型后位移从成形末状态起算；与全流程 Standard 对比时误用会得出"结果不一致"的假结论。

## 要点速记

1. 成形用 Explicit、回弹 import 到 Standard，是该类问题的最经济标准流程。
2. 要"看回弹"就更新参考构型，要"连续位移总量"就不更新。
3. 回弹步只留刚体抑制 + 对称边界，去掉全部接触。
4. Explicit 成形提速先确认材料率无关；否则改用 mass scaling。
5. 钣金问题优先 surface-to-surface/general contact（直接计壳厚）；node-to-surface 必须配 softened 压力-过盈曲线。
6. 成形质量诊断看 STH 减薄分布与剪切带，再调压边/拉延筋布局。

## 关联

- **ch005**：本章是成形章"回弹模拟"主题的 import 实现；质量缩放理论见厚板轧制例题。
- **ch003**：O 形圈 sequence 3（Standard 预载 import 到 Explicit）是反向 import 的例子。
- **ch011**：轮胎 import（importrolling）与 symmetric results transfer 同属结果传递技术族。
- **外部概念**：Numisheet benchmark 系列、Hill 各向异性屈服准则、Nagtegaal-Taylor 隐式/显式对比研究。
