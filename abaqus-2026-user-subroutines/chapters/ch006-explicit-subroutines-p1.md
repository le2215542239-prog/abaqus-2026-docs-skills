# Chapter 006: Abaqus/Explicit User Subroutines（1/2）

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：VDFLUX、VDISP、VDLOAD、VEXTERNALDB、VFABRIC、VFILM、VFRIC、VFRIC_COEF、VFRICTION、VHETVAL、VSDVINI、VUAMP、VUANISOHYPER_INV、VUANISOHYPER_STRAIN、VUCHARLENGTH、VUCREEPNETWORK、VUEL、VUEOS、VUEXPAN、VUFIELD、VUFLUIDEXCH、VUFLUIDEXCHEFFAREA、VUGENS、VUHARD、VUHYPER

## 核心要点
本章为 Abaqus/Explicit 用户子程序手册前半（VD–VUHY 字母区）。所有 V* 子程序均按 `nblock` 材料点/节点块批量调用（`do 100 km = 1, nblock`），头文件为 `vaba_param.inc`，材料名 `cmname` 以大写传入且不得以 `ABQ_` 开头。查本章时机：Explicit 中自定义载荷/边界、摩擦、幅值、材料模型（fabric/超弹/蠕变/硬化/EOS/壳截面）时。

## 关键概念
- **块式调用**：Explicit 的 V* 子程序一次处理 `nblock` 个点；数组第一维均为 nblock。
- **VEXTERNALDB**：与外部程序协同的钩子，`lOp` 区分调用时机（0=StartAnalysis … 6=EndAnalysis）。
- **VFRIC / VFRICTION**：接触对算法用 VFRIC；通用接触（general contact）只能用 VFRICTION。
- **VFRIC_COEF**：通用接触中仅定义摩擦系数 `fCoef`（含滑移率依赖），`fCoefDeriv` 不适用。
- **VUAMP**：用户自定义幅值，可定义导数/二阶导数/积分，并通过 `lFlagsDefine(iStopAnalysis/iConcludeStep)` 终止分析或结束步。
- **VUEL**：用户自定义单元，`lflags(iOpCode)` 区分质量（1）、内力+稳定时间增量（2）、外载（3）三种操作。
- **材料点删除**：VFABRIC/VUHYPER/VUANISOHYPER 中把指定删除状态变量置 0 即删除材料点（应力清零、不可复活，块结构不变，被删点后续传入零应力/零应变增量或冻结不变量）。

## 命令与 API

**载荷/边界/热**
- **VDFLUX** `(nblock,ndim,kStep,kIncr,stepTime,totalTime,jUid,amplitude,temp,curCoords,velocity,dirCos,jltyp,sname,value)`：非均匀分布热流密度；`jltyp`：0=面基载荷、1=BFNU、11–16=S1NU/SNEGNU…S6NU；amplitude 须在子程序内自乘。
- **VDLOAD** `(nBlock,ndim,stepTime,totalTime,amplitude,curCoords,vua,dirCos,jltyp,sname,value)`：非均匀分布载荷；`vua(*,*,1/2/3)`=速度/位移/上一增量末加速度；`jltyp`：1–3=BXNU–BZNU、20–28=PNU…PENU、41–43=PXNU–PZNU。
- **VDISP** `(nblock,nDof,nCoord,kstep,kinc,stepTime,totalTime,dtNext,dt,cbname,jBCType,jDof,jNodeUid,amp,coordNp,u,v,a,rf,rmass,rotaryI,rval)`：指定边界值；`jBCType` 0=位移（取 stepTime+dtNext 处位移）、1=速度（stepTime+dtNext/2 处平均速度）、2=加速度（stepTime 处值）。步首以 stepTime=−dt 调用一次建立初始速度。
- **VFILM** `(...,temp,field,curCoords,areaNode,jltyp,sname,h,sink)`：非均匀膜系数 `h` 与汇温度 `sink`；`jltyp` 0=节点/面基、11–16=F1NU…F6NU（热壳为 FNEGNU/FPOSNU）。
- **VHETVAL**：材料内部生热（如相变潜热），可更新 statev，是 VUMATHT 的轻量替代；支持热耦合连续体与 Eulerian 单元。提取文本中该页接口签名与「待定义变量」段缺失（仅余传入变量：cmname、stepTime/totalTime/dt、coordMp、density、props、tempOld/New、tempgradNew、fieldOld/New、stateOld 等）。
- **VSDVINI** `(nblock,jElem,nIntPt,nLayer,nSectPt,ndim,nStateV,cMName,coordMp,charLength,stateIni)`：定义初始 SDV 场。
- **VUTEMP** 见第 7 章。

**协同与幅值**
- **VEXTERNALDB** `(lOp,i_Array(niArray),r_Array(nrArray))`：`lOp`=0 StartAnalysis/1 StartStep/2 SetupIncrement/3 StartIncrement/4 EndIncrement/5 EndStep/6 EndAnalysis；`i_Array(i_int_iStatus)` 可置 0=Continue/1=TerminateStep/2=TerminateAnalysis；SetupIncrement 中可改 `r_Array(i_flt_dTime)` 与 `i_int_lWriteRestart`；并行进程间可用 MPI 通信聚集/散发数据。
- **VUAMP** `(ampName,time,ampValueOld,dt,nprops,props,nSvars,svars,lFlagsInfo,nSensor,sensorValues,sensorNames,jSensorLookUpTable,AmpValueNew,lFlagsDefine,AmpDerivative,AmpSecDerivative,AmpIncIntegral)`：`time(iStepTime/iTotalTime)`；`lFlagsInfo`：iInitialization/iRegularInc/ikStep；`lFlagsDefine`：iComputeDeriv/iComputeSecDeriv/iComputeInteg/iStopAnalysis/iConcludeStep；传感器值用 `vGetSensorValue('NAME',jSensorLookUpTable,sensorValues)` 读取；`svars` 用法同 (V)UEL。
- **VUFIELD** `(FIELD,NBLOCK,NFIELD,KFIELD,NCOMP,KSTEP,JFLAGS,JNODEUID,TIME,COORDS,U,V,A)`：定义节点场变量；逐个更新（NFIELD=1，KFIELD 指定序号）或同时更新（KFIELD=−1）；梁/壳/管节点每增量两次调用（`JFLAGS(i_ufld_kPass)`=1/2），第二遍定义截面其余点或梯度；`TIME(4)` 含 current/increment/period/total；U/V/A 各 8 分量（位移、转角、声压、温度及其导数，见 i_ufld_* 索引）。

**摩擦**
- **VFRIC**（接触对专用，不能用于 general contact；与软化切向行为不兼容）：定义 `fTangential(nFricDir,nContact)`（局部切向摩擦力，初始为零）；可更新 `statev(nStateVar,nSecNod)`；传入 `nContact`、`jConSecid`、`fStickForce`（维持粘结所需力，fTangential 第一分量须在 0 与 −fStickForce 之间，越界会噪声/不稳定）、`dSlipFric`、`fTangPrev`、`fNormal`、`frictionWork`、`lContType`（1=运动学/2=罚）、`dirCosSl/dirCosN`、`shape`、两侧温度/场变量等。局部 1 向为增量滑移方向，nFricDir=nDir−1。
- **VFRICTION**（仅通用接触）：定义 `fTangential(nFricDir,nBlock)`；`state(nStates,nNodState,nBlock)` 注意同一从节点可对应多个接触点（角部），同一增量可能被多次推进状态——建议用一个 SDV 记录当前增量号防重复更新；`jFlags(1..3)`=kStep/kInc/接触类型（1 点-面、2 边-边、3 点-解析刚面）；`rData(1..4)`=步时/总时/dt/摩擦耗散；`areaCont` 为该接触点分摊面积，摩擦应力=fTangential(1,k)/areaCont(k)。
- **VFRIC_COEF** `(fCoef,fCoefDeriv,nBlock,nProps,nTemp,nFields,iData,rData,surfInt,surfSec,surfMain,props,slipData,pressure,tempAvg,fieldAvg)`：定义摩擦系数 `fCoef(nBlock,2)`（1=主滑移向、2=副滑移向）；`slipData` 索引 i_SD_SlipRateMag=1…i_SD_Slip2=6；状态变量经指针访问：`ptrStateVariables = loc(rData(i_rfc_StateV))`，`iData(i_ifc_*)` 含 kStep/kInc/Kit/Node/nStateV/nFDir。

**材料**
- **VFABRIC** `(nblock,ndim,npt,layer,kspt,kstep,kinc,nstatev,nfieldv,nprops,lOp,jElem,stepTime,totalTime,dt,cmname,coordMp,charLength,props,density,braidAngle,fabricStrain,fabricStrainInc,tempOld,fieldOld,fabricStressOld,stateOld,tempNew,fieldNew,enerIntern, fabricStressNew,stateNew,enerInelas)`：织物名义应力本构（ndirStrain=3、nshr=1、ndirStress=2）；`lOp`：−2 初始化大初应变对应应力、−1 人工小应变瞬弹性（datacheck）、0 退火、1 正常更新；可通过 `fabricStrainInc(*,ndirStrain)` 定义厚度变化；剪应变为张量分量；材料名分发多模型示例见代码节。
- **VUANISOHYPER_INV**：不变量形式各向异性超弹；定义 `uDev`（仅 Mullins 效应需要）、`duDi(nblock,nInv)`、`d2uDiDi`（三角存储，`indx(i,j)=min+max*(max-1)/2`）、`stateNew`；传入 `sInvariant(nblock,nInv)`（枚举序：I1,I2,J 后接各纤维族伪不变量）、`zeta`（纤维族间方向点积）、`nFiber`。壳单元须另行定义横向剪切刚度。
- **VUANISOHYPER_STRAIN**：应变形式；传入修正 Green 应变 `ebar(nblock,ndir+nshr)` 与 `detu`(J)；定义 `uDev,duDe,duDj,d2uDeDe,d2uDjDj,d2uDeDj`；四阶张量按三角存储（ndir+nshr)(ndir+nshr+1)/2 个分量；页面附正交 Saint-Venant Kirchhoff 完整示例（链式法则由 E 转 Ē、J）。
- **VUHYPER**：各向同性超弹；传入 `bi1,bi2,detu`；定义 `u(km,1)`（偏量部分，Mullins 时需要）、`u(km,2)`（总能量，初应力时需要）、`duDi(1..3)`、`d2uDiDi(1..6)`；PRF 下按 `networkId` 分网络定义。页面附 neo-Hookean 完整示例（c10、d1，U=C10(I1−3)+D1⁻¹(J−1)²）。
- **VUCREEPNETWORK**：PRF 网络蠕变律；定义 `dg(*,i_deqcs)`（等效蠕变应变增量）及对 q、eqcs、I1c 的导数（i_DdeqcsDq/Deqcs/Di1c）；传入 `r_array`（左 Cauchy-Green 应变不变量 I1/I2/J）、`q`（等效偏 Kirchhoff 应力）、`p`（Kirchhoff 压力）、`eqcs`、`TrCc`、`networkid`；页面附幂律应变硬化完整示例。
- **VUHARD** `(nblock,jElem,kIntPt,kLayer,kSecPt,lAnneal,stepTime,totalTime,dt,cmname,nstatev,nfieldv,nprops,props,tempOld,tempNew,fieldOld,fieldNew,stateOld,eqps,eqpsRate, yield,dyieldDtemp,dyieldDeqps,stateNew)`：金属塑性各向同性/循环硬化；定义 `yield`（屈服应力或屈服面大小）、`dyieldDeqps(*,1)`（对等效塑性应变导数）、`dyieldDeqps(*,2)`（对塑性应变率）、`dyieldDtemp`（绝热/全耦合时需要）；`lAnneal=1` 为退火（Explicit 自动将应力/应变/状态清零）。提取文本中该页传入变量表截至于 cmname，其后 nstatev…eqpsRate 的说明缺失。
- **VUEOS** `(...,densityMean,refDensity,densityNew,dkk,Em, press,dPdRho,dPdEm,stateNew)`：Mie-Grüneisen 类状态方程 p(ρ,Em)；`dkk`=体积应变增量，`Em`=比内能；`dPdRho` 进稳定时间增量，`dPdEm` 进外层 Newton 迭代；页面附 USUP 线性 EOS 复现示例。
- **VUEXPAN** `(nblock,nDir,nShr,nExpanType,...,strainThInc,dStrainTherDT,stateNew)`：热膨胀；`nExpanType` 1=各向同性/2=正交/3=各向异性；定义热应变增量 `strainThInc` 与温度导数 `dStrainTherDT`（分量顺序：先正向后剪切，平面应力只取前 3 个）。
- **VUCHARLENGTH** `(...,jElType,jElem,totalTime,stepTime,dt,cmname,coordMp,coordNode,direct,T,props,field,stateOld,charLength)`：自定义特征单元长度（软化/损伤正则化用），默认值为几何平均（一阶元取跨元典型长度、二阶减半）；`jElType(1..3)`=形状(1 line…6 hex)/维数(1 2D、2 3D、3 轴对称、4 平面应力)/截面(1 solid…4 membrane)；结果传给同材料点的 VFABRIC/VUMAT/VUSDFLD/VUEOS；ncomp>1 时内置模型只用第一分量；先于 VUSDFLD 调用（VUSDFLD 的场变量改动此处不可见）；SC8R/SC8RT 节点顺序依堆叠方向。
- **VUGENS**：壳一般截面（`SHELL GENERAL SECTION`）本构；定义截面刚度对称部分 `ddndde`（三角存储，(ndir+nshr)×((ndir+nshr)×2+1)，须保守且对称化以保证稳定时间增量正确）、`forceNew/xmomNew`（3D 壳 (ndir+nshr)，轴对称 ndir+nshr=2）、`stateNew`；可更新 `enerInternNew/enerInelasNew`；传入 `strainInc`（含厚度应变，ndir+1+nshr）、`curvInc/curvNew`、`defgradOld/New`、`gamma`（横向剪切应变）、`thick`；不能用于 continuum shell；有横向剪切的壳须另行定义横向剪切刚度（可用 TVS DAMAGE 因子修改）。
- **VUEL** `SUBROUTINE VUEL(nblock,rhs,amass,dtimeStable,svars,nsvars,energy,nnode,ndofel,props,nprops,jprops,njprops,coords,mcrd,u,du,v,a,jtype,jElem,time,period,dtimeCur,dtimePrev,kstep,kinc,lflags,dMassScaleFactor,predef,npredef,jdltyp,adlmag)`：用户单元。`lflags(iOpCode)`：jMassCalc=1 填质量阵 `amass`（须对称，只填非零项）、jIntForceAndDtStable=2 填内力 `rhs` 与 `dtimeStable`（Courant 稳定上限）、jExternForce=3 填外载；`energy` 索引 iElPd=1 塑性耗散…iElDc=12 畸变控制能（动能不可改）；页面附 3D 桁架单元完整示例。

**流体交换**
- **VUFLUIDEXCH** `(nstatev,nfieldv,nprops,stepTime,totalTime,dt,jCavType,fluExchName,effArea,amplitude,props,lExchEnv,pcavNew,pcavOld,ctempNew,ctempOld,cvol,cmass,rMix,CpMix,DCpDtemp,field,stateOld, stateNew,rMassRate,rEneRate,DMassRateDPcav,DMassRateDTemp,DEneRateDPcav,DEneRateDTemp)`：自定义腔间质量流率/热能流率；正值=主腔→次腔；`jCavType` 1=液压/2=绝热气/3=等温气；`lExchEnv=1` 为与环境交换（负质量流率被忽略）；对两腔压力/温度的 4 组导数必须定义；amplitude 须自乘。
- **VUFLUIDEXCHEFFAREA** `(nblock,nprop,props,stepTime,totalTime,fluExchName,cMatName,lFabric,braidAngle,strain,origArea,pcav,ctemp,effArea)`：按材料点状态定义流体交换有效面积（泄漏）；仅限膜单元面；织物材料可按纱向名义应变与夹角变化（iFiberStrain1=1、iFiberStrain2=2、iFiberChangeAng=4）定义；effArea 传入时为当前面积，须更新为参与交换的面积。

## 代码示例
```fortran
C     VUHARD 核心骨架（页面接口节录）
      subroutine vuhard(
     * nblock, jElem, kIntPt, kLayer, kSecPt,
     * lAnneal, stepTime, totalTime, dt, cmname,
     * nstatev, nfieldv, nprops,
     * props, tempOld, tempNew, fieldOld, fieldNew,
     * stateOld, eqps, eqpsRate,
     * yield, dyieldDtemp, dyieldDeqps, stateNew )
      include 'vaba_param.inc'
      dimension props(nprops), eqps(nblock), eqpsRate(nblock),
     1 yield(nblock), dyieldDtemp(nblock), dyieldDeqps(nblock,2)
      do 100 km = 1,nblock
C       yield(km) = ...; dyieldDeqps(km,1)=...; dyieldDeqps(km,2)=...
100   continue
```
- **说明**：VUHARD 定义屈服应力（或屈服面大小）及其对等效塑性应变、应变率、温度的导数。

```fortran
C     按材料名分发多个用户材料模型（VFABRIC/VUANISOHYPER 等通用模式）
      if (cmname(1:4) .eq. 'MAT1') then
        call VFABRIC_MAT1(argument_list)
      else if (cmname(1:4) .eq. 'MAT2') then
        call VFABRIC_MAT2(argument_list)
      end if
```
- **说明**：cmname 以大写传入，测试材料名须用大写；子程序本身只作目录分发。

## 常见误区
- **忘记乘 amplitude**：VDFLUX/VDLOAD/VUFLUIDEXCH 的幅值只传入不自动生效，须在子程序内自乘。
- **fTangential 越界**：第一分量超出 [−fStickForce, 0] 区间会噪声或不稳定（弹性滑移恢复时 fStickForce 可为负，此时取正值才合理）。
- **VFRIC 用于 general contact**：不支持，须改用 VFRICTION 或 VFRIC_COEF。
- **VFRICTION 状态变量重复推进**：同一从节点多接触点时一增量内可能多次调用，须用 SDV 记录增量号去重。
- **VUEL 质量阵不对称或未算 dtimeStable**：质量阵必须对称；稳定时间增量算错直接影响 Courant 稳定。
- **超弹子程序用于壳却不定义横向剪切刚度**：Explicit 无法给默认值，必须另行定义。
- **超弹/Mullins 场景漏定义 u(km,1)**：仅含 Mullins 效应或初应力时才需对应分量，但不要混淆。

## 要点速记
1. V* 子程序全部块式调用，循环 `do 100 km=1,nblock`，数组第一维是 nblock。
2. 摩擦选型：接触对→VFRIC；通用接触→VFRICTION（整力）或 VFRIC_COEF（只给系数）。
3. VDISP 按 jBCType 区分位移/速度/加速度，三种类型返回值的时间点各不相同。
4. VEXTERNALDB 用 lOp 七态挂接外部程序，iStatus 可控终止步或分析。
5. VUAMP 可输出幅值的导数、二阶导数与积分，并可读传感器、触发 iStopAnalysis/iConcludeStep。
6. VUCHARLENGTH 先于 VUSDFLD 调用，其长度供给同材料点其他子程序与内置软化模型。
7. cmname 一律大写且禁用 ABQ_ 前缀；多材料模型用 cmname 分发。

## 关联
- **ch007**：VUINTERACTION、VUMAT、VUMATHT、VUMULLINS、VUSDFLD 等 Explicit 后半部分。
- **ch005**：UTEMP/UTRS/UHARD 等 Standard 对应版本。
- **ch008**：VGETPARTINFO、VGETSENSORVALUE 等工具例程与线程安全规则。
- **外部概念**：Courant 稳定条件、并行流变框架（PRF）、Mie-Grüneisen 状态方程、Coulomb 摩擦。
