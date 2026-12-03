# Chapter 016: Multiple Step Analysis

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Time in general analysis steps / Specifying loads in general steps / Linear perturbation steps / Specifying loads in linear perturbation steps / Vibrational frequencies analysis / Preprocessing / Monitoring the job / Postprocessing / The restart and state files / Restarting an analysis / Creating a restart analysis model / Monitoring the job / Plotting the eigenmodes of the pipe / Plotting X–Y graphs from field data for selected steps / Related Abaqus examples / Summary

## 核心要点
本章讲多步分析与 restart：general step 与 linear perturbation step 的区别、载荷跨步传播规则、管道拉-频两步算例，以及 restart 文件机制与重启动分析建模。查本章的场景：把载荷历程拆成多步、在预加载状态上提频、续跑或修改中断的分析。

## 关键概念
- **total time / step time**：total time 在所有 general step 间累计；每个 step 有自己的 step time（从零开始）。幅值曲线可按任一时间尺度定义。
- **general step**：响应可线性可非线性；每个 general step 的起点是上一个 general step 的终点。
- **linear perturbation step（仅 Abaqus/Standard）**：以 base state（上一个 general step 末态）为起点的线性响应分析；对弹塑性材料用初始弹性模量、超弹性用切线模量；结果对仿真无永久影响；step time 实际设为极小值（10⁻³⁶ s），不计入 total time。
- **载荷传播规则**：默认先前载荷传播到当前步；幅值曲线按 total time 定义则继续跟随曲线，否则保持上一步末的幅值。
- **perturbation 步中的载荷**：总是局部于该步，幅值为增量而非总量；输出变量也只含扰动值。
- **restart 文件**：Standard 用 .res；Explicit 用 .abq（状态）+ .pac（package）+ .sel（selected results）；两者都需 .odb。默认每个增量/间隔都写，需控制写出频率。

## 命令与 API
- 频率提取：linear perturbation step，procedure = Frequency；例用 Lanczos eigensolver 提取前 8 阶模态。
- 请求 restart 输出：Step 模块主菜单 `Output → Restart Requests`，按步设置写出间隔（如 Pull I 每 10 增量、Frequency I 每增量）。
- 重启动模型：Model Tree → Models → 双击模型 → Edit Model Attributes 指定从哪个 job（如 Pipe）与哪个 step 末读 restart 数据；Job 的 job type 必须设为 Restart，否则 CAE 忽略 restart 属性。
- Explicit 续跑长步：用 Recover job type。
- X–Y 场输出提取：Create XY Data → ODB field output → 选 S11、Integration Point、section point（beam 类）、Element labels 输入单元号、Active Steps/Frames 限定某步。

## 代码示例
```text
重启动分析模型约束（文档规则原文要点）：
- 不得修改/新增 restart 点之前已有的 geometry、mesh、materials、sections、
  beam profiles/orientations、interaction properties、constraints
- 不得修改 restart 点及之前的 step、load、BC、predefined field、interaction
- 可以定义新的 sets 和 amplitude 曲线
```
- **说明**：restart 模型在 restart 位置之前必须与原模型完全一致；新步（如 Pull II 加 8 MN、Frequency II 再提频）追加在 restart 点之后。

## 参考表
管道算例结果：无载最低频率 40.1 Hz；4 MN 拉伸后 47.1 Hz（仍低于 50 Hz 谐载上限，可能共振）；restart 后 8 MN 时 53.1 Hz，满足要求。

| 情形 | restart 点选择 |
| --- | --- |
| 中断续跑 | 指定中断的 step/increment，Abaqus 先完成原 step |
| 增加新步 | 指定上一分析的最后一个 step、最后增量 |
| 中途修改（如增量上限被打满） | 声明当前 step 在指定点终止，新步复制原步定义但：增量数加大、新步总时间 = 原步总时间 − 已完成时间、按 step time 定义的幅值需按新时间尺度重定义；载荷/BC 幅值不变（general 步中总是总值） |

## 常见误区
- **同一 job 混用 implicit 与 explicit step**：不允许。
- **以为 perturbation 步会改变后续 general 步起点**：后续 general 步仍从上上个 general 步末态继续，扰动响应不留痕。
- **restart 时不设 job type = Restart**：CAE 忽略模型的 restart 属性。
- **忘记 restart 后有两个 .odb**：原步数据在 Pipe.odb，新步在 PipeRestart.odb，绘图时须选对文件。
- **restart 文件体积失控**：默认每增量写出，大模型必须控制频率或允许步内覆盖。
- **超增量上限后直接 restart**：Standard 会认为仍在原步中途，再次超限；必须按上表重建新步。

## 要点速记
1. 多步 = 事件顺序：general 步串接非线性历程，perturbation 步插在中间查线性特征。
2. 频率提取需要质量矩阵——材料必须定义 density。
3. 载荷默认传播；只改需要改的那个 step 的载荷状态（Load Manager 中黄色单元格标识修改过的状态）。
4. 线性扰动输出只是相对 base state 的扰动量。
5. restart 前保存好 .res/.abq/.pac/.sel/.odb 全套文件。
6. 静力分析中 time 无物理意义（无阻尼/率相关时），time period 取 1.0 即可。

## 关联
- **ch010**：Linear Dynamics——频率提取与模态叠加的背景。
- **ch011**：非线性增量/迭代控制，与 restart 中断恢复配合。
- **ch003**：第一个多步算例（overhead hoist）的基础流程。
- **外部概念**：base state、Lanczos eigensolver、预应力模态（stress stiffening）。
