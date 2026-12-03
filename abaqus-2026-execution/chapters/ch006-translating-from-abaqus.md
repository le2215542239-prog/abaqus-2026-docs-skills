# Chapter 006: Execution Procedures / Translating Abaqus Files to Nastran Bulk Data Files

> 来源：Abaqus Execution Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：tonastran、matrixtonastran（sim2dmig）、odbtonastran（toOutput2）、adams、tosimpack、toexcite、Environment File Settings、Managing Memory and Disk Resources

## 核心要点
覆盖 Abaqus→外部的翻译器（Nastran 输入/矩阵/Output2、Adams MNF、Simpack FBI、EXCITE）以及两个基础主题：环境文件（`abaqus_v6.env`）的设置层级/语法/常用参数，和内存/磁盘资源管理（`memory`/`scratch`）。写环境文件或调大作业资源时查本章。

## 关键概念
- **环境设置层级**：host 级（安装目录 `install_dir/os/SMA/site/` 下 `custom_v6.env` 或 `abaqus_v6.env`）→ user 级（家目录 `abaqus_v6.env`）→ job 级（当前目录 `abaqus_v6.env`）；同名设置后者覆盖前者，命令行又覆盖环境文件。Windows 下家目录由 `HOME` 或 `HOMEDRIVE`+`HOMEPATH` 定位。
- **环境文件语法**：Python 语法 `parameter=value`；`#` 注释；字符串加引号；三引号可跨行；列表用 `()` 或 `[]`（单元素元组须带逗号）。
- **scratch 数据两类**：performance-critical（必须驻留内存）与 generic（可内存可磁盘）；Abaqus/Explicit 分析阶段不写磁盘 scratch。
- **MEMORY ESTIMATE**：datacheck 后 `.dat` 文件中的表，含 "MINIMUM MEMORY REQUIRED"（临界 scratch 全驻内存的下限）与 "MEMORY TO MINIMIZE I/O"（全部 scratch 驻内存的值）。
- **FLEXIBLE BODY**：子结构生成必须加 `*FLEXIBLE BODY, TYPE=ADAMS|SIMPACK|EXCITE` 才能被对应翻译器消费。

## 命令与 API

```text
abaqus tonastran job=名 [input=文件] [sim2dmig] [complex={YES|NO}]
abaqus adams    job=名 [substructure_sim=文件]
       [length=单位] [mass=单位] [time=单位] [force=单位]
       [adams_mnf_block_16={I|Q}]
abaqus tosimpack  job=名 [length/mass/time=单位]   # 读 .sim 生成 FBI 文件（恒为 SI 单位）
abaqus toexcite   job=名                            # 读 .sim 生成 EXCITE 二进制文件
abaqus information=environment                      # 诊断环境设置
```

## 代码示例
```text
# 子结构生成（输入文件内），供 Adams/Simpack/EXCITE 翻译
*SUBSTRUCTURE GENERATE, MASS MATRIX=YES, RECOVERY MATRIX=YES,
    VISCOUS DAMPING MATRIX=YES, STRUCTURAL DAMPING MATRIX=YES
*FLEXIBLE BODY, TYPE=SIMPACK
*ELEMENT RECOVERY MATRIX, POSITION=AVERAGED AT NODES
S,
# 非 SI 单位模型运行 Adams 翻译时显式声明单位
abaqus adams job=body substructure_sim=body_Z01.sim length=mm mass=mgg time=s force=n
```
```python
# 环境文件片段：向并行计算节点导出环境变量（须本地 abaqus_v6.env）
import os
os.environ['MYVAR_1']='value1'
os.environ['MYVAR_2']='value2'
mp_environment_export +=('MYVAR_1', 'MYVAR_2')
```
- **说明**：展示柔性体子结构生成 keyword 组合与 `mp_environment_export` 用法；批队列默认只把提交时的环境变量传到首节点。

## 参考表
常用环境文件参数（命令行默认类）：

| 参数 | 含义 / 默认 |
| --- | --- |
| `cpus` | 并行处理器数；默认 1（协同仿真默认 2） |
| `parallel` | Explicit 并行方式 `DOMAIN`/`LOOP`，默认 `DOMAIN` |
| `domains` | Explicit 域数；`parallel=domain` 时 cpus 须被其整除 |
| `standard_parallel` | `ALL`（单元操作+求解器并行，默认）或 `SOLVER` |
| `gpus` | Standard GPGPU 加速的 GPU 总数（跨主机），默认不启用 |
| `double_precision` | Explicit 精度：`EXPLICIT/BOTH/CONSTRAINT/OFF`，默认 `OFF` |
| `run_mode` | 默认运行方式；analysis/sysVerify 为 `background`，viewer 为 `interactive` |
| `scratch` | scratch 目录（须已存在且可写），Linux 默认 `$TMPDIR` 或 `/tmp` |
| `memory` | 内存上限：`"2048 mb"`/`"2 gb"`/`"25 %"`，默认物理内存 80%；1 mb=1,048,576 字节 |
| `mp_host_list` | 并行主机及核数，如 `[['maple',1],['pine',1],['oak',2]]` |
| `ask_delete` | 同名旧作业文件删除前是否询问，默认 `ON` |
| `auto_calculate` | ODB 后处理时机：`ANALYSIS`（默认）/`ON`/`OFF` |
| `odb_output_by_default` | 是否自动产生 ODB 输出，默认 `ON` |
| `output_warnings_level` | 输出请求校验警告级别：`ALL/OFF/DEFAULT`（默认 `DEFAULT`，抑制常见警告） |
| `unconnected_regions` | datacheck 时为不连通区域建 `MESH COMPONENT N` 集合，默认 `OFF` |
| `order_parallel` | 直接稀疏求解器排序是否并行，默认 `ON` |
| `cosimulation_port` / `cosimulation_timeout` / `portpool` | 协同仿真端口（48000）/ 超时（3600 s）/ 端口池 |
| `cpus_weight_std` / `cpus_weight_xpl` | 协同仿真 CPU 按产品分配权重 |
| `adams_length_units` 等 | Adams 翻译器单位默认（length/mass/time/force） |

典型 datacheck 内存参考值：25 万 DOF≈250 mb；100 万≈750 mb；250 万≈1200 mb；500 万≈2000 mb。

## 常见误区
- **把 scratch 目录指向慢速盘**：scratch 数据访问频繁，scratch 盘 I/O 速度直接决定分析性能；且 `scratch` 目录必须预先存在（Abaqus 不自动创建）。
- **memory 设得低于 MINIMUM MEMORY REQUIRED**：只会得到警告且作业大概率跑不完；应先用 datacheck 拿估计再设值。memory 可在 datacheck 后续跑（continue）时改，无需重跑输入处理。
- **混用虚拟内存当物理内存**：指南均以物理内存为基准；用 swap 会有显著 I/O 惩罚。
- **排大队列不核算内存**：共享内存机器上建议 `memory` 设为队列限额的约 90%；多用户机器按"物理内存 ÷ 并发作业数"或按 CPU 比例分配并互相协调。
- **Adams 翻译丢负特征值模态**：预应力子结构可能产生负特征值，默认被删除并重正交化；需保留时设环境变量 `MDI_MNFWRITE_OPTIONS=negative_roots_OK`（Linux 用 `setenv`）。
- **非 SI 单位模型忘配单位**：Adams/Simpack 翻译须用 `length/mass/time/force` 选项或 `adams_*_units` 环境变量（英制质量单位为 `slinch`）；Simpack FBI 恒为 SI，也可用输入文件 `*UNIT SYSTEM`。
- **odbtonastran 期待任意分析结果**：toOutput2 只支持 STATIC 和 FREQUENCY 过程，且只翻译 spring 与三维连续体/壳/膜/梁/杆单元的结果；需在输入文件用 `*OUTPUT, FIELD` + `*NODE OUTPUT`（U, RF, CF）+ `*ELEMENT OUTPUT`（S, E, SF, NFORC）保证数据存在；壳中面应力应变取底/顶表面均值。

## 要点速记
1. 排错环境设置先跑 `abaqus information=environment` 打印当前生效值。
2. 大作业先 `datacheck`，按 `.dat` 中 MEMORY ESTIMATE 定 `memory`。
3. 环境文件按 host→user→job 三层组织，命令行参数永远优先。
4. 子结构导出 Adams/Simpack/EXCITE：生成步必须写质量+刚度矩阵并配 `*FLEXIBLE BODY, TYPE=…`。
5. SIM 矩阵回 Nastran 用 `abaqus tonastran sim2dmig`（生成 .bdf 的 DMIG 系数，`complex` 控制复数输出）。
6. Explicit 不用管磁盘 scratch；Standard 要给 `scratch` 配高速盘。

## 关联
- **ch002**：命令行 `memory/scratch/cpus` 选项与环境文件参数一一对应。
- **ch005**：反向翻译（Nastran→Abaqus）；子结构生成与 `substructurerecover` 工作流。
- **ch007**：`parallel/domains/standard_parallel/gpus` 的并行机制细节。
- **外部概念**：MSC.Adams MNF、Simpack FBI、EXCITE CON6/SMOT 柔性体、Nastran Output2。
