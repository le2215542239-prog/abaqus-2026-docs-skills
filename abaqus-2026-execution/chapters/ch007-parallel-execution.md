# Chapter 007: Parallel Execution

> 来源：Abaqus Execution Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Parallel Execution、Parallel Execution in Abaqus/Standard、Parallel Execution in Abaqus/Explicit、File Extension Definitions、Fortran Unit Numbers

## 核心要点
讲解 Abaqus 三种并行实现（threads / MPI / hybrid）、Standard 与 Explicit 各自的并行能力与限制、稳态动力学的频率分割技术，以及作业文件扩展名与 Fortran 单元号速查。配置并行作业或排查并行文件时查本章。

## 关键概念
- **三种并行模式**：threads（共享内存，同进程多线程）、message passing（多进程 MPI 通信，需安装 MPI 组件）、hybrid（进程间 MPI + 进程内线程）。
- **domain-level parallelization**（Explicit 默认且最高效）：模型按拓扑域切分，各域独立计算、增量间交换边界信息；**loop-level** 仅并行单元/节点/接触对底层循环，仅在域级不可用时用。
- **dynamic load balancing**：Explicit 过分解（over-decomposition）后周期性重分配域；推荐域数为处理器数的 2–4 倍，适合气囊、耦合 Eulerian-Lagrangian 等负载时变问题。
- **pure thread-based direct sparse solver**：Standard 默认的线程稀疏求解器；遇 adjoint 瞬态灵敏度、GPGPU 加速、MPI 并行或内存放不下时自动回退 hybrid direct sparse solver。
- **频率分割（ssd_split/ssd_partition）**：稳态动力学把频率点切成多个分区独立并行跑，无需改输入文件；限单步分析，多步场景用 restart 实现；结果用 `abaqus odbcombine frequencyrange=` 合并（仅 `resultsformat=odb`）。
- **domain_n**：Explicit 为每个并行域生成的单元/节点集，可在 CAE 中查看。

## 命令与 API

```text
abaqus job=j cpus=N [threads_per_mpi_process=m]     # cpus 须能被 m 整除
   [parallel={domain|loop}] [domains=D]
   [dynamic_load_balancing={on|off}]
   [standard_parallel={all|solver}]
   [gpus=G]                                          # GPGPU 总数（跨主机）
   [ssd_split=分区总数 ssd_partition=当前分区号]
# 环境文件：mp_host_list=[['host1',n1],['host2',n2],...]
```

- Standard 可并行的功能：analysis input preprocessing（仅 MPI，纯 datacheck 不并行）、direct sparse solver、iterative solver、eigensolvers、element operations。
- GPGPU 加速可用于 Standard 的 direct solver、AMS eigensolver、modal frequency response solver；direct-solution SSD 推荐每 MPI 域 1 块 GPGPU。
- `threads_per_mpi_process` 应取每 NUMA 节点的核数（每 NUMA 一个 MPI rank），集群批提交 ppn 设为每节点全部核数。

## 代码示例
```text
# 混合并行：32 核，每 MPI 进程 8 线程 → 4 个 MPI rank
abaqus job=impact cpus=32 threads_per_mpi_process=8
# Explicit 域并行 + 动态负载平衡（域数取 CPU 的 2–4 倍）
abaqus job=airbag cpus=16 parallel=domain domains=48 dynamic_load_balancing=on
# 稳态动力学 100 频率分 3 区（33/33/34）独立跑后合并
abaqus job=job1 ssd_split=3 ssd_partition=1 cpus=80 ...
abaqus odbcombine job=job1 frequencyrange=job1.odb job2.odb job3.odb
```
- **说明**：覆盖单机 hybrid、Explicit 域并行与 SSD 频率分割三种典型并行提交方式（SSD 示例命令在提取文本中残缺，参数用法依据正文描述）。

## 参考表
关键文件扩展名（重启动必需项加粗）：

| 扩展名 | 用途 |
| --- | --- |
| `.inp` | 分析输入文件 |
| `.dat` | 打印输出（Explicit 不写分析结果到此） |
| `.sta` | 状态文件，增量摘要；并行域数列于此 |
| `.msg` / `.log` | 消息文件 / 执行过程日志 |
| **`.res`** | 重启动文件 |
| **`.stt` / `.mdl`** | 状态文件 / 模型文件（重启必需；并行时附进程标识） |
| **`.abq` / `.pac` / `.sel`** | Explicit 状态/打包/选择结果文件（重启必需） |
| **`.odb`** | 输出数据库（重启必需；写时生成 `.lck` 锁文件） |
| `.fil` / `.fin` | 结果文件 / ascfil 转换后的文件（ASCII 或二进制） |
| `.prt` | part/assembly 信息（restart、import、顺序耦合、子模型等必需） |
| `.sim` | SIM 模型结果文件（`resultsformat=sim/both`）；也存线性动力学模态数据 |
| `.psf` / `.var` / `.par` / `.pes` / `.pmg` | 参数化研究脚本与派生文件 |
| `.sup` | 子结构文件（Standard） |
| `.023` | 进程间通信文件 |
| `.cid` | 许可证恢复/挂起信息 |
| `.bsp` | 网格化梁截面属性文本 |

Fortran 单元号（Explicit 侧，提取文本仅含 Explicit 部分）：6=.log、12/13=.res（新/旧）、15=.dat/.pre、23=.023、60=.pac、61=.abq、63=.sel、64=.msg、65=.odb、67/68=import 旧 .pac/.abq；域并行时 CPU#1 起每 CPU 增 10（70/71/73、80/81/83…）。

## 常见误区
- **线程安全疏忽**：hybrid 执行下用户子程序（及其调用的子程序）必须 thread safe——禁用 common blocks、data 语句、save 语句；分布式运行中可用原生 MPI 调用（Fortran/C++）在同步点跨 rank 交换信息。
- **期望跨核数结果逐位一致**：Standard 结果随处理器数、Explicit 结果随域数可能有有限精度差异；屈曲/失稳类敏感系统要保证多次运行用相同处理器数（Standard）或相同域数（Explicit）。
- **loop-level 滥用**：loop-level 超过约 4 核扩展性差、多域反而降性能、Windows 不支持；仅域级不可用时才选（如 extreme value output、steady-state detection 与域级不兼容——含这些特性会直接报错）。
- **不可跨域特性**：接触对不能跨域（kinematic 接触要求相关节点同域且不共享）； kinematic constraints 节点（shell-to-solid 除外）限单域；ALE 域内有 tracer particles 时相邻 ALE 域间共享节点会被设为非自适应，结果可能与串行明显不同——必要时 `domains=1` 改 loop-level。
- **重启动并行方式错配**：域级打包的 Explicit 分析不能用 loop-level 重启动（反之亦然）；域级重启动要求处理器数能整除原域数；异常终止后须先 `convert` 合并 state/selected results 文件。
- **mode-based SSD 用 MPI**：mode-based 不能 MPI 并行，仅单节点线程模式 + GPGPU；subspace-based 也只有线程并行；direct-solution SSD 才推荐集群 hybrid + GPGPU。
- **AMS 特征求解用 MPI**：AMS eigensolver 不支持 MPI 并行（可用 GPGPU）；Lanczos/subspace 的 MPI 运行后，后续模态分析只能以线程并行重启动。

## 要点速记
1. 默认选域级并行；只有域级报错（extreme value output、steady-state detection 等）才退到 loop-level。
2. 用 `cpus` + `threads_per_mpi_process` 表达拓扑：每 NUMA 节点一个 MPI rank。
3. 负载随时间/空间变化时开 `dynamic_load_balancing=on`，域数设 CPU 的 2–4 倍。
4. 大频率扫描用 `ssd_split/ssd_partition` 分区并行，再用 `odbcombine frequencyrange=` 合并。
5. 需要逐位可重复的结果时，固定处理器数（Standard）或域数（Explicit）。
6. 查 `.sta` 确认实际域数；查 `.lck` 判断 ODB 是否被占用。

## 关联
- **ch002**：`cpus/parallel/domains/gpus/threads_per_mpi_process/convert` 命令行选项。
- **ch004**：`odbcombine` 合并频率分区结果；`sysVerify` 含 MPI 验证。
- **ch006**：`mp_host_list`、`standard_parallel`、`double_precision` 等环境参数。
- **外部概念**：MPI、NUMA 架构、RCB（recursive coordinate bisection）与 graph partitioning 域分解算法。

## 提取文本缺口说明
动态负载平衡不支持的功能清单、SSD 三种类型的枚举列表、频率分割示例的完整命令行、以及 Abaqus/Standard 的 Fortran 单元号表在分配行号区间内缺失（提取文本只保留 Explicit 部分），本章相应位置未硬编。
