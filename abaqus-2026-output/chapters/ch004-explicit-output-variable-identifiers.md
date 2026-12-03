# Chapter 004: Output Variables / Using Abaqus/Explicit Output Variable Identifiers

> 来源：Abaqus Output Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/Explicit Output Variable Identifiers、Element Integration Point Variables、Element Section Variables、Whole Element Variables、Element Face Variables、Nodal Variables、Surface Variables、Integrated Variables、Total Energy Output、Time Increment and Mass Output、The Postprocessing Calculator

## 核心要点
本章是 Abaqus/Explicit 全部输出变量标识符的分类速查，每个标识符标注 **Field / History / .fil** 三列可用性（Explicit 无 .dat 结果打印）。末尾附 Postprocessing Calculator（后处理计算器）的运行规则。请求 Explicit 输出或调试 ODB 缺少节点外推值时查本章。

## 关键概念
- **方向定义**：单元变量 1/2/3 为默认约定方向（实体=全局、壳膜=面内、梁管=轴向/横向），有局部 orientation 时为局部方向；节点变量恒为全局方向（轴对称 1=R、2=Z），即使节点定义了局部坐标系。
- **主值输出规则**：张量 ABC 的全部主值用 `ABCP`，最小/中间/最大用 `ABCP1/2/3`；平面应力/膜/壳的 history 输出只给面内主值；梁/管/桁架无主值；塑性应变主值不可请求。
- **field 主值/不变量替换**：field 请求主值或不变量时，实际改写为对应张量分量输出，由 Abaqus/CAE 计算主值；history 则必须显式请求主值（CAE 不计算 history 数据）。
- **Postprocessing Calculator**：Explicit 默认在分析完成后自动运行，把积分点结果转移到用户指定位置（节点/质心）；Standard 默认分析内完成，可由环境变量 `auto_calculate` 改变。
- **tracer particle 输出**：与自适应网格联用时由 calculator 从粒子所在单元插值；Eulerian 分析中不走 calculator。

## 命令与 API
| 用途 | 用法 |
| --- | --- |
| 手动运行后处理计算器 | `abaqus convert=odb`（执行程序选项） |
| 分析运行中预览后处理结果 | `abaqus convert=odb oldjob=...`（写新 ODB，名为 job 参数值；ODB 不一致时自动退出并警告，可重试） |
| 控制自动计算 | 环境文件变量 `auto_calculate` |
| 局部坐标系节点 field 输出 | ODB 中写入全局到局部旋转的 quaternion，CAE 自动用它转换显示 |

## 代码示例
```text
*OUTPUT, FIELD, NUMBER INTERVAL=20
*ELEMENT OUTPUT
S, LE, PE, PEEQ, EVF
*NODE OUTPUT
U, V, A, RF
*OUTPUT, HISTORY, TIME INTERVAL=1e-5
*ENERGY OUTPUT
ALLKE, ALLIE, ALLWK, ETOTAL
```
- **说明**：典型 Explicit 输出请求：field 20 区间写应力/对数应变/塑性应变/等效塑性应变/体积分数（EVF）；history 按时间间隔写全模型能量平衡量。

## 参考表
**Element integration point 变量（代表项）：**

| 标识符 | 含义 |
| --- | --- |
| S / Sij / SP / SPn | 应力 / 分量 / 主应力 |
| MISES / PRESS / TRIAX | Mises 等效应力 / 等效压力 / 应力三轴度 |
| E / LE / NE / THE / ER | 无穷小/对数/名义/热应变、对数应变率（各带 ij、P、Pn 形式；ERV 体积应变率） |
| PE / PEEQ / PEEQT / PEEQR / PEEQMAX | 塑性应变 / 等效塑性应变 / 单拉等效 / 率相关等效塑性应变率 / 全截面点最大值 |
| CE / CEEQ / CEEQNET(k) / CEEQSSNET(k) | 蠕变应变与并联流变框架网络量 |
| ALPHA / ALPHAP | 随动硬化总移置张量 |
| YIELDS / YIELDCRT / YIELDPOT | 屈服应力 / 屈服判据 / 屈服势（按塑性模型可用） |
| MASSADJUST | 质量调整的单元调整质量（仅首 step 首帧） |
| STATUSMP | 各材料点状态（1.0 激活/0.0 失效） |
| DMICRTMAX → DMICRTMAXVAL / DMICRTPOS / DMICRTTYPE | 损伤起始最大值及类型编码（1-DUCTCRT 2-SHRCRT 3-JCCRT 4-FLDCRT 5-MSFLDCRT 6-FLSDCRT 7-MKCRT；11–14 Hashin；21–24 cohesive） |

**Element section 变量**：SF（截面合力/矩）、SFn/SMn、SE/SEn/SKn（截面应变/曲率/扭转）、SSAVG（壳平均膜+横向剪应力）、STH（当前截面厚度）、STHIN（变薄/增厚比）、SFAILRATIO（壳层失效比例）、SORIENT（复材壳截面方向）。

**Whole element 变量**：连接器系列最全——CTF/CEF/CVF/CUF/CSF/CNF/CRF/CCF（总/弹性/黏性/单轴/摩擦/接触/反力/集中力与力矩）、CU/CUE/CUP/CUPEQ/CCU/CP（相对/弹性/塑性/等效塑性/本构运动、相对位置）、CV/CA（相对速度/加速度）、CDMG（总损伤）、CDIF/CDIM/CDIP（力/运动/塑性运动损伤起始）、CSLST/CFAILST（止挡锁定/失效标志）、CASU/CIVC（累积滑移/瞬时滑速）、CDERU/CDERF（派生位移/力）。

**Element face 变量**（仅 Field）：P（DLOAD 时自动改名 PDLOAD）、STAGP（滞止压力）、VP（黏性压力）、IWCONWEP（CONWEP 空爆压力）、TRNOR/TRSHR（法向/切向牵引）。

**Nodal 变量**：COORD、UT/UR/UMAG、VT/VR/VMAG、AT/AR/AMAG、RF/RM/RFMAG、CF/CM、RFL、NT、POR/PABS、NVF、STRAINFREE、TIEDSTATUS/TIEADJUST、PRELV 等。

**Surface 变量**（基本仅 Field）：CSTRESS（general contact: CPRESS+CSHEARMAG；contact pair: CPRESS+CSHEAR1/2）、CDISP（COPEN+CSLIP1/2/CSLIPEQ）、CFORCE、CSTATUS、CFRICWORK、CNAREA、CNMSF（接触质量缩放因子）、COPENMIN、CTHICK、CSLIPR、CWEAR（累积磨损）、FSLIP/FSLIPR（接触滑程/滑率）、BONDSTAT/BONDLOAD（点焊 history）、PPRESS/PFORCE（流体压力穿透）、NDTTOTAL（含质量缩放的接触面稳定时间增量）。

**Integrated 变量**（History only）：SOAREA、SOF、SOM（穿过面总力/总矩）；单元集：MASS、DMASS、UCOM/VCOM/ACOM、COORDCOM；Eulerian：MASSEUL/VOLEUL/PAVG/TAVG；离散粒子：PDMASS/PDVRMS/PDTEMP/PDPAVG/PDPGAUGE。

**Total energy（History；.fil 多数可用）**：ALLAE、ALLCD、ALLFD、ALLIE、ALLKE、ALLPD、ALLSE、ALLVD、ALLWK、ALLIHE、ALLHF、ALLDMD、ALLDC、ALLFC、ALLPW、ALLCW、ALLMW、ALLPG、ETOTAL。关系：`ALLIE=ALLSE+ALLPD+ALLCD+ALLAE+ALLDMD+ALLDC+ALLFC`；`ETOTAL=ALLKE+ALLIE+ALLVD+ALLFD+ALLIHE−ALLWK−ALLPG−ALLPW−ALLCW−ALLMW−ALLHF`。

**Time increment & mass**：DT（时间增量）、DMASS（质量缩放总百分比）、CDMASS（仅接触质量缩放）、SSPEEQ/SSPRD→SSSPRD/SSFORC/SSTORQ（稳态检测范数）。

## 常见误区
- **不带 oldjob 在分析运行中手动跑 calculator**：会损坏 ODB；必须等分析结束，或用 `oldjob` 写到新文件。
- **CPU 超时重启后指望自动扩展原 ODB**：不会；须手动运行 calculator 扩展原始 ODB。
- **期望 Explicit 把积分点值写到节点**：Explicit 大多只写积分点数据，位置转移由 postprocessing calculator 完成。
- **用 history 请求想得到主值却写了主张量**：CAE 不对 history 数据算主值，必须显式请求 SPn 等。
- **field 主值精度苛求**：ODB 张量分量为单精度，主值计算可能有微小舍入误差（解析零值显示为小非零值）。
- **分布载荷输出含用户子程序贡献**：用户子程序定义的载荷贡献不显示在输出中。

## 要点速记
1. Explicit 变量可用性只有三列：Field/History/.fil，无 .dat。
2. 节点结果恒为全局方向；局部系节点的 field 输出附带 quaternion 供 CAE 转换。
3. 张量主值用 `ABCP`/`ABCPn`；壳膜 history 只给面内主值。
4. field 请求主值会被替换为分量输出（CAE 计算），history 必须显式请求。
5. Explicit 分析结束后 calculator 自动跑；分析中预览用 `convert=odb oldjob=`。
6. 能量平衡查 ETOTAL 与 ALLIE/ALLKE/ALLWK 组合；ALLFD/ALLWK/ETOTAL 等仅全模型。
7. 连接器诊断用 CTF/CU/CV/CA 加损伤系列 CDMG/CDIF/CDIM/CDIP。

## 关联
- **ch002**：ODB 输出请求机制（频率、filter、integrated output 限制）。
- **ch003**：Abaqus/Standard 对应标识符集。
- **ch007**：按字母序的 Explicit 变量索引。
- **外部概念**：Abaqus/Explicit User Subroutines；Integrated Output Section Definition；Environment File Settings（auto_calculate）。
