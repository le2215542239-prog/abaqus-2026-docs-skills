# Chapter 003: Execution Procedures / Abaqus Co-Simulation

> 来源：Abaqus Execution Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：SIMULIA Co-Simulation Engine Director Execution、Abaqus/Standard, Abaqus/Explicit, and FMU Co-Simulation Execution、SIMULIA Co-Simulation Engine FMU Execution

## 核心要点
介绍协同仿真（co-simulation）的三条执行途径：`abaqus cosimulation` 一体化提交、`abaqus cse` 单独启动 CSE director、`abaqus fmu` 单独挂接 FMU 实例。需要 Standard/Explicit 联合仿真或接入 FMI 组件时查本章。

## 关键概念
- **SIMULIA Co-Simulation Engine (CSE) director**：管理 Standard↔Explicit 协同仿真的额外进程；通常由 `abaqus cosimulation` 或 Abaqus/CAE 自动拉起，仅在必须分别提交各子分析时才需手动 `abaqus cse`。
- **cosimjob**：协同仿真汇总日志文件名（生成 `cosim-job-name.log`），命令行缺省时会被提示输入。
- **configure**：协同仿真配置文件（XML）；缺省时尝试根据子分析输入文件中的 co-simulation controls 自动生成。
- **FMU / FMI**：符合 Modelisar 组织 FMI 标准的 Functional Mockup Unit 文件，可参与信号/执行器类协同仿真；同一 FMU 多实例需在 `fmu` 列表中重复文件名并用 `fmuinstance` 区分。
- **csedirector=host:port**：子分析/独立 FMU 进程连接 CSE director 的地址。

## 命令与 API

```text
abaqus cse job=cosim-job-name configure=config-file listenerport=port
       [datacheck] [interactive] [license_type={token|credit}]

abaqus cosimulation cosimjob=name configure=file
       job=job1,job2,...                      # Abaqus 子分析，逗号分隔
       [cpus=N | cpus=n1,n2,...] [cpuratio=w1,w2,...]
       [interactive|background|queue=q] [after=time]
       [timeout=秒] [listenerport=port] [portpool=start:end]
       [input=…,…] [user=…,…] [globalmodel=…,…] [memory=…,…]
       [oldjob=…,…] [double=NONE,{both|constraint|explicit|off},…]
       [scratch=…,…] [output_precision={single|full},…]
       [fmu=a.fmu,b.fmu] [fmuinstance=n1,n2]

abaqus fmu csedirector=host:port fmu=fmu-file instance=name
       [interactive] [timeout=秒]
```

- 子分析相关选项均为逗号分隔列表，长度与顺序必须与 `job` 列表一致；某选项只对一个子分析有效时，另一个填 `NONE`。
- CPU 分配三种方式：`cpus=n1,n2` 逐作业指定；`cpus=N` + `cpuratio=w1,w2` 按权重在作业间分配；`cpus=N` + 环境变量 `cpus_weight_std`/`cpus_weight_xpl` 按产品分配。权重为归一化浮点数（`4.0,1.0`、`16,4`、`0.8,0.2` 等价）。
- 除不尽时：`job` 列表中靠前的作业向下取整，最后一个作业向上取整（如 8 CPU、Standard:Explicit=2:1，Explicit 列前则分 2/6，Standard 列前则分 3/5）。
- `timeout` 默认 3600 秒（环境变量 `cosimulation_timeout` 可改）；`portpool` 默认 `51000:52000`（环境变量 `portpool` 可改）。

## 代码示例
```text
# 一体化提交 Standard+Explicit 协同仿真到 long 队列，8/4 核分配
abaqus cosimulation cosimjob=beam job=beam,beam2 \
    configure=beam_config cpus=8,4 queue=long

# Standard + FMU 交互式协同仿真
abaqus cosimulation cosimjob=cosim_controls \
    job=plant configure=cosim_controls fmu=controller interactive

# 分离式提交（三台机器）：先起 director，再让各子分析连入
abaqus cse job=cosim listenerport=44444 configure=explicit_standard_config.xml   # mercury
abaqus job=explicit csedirector=mercury:44444                                    # earth
abaqus job=standard csedirector=mercury:44444                                    # venus

# 同一 FMU 的两个实例分别挂接
abaqus fmu fmu=controller.fmu instance=controller1 csedirector=mercury:44444
abaqus fmu fmu=controller.fmu instance=controller2 csedirector=mercury:44444
```
- **说明**：展示一体化提交、批队列提交与分离式（director + 子分析 + 多 FMU 实例）两种协同仿真启动模式。

## 常见误区
- **在分布式集群上跑协同仿真**：子分析只能运行在单机或头节点可被两子作业共享的计算集群上。
- **用本过程接第三方软件**：该执行过程不支持与第三方应用协同仿真，第三方耦合需查对应程序文档（可用 `listenerport` 让第三方作业加入）。
- **给 FMU 分配多 CPU**：FMU 不支持多 CPU，`cpus`/`cpuratio` 只作用于 Abaqus 子作业。
- **纯 FMU 协同仿真用变步长**：只含 FMU 的协同仿真唯一支持的时间协商方法是 constant time step。
- **滥用 `abaqus fmu`**：官方建议仅当 `abaqus cosimulation` 不支持你的 FMU 用法时才用此过程。
- **子分析选项列表长度不一致**：各逗号列表的条目数与顺序必须互相一致，否则行为错配。

## 要点速记
1. 优先用 `abaqus cosimulation` 一体化提交；只有必须分开提交时才手动 `abaqus cse` + `csedirector=`。
2. 让 `configure` 缺省以尝试自动生成配置文件，失败时再显式提供 XML。
3. 用 `cpus` 单值 + `cpuratio` 或环境变量 `cpus_weight_std/xpl` 控制 CPU 分配，并记住取整偏向列表末位作业。
4. 多实例 FMU 必须在 `fmu` 列表中重复文件名并配 `fmuinstance`。
5. 跨机连接时用 `timeout`（默认 3600 s）与 `portpool`（默认 51000:52000）适配网络环境。

## 关联
- **ch002**：`job/oldjob/double/scratch/output_precision` 等选项语义与分析执行一致。
- **ch006**：`portpool`、`cosimulation_timeout`、`cpus_weight_std/xpl` 等环境文件设置。
- **外部概念**：FMI 标准（fmi-standard.org）、Abaqus/CAE 的 co-simulation 提交。
