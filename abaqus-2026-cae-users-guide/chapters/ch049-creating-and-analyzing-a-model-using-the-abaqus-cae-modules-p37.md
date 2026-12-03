# Chapter 49: Creating and analyzing a model using the Abaqus/CAE modules（37/42）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Restarting after adding more analysis steps、Restarting after modifying existing analysis steps、Restarting from the middle of a step、Visualizing results from restart analyses、Recovering an Abaqus/Standard analysis、Remote submission of restart jobs、Creating a new analysis job、Submitting/Continuing/Killing an analysis job、Performing a data check on a model、Writing the input file only、Viewing the results of your job、Navigating the job customization options（Submission/General/Memory/Parallelization/Precision）、Creating a new adaptivity process、Performing a data check on an adaptivity process

## 核心要点
本章覆盖 Job 模块中 restart（重启动）分析的四种典型场景与恢复（recover）流程，以及 analysis job 的创建、数据检查、提交、监控、终止和 job editor 五个 tab 页的全部定制选项。查"如何不重算已完成步就续算"、"Job Manager 每个按钮干什么"、"许可证/并行/精度在哪里设"时用本章。

## 关键概念
- **Restart（重启动）**：利用 Edit Restart Requests（Step 模块）保存的重启动信息，从某步末尾或某增量处继续分析，避免重算已完成步。需先把 job type 设为 Restart。
- **Edit Model Attributes 对话框**：`Model > Edit Attributes`，设置 Read data from job、restart 起始步/增量（increment/interval/iteration/cycle）、是否 complete the step。
- **Data Check**：仅跑输入文件处理器检查模型一致性，生成/重新生成 .inp，并保存续算所需的全部文件；同时生成可在 Visualization 模块查看的 odb（核对 face labels、surface normals、material orientations）。
- **Job editor 五个 tab**：Submission / General / Memory / Parallelization / Precision。
- **Adaptivity process**：自适应重划分流程，每次迭代生成一个 job，job 名以 Job Prefix 开头。
- **Keywords Editor**：`Model > Edit Keywords`，对生成 keyword 的修改保留在模型中；与手工改 .inp 有本质区别。

## 命令与操作路径
（提取文本中大量菜单路径因图标未提取而缺失，以下按可确认的路径与 Manager 按钮整理）

**Restart 流程（三种场景）**

1. 加新步后 restart（Step-1/2 已完成，加 Step-3）：
   - 复制模型 `Model-A` → `Model-A-restart` 并置为当前模型；加入 Step-3，新增或修改从 Step-2 传播的 prescribed conditions（loads/BCs/interactions/fields/output requests）。
   - `Model > Edit Attributes`（Edit Model Attributes 对话框）设置重启动来源。
   - 复制 Job-A → Job-A-restart；在 Edit Job 对话框选 job type = **Restart**；提交。

2. 修改已有步后 restart（Step-1 有效、Step-2 需重算）：同上，复制模型与 job，利用 Step-1 的结果重算 Step-2。

3. 从步中间 restart（如 Step-2 在增量 25 发散，想从增量 20 以更低载荷续算）：前提是用 Step 模块按固定频率（如每 10 增量）保存了 restart 信息；重启动分析用一个新步从指定增量继续。

**Recover Abaqus/Standard 分析**（如断电在 Step-2 增量 17 中断，最后 restart 数据在增量 10）：
- 复制模型为 Model-A-recover；`Model > Edit Attributes`：toggle on **Read data from job**（填 Job-A）；设置 restart location：步 = Step-2；选 **Restart from increment, interval, iteration, or cycle** = 10；选 **and complete the step**。
- 复制 Job-A → Job-A-recover（Abaqus/CAE 自动设为 Restart 类型）；提交。

**Job Manager / 主菜单操作**

| 操作 | 路径 | 说明 |
| --- | --- | --- |
| 创建 job | `Job > Create`（或 Job Manager 中 Create / toolbox 图标）→ Create Job 对话框 | Name；Source = Model 或 Input file（选 .inp）；Continue 进入 job editor |
| Data Check | 主菜单对应命令，或 Job Manager 选 job 后点 Data Check | 结果看工作目录 .dat 文件或 job monitor |
| Submit | 主菜单，或 Job Manager 中选 job 点 Submit | 按 job editor 设置提交；Status 列实时更新 |
| Continue | 主菜单，或 Job Manager 中 Continue | data check 后续算完整分析，沿用 job editor 设置 |
| Kill / 终止 | Job Manager 终止 | 需确认；状态变为 Terminated |
| Write Input | 主菜单，或 Job Manager 中 Write Input | 只写 `job名.inp`（ASCII）到启动目录，不分析 |
| Results | 主菜单 Results | 进入 Visualization 模块并给出基本绘图 |
| Monitor | Job Manager / 主菜单 | 打开 job monitor 对话框 |

**Job editor tab 页要点**

| Tab | 关键设置 |
| --- | --- |
| Submission | Job Type（含 Restart）；Run Mode；Submit Time（Immediately / Wait—仅 Linux 且非批队列 / At—指定时刻，批队列需 `after_prefix` 参数）；远程队列提交；SimUnit 许可：Default（用环境文件 `license_type`，缺省用 tokens）/ Tokens / Credits；3DEXPERIENCE Connector 启动时另有 License Server = 3DExperience On-Cloud / Local |
| General | Preprocessor Printout（input echo/contact constraints/model definition/history 输出到 .dat，job 默认全开；**inp 来源的 job 不可用**，须写在 inp 内）；Scratch directory（Linux 默认 `$TMPDIR` 或 `/tmp`，Windows 默认 `TEMP` 或 `\TEMP`）；User subroutine file；Results Format = ODB / SIM / both |
| Memory | 初始值来自 `abaqus_v6.env`；未指定时 Abaqus 自动按物理内存百分比分配（平台相关、通常占大部分）；多 job 并行跑时应下调 |
| Parallelization | 处理器数；Abaqus/Standard 可选 GPGPU 加速 direct sparse solver 及 GPGPU 数量；Abaqus/Explicit：domains 数（domain 级并行时须等于或为处理器数的整数倍；倍数时可开 **Activate dynamic load balancing**，默认关，对应执行程序的 `dynamic_load_balancing`，domains=2–4×处理器数时收益最佳）；方法 = Domain（默认）/ Loop（选 Loop 时 multiprocessing mode 必须为 Default） |
| Precision | Abaqus/Explicit 精度：single / forced single（覆盖环境变量 double_precision）/ double（analysis only / constraints only / analysis and packager），对应 `double` 选项；节点输出精度 single / full，对应 `output_precision` |

**Adaptivity process 创建与 data check**：`Adaptivity > Create`（Edit Adaptivity Process 对话框）：Name、Model、Description、**Job Prefix**（缺省用 process 名）；Data Check 经主菜单或 Adaptivity Process Manager 中 Data Check，生成的 job 按命名规则出现在 Jobs 容器，结果看 .dat 或 job monitor。

## 代码示例
本章为 GUI 操作指南，无代码示例。

## 参考表

**Restart 可视化要点**：每次 restart 分析产生新的 odb；Visualization 一次只能画一个 odb。跨全部步做动画须先用 execution procedure 合并 odb（Joining Output Database (.odb) Files）；跨步画 X–Y history 时，各 X–Y data object 不得引用同一步的重叠数据（第一个只用 Step-1，第二个用修改后的 Step-2 + 新 Step-3）。

**远程 restart 提交**：restart 文件多为平台相关二进制文件，Windows/Linux 之间不可互换（.prt 为 ASCII 例外）；两台机器须二进制兼容，建议原始与 restart 分析在同一平台执行；Abaqus 不测试跨平台 restart 兼容性。远程提交时默认在 job 完成后把 restart 所需文件拷回本地目录；job 提前终止时可能需手工拷贝。

## 常见误区
- **手工编辑 .inp 后再从 Job 模块提交**：修改会丢失。正确做法：以 Input file 为 Source 新建 job 提交改过的 inp；或用 Keywords Editor 修改（保留在模型中）。
- **restart 跨平台续算**：二进制文件不兼容，Windows↔Linux 不可行。
- **模型引用 user subroutine 但 General 页未指定文件**：job monitor 报错。
- **以为 Wait/At 在所有平台可用**：Wait 仅 Linux 且非批队列；At 在 Windows 仅批队列可用。
- **选 ODB 格式却找不到 .sim 结果**：可能仍生成 .sim 文件，但不含分析结果。
- **对 inp 来源的 job 找 Preprocessor Printout**：该选项不可用，须写在 inp 内。

## 要点速记
1. restart 三件套：复制模型 → Edit Model Attributes 设读取来源与位置 → 复制 job 并设类型 Restart。
2. 恢复中断分析时选 "and complete the step"，从最后保存的增量续跑至步完成。
3. Data Check 不只查错，还生成续算所需全部文件和一个可核查模型方向的 odb。
4. 修改 inp 后必须以 Input file 为 Source 新建 job；Keywords Editor 的修改才随模型保留。
5. 并行设置：Explicit 的 domains 须为处理器数的倍数才能开 dynamic load balancing；选 Loop 方法则 multiprocessing mode 只能 Default。
6. job/adaptivity editor 的多数默认值可用 `abaqus_v6.env` 统一控制。

## 关联
- **ch050**：adaptivity process 的提交/终止/定制与 co-execution、optimization process 操作（本章只讲创建与 data check）。
- **外部概念**：Edit Restart Requests（Step 模块）、abaqus 执行程序参数（double、output_precision、dynamic_load_balancing、license_type）、Managing Memory and Disk Resources。
