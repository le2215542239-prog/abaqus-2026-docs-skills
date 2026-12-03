# Chapter 007: Accessing remote file systems for installation and execution / Running Abaqus remotely on Linux

> 来源：Abaqus Configuration Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：NFS-mounted file systems、Exporting the display、Using a network ODB connector、Verification procedure

## 核心要点
远程/NFS 场景下运行 Abaqus 的三种配置及其性能风险、网络 ODB connector 的认证机制，以及 `abaqus verify` 安装验证过程的全部选项。部署远程运行环境或验收安装时查本章。

## 关键概念
- **NFS 场景分级**：(1) 安装远程、CPU/save/scratch 全本地——可接受，前提是本地内存够以免代码频繁换页；(2) save 或 scratch 在 NFS 上——大数据量跨网传输，性能极差且可能拖垮网络，应避免；Abaqus 不捕获 NFS 文件错误，瞬时故障即导致作业失败。
- **exporting the display**：远程登录跑 CAE/Viewer、图形回传本地——OpenGL/GLX 库小不兼容就会出严重图形问题甚至无法运行，官方明确"not supported"。
- **network ODB connector**：访问远程 ODB 的连接；默认用 server/client 间往返的 key 认证；若远端家目录有 `.abaqus_net_passwd` 则改用该密码（仅本人可读写、≥8 字符、30 天须更新）；手动起 server 用 `abaqus networkDBConnector`（无密码文件时不能手动启动）。删除 `install_dir/os/code/bin/SMAExternal/dmbwtr/` 下的 `dmbwtr`、`dmbwtrd` 可禁用该功能。
- **verification procedure**：对每个许可产品跑验证算例并与参考值比较；教学版许可只验证 Standard/Explicit/CAE。

## 命令与 API

```text
abaqus verify [-adams -all -ams -tosca -cae -catiav4 -cPerf -dcatiav5
   -design -docUrl -exp -foundation -help -install -ioPerf -log -make
   -moldflow -noGui -noLic -parallel -param -parasolid -proe -retainFiles
   -scripting -std -swi -user_exp -user_std -verbose -viewer]
```

## 代码示例
```text
abaqus verify -all -log          # 验证全部许可产品并写 verify.log
abaqus verify -std -exp -user_std -parallel -verbose
```
- **说明**：典型验证组合；`-all` 会忽略除 `-log`/`-noLic` 外的其他选项。

## 参考表
verify 选项分组：

| 组 | 选项 |
| --- | --- |
| 常用 | `-all`（全部许可产品）、`-help`、`-install`（参数化研究+CAE）、`-log`（输出到 verify.log） |
| 产品 | `-std` `-exp` `-cae` `-viewer` `-ams` `-design` `-foundation` `-param` `-tosca` `-user_std` `-user_exp` |
| 翻译器 | `-adams` `-catiav4` `-dcatiav5` `-moldflow` `-parasolid` `-proe` `-swi`（后三者仅验证 CAE 内几何导入能力，不验证对应 Associative Interface 插件） |
| 附加 | `-cPerf`（CAE 性能）、`-ioPerf`（I/O 性能）、`-make`、`-noGui`、`-docUrl`、`-parallel`、`-scripting`、`-retainFiles`（保留 verify 目录文件，默认成功后删除）、`-verbose`、`-noLic`（跳过许可检查，须配 `-all`/`-install`/产品列表） |

失败排查：查 verify 目录（`install_dir/InstallDate/logs/.../tmp/`）中残留的诊断文件；确认许可文件安装正常；确认没有验证未许可产品；确认 OS 与编译器级别符合 Program Directory（media.3ds.com/support/progdir）。

## 常见误区
- **scratch/save 放 NFS**：最差的配置；Standard 作业实在要用时先迁 save 目录、最后才迁 scratch。
- **远程 X 转发跑 CAE**：display export 配置不受支持，应改用本地客户端+网络 ODB connector 看远程结果。
- **密码文件权限过宽**：`.abaqus_net_passwd` 只允许本人读写，否则认证失败。
- **验证失败后目录被删**：默认成功才删；想留证据用 `-retainFiles`；失败产品的诊断本来就会保留。

## 要点速记
1. 远程运行首选"安装远程、数据全本地"，保证本地内存充足。
2. 跨机器看结果用 network ODB connector，别用 X display export。
3. 排 connector 连接问题时手动在远端跑 `abaqus networkDBConnector`。
4. 安装后先 `abaqus verify -install`，集群环境补 `-parallel`，脚本接口补 `-scripting`。
5. verify 失败先看残留诊断、许可文件和 Program Directory 的前置要求。

## 关联
- **ch002**：`savedir`/`scrdir` 等 job 变量；`mp_file_system` 的 LOCAL/SHARED 与 NFS 场景呼应。
- **ch006**：安装子目录结构（dmbwtr 所在路径）。
- **外部概念**：NFS、GLX、DSLS/FLEXnet 许可验证。
