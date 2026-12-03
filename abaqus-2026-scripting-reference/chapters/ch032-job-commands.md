# Chapter 032: Python commands / Job commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Job / JobFromInputFile / Message / ModelJob / Queue / Coexecution / OptimizationProcess

## 核心要点
本章覆盖分析作业的全部对象：从模型或 input 文件创建 Job、作业状态与消息、远程队列、协同执行（co-execution）与优化流程。提交/监控/批量管理分析时查本章。

## 关键概念
- **ModelJob（mdb.Job）**：以 MDB 模型为定义创建作业。
- **JobFromInputFile（mdb.JobFromInputFile）**：以 input 文件为定义创建作业；不支持 RESTART。
- **Message**：分析过程消息，成员 `type` 为 SymbolicConstant（ABORTED、ANY_JOB、ANY_MESSAGE_TYPE 等）。
- **Queue**：`session.Queue` 创建远程队列（仅 Linux）。
- **Coexecution**：`mdb.coexecutions[name]`，一组作业构成的联合仿真。
- **OptimizationProcess**：`mdb.OptimizationProcess`，以某 job 为原型跑优化循环。

## 命令与 API

### mdb.Job（ModelJob 构造器）
必需：`name`、`model`（模型名或 Model 对象）。
主要可选参数：
| 参数 | 取值 | 默认 |
|---|---|---|
| description | String | — |
| type | ANALYSIS / SYNTAXCHECK / RECOVER / RESTART | ANALYSIS |
| queue | String 队列名 | '' |
| waitHours / waitMinutes | Int | 0（与 atTime 互斥；queue 设定时忽略） |
| atTime | String（Linux at 语法） | '' |
| echoPrint / contactPrint / modelPrint / historyPrint | Boolean | OFF |
| scratch / userSubroutine | String 路径 | '' |
| numCpus | Int >0 | 1 |
| memory | Int | 90 |
| memoryUnits | PERCENTAGE / MEGA_BYTES / GIGA_BYTES | PERCENTAGE |
| getMemoryFromAnalysis | Boolean | ON |
| explicitPrecision | SINGLE / FORCE_SINGLE / DOUBLE / DOUBLE_CONSTRAINT_ONLY / DOUBLE_PLUS_PACK | SINGLE |
| nodalOutputPrecision | SINGLE / FULL | SINGLE |
| numDomains | Int（numCpus>1 时须为其倍数） | 1 |
| activateLoadBalancing | Boolean | OFF |
| multiprocessingMode | DEFAULT / THREADS / MPI / HYBRID | DEFAULT |
| numThreadsPerMpiProcess | Int >0 | 1 |
| licenseType | DEFAULT / TOKEN / CREDIT（DSLS SimUnit） | DEFAULT |

Job 只读成员：`analysis`（STANDARD/EXPLICIT/UNKNOWN）、`status`（SUBMITTED/RUNNING/ABORTED/TERMINATED/COMPLETED/CHECK_RUNNING/CHECK_COMPLETED；message 为空时 NONE）、`messages`（MessageArray）、`environment`（环境变量元组）。

### mdb.JobFromInputFile
`mdb.JobFromInputFile(name, inputFileName, type=ANALYSIS, ...)`：参数与 Job 基本相同，差异：
- `type` 仅 ANALYSIS / SYNTAXCHECK / RECOVER；传 RESTART 抛 `ValueError: RESTART of input file job is not currently supported`。
- inputFileName 缺 .inp 扩展名时自动补上。
- `analysis` 固定为 UNKNOWN。

### Job 通用方法（对象方法，页面含 submit 等常规操作）
- `submit(...)`、`kill()`、`waitForCompletion()`、`writeInput(...)`：提交、终止、阻塞等待、写 inp。

### session.Queue
`session.Queue(name, queueName, hostName='', fileCopy=...)`
- queueName 为远程分析队列名；hostName 远程主机；远程队列仅 Linux 可用。

### Coexecution（mdb.coexecutions[name]）
- `submit(...)`：提交联合执行。
- `kill()`：终止。
- `writeInput(...)`：为每个分析写 input 文件。
- `waitForCompletion()`：阻塞到全部分析结束；status 非 SUBMITTED/RUNNING 时立即返回。

### mdb.OptimizationProcess
`mdb.OptimizationProcess(name, model, task, prototypeJob, description=..., maxDesignCycle=15, dataSaveFrequency=OPT_DATASAVE_SPECIFY_CYCLE, saveInitial=True, saveFirst=True, saveLast=True, saveEvery=None, licenseType=DEFAULT)`
- task 为优化任务名；prototypeJob 为原型作业名。
- dataSaveFrequency：OPT_DATASAVE_EVERY_CYCLE（每循环保存）/ OPT_DATASAVE_SPECIFY_CYCLE（按 saveEvery 每 n 循环保存，saveEvery=3 时保存 1, 4, 7…）。
- 异常 AbaqusException。

## 代码示例
```python
# 从模型建 job 并提交
j = mdb.Job(name='Job-1', model='Model-1',
            numCpus=8, numDomains=8,
            multiprocessingMode=MPI,
            memory=90, memoryUnits=PERCENTAGE)
j.submit()
j.waitForCompletion()
print(j.status)   # COMPLETED / ABORTED / ...
# 从 input 文件建 job
j2 = mdb.JobFromInputFile(name='Job-inp',
                          inputFileName='model.inp',
                          type=ANALYSIS, numCpus=4)
j2.submit(consistencyChecking=OFF)
```
- **说明**：演示两种建 job 途径与典型的提交-等待-查状态流程。

## 常见误区
- **JobFromInputFile 用 RESTART**：直接抛 ValueError；restart 请用 mdb.Job 配 RESTART。
- **numDomains 不是 numCpus 倍数**：Explicit 并行要求 numDomains 为 numCpus 的倍数。
- **waitHours 与 atTime 同用**：互斥；queue 非空时 waitHours/Minutes 被忽略。
- **Windows 上等远程队列**：Queue 与 at 命令仅 Linux 平台可用。

## 要点速记
1. mdb.Job 用模型，mdb.JobFromInputFile 用 inp 文件。
2. 提交流程：创建 → submit → waitForCompletion → 查 status。
3. 并行三参数：numCpus、numDomains（倍数）、multiprocessingMode。
4. 精度控制：explicitPrecision、nodalOutputPrecision。
5. coexecution 管理多作业联合仿真，统一 submit/kill/wait。
6. OptimizationProcess 以 prototypeJob 为模板迭代。

## 关联
- **ch027**：Input File Parser（inp 读取，与 JobFromInputFile 互补）。
- **ch020**：GraphicsOptions（与批量无 GUI 提交相关）。
- **ch046**：Model 命令（job 引用的模型定义）。
- **外部概念**：Abaqus 并行（MPI/threads/HYBRID）、DSLS SimUnit 许可。
