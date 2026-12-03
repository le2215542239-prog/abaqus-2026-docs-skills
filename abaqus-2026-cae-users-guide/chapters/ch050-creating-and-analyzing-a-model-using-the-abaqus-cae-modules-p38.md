# Chapter 50: Creating and analyzing a model using the Abaqus/CAE modules（38/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Configuring adaptivity process attributes、adaptivity process 的 Memory/General/Parallelization/Precision 设置、Continuing/Submitting/Terminating an adaptivity process、Creating and editing co-executions、co-execution 的 Submit/Data Check/Terminate/Results、Creating and editing optimization processes、Validating/Submitting/Monitoring/Continuing an optimization process、Creating the optimization files、Extracting a smoothed mesh、Combining optimization results、Entering and exiting the Sketch module、Understanding the role of the Sketch module

## 核心要点
本章覆盖三类"流程型"对象的完整操作：adaptivity process（自适应重划分）、co-execution（多 job 同步联合仿真）、optimization process（拓扑/形状/尺寸/加强筋优化），以及优化后的网格平滑提取与结果合并。末尾进入 Sketch module 概念。查"怎么提交/监控/续跑一个 process 而不是单个 job"时用本章。

## 关键概念
- **Adaptivity process**：围绕 Abaqus/Standard 分析反复自动重划分的流程；editor 的设置对每次迭代后的分析生效。
- **Co-execution**：多个模型的 job 同步执行的联合仿真（Structural-to-Structural Co-Simulation）；创建后 job 参数只能在各 job editor 单独改。
- **Optimization process**：由 optimization task 驱动的设计循环；每个 design cycle 跑一个 Abaqus job，输出存到以 process 名命名的目录。
- **Validation（优化）**：只检查 task 配置与模型存在性，**不检查模型本身**——必须先完整跑通一次普通分析。
- **Smoothed mesh extraction**：优化完成后从拓扑/形状/加强筋优化结果提取平滑三角面网格（可回导 CAD 或 Abaqus/CAE）。
- **Stand-alone sketch**：不与特征关联、存在模型中的二维轮廓，可编辑/复制/改名/删除，也可被 retrieve 进其他 sketch。

## 命令与操作路径
（提取文本中部分菜单路径因图标未提取而缺失，按 Manager 与对话框字段整理）

**Adaptivity process**（Adaptivity Process Manager）

| 操作 | 说明 |
| --- | --- |
| editor · Adaptivity tab | 最大迭代数；run mode |
| editor · General tab | Preprocessor Printout（**默认全部关**，与 job editor 不同）、Scratch directory、User subroutine file、Results Format（ODB/SIM/both） |
| editor · Memory tab | Memory allocation units（Percent of physical memory / Megabytes / Gigabytes）；Maximum preprocessor and analysis memory |
| editor · Parallelization tab | 处理器数与并行方法 |
| editor · Precision tab | 节点输出精度 single / full（= `output_precision`） |
| Submit | 主菜单或 Manager 中 Submit；**必须保持当前 Abaqus/CAE 会话存活**，退出后只能改用手动重划分续跑 |
| Continue | data check 后续跑完整 process；仅与 data check 联用，不能用于已完成 process 的重划分续算（须重新提交整个 process） |
| Terminate | 经 **Job Manager** 终止当前运行的 job，即终止整个 process |

每轮迭代后 message area 列出各 remeshing rule 的 error indicator 变量及其是否满足。

**Co-execution**（Co-execution Manager；Edit Co-execution 对话框）
- 创建：主菜单 → Edit Co-execution 对话框：Name、Description、**Models table**（从 Model Name 列选模型，表内显示分析产品与默认 job 名，可改 Job Name）；用 Submission/General/Memory/Parallelization/Precision 五个 tab 设各 job 初始参数；**Communication time out**（收不到耦合分析通信时终止，默认 10 分钟）；OK。
- Submit / Data Check：主菜单或 Manager 按钮；涉及的 job 出现在 Model Tree 的 Jobs 容器（Co-executions 容器内），右键 job → Monitor 查看。
- Terminate：Manager 中终止所有 job；状态变 Terminated；终止瞬间 job 间通信报错信息可忽略。
- Results：完成后每个 job 一个 odb，Visualization 模块图形化查看合并结果。

**Optimization process**（Optimization Process Manager）

| 操作 | 说明 |
| --- | --- |
| 创建 | Edit Optimization Process 对话框：Name（同名目录存输出）、Model、**Optimization Task**、Description、最大 design cycles 数；结果写出频率：Initial（n=0，不做 FE 分析，只准备模型）/ First（n=1）/ Last / Every n cycles（n=3 时存 cycle 2,5,...） |
| Validate | 主菜单或 Manager 按钮；只查 task 配置与模型存在性 |
| Submit | 提交后 process 出现在 Model Tree，Jobs 容器含各 cycle 的 job |
| Monitor | optimization process monitor：表格按 design cycle 行列出目标函数与约束值；右键单元格可操作；**Plot** 按钮画 design response 随 cycle 的 X–Y 图；右上角 **Monitor** 按钮看关联 Abaqus job（多模型时先选 job）；数据来自 `optimization_status_all.csv` 和 `optimization_report.csv`——运行期间不能用 Excel 等占用这两个文件 |
| Continue | 仅限因**外部原因**失败（如机器问题）的 process 可 restart；模型本身报错（如单元畸变）restart 无效；restart 前可在 editor 改 task、模型、最大 cycle 数；总是从最近修改的模型重启分析 |
| Write Files | 在工作目录生成优化参数文件 `.par` 与 `.inp` 副本；可命令行运行：`abaqus optimization -task parameter file -job results folder`（两文件须同目录） |
| Results | 进入 Visualization：拓扑优化显示 view cut（isosurface 变量为归一化材料属性）；形状优化显示表面节点新位置的未变形视图；尺寸优化显示壳厚度 |

**Extracting a smoothed mesh**：优化完成后提取平滑 isosurface 三角网格；流程为可选 filtering（先去局部不规则）→ 迭代 smoothing（移动表面节点）→ data reduction（合并近共面相邻三角，直到减少量达指定百分比；可设判定共面的角度）。可对整个 assembly 出一个文件，或对选定 part instances 分别出文件。

**Combining optimization results**：主菜单或 Manager 中 Combine → Combine Optimization Results 对话框：
- Optimization result directory（可改路径）。
- Base results 来源：**Initial** / **Last**（形状优化不要选 Last）/ **Original Model**（须先手工跑原模型分析；其 inp 在 `process名\SAVE.inp\process名_org.inp`）。
- 合并哪些 cycle 的 odb：All / Last / Initial and last / Every n cycles / Specify（如 `1,5,7,9`）。
- 选 Models、Steps、Analysis Field Variables（优化变量恒被包含）；结果 odb 可能很大，只选需要的。
- Submit → Combine Optimization Results Monitor 显示合并状态与日志；完成后 Manager 中 Results 查看。

**Sketch module 进出**：context bar 的 Module list 选 Sketch 进入；退出时先按鼠标中键（mouse button 2）退出当前绘图工具，再点 prompt area 的完成按钮，选其他模块。sketch 随模型保存自动保存。**Sketch module ≠ Sketcher**：Sketcher 是绘图环境，Part 等模块建特征时也会启动；退出 Sketcher 时把 sketch 并入 part/assembly 并恢复原视图。

## 代码示例
本章为 GUI 操作指南，无代码示例（仅有一条命令行用法：`abaqus optimization -task parameter file -job results folder`）。

## 常见误区
- **提交 adaptivity process 后退出 Abaqus/CAE**：自动重划分不会发生，只能手动 remeshing 续跑。
- **用 Continue 续跑已完成的 adaptivity process**：无效；Continue 仅衔接 data check，完成后须重新提交整个 process。
- **优化前先 Validate 就提交**：validation 不检查模型；必须先完整跑通普通分析。
- **模型错误导致优化失败后直接 restart**：同一错误会重现，restart 只对外部原因失败有效。
- **优化运行期间用 Excel 打开 `optimization_status_all.csv`**：会阻塞 Optimization module 写文件。
- **形状优化合并结果时选 Last 作 base**：不应选；形状优化改变了几何。
- **终止 co-execution 后看到一堆报错**：job 间通信被切断所致，一般可忽略。

## 要点速记
1. adaptivity process editor 的五个 tab 设置作用于每一次迭代后的分析；其 Preprocessor Printout 默认全关（job 默认全开）。
2. co-execution 创建后 job 参数锁死，只能在各 job editor 里改；Communication time out 默认 10 分钟。
3. 终止 adaptivity process 用 Job Manager，终止 co-execution 用 Co-execution Manager，终止 optimization process 靠终止当前 Abaqus job。
4. 优化结果合并时 base 选 Initial 最稳；Original Model 需要先手工跑一遍原模型。
5. 平滑网格提取顺序：filtering → smoothing → data reduction。
6. stand-alone sketch 存于模型数据库，可用 sketch retrieve 工具并入其他 sketch（原点对齐、可平移/旋转/镜像/缩放）。

## 关联
- **ch049**：analysis job 与 adaptivity process 的创建、data check 及 job editor 五个 tab 的详细字段。
- **ch051**：Sketch module/Sketcher 的概念与工具（本章仅引入）。
- **外部概念**：Adaptive Remeshing、Structural-to-Structural Co-Simulation、Optimization module 的 optimization task、view cut/isosurface。
