# Chapter 007: Output Variable Indexes

> 来源：Abaqus Output Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/Standard Output Variable Index、Abaqus/Explicit Output Variable Index

## 核心要点
本章对应官方文档中两个按字母顺序排列的输出变量索引页：Abaqus/Standard 索引约 950 个标识符，Abaqus/Explicit 索引约 480 个标识符。每个条目链回 ch003/ch004 中的变量定义页。已知变量名、想确认它是否存在/属于哪类输出时查本章对应的索引页。

## 关键概念
- **索引作用**：纯检索页——按字母列出全部可用输出变量标识符，不含定义；定义在 ch003（Standard）与 ch004（Explicit）各分类页中。
- **标识符命名模式**（从索引归纳，便于猜名后核对）：
  - 分量形式：`Xij`（张量 ij 分量）、`Xn`（第 n 个分量/自由度/场变量）。
  - 主值形式：`XP`（全部主值）、`XPn`（SP1/SP2/SP3 等最小/中间/最大）。
  - 平均/误差指示对：`xxxAVG`（单元平均）↔ `xxxERI`（误差指示，仅 Standard）。
  - 全模型量：`ALLxx`（能量系列）；截面量：`SOx`（SOF/SOM/SOAREA…）；连接器量：`Cxx`（CTF/CU/CV…）；接触量：`C` 开头（CPRESS/CSTRESS/CDISP…）；稳态动态幅值相位：`P` 前缀（PU/PHS…），RMS：`R` 前缀（RU/RS…）。
  - Explicit 特有：`EVF`（体积分数）、`DMASS`/`CDMASS`（质量缩放）、`SSxxxx`（稳态检测）、`MASSEUL`/`VOLEUL`（Eulerian）、`PDxxx`（离散粒子）。
  - Standard 特有：`xxxERI` 误差指示、`GU/GV/GA` 模态广义坐标、`IRxx` inertia relief、`PHxxx/RCxx` 连接器稳态/RMS 量。
- **后缀变体也算独立条目**：如 `S`、`Sij`、`SP`、`SPn` 各占一条；检索时注意连字符化变体（如 `CEEQNETk`、`SNETk_ij`、`FVEn_ij`）。

## 命令与 API
索引页本身无命令。使用流程：
1. 在索引页（官方文档 simaout-c-stdoutindex.htm / simaout-c-expoutindex.htm）按字母定位标识符。
2. 跳转/回查 ch003、ch004 的分类页确认 Field/History/.fil/.dat 可用性与精确含义。
3. 在 `*ELEMENT OUTPUT`、`*NODE OUTPUT` 等请求数据行中使用该标识符（见 ch002）。

## 代码示例
```text
*ELEMENT OUTPUT, ELSET=CRIT
S, MISES, PEEQ, SDV
*NODE OUTPUT, NSET=TIPS
U, RF, TF
```
- **说明**：标识符照抄索引拼写即可；分量级（如 S11）只能用于 history 输出与 .dat 表，field 云图请求写主标识符 S。

## 参考表
**索引规模与首尾条目（用于校验检索范围）：**

| 索引 | 规模（提取文本中条目数） | 首字母段示例 | 末尾条目示例 |
| --- | --- | --- | --- |
| Abaqus/Standard | 约 950 条 | ACADMIT、ALEAKVR、ALLAE… | …VVF/VVFG/VVFN、WARP、WEIGHT、XC、XN、XS、XT、YIELDS |
| Abaqus/Explicit | 约 480 条 | ACOM、ACTEMP、ALLAE、ALPHA… | …UMAG、VOLEUL、VP、XN、XS、XT、YIELDCRT、YIELDPOT、YIELDS |

（完整逐条清单体量过大，不在本文件复制；逐字清单以官方索引页为准。）

## 常见误区
- **凭记忆拼变量名**：索引中大量形似条目（如 PEEQ/PEEQT/PEEQR/PEEQMAX/PEQC/PEQCn），拼错一个字母即请求失败或得到错误量；必须按索引逐字核对。
- **把 Standard 变量用于 Explicit**（或反之）：两索引交集有限（如 ALL 能量系列、S、U、RF 共用），但 xxxERI、GU、IRxx 仅 Standard，EVF、SSxxxx、PDxxx 仅 Explicit。
- **在索引页找定义**：索引只有名称列表；定义、单位、适用单元在分类页（ch003/ch004）。

## 要点速记
1. 先猜命名模式（主值加 P、分量加 ij/n、误差加 ERI、平均加 AVG），再到索引核对拼写。
2. 用索引确认变量是否存在，用 ch003/ch004 确认四列可用性。
3. Standard 索引约为 Explicit 的两倍体量；跨求解器建模时分别核对。
4. 2026 GA 新增变量（CEEQNET、SDEFRESNET、ERPAC 等）已收录在索引中（见 ch001 What's New）。
5. 检索含下划线/k 后缀的并联流变框架变量时，注意 `CEEQNETk`、`SNETk_ij` 这类复合后缀。

## 关联
- **ch003**：Standard 变量定义（索引条目的目标页）。
- **ch004**：Explicit 变量定义。
- **ch001**：What's New 列出的新增变量。
- **外部概念**：官方 HTML 文档中索引条目带超链接，可直接跳转定义。
