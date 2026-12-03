# Chapter 003: Output Variables / Using Abaqus/Standard Output Variable Identifiers

> 来源：Abaqus Output Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/Standard Output Variable Identifiers、Element Integration Point Variables、Element Centroidal Variables、Element Section Variables、Whole Element Variables、Element Face Variables、Whole Element Energy Density Variables、Whole Element Error Indicator Variables、Nodal Variables、Modal Variables、Surface Variables、Cavity Radiation Variables、Section Variables、Whole and Partial Model Variables、Solution-Dependent Amplitude Variables、Structural Optimization Variables

## 核心要点
本章是 Abaqus/Standard 全部输出变量标识符的分类速查。每个标识符标注四种可用性：**Field / History / .fil / .dat**（yes/no/automatic）。按输出位置分为：积分点、质心、截面点、整个单元、单元面、节点、模态、表面、截面、全/部分模型等类别。请求输出时先用本章确认变量名是否支持目标文件与输出类型，再查 ch007 索引。

## 关键概念
- **Element integration point variables**：材料计算点处的量（S、E、PE、CE 等应力应变）。
- **Element centroidal variables**：单元质心量；本章该页主要为电磁量（EMB 磁通密度、EMH 磁场、EME 电场、EMCD 涡电流密度、EMJH 焦耳热耗散率等）。
- **Element section variables**：梁/管/壳截面量（SF 截面力、SE 截面应变、SK 曲率变化与扭转、STH 截面厚度、SVOL 截面积分体积、BIMOM/BICURV 开口截面梁双力矩/双曲率、ESF1 压力载荷下有效轴力）。
- **Whole element variables**：整单元属性，其中连接器（connector）量最多：CTF/CEF/CVF/CSF/CNF（总/弹性/黏性/摩擦/接触力与力矩）、CU/CUE/CUP/CUPEQ（相对/弹性/塑性/等效塑性运动）、CALPHAF/CALPHAM（随动硬化移置力）等。
- **Element face variables**：单元面上的载荷量（P 均布压力、HP 静水压力、TRNOR/TRSHR/TRVEC 法向/切向/矢量牵引力、FLUXS 热通量、FILMCOEF/SINKTEMP/AMBIENTTEMP 膜系数/汇温度/环境温度）；均仅 Field。
- **Whole element energy density variables**：ELEDEN（全部能量密度分量）、EKEDEN（动能密度）、ESEDEN（弹性应变能密度）等；频域分析中为每循环净值/幅值/峰值（EKEDENA、EKEDENP 等）。
- **Error indicator variables**：ENDEN/ENDENERI、MISESAVG/MISESERI、PEEQAVG/PEEQERI、PEAVG/PEERI、CEAVG/CEERI、HFLAVG/HFLERI、EFLAVG/EFLERI、EPGAVG/EPGERI（平均值+误差指示成对，仅 Field）。
- **Modal variables**：GU/GV/GA（各模态广义位移/速度/加速度）、GPU/GPV/GPA（相位角）、SNE/KE（每模态应变能/动能）。
- **Solution-dependent amplitude variables**：随任何输出请求自动给出（Riks 载荷比例因子、解相关幅值当前值、蠕变应变率比值——标识符名在提取文本中缺失）。

## 命令与 API
标识符按"主标识符 + 分量后缀"组织：`S`、`Sij`（分量，仅 History/.dat）；`PEEQ`、`PEQCn`；connector 的 `CTFn`/`CTMn` 等。关键约定：
- **Field: yes** 才能画云图；**History: yes** 才能画 X–Y 曲线；**.fil/.dat** 表示能否写结果文件/数据文件（automatic = 预选中自动包含）。
- 多数不变量与派生量（MISES、PEEQ）仅在请求主张量（如 S、PE）后可用。
- `STATUS`：单元状态（1.0 激活 / 0.0 失效），分析自动加入输出。
- `DMICRTMAX` 派生三个量：`DMICRTMAXVAL`（最大损伤起始值）、`DMICRTPOS`（所在截面点）、`DMICRTTYPE`（判据类型编码：1-DUCTCRT、2-SHRCRT、4-FLDCRT、5-MSFLDCRT、6-FLSDCRT、11–14 Hashin、21–24 cohesive MAXS/MAXE/QUADS/QUADE）。

## 代码示例
```text
*ELEMENT OUTPUT
S, E, PE, PEEQ, ENER, SDV
*NODE OUTPUT
U, V, RF, CF, NT
```
- **说明**：典型的 Abaqus/Standard 输出请求：单元积分点的应力/应变/塑性应变/等效塑性应变/能量密度/解相关状态变量，节点的位移/速度/反力/集中载荷/温度。SDV 对应用户子程序中定义的状态变量，UVARMn 对应 UVARM 子程序输出。

## 参考表
**Nodal variables 核心成员（均为 Field+History 可用，除注明）：**

| 标识符 | 含义 |
| --- | --- |
| U / UT / UR / Un / URn | 位移（含转角）/ 平动 / 转动 / 分量 |
| UACT / UTACT / URACT | 自节点激活时刻起算的位移（model change 用） |
| V / A（VT/VR、AT/AR） | 速度 / 加速度 |
| RF / RM / RFn / RMn | 反力 / 反力矩（与指定位移共轭） |
| CF / CFn / CMn | 集中载荷 / 力矩 |
| TF / TFn / TMn | 总力 = RF + CF |
| NT / NTn | 节点温度 |
| POR | 孔压或声压 |
| EPOT / NNC / NNCn | 电位 / 归一化浓度 |
| RFL / RFLE | 反作用通量 / 不含外加通量的总通量 |
| COORD / COORn | 节点坐标（大位移时为当前坐标） |
| RVF / RVT | 孔压分析反应流体体积通量 / 其时间积分 |
| TU/TV/TA、PTU | 模态动态/稳态/随机响应的总位移/速度/加速度（含基座运动） |
| RU/RTU/RV/RTV/RA/RTA/RRF | 随机响应 RMS 量 |
| PU/PUR/PPOR/PRF | 稳态动态幅值+相位（仅 .fil/.dat） |

**Surface variables 代表项**：CSTRESS（CPRESS+CSHEAR）、CDISP（COPEN+CSLIP）、CFORCE（CNORMF+CSHEARF）、CSTATUS、CSDMG、CSMAXSCRT 等 cohesive 接触损伤判据、CRKDISP/CRKSTRESS（富集单元裂缝面）。

**Whole/partial model 代表项**：XC/UC/VC/HC/HO/RI/MASS/VOL（等效刚体运动，仅 direct-integration 隐式动态，部分可用于静力但仅 ODB）；IRX/IRA/IRF/IRRI/IRMASS（inertia relief）；VOLC（ALE 自适应网格域体积变化）；CRPTIME（蠕变时间）；SOC、AMOUNT(E/S)、ECHEMQV1–5（电化学）；能量类见下表。

**全模型能量（History only；.fil/.dat 多为 automatic）：**ALLAE、ALLCCDW、ALLCCE(N/T)、ALLCCSD(N/T)、ALLCD、ALLEE、ALLFD、ALLIE、ALLJD、ALLKE(A/P)、ALLKL、ALLPD、ALLQB、ALLSD、ALLSE(A/P)、ALLVD(E/G/M)、ALLHD(E/G/M)、ALLDMD、ALLWK、ETOTAL、EFLOW、PFLOW、RADEN、RADPOW、ALLHUMDFLUX、ALLUSER、ALLERPWR。关系式：`ALLIE = ALLSE+ALLPD+ALLCD+ALLAE+ALLQB+ALLEE+ALLDMD`；`ETOTAL = ALLKE+ALLIE+ALLVD+ALLSD+ALLKL+ALLFD+ALLJD+ALLCCE−ALLWK−ALLCCDW`。

**Section variables**（SO 前缀；不可用于 linear dynamic procedures）：SOAREA（截面面积）、SOF/SOM/SOCF（总力/总矩/力中心）；传热 SOH、电 SOE、质量扩散 SOD、孔流 SOP；耦合分析可组合（如热电分析 SOH+SOE 均有效）。

**Structural optimization variables**（由 Optimization module 每个设计循环自动请求）：拓扑优化 MAT_PROP_NORMALIZED；形状/尺寸/加强筋（bead）优化另有自动变量（如 bead 优化的 DISP_NORMAL_VAL）。

## 常见误区
- **在 ODB 里找转动分量而只请求了 history 输出**：U/V/A/RF/TF 的转动分量只有 field 输出进 ODB。
- **对 steady-state dynamic 请求普通能量密度**：只有部分能量量可用且为每循环净值；EENER/JENER/DMENER/PENER/CENER 不可用。
- **以为 element face 变量可写 history**：P、HP、TRNOR、TRSHR、FLUXS 等全部仅 Field。
- **用 DLOAD 定义压力还查 P**：此时变量名自动改为 PDLOAD（HP → HPDLOAD）。
- **frequency extraction 中直接比能量密度绝对值**：动能/应变能密度逐模态归一化（全模型动能+应变能=1）。
- **substructure 内恢复质心/节点外推单元输出**：不可用。

## 要点速记
1. 查变量先确认四列可用性（Field/History/.fil/.dat），再写请求。
2. 分量标识符（Sij、CTFn 等）多数仅 History/.dat；field 需用主标识符。
3. 连接器输出用 C 前缀系列（CTF/CEF/CVF/CSF/CNF/CU/CUE/CUP）。
4. 误差指示与基解变量成对（xxxAVG ↔ xxxERI），只支持 Field。
5. 截面（SOx）变量可做自由体图输出，但 linear dynamic procedures 不可用。
6. 全模型能量写 .fil/.dat 是 automatic（预选即含），History 需显式请求。
7. Solution-dependent amplitude 变量自动随输出给出，无需请求。

## 关联
- **ch002**：如何请求这些变量（field/history、频率、PRESELECT）。
- **ch004**：Abaqus/Explicit 对应的标识符集。
- **ch007**：按字母顺序的完整变量索引。
- **外部概念**：UVARM/SDV 用户子程序；Abaqus/CAE Adaptive Remeshing（用 xxxERI）。
