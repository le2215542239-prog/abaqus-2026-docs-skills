# Chapter 004: Execution Procedures / Abaqus Utilities

> 来源：Abaqus Execution Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Hardware System Verification、Python Execution、Licensing、findkeyword、fetch、redistadb、upgrade、sim_version、odbtosim、odbreport、restartjoin、substructurecombine、substructurerecover、odbcombine、networkDBConnector、emloads、mtxasm、encrypt、ascfil、append

## 核心要点
汇总 `abaqus` 全部辅助工具命令：信息/示例查询、ODB 报告与合并、重启动文件瘦身、子结构恢复、加解密、格式转换、许可与硬件验证。做后处理自动化、结果文件管理或数据保护时查本章。

## 关键概念
- **findkeyword / fetch**：先查后取——`findkeyword` 在示例/验证/基准问题库中按 keyword 检索输入文件，`fetch` 把文件从压缩归档解出（支持通配符，Linux 下特殊字符需加引号）。
- **ODB 容器结构**：model data（mesh、sets 单一容器）+ results data（steps→frames→fieldOutputs、historyRegions→historyOutputs 聚合容器）；`odbreport` 的选项一一对应容器。
- **primary output database**：`odbcombine` 先全量（经滤）拷贝主 ODB，再从其余 ODB 中只拷匹配 step/frame 的数据。
- **restartjoin vs odbcombine**：同一分析重启动前后的 ODB 用 `restartjoin`；不同结果的 ODB 用 `odbcombine`（子结构 ODB 合并也推荐后者）。
- **include_only 加密**：加密文件只能被 `*INCLUDE` 引用、不可解密；加密文件中不能用参数化输入，且 Abaqus 不能直接运行加密的 .inp。

## 命令与 API

```text
abaqus sysVerify [cpus=N] [interactive|background|queue=q]
abaqus python [python_file_name] [sim=SIM文件] [log=日志文件]
abaqus licensing [lmstat|lmdiag|lmpath|lmtools|dslsstat|reporttool]
abaqus findkeyword [job=name] [maximum=N] 后接 keyword 数据行
abaqus fetch job=文件名 [input=input-file]
abaqus redistadb oldjob=name input=文件 [step=N] [increment=N]
                [outdir=目录] [copyfiles=yes] [list=yes]
abaqus upgrade job=name odb=旧odb文件
abaqus sim_version {convert=旧sim [out=新sim] [level=级别] | query=sim | -current}
abaqus odbtosim ...（ODB→SIM 转换）
abaqus odbreport job=name [odb=file] [mode={TEXT|HTML|CSV}] [all]
       [mesh] [sets] [results] [step=名|_LAST_] [frame=N|_LAST_]
       [framevalue=值] [field=变量,...] [components|invariants|orientation]
       [histregion=名] [history=变量,...] [instance=名|_NONE_]
       [blocked] [extrema]
abaqus restartjoin originalodb=原odb restartodb=重启动odb [copyoriginal] [history] [compressresult]
abaqus odbcombine job=name input=配置.xml [verbose={1|2}] [frequencyrange=odb列表]
abaqus substructurecombine baseodb=基odb copyodb=副本odb [all] [step=名] [frame=N] [variable=key]
abaqus substructurerecover job=name substructure=Z名 [input=解文件]
       [format={OP4|INP4|MDF|ASC|SIM|FBR}] [eigenproblem]
       [minframevalue=] [maxframevalue=] [resultsformat={ODB|SIM|BOTH}]
       [output=U,V,A,S,E,...] [nset=...] [elset=...] [body=名]
abaqus networkDBConnector port={端口|auto_assigned} [timeout=秒] [host=主机] [stopping]
abaqus emloads job=目标odb input=后续分析inp sourceodb=涡流分析odb
abaqus mtxasm job=装配mtx名 oldjob=单元mtx的sim [text]
abaqus encrypt / abaqus decrypt  input/file=… output=… password=…
       [license=特性,...] [siteid=ID,...] [include_only] [expiration=YYYY-MM-DD]
abaqus ascfil job=name   # .fil 二进制→ASCII（生成 .fin）
abaqus append job=新名 oldjob=旧名 input=追加fil   # 拼接 .fil 历史内容
```

## 代码示例
```text
# 查找含 *RESTART,WRITE 的示例问题并取回输入文件
abaqus findkeyword
RESTART,WRITE
abaqus fetch job=c2.inp
# 重启动瘦身：只保留指定 frame 的 .mdl/.stt，并拷贝 odb/prt/res/sim/fil
abaqus redistadb oldjob=test_old input=contactdamp_restart copyfiles=yes
abaqus job=test_res input=contactdamp_restart oldjob=test_old_RES cpus=4
# ODB 报告：beam.odb 每步第 3 帧的 RF 变量
abaqus odbreport job=beam frame=3 field=RF
# SIM 文件降级供旧版 3DEXPERIENCE app 使用
abaqus sim_version convert=cur.sim out=old.sim level=R2016x
# 涡流时谐分析结果映射为后续热/力分析的集中载荷
abaqus emloads job=target input=heat.inp sourceodb=eddy.odb
```
- **说明**：展示"查—取—瘦身—报告—转换—映射"的典型工具链。

## 参考表
`odbcombine` 配置文件的默认过滤与排除数据：

| 项 | 说明 |
| --- | --- |
| 默认过滤（无 `<DefaultFilters>` 时） | Steps=`LAST`、Frames=`LAST`、Vars=`ALL` |
| 符号常量 | `'ALL'`、`'FIRST'`、`'LAST'`；frames 支持范围如 `1,3,5,7:9` |
| 优先级 | ODB 专属 `<Filter>` 优先于 `<DefaultFilters>` |
| 不并入的数据 | history output、surface 数据、解析刚体实例数据、场输出的局部坐标系 |
| 频域分割合并 | 配合 `ssd_split`/`ssd_partition`，用 `frequencyrange=odb1 odb2 ...` 按分区号升序给出，结果存于首个 ODB |

## 常见误区
- **重启动 ODB 用 odbcombine 合并**：应用 `restartjoin`；`odbcombine` 面向不同结果。`restartjoin` 默认原地改写原 ODB（用 `copyoriginal` 生成 `Restart_` 前缀副本）且默认不拷 history（用 `history` 开启）；步间重启动直接追加，步中重启动用重启动分析数据替换被中断步。
- **加密后想直接运行 .inp**：加密文件必须被未加密输入文件 `*INCLUDE` 引用（提取文本中具体 include 语句与命令行示例缺失）；行加密变长后不得超 256 字符；密码区分大小写且技术支持无法找回。
- **substructurecombine 未备份基 ODB**：该工具原地覆写 base ODB，且一次只合并两个；官方注明优先用 `odbcombine`。
- **指望加密能彻底防泄露**：加密只防止未授权使用；材料/connector 行为虽不进 ODB/data 输出，满足条件的接收者仍可重建部分明文，必要时应配合合同约束。
- **SIM Results Python API 当全功能模型接口用**：它不能读写载荷、边界条件、相互作用、材料属性、表面等大量模型属性，writer 也不能添加 part/assembly 信息。
- **odbtosim 认为全量转换**：MMIXDME/MMIXDMI/NFORC/SSPEEQ/SSSSPRD/SSTORQ/SSFORC/TIME 等变量、ELBOW31C/dashpot/spring/子结构/用户单元及 coupling 约束均不转换。
- **networkDBConnector 服务端放 Windows**：网络 ODB server 必须运行在 Linux；密码存于服务端家目录 `.abaqus_net_passwd`（≥8 字符，30 天更新，两端内容一致且仅本人可读写）。

## 要点速记
1. 找示例输入文件：`abaqus findkeyword` 检索 + `abaqus fetch job=名`（无扩展名取全部关联文件）。
2. 升级旧 ODB 用 `abaqus upgrade`（6.1 及以后版本），务必核查生成的 `.log`。
3. 大模型重启动前用 `abaqus redistadb` 把分析数据库减到单个 frame。
4. 用 `abaqus odbreport` 先出摘要（实例、集合、步、变量名）再按容器选项细化；容器名区分大小写、含空格需加双引号。
5. 子结构结果恢复用 `abaqus substructurerecover`，解文件格式取 `.op4/.inp4/.mdf/.asc/.sim/.fbr`；`eigenproblem` 与 `input/format` 互斥。
6. 敏感数据外发用 `abaqus encrypt`，按需加 `license=`/`siteid=`/`include_only`/`expiration=` 限制。
7. 硬件验收用 `abaqus sysVerify`（含 MPI 分布式并行测试）；许可问题用 `abaqus licensing`。

## 关联
- **ch002**：分析执行主命令；`resultsformat=sim` 生成 SIM 文档。
- **ch007**：`.fil/.fin/.odb/.sim` 等文件扩展名定义。
- **外部概念**：FLEXnet End User Guide、FMI 标准、3DEXPERIENCE Physics Results Explorer、SIM Results Python API（SIMResultsReader/SIMResultsWriter）。
