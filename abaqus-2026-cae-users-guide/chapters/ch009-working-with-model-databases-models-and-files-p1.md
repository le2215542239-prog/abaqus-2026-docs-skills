# Chapter 009: Working with Abaqus/CAE Model Databases, Models, and Files（1/4）—— 模型数据库、生成文件、File 菜单、network ODB

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：What is a model database/model contents/model attributes；network ODB connector 概念/安全/缓存；files generated；replay/journal/recover/scripts/macro/custom env；File menu；new/open/upgrade MDB；create/customize/manage network ODB connector；close ODB；work directory；save/save without license/save as

## 核心要点
本章讲 .cae 模型数据库的工作方式、Abaqus/CAE 会话产生的全部文件（.rpy/.jnl/.rec/.cae/.odb/.lck/.res/.dat/.msg/.sta/.fil/.ods）、File 菜单全部功能、network ODB connector 远程读结果；管理模型文件与崩溃恢复必查。

## 关键概念
- **Model database（.cae）**：存模型与 analysis jobs；同时只能打开一个，但可含多个 model（同时处理多模型必须放同一 .cae）。**绝不自动保存**——只有显式 File→Save 才写盘。向后兼容旧版本 .cae。
- **Replay file（abaqus.rpy）**：记录会话中几乎一切操作（含 canvas 操作），保留最近 5 个版本（abaqus.rpy 最新，带编号的是旧版，编号越大越新）。
- **Journal file（model_database_name.jnl）**：只含改变已保存模型数据库的命令，保存时由 recover 命令生成；用于 `abaqus cae recover=xxx.jnl` 重建损坏的 .cae（不要用 File→Run Script 跑 .jnl，会不完整）。拷贝 .cae 必须连同 .jnl。
- **Recover file**：未命名会话为 abaqusn.rec、已保存库为 model_database_name.rec；只记录自上次保存以来改模型的命令。意外退出后下次启动会提示 recover/discard/disregard；recover 时可跳过最后一条命令（若是它导致崩溃）。
- **Model attributes**（Model→Edit Attributes）：Description（写入 inp 头部上方，不入 .odb）、Type（Standard & Explicit 默认 / Electromagnetic，决定菜单/工具箱/Model Tree 过滤）、物理常数（Absolute zero temperature、Stefan-Boltzmann constant、Universal gas constant、acoustic wave formulation）、restart 信息（job/step/increment or interval）、submodel 信息、model instance 信息（初始步中的约束/connector 指派/接触是否随实例复制）。

## 分析与会话产生的文件
| 文件 | 内容/要点 |
| --- | --- |
| job_name.inp | 提交 job 时生成的分析输入文件 |
| job_name.odb | 结果库；Step module 的 output request manager 控制写入变量与频率；写入需写权限；可视化或导入 mesh |
| job_name.lck | .odb 以写权限打开时的锁文件，关闭/分析结束自动删除 |
| job_name.res | Standard 重启文件；Explicit 的重启数据写入 job_name.abq（state file） |
| job_name.dat | 打印输出；Abaqus/CAE 自动按 procedure 请求默认输出，不能再定制 |
| job_name.msg | 求解诊断信息（Step module 控制诊断级别） |
| job_name.sta | 分析进度；可输出单节点单自由度监视值（DOF monitor） |
| job_name.fil | 供外部程序读的结果文件（submodel 可读 .odb 或 .fil）；默认不生成 |
| job_name.ods | scratch ODB：Visualization 中新建 field output 的 session step，关闭源 .odb 或会话结束时删除 |
| abaqusMacros.py | 宏文件；按序搜索三个目录（home、当前目录等——具体目录列表在提取文本中缺失），同名宏以最后遇到的为准 |

文件默认写入 work directory（File→Set Work Directory 修改；不影响 .rpy 位置与打开/保存对话框默认目录；abaqus.rpt 等无路径文件写入此处；文件对话框点 work 图标直达）。

## File 菜单与保存/升级
- New（Standard/Explicit 或 Electromagnetic 模型库）、Open（.cae 或 .odb）、Network ODB Connector、Close ODB（释放内存）、Set Work Directory、Save / Save As（删除过内容时 Save As 可缩小文件；Save 同名不压缩；**不能用 abaqus 作库名**）、Compress、Save Display Options、Save/Load Session Objects（view cuts、display groups、paths 等存到文件/.cae/.odb）、Import/Export（sketch、part、model、assembly、VRML、3D XML、OBJ）、Run Script、Macro Manager、Print、Abaqus PDE、Exit。
- 打开 .odb 默认只读；要复制 X–Y 数据入库须写权限打开；远程 .odb 只能只读；多开 .odb 叠加显示用 Append to layers（overlay plot），且全部须已升级到当前版本。旧版本文件打开时：有写权限→提示转换（备份原文件与 .jnl，在当前目录生成新文件与 file_name-upgrade.log）；只读本地 .odb→转换副本存 $TMPDIR/TEMP，退出即删；远程 .odb→转换副本存远程 /tmp 或 $TMPDIR。永久升级用 `abaqus upgrade` 工具（远程库须在其所在系统上执行）。旧版 .cae 升级后手工加的 keywords 可能错位：用 Keywords Editor 的 Discard All Edits 后重建。
- 丢失 license 时可保存当前库：只保存 procedure 开始前已完成的部分；保存后仅剩 reacquire/exit。

## Network ODB connector
- 用途：本地查看远程机器上（仍在运行的）分析结果；只能访问远程 .odb，不能访问远程 .cae；客户端 Windows/Linux 均可，**server 必须在 Linux**，且远程须装有 Abaqus。
- 创建：File→Network ODB Connector；创建后必须 Start（File→Start Network ODB Connector，或在 Open Database 对话框 Directory 下 Network connectors 双击）。通常由 Abaqus/CAE 自动启动 server（要求本地与远程用户名相同）；否则在远程用 `abaqus networkDBConnector` 手动启动并把返回的端口号填入 connector。
- Advanced tab：Automatically start server / Use manually started server；shell 选 ssh（推荐，需远程 sshd）或 rsh，两者都必须配置为**不提示密码**；Auto-assign port 或 Specify port。
- 安全：默认用生成的 key 双向认证；远程 home 下存在 .abaqus_net_passwd 时改用其中密码（须仅本人可读写、至少 8 字符、30 天更新）。
- 缓存：会话启动时在 scratch 目录建缓存，显著提升远程 .odb 读取性能；上限=目录可用空间 80%；可用 abaqus_v6.env 中 `nodb_cache_limit`（单位 MB，最小 500，如 `nodb_cache_limit=20000`=20 GB）限制。
- Manager 可 edit/copy/rename/delete/start/stop；edit/rename/delete 前须先 stop。

## 常见误区
- **指望自动保存**：没有，勤按 Save；崩溃靠 .rec 恢复。
- **用 Run Script 跑 .jnl**：可能得到不完整的库，正确做法是 `abaqus cae recover=xxx.jnl`。
- **Save 后文件没变小**：Save 不压缩，用 Compress 或 Save As。
- **远程 .odb 想写入/想用 Windows server**：都只读、server 仅 Linux。
- **低版本 CAE 开高版本文件**：不支持；高版本开低版本需升级。

## 要点速记
1. 崩溃恢复：下次启动按提示 recover；可疑的最后命令可跳过。
2. 备份 .cae 时连同 .jnl 一起拷贝。
3. 远程看结果：建 network ODB connector + Start，缓存默认已够大。
4. 多模型协同放同一个 .cae；多 viewport 各显一个模型。
5. 模型 Description/物理常数/restart 信息在 Model→Edit Attributes。
6. 提交前 Job module 会检查完整性（如动态分析必须有 density）。

## 关联
- **ch010**：模型间复制对象、keywords editor、import 概念。
- **ch002**：启动选项（recover/replay/noGUI）。
- **ch004**：overlay plot 与多 ODB 显示。
- **外部概念**：abaqus_v6.env、Abaqus PDE、submodeling。
