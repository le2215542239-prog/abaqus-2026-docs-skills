# Chapter 002: Customizing the Abaqus environment / Using the Abaqus environment files

> 来源：Abaqus Configuration Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Environment file syntax、Memory and disk management、Parallelization、Job customization、System customization、Executable、License management、batch queue 参数、Job variables

## 核心要点
环境文件（`abaqus_v6.env`）参数的完整速查：语法规则、内存/磁盘、并行、作业定制、系统定制、可执行文件前缀、许可证管理与执行钩子函数（`onJobStartup`/`onJobCompletion` 等）及其可用 job 变量。改任何 Abaqus 运行行为前先查本章参数。

## 关键概念
- **参数层级与锁定**：安装目录 > 家目录 > 当前目录（高优先级锁定低优先级）；`admin=[参数列表]` 可禁止低层级文件修改指定参数。
- **钩子函数**：`onJobStartup`（作业前）、`onJobCompletion`（作业后，执行顺序：当前目录→家目录→安装目录）、`onCaeStartup`、`onCaeGraphicsStartup`、`onDesignStartup`。
- **job 变量**（钩子函数内可用）：`id`、`savedir`、`scrdir`、`analysisType`（`EXPLICIT`/`STANDARD`）；MPI 作业另有 `host_list`、`local_host`、`rsh_command`、`file_system`、`cpus`；函数外还有 `abaqus_version`、`applicationName`。
- **placemarker**：`queue_cmd`/`compile_*`/`link_*` 中的 `%J`（job 名）、`%S`（.com 脚本）、`%L`（.log）、`%Q`（队列名）、`%F`/`%U`/`%B` 等，由执行过程替换，用户不可改其值。

## 命令与 API（参数语法）
```python
parameter=value            # 参数区分大小写，必须有值
parameter="string"         # 字符串加单/双引号；三引号 """ 可跨行
parameter=[v1, v2]         # 列表用方括号
parameter=(v1,)            # 元组用圆括号，单元素须带逗号
# 注释；引号内 # 不是注释；同类引号嵌套用 \ 转义
```

## 代码示例
```python
# 并行与内存
mp_host_list=[['maple',1],['pine',1],['oak',2]]
mp_file_system=(DETECT, DETECT)        # (提交目录, scratch目录) 的文件系统类型
memory="80 %"                           # 也可用 "2048 mb" / "2 gb"
scratch="/tmp"
threads_per_mpi_process=8               # 每 MPI 进程线程数，Explicit 默认 1（纯 MPI）

# 编译/链接定制（一般不改；win86_64.env 有免 Fortran 编译器的注释方案）
compile_fortran="ifort /c %F ..."
link_sl=("link", "%F", "%U", "%B")

# 许可证
abaquslm_license_file="27000@rose"      # 双服务器 Windows 用 ; 、Linux 用 : 、三冗余用 ,
license_server_type=DSLS                # FLEXNET | DSLS(默认)
license_model=AUTOMATIC                 # AUTOMATIC | LEGACY | SIMUNIT
license_type=TOKEN                      # TOKEN(默认) | CREDIT（仅 SIMUNIT 模型下有效）

# 站点封锁未授权模块（配合 admin）
no_explicit=ON
admin=[no_explicit, memory]
```
- **说明**：给出环境文件高频配置片段；`%` 占位符示例见 `queue_cmd`/`compile_*` 定义。

## 参考表
内存/磁盘与并行关键参数：

| 参数 | 含义 / 默认 |
| --- | --- |
| `memory` | Standard 预处理+分析内存上限（mb/gb/%），默认物理内存 80% |
| `abq_ker_memory` | CAE/Viewer 内核内存上限（MB），最小 256；超限报 memory allocation failure |
| `scratch` | scratch 目录全路径（Linux `$TMPDIR`→/tmp；Windows `%TEMP`→\TEMP） |
| `nodb_cache_limit` | 网络 ODB 本地缓存上限（MB），最小 500 |
| `usub_lib_dir` | 预编译子程序库目录（`standardU`/`explicitU`/`explicitU-D`） |
| `cpus` / `max_cpus` | 用/限处理器数；`max_cpus` 不设=系统可用数 |
| `parallel` / `domains` | Explicit `DOMAIN`(默认)/`LOOP`；域数（`parallel=DOMAIN` 时 cpus 须整除 domains） |
| `standard_parallel` | `ALL`(默认)/`SOLVER` |
| `direct_solver` | `DMP`（hybrid 稀疏求解器）/`SMP`（纯线程，默认） |
| `order_parallel` | 直接求解器排序并行，默认 `ON` |
| `gpus` | Standard GPGPU 加速的 GPU 总数 |
| `mp_mpi_implementation` | MPI 实现：`{DEFAULTMPI:IMPI, STANDARD:PMPI}`（Linux 默认）；常量 `PMPI/IMPI/NATIVE` |
| `mp_mpirun_options` / `mp_mpirun_path` | MPI 启动器选项/路径（字典按 PMPI/IMPI/NATIVE 键） |
| `mp_num_parallel_ftps` | 并行文件暂存并发数（scratch, 工作目录），设 1 禁用 |
| `mp_rsh_command` | 远程 shell 命令，如 `'ssh -n -l %U %H %C'`；用 ssh 时自动以 scp 拷文件 |

作业/输出定制：`auto_calculate`（`ANALYSIS`默认/`ON`/`OFF`）、`odb_output_by_default`（默认 ON）、`printed_output`（ON 等效 `*PREPRINT, CONTACT=YES, ECHO=YES, HISTORY=YES, MODEL=YES`）、`split_dat`（ON 时输入处理输出到 `.pre`）、`max_history_requests`（默认 10000；S 张量 C3D10M 一个变量=6 分量×4 积分点=24 请求）、`cae_error_limit`(50)/`cae_warning_limit`(200)、`double_precision`（`EXPLICIT/BOTH/CONSTRAINT/OFF`，默认 OFF）、`unconnected_regions`（datacheck 建 `MESH COMPONENT N` 集）、`run_mode`（`INTERACTIVE/BACKGROUND/BATCH`，默认 BACKGROUND）、`cae_no_parts_input_file`、`verbose`（`ON/OFF/1/2/3`：1 命令+性能、2 许可事务、3 OS 环境）。

许可证：`cae_timeout`（闲置归还令牌分钟数，默认 60）、`lmhanglimit`（排队上限分钟，默认 0=无限）、`lmqueuesleep`（查队列间隔秒，默认 30 最小）、`lmsvrdownlimit`（服务器不可达重试分钟，默认 0=无限）、`lminteractivequeuing`（交互排队，默认 OFF）、`lmlicensequeuing`（批/noGUI 排队，默认 ON）、`lmlog`（用量写 debug log，默认 ON）、`lmproject`、`computer_location`、`academic`（`TEACHING`/`RESEARCH`）、`dsls_license_config`（DSLicSrv.txt 路径）。

可执行前缀：`exe_prefix` 及覆盖项 `explicit_prefix`/`explicit_dp_prefix`/`package_prefix`/`pre_prefix`/`standard_prefix`。文档：`browser_type`（`FIREFOX`/`CUSTOM_BROWSER`）、`browser_path`（列表时须含 `%s` 占位 URL）、`doc_root`、`doc_lang`。

## 常见误区
- **旧版本 env 文件直接合并**：官方明确旧版 `abaqus_v6.env` 设置可能与新版本不兼容，升级后要逐条核对。
- **run_mode=BATCH 却没定义队列**：文档注明未定义批队列时不要设 `run_mode=BATCH`。
- **mp_file_system 元组顺序颠倒**：第一项是提交目录、第二项是 scratch 目录；LOCAL 会触发文件拷贝且要求所有主机能建同样目录结构。
- **历史输出请求爆炸**：向量/张量按"分量×积分点"计请求数，超 `max_history_requests` 直接出问题；大量历史数据应改写 field output 到 ODB 再提取。
- **queue_cmd 占位符拼错**：`%%` 才是字面 `%`；`%S`→`job-name.com`、`%L`→`job-name.log`、`%T`/`%A` 仅在 `after` 选项时替换。
- **忽略 verbose 调试**：作业提交异常先设 `verbose=3` 看 OS 环境与许可事务。

## 要点速记
1. 排错第一招：`abaqus information=environment` + `verbose=2/3`。
2. 用 `admin=[...]` 在站点级锁定关键参数，防止用户层覆盖。
3. 并行集群配置核心四元组：`mp_host_list`、`mp_file_system`、`mp_rsh_command`、`mp_mpi_implementation`。
4. 用 `onJobStartup`/`onJobCompletion` 钩子 + job 变量做提交前后自动化（通知、清理、记账）。
5. 子程序库用 `usub_lib_dir` + `abaqus make` 预编译，免每次链接。
6. 许可证排队行为按会话类型分别调：`lminteractivequeuing`（交互）vs `lmlicensequeuing`（批/noGUI）。

## 关联
- **ch003**：`queue_name`/`queue_cmd` 对应的面向对象批队列类定义。
- **ch004**：环境文件示例（含 admin 锁定、钩子函数、自定义队列）。
- **外部概念**：FLEXnet、DSLS（DSLicSrv.txt）、SimUnit token/credit 许可模型。
