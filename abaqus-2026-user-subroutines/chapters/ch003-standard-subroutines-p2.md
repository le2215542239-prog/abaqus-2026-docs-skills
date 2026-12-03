# Chapter 003: Abaqus/Standard User Subroutines（2/4）——UCREEPNETWORK 至 UFLUIDCONNECTORLOSS

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：UCREEPNETWORK、UCURE、UDAMAGEMF、UDECURRENT、UDEMPOTENTIAL、UDMGINI、UDSECURRENT、UECHEMECDBV、UECHEMECDDISS、UECHEMECDLPL、UECHEMECDSEI、UECHEMECDSEIREFORM、UEIGENSTRAIN、UEL、UELEMDRESP、UELMAT、UEPACTIVATIONFACET、UEPACTIVATIONSETUP、UEPACTIVATIONVOL、UEREF、UEXPAN、UEXTERNALDB、UFIELD、UFLUID、UFLUIDCONNECTORLOSS

## 核心要点
本章覆盖字母序第二个四分之一：并行流变框架蠕变网络（UCREEPNETWORK）、固化（UCURE）、损伤（UDAMAGEMF/UDMGINI）、电磁（UDECURRENT/UDEMPOTENTIAL/UDSECURRENT）、电化学电池子程序族（UECHEMECD*、UEIGENSTRAIN、UEREF）、用户单元（UEL/UELMAT）、增材制造渐进单元激活（UEPACTIVATION*）、热膨胀（UEXPAN）、外部数据库（UEXTERNALDB）、场变量（UFIELD）与腔体流体（UFLUID*）。电化学族均为 2025 FD03 新增。

## 关键概念
- **并行流变框架（parallel rheological framework）**：材料由多个网络叠加，子程序通过 `networkID` 识别当前网络（UCREEPNETWORK、UHYPER 等）。
- **outputData/i_array/r_array/c_array 参数化接口**：新型子程序（UCREEPNETWORK、UDECURRENT、UDEMPOTENTIAL、UDSECURRENT、UECHEMECD* 等）不再用固定命名参数，而用 parameter 常量索引数组（如 `i_creep_kstep`、`ir_creep_timeinc`），扩展性好。
- **多孔电极理论（porous electrode theory）**：电化学单元基础，解变量经 `aba_solutionvarloc.inc`/`aba_echemsolutionvarloc.inc` 定位（i_sol_phiS 固相电势、i_sol_phiE 电解液电势、i_sol_Ce 离子浓度、i_sol_porP 孔压）。
- **LFLAGS 过程标志**：UEL/UELMAT/UEPACTIVATIONVOL 用 LFLAGS(1) 标识分析过程类型、LFLAGS(3) 标识本次需计算的量（1=正常增量 RHS+AMATRX，2=刚度，3=阻尼，4=质量，5=半增量残差，6=初始加速度，100=扰动输出）。
- **LOP 调用时机（UEXTERNALDB）**：0=分析开始，1=增量开始，2=增量结束，3=分析结束，4=重启动分析开始。

## 命令与 API（按主题分组）

### 蠕变网络与固化
**UCREEPNETWORK**——并行流变框架下的网络蠕变律：
```fortran
      subroutine ucreepnetwork(outputData, statev,
     *   nOutput, nstatv, networkid, coords, temp, dtemp, nfield,
     *   predef, dpred, nprops, props,
     *   i_array, niarray, r_array, nrarray, c_array, ncarray)
```
- 定义 `outputData(io_creep_equiv_creepinc)`（等效蠕变应变增量）及对各变量的 7 个导数（io_creep_deqcreepinc_deqcreep / _dqtild / _dinv1crp / _dinv1 / _dinv2 / _ddetf / _dpress）。
- 信息经 `i_array(i_creep_kstep/kinc/noel/npt/layer/kspt/lend)`、`r_array(ir_creep_step_time/total_time/creep_time/timeinc/equiv_creep_strain/qtild/inv1crp/inv1/inv2/detf/press)`、`c_array(ic_creep_material_name)` 读取；`networkid` 标识网络。
- 官方示例给出 Bergstrom-Boyce 模型完整实现（见"代码示例"思路：`deq = dt*A*(dLamb-1+E)**C*sigmaB**m`）。

**UCURE**——固化度（degree of cure）速率：
```fortran
      SUBROUTINE UCURE(DOC, DOCRATEARRAY, NOEL, NPT, LAYER, KSPT,
     *   KSTEP, KINC, JPROC, CMNAME, NSTATV, STATEVOLD, STATEV,
     *   COORDS, TIME, DTIME, PNEWDT, TEMP, DTEMP, NFIELD, PREDEF,
     *   DPRED, NPROPS, PROPS, NIARRAY, I_ARRAY, NRARRAY, R_ARRAY,
     *   NCARRAY, C_ARRAY)
```
定义固化度 `DOC` 与速率数组 `DOCRATEARRAY`（含速率及其对温度、固化度的导数；Kamal 模型为例）。须 `INCLUDE 'ABA_PHCON_PARAM.INC'`（普适常数）。

### 损伤
**UDAMAGEMF**——平均场均匀化复合材料的宏/微观损伤：定义宏观损伤 `SDEGMACRO` 与各组元损伤 `SDEGMICRO(NPHASES)`；用 parameter 索引 `IMICROPROPS(I_PHASETYPE/I_SHAPE)`、`RMICROPROPS(I_VOLFRAC/I_AR)`（相类型 I_TYPE_MATRIX/INCLUSION/VOID；形状 I_SHAPE_SPHERE/CYLINDER/PENNY/OBLATE/PROLATE/ELLIPCYL）；经 utility `GETVRM_MF('SDEG', KPHASE, JPHASE2MAT, ARRAY, JARRAY, FLGRAY, JRCD, JMAC, JMATYP, SECLAYO, LACCFLG)` 取组元材料点量（SECLAYO/JPHASE2MAT/JMAC/JMATYP/LACCFLG 须原样传入）。
**UDMGINI**——自定义损伤起始准则：定义各失效机制指标向量 `FINDEX(NFINDEX)` 与断裂面法向 `FNORMAL(NDI,NFINDEX)`；可更新 STATEV 与能量量 SSE/SPD/SCD/SVD/SMD（仅影响能量输出）。

### 电磁（涡电流/磁静态）
三者均为块（nBlock）接口，用 parameter 索引 i_array/r_array/c_array：
- **UDECURRENT**——体电流密度矢量：`subroutine udecurrent(bodycurrent, predef, coords, nBlock, i_array, niarray, r_array, nrarray, c_array, ncarray)`；瞬态涡电流/磁静态按位置/时间，时谐涡电流按位置/频率/相位。
- **UDEMPOTENTIAL**——磁矢势：`subroutine udempotential(vecPot, coords, nBlock, ...)`；索引 `i_udempot_kstep/kinc/noel/currtyp/phase/proc`，`i_udempot_phase_real/imag`，过程 `i_proc_lf_th/lf_td/ms`。
- **UDSECURRENT**——面电流：`subroutine udsecurrent(surfacecurrent, coords, nBlock, ...)`；索引名前缀 `i_udsecurr_`，`i_currtyp_tangential`。

### 电化学电池族（多孔电极单元）
公共骨架：`uechemecd*(ecd*, dEcd*_dCSurfNorm, dEcd*_dT, dEcd*_dSol, dEcd*_dPress, overpoteta_*, [特有量], chargeDischarge, jmac, jMatyp, matlayo, laccFlag, cmname, cParticleName, kstep, lFlags, kinc, time, dtime, noel, npt, ntens, ndi, nshr, props, nprops, predef, dpredef, npredef, statev, statevOld, nstatev, Temp, dTemp, Press, coords, solutionvar, dsolutionvar, nSolutionVar, cSurfNorm, cAvgNorm, ..., i_array, niarray, r_array, nrarray, c_array, ncarray)`；额外 INCLUDE：`aba_tcs_param.inc`、`aba_phcon_param.inc`、`aba_solutionvarloc.inc`。
| 子程序 | 定义对象 | 特有传入量 |
| --- | --- | --- |
| **UECHEMECDBV** | Butler-Volmer 嵌入电流 `ecdbv` | `RSEI_BV`（SEI 膜阻）、`OCPBV`、`dOCPBVdCsurfNorm`、`ecdTotalOld`、`SEILPLFilmThick` |
| **UECHEMECDDISS** | 电极溶解老化电流 `ecddiss` | `epsS_diss`、`ocpDiss` |
| **UECHEMECDLPL** | 析锂（LPL）老化电流 `ecdlpl` | `filmResis` |
| **UECHEMECDSEI** | SEI 老化电流 `ecdsei` | `concEC_bulk`、`concEC_surf`、`ocpSEI`、`SEIResis` |
| **UECHEMECDSEIREFORM** | SEI 再生成电流 `ecdseir` | `ocpSEI` |
| **UEREF** | 开路电势（OCP）`ocp` 及 `docp_dCSurfNorm`、`docp_dT` | `ecdBVOld`（无 Press） |
| **UEIGENSTRAIN** | 各物理场本征应变 `dEigStrain` 及 `dEigStrain_dT`、`dEigStrain_dSol`、`iEigStrainAssemble` | （无 Press/cSurfNorm 之外的电化学量） |

### 用户单元
**UEL**：
```fortran
      SUBROUTINE UEL(RHS,AMATRX,SVARS,ENERGY,NDOFEL,NRHS,NSVARS,
     1 PROPS,NPROPS,COORDS,MCRD,NNODE,U,DU,V,A,JTYPE,TIME,
     2 DTIME,KSTEP,KINC,JELEM,PARAMS,NDLOAD,JDLTYP,ADLMAG,
     3 PREDEF,NPREDF,LFLAGS,MLVARX,DDLMAG,MDLOAD,PNEWDT,
     4 JPROPS,NJPROP,PERIOD)
```
- 核心任务：按 LFLAGS 定义 `RHS`（残差/载荷向量）、`AMATRX`（Jacobian/刚度/质量/阻尼矩阵）、更新 `SVARS`，必要时控制 `PNEWDT`；`ENERGY(8)` 能量输出。
- LFLAGS(1) 过程键：1,2 静力；11,12 直接积分动力；13 子空间动力；21 拟静力；31–33 传热；61 地应力；62–65 孔压扩散/应力；71–73 耦合温-位移；75–77 热电；102–104 热电-结构；91–95 模态/直接稳态动力。
- 分布载荷：`JDLTYP` 中 Un 为正整数 n、UnNU 为负整数 −n；`ADLMAG`/`DDLMAG` 给载荷总量/增量（UnNU 的载荷由 UELMAT/子程序内部处理，ADLMAG 对应项为零）；Riks 步 NRHS=2，RHS(·,2) 为增量载荷向量；所有力载荷必须以分布载荷形式传入。
- `MCRD` = 用户定义最大坐标数与 ≤3 的最大活动自由度两者之大；`PREDEF(K1,K2,K3)`：K1=1 增量末值/2 增量，K2=1 温度、≥2 场变量，K3 节点号。
- 隐式动力：PARAMS(1:3)=α,β,γ 积分算子参数；需把 t 时刻静态残差存入 SVARS（半增量残差还需前增量值）。

**UELMAT**——带 Abaqus 材料库的用户单元：签名同 UEL 末尾加 `MATERIALLIB`；循环积分点并调 utility `MATERIAL_LIB_MECH(materiallib, stress, ddsdde, stran, dstran, kintk, dvdv0, dvmat, defGrad, predef_loc, dpredef_loc, npredf, celent, coords_ip)` 取应力与 Jacobian；LFLAGS(1) 不支持的扰动过程（特征值屈曲、响应谱、瞬态模态动力、稳态动力、随机响应）不会调用。

**UELEMDRESP**——伴随设计灵敏度的单元设计响应：定义自定义应力/塑性应变不变量函数及其导数（`dresp_id`、`dresp_derivatives`），在该单元集全部材料点调用。

### 渐进单元激活（增材制造）
- **UEPACTIVATIONSETUP**：`subroutine uepactivationsetup(lop, epaName, epaElsetName, jActivatingElems, nActivatingElems, kstep, kinc, time, dtime)`——每次激活事件前调用，得激活单元列表。
- **UEPACTIVATIONVOL**：定义本增量加入单元的体积分数 `volFractAdded(*)`；可更新 `eigenstrains(*)`（局部取向时须按局部系给出）、`ori(3,3)`、`lFlags(4)`（=1 请求更新取向，仅实体单元首次加料时有效）、`svars`；传入 `volFract(*)`（上一增量总体积分数）、节点温度/场变量对值。可访问 event series 数据。
- **UEPACTIVATIONFACET**：部分单元激活时定义各 facet 新增面积分数 `DELTAAREAFACET(NELEMFACETS,NEVENTS)` 及其冷却积分点/暴露时间、内部切割自由面 `AREACUT` 系列；`VOLFRACT/VOLFRACTADDED` 同 VOL 版。（提取文本中该页接口签名行缺失，变量名以提取文本为准。）

### 热膨胀、外部数据库与场变量
**UEXPAN**——热/场膨胀应变：
```fortran
      SUBROUTINE UEXPAN(EXPAN,DEXPANDT,TEMP,TIME,DTIME,PREDEF,
     1 DPRED,STATEV,CMNAME,NSTATV,IARRAY)
```
定义热应变增量 `EXPAN(*)`（各向同性 1 个、正交 3 个、各向异性 6 个分量，直接分量在前）与 `DEXPANDT(*)`（对温度导数；场膨胀应变为标量且应置零）；`IARRAY(1)`=单元号、`IARRAY(2)`=孔压流体膨胀标志、`IARRAY(3)`=场变量号（0=热应变）；耦合温-位移分析中每材料点每迭代调用两次；热应变仅可弱依赖状态变量（其对 SDV 的导数不进 Jacobian）。

**UEXTERNALDB**——外部数据库/软件交互：`SUBROUTINE UEXTERNALDB(LOP,LRESTART,TIME,DTIME,KSTEP,KINC)`；按 LOP=0/1/2/3/4 在分析开始、增量始、增量末、分析末、重启动始调用；LOP=2 时应把重启动所需信息写外部文件；**不要**在其中调 XIT。

**UFIELD**——节点预定义场变量：`SUBROUTINE UFIELD(FIELD,KFIELD,NSECPT,KSTEP,KINC,TIME,NODE,COORDS,TEMP,DTEMP,NFIELD)`，定义 `FIELD(NSECPT,NFIELD)`；忽略直接指定的场值；可修改从结果文件读入的值；与 USDFLD 配合（UFIELD 的节点场值插值到材料点后可再被 USDFLD 修改）。

### 腔体流体
**UFLUID**——流体腔流体属性：`SUBROUTINE UFLUID(RHO,CP,CT,PNEWDT,ENER,PRESS,DPRESS,PRESSI,TEMP,DTEMP,TEMPI,TIME,DTIME,KSTEP,KINC,NONUM,FLNAME,LFLAG)`，定义密度 `RHO`、比热 `CP`、温胀系数 `CT`。
**UFLUIDCONNECTORLOSS**：`subroutine ufluidconnectorloss(ak1, ak2, coords, flow, rho, visc, dia, area, ndim, jelno, kStep, kInc, time, nIarray, i_array, nRarray, r_array, ncarray, c_array)`——定义流体连接器损耗系数 `ak1`、`ak2`（写），读流量/密度/粘度/管径/面积。

## 代码示例
```fortran
c     UCREEPNETWORK：Bergstrom-Boyce 模型（官方示例节选）
      A  = props(1)
      dm = props(2)
      C  = props(3)
      E  = props(4)
      dI1    = r_array(ir_creep_inv1crp)
      dLamb  = (dI1/three)**half
      sigmaB = r_array(ir_creep_qtild)
      dt     = r_array(ir_creep_timeinc)
      deq    = dt*A*(dLamb-one+E)**C*sigmaB**dm
      deqdi1 = deq*C/(dLamb-one+E)/dLamb/six
      deqdq  = dm*dt*A*(dLamb-one+E)**C*sigmaB**(dm-one)
      outputData(io_creep_equiv_creepinc)       = deq
      outputData(io_creep_deqcreepinc_dqtild)   = deqdq
      outputData(io_creep_deqcreepinc_dinv1crp) = deqdi1
c     其余导数置零
```
- **说明**：参数化数组接口的典型用法——材料常数读 props，运动学量读 r_array，结果与导数写 outputData；lend 标志（i_array(i_creep_lend)）区分增量起点/终点调用。

## 常见误区
- **UEL 中 Riks 步直接用力载荷**：Riks 分析所有力载荷必须经 Un/UnNU 分布载荷定义传入，否则无法组增量载荷向量 RHS(·,2)。
- **忘记 UEXTERNALDB 不能调 XIT**：在该子程序内调 XIT 属禁止行为。
- **UEXPAN 场膨胀应变给了非零 DEXPANDT**：场膨胀时应变的温度导数为标量且必须置零。
- **电化学子程序忘 include aba_solutionvarloc.inc**：solutionvar 索引（i_sol_phiS 等）将无定义。
- **UDAMAGEMF 改写传入的 JMAC/JMATYP 等**：这些变量须原样传给 GETVRM_MF，不可修改。

## 要点速记
1. 新型子程序认 parameter 索引数组（i_array/r_array/c_array/outputData），不要凭老接口习惯写固定参数。
2. UEL/UELMAT 的一切行为由 LFLAGS 驱动：先看 LFLAGS(1) 过程、再看 LFLAGS(3) 请求量。
3. 隐式动力 UEL 必须把上一时刻残差存入 SVARS，半增量残差还需更前一增量值。
4. UEXTERNALDB 用 LOP 五态管理外部文件与历史信息；LOP=2 写重启动数据。
5. 电化学族六子程序共享同一接口骨架，区别只在定义对象与少数特有传入量。
6. UEPACTIVATIONVOL 的 volFractAdded 是本增量"新加料"体积分数，不是总量。

## 关联
- **ch001**：UECHEMECD*/UEREF/UEIGENSTRAIN 的 What's New 条目与通用规则。
- **ch002**：DECURRENT（面/体电流密度的另一接口）与 UCOUPLEDCONSTRESP（同族全耦合本构）。
- **ch004**：UMAT（与 UELMAT 中 MATERIAL_LIB_MECH 对应的用户材料路径）、UMDFLUX（与 UEPACTIVATION 共用 event series）。
- **外部概念**：*USER ELEMENT、*UEL PROPERTY、*ELEMENT PROGRESSIVE ACTIVATION、Parallel Rheological Framework、Special-Purpose Techniques for Additive Manufacturing。
