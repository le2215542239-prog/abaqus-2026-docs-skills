# Chapter 007: Abaqus/Explicit User Subroutines（2/2）

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：VUINTER、VUINTERACTION、VUMAT、VUMATHT、VUMULLINS、VUSDFLD、VUSUPERELASHARDMOD、VUTEMP、VUTRS、VUTRSNETWORK、VUVISCOSITY、VWAVE

## 核心要点
本章为 Abaqus/Explicit 用户子程序手册后半（VUI–VW 字母区），核心是 VUMAT（用户材料）与界面本构（VUINTER/VUINTERACTION），另有热材料、Mullins 软化、场变量重定义、超弹硬化、温度/移位、粘度与 Aqua 波浪。所有子程序按 nblock 块调用，头文件 `vaba_param.inc`。

## 关键概念
- **VUMAT**：Explicit 用户材料子程序，块式更新应力与状态变量；通过 `jInfoArray` 取积分点/层号等信息。
- **EFFMOD 参数**：`*USER MATERIAL` 指定 EFFMOD 时，VUMAT 须在 `dtArray(2:nblock+1)` 填剪切模量、`dtArray(nblock+2:2*nblock+1)` 填体积模量，直接控制稳定时间增量（防止高非线性材料自动模量估计不保守）。
- **材料点删除**：删除状态变量置 0 → 应力清零删除；块结构不变，被删点后续传零应力/零应变增量；不可复活。
- **VUINTER vs VUINTERACTION**：VUINTER 用于接触对（contact pair）界面力学/热本构；VUINTERACTION 用于通用接触，按「跟踪厚度（tracking thickness）」筛出 proximity point。
- **VUSDFLD**：在材料点局部重定义场变量（FV）并更新 SDV；改动仅对本增量材料点有效，节点场变量不受影响；历史依赖须用 SDV 实现。
- **显式解依赖**：VUSDFLD 等只在增量开始处取材料点量，本增量内结果不影响材料属性（显式格式，稳定步长通常足够小）。

## 命令与 API

**VUMAT** — `subroutine vumat(nblock, ndir, nshr, nstatev, nfieldv, nprops, jInfoArray, stepTime, totalTime, dtArray, cmname, coordMp, charLength, props, density, strainInc, relSpinInc, tempOld, stretchOld, defgradOld, fieldOld, stressOld, stateOld, enerInternOld, enerInelasOld, tempNew, stretchNew, defgradNew, fieldNew, stressNew, stateNew, enerInternNew, enerInelasNew)`。必定义 `stressNew(nblock,ndir+nshr)`、`stateNew`；可更新 `enerInternNew/enerInelasNew`。`jInfoArray` 索引：i_info_AnnealFlag=1（退火标志，=1 时 Explicit 自动清零应力/应变/状态）、i_info_Intpt=2、i_info_layer=3、i_info_kspt=4、i_info_effModDefn=5（=1 须定义体积/剪切模量）、i_info_ElemNumStartLoc=6（经 `ptrjElemNum = loc(jInfoArray(iElemNumStartLoc))` 取单元号数组）。`dtArray(1)` 为时间增量。传入 `strainInc`（应变增量）、`relSpinInc`（共旋系相对转动增量，3D 存 3 分量、2D 存 1 分量）、`stretchOld/New`、`defgradOld/New`（3D 存 9 分量、2D 存 5 分量）。VUMAT 应力率与内置模型（连续体多用 Jaumann 率）公式不同，仅在材料点有限转动伴随有限剪切时差异显著。页面附随动硬化 J2 塑性弹性预测-径向返回完整示例（statev 存背应力 4 分量+等效塑性应变）。

**VUINTER**（接触对界面本构）— `subroutine vuinter(sfd, scd, spd, svd, stress, fluxSec, fluxMain, sed, statev, kStep, kInc, nFacNod, nSecNod, nMainNod, nSurfDir, nDir, nStateVar, nProps, nTemp, nPred, numDefTfv, jSecUid, jMainUid, jConMainid, timStep, timGlb, dTimCur, surfInt, surfSec, surfMain, rdisp, drdisp, drot, stiffDflt, condDflt, shape, coordSec, coordMain, alocaldir, props, areaSec, tempSec, dtempSec, preDefSec, dpreDefSec, tempMain, dtempMain, preDefMain, dpreDefMain)`。必更新 `stress(nDir,nSecNod)`（局部系界面应力：正法向应力=压入面的压力；正剪应力沿局部切向）；可更新 `fluxSec/fluxMain`（正=流入表面，两面不必相等相反，可模拟摩擦生热与差异加热）、`sed`（弹性应变能密度→ALLSE）、`sfd/scd/spd/svd`（摩擦/蠕变/塑性/粘性耗散增量→SFDR、ALLFD/ALLCD/ALLPD/ALLVD，仅影响输出）。`rdisp`：法向相对位移（正=穿透、负=分离）及切向累积滑移；`drot(2,2,*)` 为切向增量旋转阵（用于旋转向量/张量状态变量，rdisp 切向分量调用前已旋转）；`stiffDflt/condDflt` 为默认罚刚度（FL⁻³）与默认罚导热（Jθ⁻¹T⁻¹）；解析刚面时 rdisp/drdisp/drot 置 `r_MaxVal`，对应 alocaldir 无效。局部 1 向=接触法向；解析柱面 2 向=母线方向、回转面 3 向=环向。

**VUINTERACTION**（通用接触界面本构）— 提取文本中该页接口签名块缺失（表格抽取丢失），变量清单完整：必更新 `stress`（局部系界面应力）；可更新 `fluxSec/fluxMain`、`state(nStates,nNodState,nBlock)`、`sed/sfd/scd/spd/svd`（同 VUINTER，状态变量仅适用 node-to-face 接触）。只读变量：`nBlock`（proximity point 数）、`nBlockAnal/nBlockEdge`、`nNodState/nNodSec/nNodMain`（1=点-面/点-解析刚面，2=边-边；主面节点数：解析 1、边 2、2D 面片 2、3D 面片 4）、`nDir`、`nStates/nProps/nTemp/nFields`、`jFlags(1..3)`=kStep/kInc/接触类型（1 点-面、2 边-边、3 点-解析刚面）、`rData(1..4)`=步时/总时/dt/跟踪厚度、`jSecUid/jMainUid`、`props`、`penetration`（正=穿透）、`drDisp`、`dRot`（当前未定义）、`stiffDef/condDef`（默认罚刚度/罚导热）、`dircos(nDir,nDir,nBlock)`（局部系方向余弦，1 向=法向）、`coordSec/coordMain`、`areaProx`（proximity 点分摊面积，法向接触力=stress(1,k)*areaProx(k)）、`shapeSec/shapeMain`、两侧 `temp*/dTemp*/field*/dField*`。同一从节点可有多个 proximity point（主面角部常见），SDV 重复推进问题与 VFRICTION 相同，建议用 SDV 记录增量号去重。跟踪厚度外的表面部分本增量不传入。

**VUMATHT** — `subroutine vumatht(nblock, nElem, nIntPt, nLayer, nSectPt, ntgrad, nstatev, nfieldv, nprops, cmname, stepTime, totalTime, dt, coordMp, density, props, tempOld, fieldOld, stateOld, enerThermOld, tempNew, tempgradNew, fieldNew, stateNew, fluxNew, enerThermNew, dEnerThDTemp, condEff)`：热材料本构（全耦合热-应力）。定义热流 `fluxNew(nblock,ntgrad)`、内能 `enerThermNew`、`dEnerThDTemp(*,1/2)`（对温度/温度增量率导数）、`condEff`（有效导热系数，进热稳定时间增量估计 Δt≈ρc·l²/(2k) 量级）。页面附各向同性 Fourier 导热+常比热完整示例（props(1)=k，props(2)=c）。

**VUMULLINS** — `subroutine vumullins(nblock, jElem, kIntPt, kLayer, kSecPt, cmname, nstatev, nfieldv, nprops, props, tempOld, tempNew, fieldOld, fieldNew, stateOld, enerDamageOld, uMaxOld, uMaxNew, uDev, eta, detaDuDev, stateNew, enerDamageNew)`：Mullins 软化；定义损伤变量 `eta(nblock)` 与 `detaDuDev`（对未损伤材料偏量应变能密度 U 的导数——主材料为超弹时；hyperfoam 时对总应变能；进稳定时间增量）；传入 `uMaxOld/uMaxNew`（历史最大主应变能密度）、`uDev`；`enerDamageNew` 仅用于输出（可总量或增量式定义）。材料点删除规则同 VUHYPER（删除后冻结应变能值）。

**VUSDFLD** — `subroutine vusdfld(nblock, nstatev, nfieldv, nprops, ndir, nshr, jElem, kIntPt, kLayer, kSecPt, stepTime, totalTime, dt, cmname, coordMp, direct, T, charLength, props, stateOld, stateNew, field)`：定义 `field(nblock,nfieldv)`（材料点场变量，入参为节点插值的增量末值）并更新 `stateNew`。材料点数据经 `VGETVRM('VAR',rData,jData,cData,jStatus)` 获取（S、PE、PEEQ、MISES、SDEG、各损伤起始准则等键）。注意：VUSDFLD 的剪应变是张量分量，而 Standard 的 USDFLD 用工程剪应变。页面附损伤弹性模型示例（模量随最大拉应变退化，EPSMAX 存为 SDV）。

**VUSUPERELASHARDMOD** — `subroutine vusuperelashardmod(nblock, jElem, kIntPt, kLayer, kSecPt, stepTime, totalTime, dt, cmname, nstatev, nfieldv, nprops, props, tempOld, tempNew, fieldOld, fieldNew, stateOld, CAS, CSA, eqps, RefT, EmodARef, EnuARef, EmodSRef, EnuSRef, SsASRef, SfASRef, SsSARef, SfSARef, EmodA, EnuA, EmodS, EnuS, SsAS, SfAS, SsSA, SfSA, stateNew)`：超弹性形状记忆合金硬化的 Explicit 块式版本；定义奥氏体/马氏体模量与泊松比（EmodA/EnuA/EmodS/EnuS）及四个相变应力（SsAS/SfAS/SsSA/SfSA），各量均有对应参考值传入；另传入加卸载 σ-T 斜率 CAS/CSA、等效塑性应变 eqps、参考温度 RefT。

**VUTEMP** — `SUBROUTINE VUTEMP(TEMP, NBLOCK, NCOMP, NFIELD, KSTEP, JFLAGS, JNODEUID, TIME, FIELD, COORDS, U, V, A)`：节点指定温度。梁/壳/管节点每增量两次调用（`JFLAGS(i_utmp_kPass)`=1/2）：第二遍定义截面其余点温度或截面梯度（3D 梁 2 个梯度、2D 梁/壳 1 个）。`TIME(4)`：Current/Increment/Period/Total；U/V/A 各 7 分量（平动 3、转动 3、声压 1 及其导数，索引 i_utmp_*）。TEMP 传入时为上一增量温度值。

**VUTRS** — `subroutine vutrs(nblock, nstatev, nfieldv, nprops, stepTime, totalTime, dt, cmname, props, density, coordMp, tempOld, fieldOld, stateOld, tempNew, fieldNew, shift, stateNew)`：时域粘弹性温度-时间移位函数；定义 `shift(k,1)`（增量开始）与 `shift(k,2)`（增量结束），Explicit 对 ln(A) 在增量内做线性平均近似；任一元素 ≤0 则不施加时间移位（注意与 Standard UTRS 不同，后者会出错终止）。场变量可先经 VUSDFLD 重定义。

**VUTRSNETWORK** — 同上但按 PRF 网络：`subroutine vutrsnetwork(nblock, networkID, ..., nIarray, i_array, nRarray, r_array, shift, stateNew)`；`shift(k,io_trs_shift_begin)`/`shift(k,io_trs_shift_end)`（参数 io_trs_shift_begin=1、io_trs_shift_end=2）；`i_array/r_array` 当前未使用。页面附 WLF 移位函数示例。

**VUVISCOSITY** — `subroutine vuviscosity(nblock, jElem, kIntPt, kLayer, kSecPt, stepTime, totalTime, dt, cmname, nstatev, nfieldv, nprops, props, tempOld, tempNew, fieldOld, fieldNew, stateOld, shrRate, viscosity, stateNew)`：按等效剪切应变率 `shrRate` 定义材料粘度 `viscosity`（单位 FL⁻²T）。页面附 Cross 粘度模型完整示例：η=η0/(1+(λγ̇)^(1−n))，props=(η0, λ, n)。

**VWAVE** — `subroutine vwave(fWaveSurf, fUnsteadyVel, fFluidAcc, fUnsteadyPress, fUnsteadyDPressDZ, ScaleSteady, ScaleUnsteady, kStep, kInc, nblock, ndim, nprops, naquaconst, nwindconst, nstatevar, nfieldvar, iElemType, iLoadType, sname, lUpdFluidVar, Coord, Velocity, StateVar, FieldVar, DirVec, AquaSteadyConstants, WindConstants, fSteadyVel, Props, dt, timeTotal, timeStep)`：Abaqus/Aqua 用户自定义波浪（Explicit 版）。两次调用结构：`lUpdFluidVar=j_upd_FreeSurf(0)` 第一遍在节点更新瞬时波面 `fWaveSurf`（可更新 StateVar）；第二遍按 `j_upd_FluidVarBuoyancy(1)` 更新 `fUnsteadyPress/fUnsteadyDPressDZ`、`j_upd_FluidVarDrag(2)` 更新 `fUnsteadyVel`、`j_upd_FluidVarInertia(3)` 更新 `fFluidAcc`。稳态/非稳态部分分别由 `ScaleSteady/ScaleUnsteady` 缩放（阻力载荷时取载荷数据线幅值，其余默认 1）。`iLoadType` 识别载荷：j_lcr_PB=51、DragFDD=53…DragFI2=62（分布）、j_ccr_TSB=1002…DragTSI=1006（集中）；`DirVec` 为线元切向或面法向，其模为外径/过渡截面积/节点面积（视载荷与单元类型而定）。

## 代码示例
```fortran
C     VUMAT 头部：jInfoArray 解码与单元号指针（页面接口节录）
      parameter (i_info_AnnealFlag = 1,
     *     i_info_Intpt    = 2,
     *     i_info_layer    = 3,
     *     i_info_kspt     = 4,
     *     i_info_effModDefn = 5,
     *     i_info_ElemNumStartLoc = 6)
      pointer (ptrjElemNum, jElemNum)
      dimension jElemNum(nblock)
      lAnneal = jInfoArray(i_info_AnnealFlag)
      iLayer  = jInfoArray(i_info_layer)
      kspt    = jInfoArray(i_info_kspt)
      intPt   = jInfoArray(i_info_Intpt)
      iUpdateEffMod = jInfoArray(i_info_effModDefn)
      iElemNumStartLoc = jInfoArray(i_info_ElemNumStartLoc)
      ptrjElemNum = loc(jInfoArray(iElemNumStartLoc))
```
- **说明**：VUMAT 开头固定解码 jInfoArray；i_info_effModDefn=1 时须在 dtArray 中返回剪切/体积模量。

```fortran
C     VUMATHT 示例：各向同性导热 + 常比热（props(1)=k, props(2)=c）
      do km = 1, nblock
         do i = 1, ntgrad
            fluxNew(km, i) = -cond*tempgradNew(km,i)
         end do
         condEff(km) = cond
         if (totalTime .eq. zero) then
            dEnerTh = specHeat*(tempNew(km) - tempZero)
         else
            dEnerTh = specHeat*(tempNew(km) - tempOld(km))
         end if
         enerThermNew(km) = enerThermOld(km) + dEnerTh
         dEnerThDTemp(km,1) = specHeat
         dEnerThDTemp(km,2) = zero
      end do
```
- **说明**：Fourier 定律更新热流，并给出内能、其对温度导数与有效导热系数。

## 常见误区
- **VUMAT 高非线性材料不设 EFFMOD**：自动有效模量估计可能不保守，导致稳定时间增量过大、计算失稳。
- **VUSDFLD 期望改节点场变量**：改动仅限材料点且每增量恢复为插值；历史依赖必须存入 SDV。
- **混淆 VUSDFLD 与 USDFLD 剪应变约定**：VUSDFLD 用张量分量，USDFLD 用工程分量。
- **VUTRS 与 UTRS 对非法移位值行为不同**：Explicit 中 shift≤0 只是不施加移位，不会报错；Standard 会终止。
- **VUINTER/VUINTERACTION 热流只定义一面**：两面 flux 都必须指定，且不必相等相反。
- **解析刚面主面使用 rdisp/alocaldir 前不检查 r_MaxVal**：远离主面的从节点这些量无效。

## 要点速记
1. VUMAT 必定义 stressNew 与 stateNew；能量 enerInternNew/enerInelasNew 应更新否则能量平衡图不准。
2. 界面本构选型：接触对→VUINTER；通用接触→VUINTERACTION。
3. VUMATHT 须同时给 fluxNew、enerThermNew、dEnerThDTemp、condEff 四组量。
4. VUMULLINS 的 detaDuDev 进稳定时间增量，不可随意给零。
5. VUTEMP/VUFIELD 对梁壳管节点两次调用，勿遗漏第二遍的截面梯度。
6. VWAVE 用 lUpdFluidVar 分支处理波面/浮力/阻力/惯性四类更新。
7. 材料点删除标志置 0 即删，不可复活，块结构不变。

## 关联
- **ch006**：VFRIC/VFRICTION（摩擦，与 VUINTER 界面本构互补）、VUHARD、VUHYPER、VUFIELD。
- **ch005**：UTRS/UTEMP/USUPERELASHARDMOD 等 Standard 对应版本。
- **ch008**：VGETVRM、VGETPARTINFO 等工具例程。
- **外部概念**：Jaumann 应力率、径向返回算法、并行流变框架、Abaqus/Aqua 波浪载荷。
