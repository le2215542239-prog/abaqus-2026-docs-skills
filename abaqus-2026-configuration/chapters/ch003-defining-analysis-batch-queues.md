# Chapter 003: Customizing the Abaqus environment / Defining analysis batch queues

> 来源：Abaqus Configuration Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Queue class、Predefined derived classes

## 核心要点
面向对象批队列机制：基类 `Queue` 的方法契约与六个预定义派生类（AtQueue/BatchQueue/HoldQueue/LSFQueue/NQSQueue/PBSQueue）。要把 Abaqus 作业接入站点调度系统或自定义提交行为时查本章。

## 关键概念
- **Queue 基类**：分析批队列的抽象基类；派生类实例化并插入 analysis queues 字典后，即可在 `abaqus` 命令行用 `queue=` 选用。
- **job-name.com**：`createScript` 生成的 Python 分析脚本，是队列真正提交/执行的对象。
- **submit**：必须由派生类实现的抽象方法；返回整数退出码（0 成功，非 0 失败）。
- **立即返回要求**：若队列从 Abaqus/CAE 提交，`spawn` 执行的命令必须立即返回状态（如 `qsub`、`bsub`、`at`、`batch`），否则 CAE 无法监控作业进度。
- **异常**：`FileCreationError`（.com 无法写入）、`SpawnError`（命令无法执行）、`QueueError`（如 AtQueue 缺 `after`）。

## 命令与 API
Queue 基类方法：

| 方法 | 契约 |
| --- | --- |
| `__repr__()` | 返回类名字符串；`abaqus information=environment` 打印队列描述时用；派生类应重写 |
| `createScript(options)` | 在当前目录生成 `job-name.com`；`submit` 之前由执行过程调用；失败抛 `FileCreationError` |
| `getDriverName()` | 返回调用 Abaqus 执行过程的命令名 |
| `getPython()` | 返回 Abaqus Python 解释器绝对路径 |
| `getNumRequiredTokens(options)` | 返回分析所需许可证令牌数（整数） |
| `spawn(cmd, env, verbose=OFF)` | 新进程执行命令并等待完成，返回退出码；无法执行抛 `SpawnError` |
| `submit(options, env)` | 抽象方法，派生类必须实现；多数派生类内部调 `spawn` 并返回其退出码 |

## 代码示例
```python
# 派生类的典型 submit 结构（概念示意，基于文档描述）
def submit(self, options, env):
    cmd = "qsub %s" % scriptName      # 立即返回的调度命令
    return self.spawn(cmd, env)       # 返回退出码：0 成功
```
- **说明**：`submit` 的通用实现模式——组织调度命令、经 `spawn` 执行、透传退出状态。

## 参考表
预定义派生类：

| 类 | 行为 |
| --- | --- |
| `AtQueue` | 用 Linux `at` 在 `after` 指定时刻运行 .com；缺 `after` 抛 `QueueError` |
| `BatchQueue` | 用 Linux `batch` 命令运行 .com |
| `HoldQueue` | 只生成 `job-name.com` 后退出，不提交（打印提示并返回 0）；用于人工检查脚本 |
| `LSFQueue` | `bsub` 提交到 LSF；构造参数 `name` 可选（缺省默认队列） |
| `NQSQueue` | `qsub` 提交到 NQS；构造参数 `name` 可选 |
| `PBSQueue` | 生成 `job-name.pbs` 并 `qsub job-name.pbs`；.inp 与 .com 拷到执行主机，完成后输出拷回提交主机；构造参数 `name` 可选 |

## 常见误区
- **submit 里用阻塞式命令**：从 CAE 提交时命令必须立即返回，否则 CAE 作业监控失效。
- **忘实现 submit**：它是抽象方法，不实现无法实例化使用。
- **以为 HoldQueue 会运行作业**：它只生成脚本不提交，返回 0 只是表示"成功生成"。

## 要点速记
1. 自定义调度系统：继承 `Queue`，重写 `__repr__` 与 `submit`（内部用 `spawn`）。
2. 调试队列先 `abaqus information=environment` 确认队列描述已注册。
3. 用 `HoldQueue` 生成 `.com` 脚本人工核对后再手动提交。
4. 匹配现有调度器直接实例化 LSFQueue/NQSQueue/PBSQueue，避免重复造轮子。

## 关联
- **ch002**：`queue_cmd`/`queue_name` 字符串式队列参数（与面向对象方式并行存在）。
- **ch004**：预定义派生类与自定义队列类的完整环境文件示例。
- **外部概念**：LSF/PBS/NQS 调度系统、Linux `at`/`batch`。
