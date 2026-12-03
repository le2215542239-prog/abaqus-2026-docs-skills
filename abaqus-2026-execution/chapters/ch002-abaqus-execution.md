# Chapter 002: Execution Procedures / Abaqus Execution

> 来源：Abaqus Execution Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Obtaining Information、Abaqus/Standard and Abaqus/Explicit Execution、Abaqus Job Execution Control、Abaqus/CAE Execution、Abaqus/Viewer Execution、Making User-Defined Executables and Subroutines、Optimization Execution、Parametric Studies、Abaqus Documentation

## 核心要点
汇总 `abaqus` 执行过程的核心命令族：分析作业（`analysis`/`datacheck`/`continue` 等）、作业控制（`suspend`/`resume`/`terminate`）、CAE/Viewer 启动、用户子程序编译（`make`）、优化（`optimization`）、参数化研究（`script`）与文档/信息查询。提交或控制任何 Abaqus 作业前先查这里。

## 关键概念
- **analysis 选项组**：`analysis | datacheck | parametercheck | continue | recover | syntaxcheck | information` 互斥，缺省为 `analysis`；`convert` 例外，可与除 `datacheck/parametercheck/syntaxcheck/information` 外的任意选项同现。
- **oldjob**：重启动/导入分析时给出前序作业名，执行过程自动查找其结果文件（如 `.fil`）作为预定义场或初始状态。
- **interactive / background / queue**：三种运行方式；`queue=` 置空表示默认队列。
- **license tokens**：`suspend` 挂起作业并归还令牌；`resume` 恢复时重新检出令牌（无令牌则排队）；`terminate` 终止且不可恢复。
- **uniquelibs**：为用户子程序生成独立共享库，运行时分析命令也需加 `uniquelibs`。
- **usub_lib_dir**：环境文件变量，指向预编译子程序库目录，使分析免去现场编译链接。

## 命令与 API

```text
abaqus {help | information={environment|local|memory|release|support|system|all}
        | job=job-name | whereami}

abaqus {analysis|datacheck|parametercheck|continue|convert={select|odb|state|all}
        |recover|syntaxcheck|information={...}}
       job=job-name [input=input-file] [user={source-file|object-file}]
       [oldjob=oldjob-name] [fil={append|new}]
       [cpus=N] [parallel={domain|loop}] [domains=N]
       [threads_per_mpi_process=N] [standard_parallel={all|solver}]
       [gpus=N] [memory=memory-size] [interactive|background|queue=queue-name]
       [double={explicit|both|off|constraint}] [scratch=dir]
       [output_precision={single|full}] [resultsformat={odb|sim|both}]
       [globalmodel={results file|ODB file|SIM file}]
       [port=…] [host=…] [csedirector=host:port] [timeout=秒]
       [unconnected_regions={yes|no}] [license_type={token|credit}] …

abaqus {suspend | resume | terminate} {job=job-name host=hostname port=port-number}

abaqus cae [database=db] [replay=f] [recover=jnl] [startup=f] [script=f]
       [noGUI[=f]] [noenvstartup] [noSavedOptions] [noSavedGuiPrefs]
       [noStartupDialog] [custom=f] [guiTester[=f]] [guiRecord|guiNoRecord]

abaqus make {job=job-name | library=source-file} [user={source|object}]
       [directory=library-dir] [object_type={fortran|c|cpp}] [uniquelibs]

abaqus optimization task=parameter-file job=results-folder [cpus=N] [gpus=N]
       [memory=size] [interactive] [globalmodel=…] [scratch=dir]

abaqus script [=script-file] [startup=file] [noenvstartup]

abaqus doc          # 打开 HTML 文档（Windows 用默认浏览器；Linux 搜 Firefox）
```

## 代码示例
```text
# 后台运行热分析 c8 并把环境设置写入 log
abaqus analysis job=c8 information=environment background
# c10 用 c8 的结果文件作预定义温度场，提交到 long 队列
abaqus analysis job=c10 queue=long
# 以 c10 最终结果重启动为蠕变分析 c11（默认队列）
abaqus analysis job=c11 oldjob=c10 queue=
# 分阶段执行：数据检查交互跑，CPU 密集的分析阶段批处理跑
abaqus datacheck job=beam interactive
abaqus continue  job=beam queue=
abaqus convert=all job=beam interactive
# 无 GUI 运行脚本并传参（-- 之后的参数进 sys.argv）
abaqus cae noGUI=checkPartValidity.py -- test.cae Model-1 Part-1
# 编译用户后处理程序并运行
abaqus make job=pprocess
abaqus pprocess
# 拓扑优化
abaqus optimization task=WeightReduction job=WeightReductionResults
```
- **说明**：覆盖分析提交、重启动/导入、分阶段执行、noGUI 脚本传参与用户程序编译的典型用法。

## 参考表
作业控制命令行为对比：

| 命令 | 行为 | 许可证令牌 | 可否恢复 |
| --- | --- | --- | --- |
| `abaqus suspend` | 停止执行 | 归还令牌池 | 可（`resume`） |
| `abaqus resume` | 恢复被挂起作业 | 重新检出（不足则排队） | — |
| `abaqus terminate` | 停止分析可执行程序 | 归还 | 不可 |

注：这三个命令可远程执行，不要求在运行分析的机器上发出（用 `host=`、`port=` 指定）。

## 常见误区
- **文件名（含路径）超过 256 字符**：Abaqus 对命令行引用的文件强制 256 字符上限，超长会报错。
- **直接运行 make 生成的后处理可执行程序**：必须用 `abaqus job-name` 方式运行，否则缺少指向 Abaqus 工具库的环境变量。
- **`--` 传参后脚本取错参数**：`--` 之后参数位于 `sys.argv` 末尾，文档示例用 `sys.argv[-1]` 等倒序索引（示例为 Python 2 语法，按原文保留）。
- **replay 文件写控制流语句**：`replay` 不支持含控制流的脚本，需要逻辑时用 `script`/`startup`。
- **以为 terminate 后可 resume**：终止的作业不可恢复，需重启动应使用重启动机制。

## 要点速记
1. 提交分析用 `abaqus job=xxx`；调试期先 `datacheck`/`parametercheck`，再 `continue`。
2. 用 `oldjob=` 链接重启动或 Standard↔Explicit 导入分析。
3. 用 `suspend/resume/terminate` 远程控制运行中的作业，注意令牌释放语义。
4. 用 `abaqus cae noGUI=script.py -- args` 做无界面批处理与自动化。
5. 用 `abaqus make` 编译子程序/后处理程序，并用环境文件 `compile_fortran`、`link_exe` 等定制编译命令。
6. 用 `abaqus script=xxx.psf` 跑参数化研究；脚本引用的输入文件须与脚本同目录。
7. 并行资源用 `cpus/gpus/memory/parallel/domains` 在命令行或环境文件中设置。

## 关联
- **ch001**：命令语法约定（互斥、缩写、`-option value` 写法）。
- **ch003**：`port/host/csedirector/timeout` 选项服务于协同仿真。
- **ch007**：`cpus/parallel/domains/gpus` 等并行选项的细节。
- **外部概念**：环境文件参数（Abaqus Configuration Guide）、`aStudy.execute()` 的 `execOptions`。
