# Chapter scr-16: Using the Abaqus Scripting Interface / Interacting with Abaqus/Standard and Abaqus/Explicit

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Processing messages from Abaqus/Standard and Abaqus/Explicit；Waiting for a job to complete；An example of a callback function；Using Abaqus Scripting Interface commands in your environment file

## 核心要点
讲脚本与求解器的同步与消息交互：`waitForCompletion` 阻塞等待、`monitorManager.addMessageCallback` 事件驱动回调，以及在环境文件（environment file）中用 ASI 命令定制启动行为。

## 关键概念
- **`waitForCompletion`**：`Job` 对象方法，提交作业后阻塞脚本直至分析完成；继续后应检查作业状态确认成功；多作业时按调用顺序等待——`myJob1.waitForCompletion()` 返回前不会检查 myJob2，若 myJob2 已完成则其 `waitForCompletion` 立即返回。
- **消息回调**：`monitorManager.addMessageCallback(jobName, messageType, callback, userData)` 把回调函数关联到特定作业+特定消息（或 `ANY_JOB`/`ANY_MESSAGE_TYPE` 全关联）；CAE 收到求解器对应消息时执行回调。`removeMessageCallback` 的参数必须与对应 `addMessageCallback` 完全一致。
- **回调签名**：`def functionName(jobName, messageType, data, userData)`；`data` 成员可用 `dir(data)`/`getattr` 遍历。
- **环境文件**：会话启动时被读取，可含 ASI 命令；`onCaeStartup()` 在 CAE 启动或 `driverUtils.executeOnCaeStartup` 执行时运行；`addImportCallback('job', func)` 在用户首次进入某模块时调用函数；还有 `onCaeGraphicsStartup()`、`onJobStartup()`/`onJobCompletion()`（有自己的可用变量集，见 Job variables）。

## 命令与 API
- `myJob.submit()` / `myJob.waitForCompletion()`。
- `from jobMessage import ANY_JOB, ANY_MESSAGE_TYPE`；消息类型如 `ABORTED`、`ERROR`、`JOB_COMPLETED`。
- `monitorManager.addMessageCallback(...)` / `removeMessageCallback(...)`。
- 环境文件函数：`onCaeStartup()`、`onCaeGraphicsStartup()`、`onJobStartup()`、`onJobCompletion()`、`addImportCallback(module, func)`。
- 获取示例：`abaqus fetch job=simpleMonitor`。

## 代码示例
```python
from abaqus import *
from abaqusConstants import *
import visualization

def onMessage(jobName, messageType, data, viewport):
    if ((messageType==ABORTED) or (messageType==ERROR)):
        print('Solver problem; stop execution of callback function')
    elif (messageType==JOB_COMPLETED):
        odb = visualization.openOdb(path=jobName + '.odb')
        viewport.setValues(displayedObject=odb)
        viewport.odbDisplay.display.setValues(plotState=CONTOURS_ON_DEF)
        viewport.odbDisplay.commonOptions.setValues(renderStyle=FILLED)

monitorManager.addMessageCallback(jobName='Deform',
    messageType=ANY_MESSAGE_TYPE, callback=onMessage, userData=myViewport)
myJob = mdb.Job(name='Deform', model='Beam', description=jobDescription)
myJob.submit()      # 脚本到此结束；作业完成时回调自动显示云图
```
- **说明**：用事件驱动回调替代 `waitForCompletion`：作业完成时自动打开 ODB 并绘云图。

## 常见误区
- **回调里忘了 removeMessageCallback**：不需要时应移除，且参数必须与注册时完全一致，否则移除失败。
- **等完作业不看状态**：`waitForCompletion` 只保证"结束"，不保证"成功"，要继续前先查作业状态。
- **环境文件函数里直接用未导入模块**：模块按需加载，设置某模块偏好要用 `addImportCallback` 延迟到首次进入该模块时执行。

## 要点速记
1. 串行多作业：逐个 `submit()` + `waitForCompletion()`。
2. 并行多作业：全部先 `submit()`，再依次 `waitForCompletion()`。
3. 异步完成处理用 `addMessageCallback` 监听 `JOB_COMPLETED`/`ERROR`/`ABORTED`。
4. 回调签名固定 `(jobName, messageType, data, userData)`，userData 可传视口等上下文。
5. 环境文件用 `onCaeStartup` + `addImportCallback` 定制打印、队列、云图等默认偏好。

## 关联
- **scr-ch20**：悬臂梁示例用 `waitForCompletion` 后再开 ODB 绘图。
- **scr-ch03**：回调中打开 ODB 显示云图的命令。
- **外部概念**：事件驱动编程、回调注册/注销对称性。
