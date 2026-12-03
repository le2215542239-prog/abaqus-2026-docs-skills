# Chapter 004: Customizing the Abaqus environment / Examples

> 来源：Abaqus Configuration Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Example environment file、onJobCompletion 通知、onCaeStartup 定制、自定义浏览器、预定义队列类、自定义队列类、字符串式批队列、admin 锁定

## 核心要点
环境文件的八个官方完整示例：综合示例、作业完成通知、CAE 启动定制、非支持浏览器、预定义/自定义队列类、字符串式批队列与 admin 参数锁定。写自己的 `abaqus_v6.env` 时直接改造这些模板。

## 关键概念
- **applicationName 条件配置**：环境文件是 Python，可按 `applicationName`（`analysis`/`datacheck`/`continue`/`cae` 等）分支设置参数。
- **addImportCallback**：在 CAE 模块（如 `job`、`visualization`）加载时回调，用于延迟注册队列与可视化偏好。
- **queues 字典**：`queues['名字'] = 队列对象()` 注册队列后，`abaqus job=x queue=名字` 即可用。
- **QueueError**：自定义队列 `submit` 中拒绝非法参数时抛出（须附描述字符串）。
- **admin 锁定**：`admin=['参数',...]` 使高层级设置不被低层级 env 文件或命令行覆盖。

## 命令与 API
见示例代码；关键 API：`session.Queue(name=..., hostName=..., queueName=..., directory=...)`、`addImportCallback('job'|'visualization', func)`、`session.printOptions/psOptions/graphicsOptions/defaultOdbDisplay.contourOptions.setValues(...)`。

## 代码示例
```python
# 1) 综合示例（Windows；改 scratch 即可用于 Linux）
scratch = "c:/temp"
if applicationName in ('analysis','datacheck','continue'):
    memory = "4 gb"

def onCaeStartup():
    session.graphicsOptions.setValues(dragMode=AS_IS, displayLists=ON)
    session.printOptions.setValues(vpDecorations=OFF,
        vpBackground=OFF, rendition=COLOR,
        printCommand='lpr -S marley -P hp3')
    session.psOptions.setValues(date=OFF)
    def setJobPreferences(module, userData):
        session.Queue(name='long', hostName='server',
            queueName='large', directory='/tmp')
    addImportCallback('job', setJobPreferences)
    def setVisPreferences(module, userData):
        session.defaultOdbDisplay.contourOptions.setValues(
            renderStyle=SHADED, visibleEdges=EXTERIOR,
            contourStyle=CONTINUOUS)
    addImportCallback('visualization', setVisPreferences)

# 2) 作业完成通知（onJobCompletion，Linux）
def onJobCompletion():
    import os, re
    userName = os.environ['USER']
    msg = 'Job %s has completed' % id
    whopipe = os.popen('who', 'r'); output = whopipe.readlines(); whopipe.close()
    loggedIn = 'no'; terminal = []
    for line in output:
        columns = re.split('[ ]+', line)
        if columns[0] == userName:
            terminal.append(columns[1]); loggedIn = 'yes'
    if loggedIn == 'no':
        os.system('Mail -s "%s" %s' % (msg, userName))      # 有 .log 则 cat 进邮件
    else:
        for termNum in terminal:
            os.system('echo "%s" | write %s %s' % (msg, userName, termNum))

# 3) 自定义队列类（注意：文档旧例为 Python 2 语法，raise QueueError, "..." 按原文保留）
run_mode = BATCH
from driverQueues import *
class NiceQueue(Queue):
    def __repr__(self):
        return 'Executes analysis using Linux nice command.'
    def submit(self, options, env):
        job = options['job']
        verbose = options.get('verbose', 0)
        if options.get('after', ''):
            raise QueueError, '"after" is not a valid argument for this queue.'
        cmd = "/bin/sh -c 'nice %s python ./%s.com 1>./%s.log 2>&1 &'" \
              % (self.getDriverName(), job, job)
        return self.spawn(cmd, env, verbose)
queues['default'] = NiceQueue()
queues['hold']    = HoldQueue()

# 4) 字符串式批队列
queue_name = ["aba_short", "aba_long", "hold"]
after_prefix = "-a"
queue_prefix = "-q"
queue_cmd  = "qsub -nr -me %P %Q %A %T -x -eo -o %L %S"
aba_short  = "qsub -nr -me -q short %A %T -x -eo -o %L %S"
aba_long   = "qsub -nr -me -q long  %A %T -x -eo -o %L %S"
hold       = "printf 'Job %S not submitted\n' "

# 5) 站点级锁定
run_mode = BATCH
no_aqua  = ON
admin    = ['run_mode','no_aqua']

# 6) 非官方支持浏览器（Linux）
browser_type = CUSTOM_BROWSER
browser_path = ['/usr/local/bin/opera', '-newwindow' '%s']   # %s 替换为文档 URL
```
- **说明**：六段示例分别对应：综合 env 文件、钩子通知、OO 队列派生（NiceQueue/LSF_ResvQueue 支持 `abqtokens` 许可预留与 `mem=` 内存预留）、字符串队列、`admin` 锁定、自定义浏览器。

## 参考表
字符串队列占位符在示例中的展开（`abaqus job=qt queue=normal` → `qsub -nr -me -q normal -x -eo -o qt.log qt.com`）：

| 占位符 | 替换为 |
| --- | --- |
| `%P` / `%Q` | `queue_prefix`（如 `-q`）/ 队列名 |
| `%A` / `%T` | `after_prefix`（如 `-a`）/ `after` 时间（未给 `after` 则不输出） |
| `%L` / `%S` | `job-name.log` / `job-name.com` |

## 常见误区
- **直接照抄 Python 2 语法**：`raise QueueError, "..."` 与 `string.join` 是旧语法；Abaqus 内置 Python 版本若升级需改写（文档按原文给出）。
- **忘记 from driverQueues import \***：自定义队列类必须导入基类与预定义类。
- **queue_name 重复定义覆盖**：示例用 `try: queue_name=list(queue_name) except: queue_name=[]` 的累加写法，避免覆盖高层级文件中已定义的队列名。
- **邮件/通知命令想当然**：`Mail`/`write` 语法因系统而异，文档提醒查本机系统文档。

## 要点速记
1. 复制综合示例作模板，先改 `scratch` 与 `memory`。
2. 用 `applicationName` 分支避免对 CAE 会话误设分析参数。
3. 队列定制优先实例化预定义类（AtQueue/BatchQueue/HoldQueue/LSFQueue/NQSQueue/PBSQueue）。
4. LSF 资源预留参考 `LSF_ResvQueue`：`getNumRequiredTokens(options)` 取令牌数、`-R rusage[...]` 传资源串。
5. 站点强制策略用 `admin` 列表锁定，示例：`admin=['run_mode','no_aqua']`。

## 关联
- **ch002**：各参数（`queue_cmd`、`admin`、`onCaeStartup` 等）的完整语义。
- **ch003**：`Queue` 基类方法契约（`spawn`/`createScript`/`getDriverName`/`getNumRequiredTokens`）。
- **外部概念**：Abaqus GUI Toolkit 的 `session` 对象模型、LSF `bsub -R rusage`。
