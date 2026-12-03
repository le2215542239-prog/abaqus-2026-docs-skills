# Chapter 045: Python commands / Messaging commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：DataObject、MonitorMgr

## 核心要点
Messaging 命令用于在 Abaqus/CAE 脚本中监听分析产品的消息：MonitorMgr 注册回调，消息到达时以 DataObject 携带分析进度数据（步、增量、迭代、时间增量等）触发回调。写作业监控、进度条、自动后处理触发器时使用。

## 关键概念
- **MonitorMgr**：消息管理器；核心方法 `addMessageCallback(jobName, messageType, callback, userData=None)`，当指定 job 发出指定类型消息时调用回调。
- **回调签名**：`def onMessage(jobName, messageType, data, userData)`；jobName 为 String，messageType 为 SymbolicConstant，data 为 DataObject，userData 为注册时传入的任意 Python 对象。
- **messageType**：ABORTED、ANY_JOB、ANY_MESSAGE_TYPE、COMPLETED、END_STEP、ERROR、HEADING、HEALER_JOB、HEALER_TYPE、INTERRUPTED、ITERATION、JOB_ABORTED、JOB_COMPLETED、JOB_INTERRUPTED、JOB_SUBMITTED、MONITOR_DATA、ODB_FILE、ODB_FRAME、SIMULATION_ABORTED/COMPLETED/INTERRUPTED/SUBMITTED、STARTED、STATUS、STEP、WARNING。
- **DataObject**：消息数据载体，成员分两组：
  - 分析进度：`phase`（BATCHPRE_PHASE/PACKAGER_PHASE/STANDARD_PHASE/EXPLICIT_PHASE/CALCULATOR_PHASE/UNKNOWN_PHASE）、`step`、`stepId`、`stepName`、`increment`、`iterations`、`equilibrium`、`severe`、`attempts`、`stepTime`、`timeIncrement`、`time`、`totalTime`、`dof`、`node`、`nset`、`value`（监控自由度当前值）。
  - 环境与来源：`processId`、`threadId`（多数情况为 0）、`timeStamp`（自 1970-01-01 UTC 的秒数）、`clientHost`、`clientName`（BatchPre/Packager/Standard/Explicit/Calculator）、`file`（.odb 全路径）、`heading`、`message`。

## 命令与 API
`addMessageCallback(jobName, messageType, callback, userData=None)`
- `jobName`：作业名 String，或 SymbolicConstant `ANY_JOB` 监听所有作业。
- `messageType`：上述 SymbolicConstant；`ANY_MESSAGE_TYPE` 监听所有类型。
- `callback`：符合签名的 Python 函数。
- `userData`：可选，透传给回调。
- 返回 None，无异常。

## 代码示例
```python
from abaqus import monitorManager

def onMessage(jobName, messageType, data, userData):
    if messageType == JOB_COMPLETED:
        print('Job %s completed' % jobName)
    elif messageType == MONITOR_DATA:
        print('step=%d inc=%d dt=%g val=%g' % (
            data.step, data.increment, data.timeIncrement, data.value))

monitorManager.addMessageCallback(ANY_JOB, STATUS, onMessage, None)
monitorManager.addMessageCallback(ANY_JOB, JOB_COMPLETED, onMessage, None)
```
- **说明**：注册两个回调监听任意作业的状态与完成消息；MONITOR_DATA 类型下从 DataObject 读取步/增量/时间增量/监控值。

## 常见误区
- **回调签名固定**：必须是四参数 `(jobName, messageType, data, userData)`，少参数会在触发时报错。
- **step 从 1 起**：DataObject.step 中 1 对应第一个分析步，不是 0 基。
- **threadId 几乎总为 0**：并行/多进程时才有意义，别用它判断分析阶段；用 phase/clientName。

## 要点速记
1. 用 `ANY_JOB`/`ANY_MESSAGE_TYPE` 做全局监听，具体 job 名做定向监听。
2. 作业生命周期消息：JOB_SUBMITTED → STARTED → STEP/ITERATION/MONITOR_DATA → JOB_COMPLETED/JOB_ABORTED/JOB_INTERRUPTED。
3. 进度数据读 DataObject 的 step/increment/time/totalTime/timeIncrement。
4. userData 用于向回调传递上下文对象，避免全局变量。

## 关联
- **ch047/ch048**：ODB 相关消息 ODB_FILE/ODB_FRAME 与输出数据库。
- **外部概念**：Abaqus 消息总线、协同仿真（co-simulation）中的 SIMULATION_* 消息、Healer 修复机制（HEALER_JOB/HEALER_TYPE）。
