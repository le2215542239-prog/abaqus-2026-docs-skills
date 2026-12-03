# Chapter 004: Abaqus/Standard User Subroutines（3/4）——UFLUIDCONNECTORVALVE 至 USETTLING

> 来源：Abaqus User Subroutines Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：UFLUIDCONNECTORVALVE、UFLUIDLEAKOFF、UFLUIDPIPEFRICTION、UGENS、UHARD、UHYPEL、UHYPER、UHYPER_STRETCH、UINTER、UINTFLUXGEN、UMASFL、UMAT、UMATHT、UMDFLUX、UMDFLUXSETUP、UMESHMOTION、UMIXMODEFATIGUE、UMOTION、UMULLINS、UPOREP、UPRESS、UPSD、URDFIL、USDFLD、USETTLING

## 核心要点
本章含全书最重要的子程序 UMAT（用户材料力学行为），以及超弹（UHYPER/UHYPER_STRETCH/UHYPEL）、硬化（UHARD）、Mullins 效应（UMULLINS）、界面（UINTER）、热材料（UMATHT）、移动热源（UMDFLUX）、自适应网格运动（UMESHMOTION）、疲劳裂纹扩展（UMIXMODEFATIGUE）、各类指定条件（UPRESS/UPOREP/UMASFL/UMOTION/UPSD）、结果文件读取（URDFIL）、场变量修改（USDFLD）与水力压裂沉浆（USETTLING）。查 UMAT 参数表直接看"命令与 API"。

## 关键概念
- **DDSDDE（材料 Jacobian）**：∂Δσ/∂Δε，Newton 收敛速度的最关键量；只影响收敛、不影响结果正确性；默认只用其对称部分，除非启用非对称求解。
- **PNEWDT**：建议新时间增量与当前增量之比；<1 放弃当前增量重试，>1 且收敛可放大步长；未选自动增量时 <1 直接终止作业。
- **并行流变框架 networkID**：UHYPER/UHYPER_STRETCH 配合 parallel rheological framework 时可区分各粘弹网络定义不同超弹模型（2025 FD01 增强）。
- **机械应变约定**：同一定义中含热膨胀时，传入 UMAT 的 STRAN/DSTRAN 已扣除热膨胀应变，可作为"弹性"应变输出。
- **element solution-dependent variables（svars）**：UMDFLUX/UEPACTIVATION* 在单元级更新的变量，区别于积分点级 STATEV。

## 命令与 API（按主题分组）

### UMAT——用户材料力学行为（核心）
```fortran
      SUBROUTINE UMAT(STRESS,STATEV,DDSDDE,SSE,SPD,SCD,
     1 RPL,DDSDDT,DRPLDE,DRPLDT,
     2 STRAN,DSTRAN,TIME,DTIME,TEMP,DTEMP,PREDEF,DPRED,CMNAME,
     3 NDI,NSHR,NTENS,NSTATV,PROPS,NPROPS,COORDS,DROT,PNEWDT,
     4 CELENT,DFGRD0,DFGRD1,NOEL,NPT,LAYER,KSPT,JSTEP,KINC)
```
**必须定义**：
- `DDSDDE(NTENS,NTENS)`：本构 Jacobian（Kirchhoff 应力增量对应变增量）；体积变化小时可近似为 Cauchy 应力形式；未启用非对称求解时仅对称部分生效。频域粘弹须定维 `DDSDDE(NTENS,NTENS,2)`，(:,:,1)=储能模量（刚度）、(:,:,2)=损耗模量（阻尼）。
- `STRESS(NTENS)`：传入增量初应力（Cauchy/真应力，已按刚体转动旋转），必须更新为增量末应力；混合单元全量形式时数组扩展：STRESS(NTENS+1) 只读、STRESS(NTENS+2)/(NTENS+3) 只写（体积应变能密度势相关量，具体表达式见原文）。
- `STATEV(NSTATV)`：传入增量初值（若 USDFLD/UEXPAN 已更新则为更新值），必须返回增量末值；有限应变下向量/张量状态变量须用 `DROT(3,3)` 自行旋转。
- `SSE, SPD, SCD`：弹性应变能、塑性耗散、蠕变耗散（比能），仅用于能量输出。
**耦合温-位移/热电-结构分析还需**：`RPL`（单位时间体积产热）、`DDSDDT(NTENS)`（应力增量对温度变化）、`DRPLDE(NTENS)`（RPL 对应变增量）、`DRPLDT`（RPL 对温度）。地应力/孔压-应力分析中孔压粘聚单元的 `RPL` 表示是否开放切向流体流动（0=无流，非零=开放且不可逆）。
**可更新**：`PNEWDT`（见关键概念）。
**传入信息**：`STRAN(NTENS)`/`DSTRAN(NTENS)`（机械应变/增量，有限应变为对数应变近似且已旋转）；`TIME(1)`=step time（增量初）、`TIME(2)`=total time；`DTIME`；`TEMP`/`DTEMP`；`PREDEF`/`DPRED`（场变量值/增量）；`CMNAME`（材料名，勿以 "ABQ_" 开头）；`NDI`/`NSHR`/`NTENS`(=NDI+NSHR)；`PROPS(NPROPS)`；`COORDS`；`DROT(3,3)`（小位移或随转基时为单位阵）；`CELENT`（特征单元长度，一阶元为跨元典型长度、二阶元为其一半、粘聚元为本构厚度）；`DFGRD0/DFGRD1(3,3)`（增量初/末变形梯度；小应变时 DFGRD1 为单位阵；梁与小应变壳不提供）；`NOEL,NPT,LAYER,KSPT,KINC`；`JSTEP(4)`（过程/NLGEOM/线性扰动标志数组）。
**分量次序**：直接分量在前、工程剪切分量在后（NDI 个直接 + NSHR 个剪切）；多材料用 `IF (CMNAME(1:4).EQ.'MAT1') THEN CALL UMAT_MAT1(...)` 分派（比较用大写）。
**注意事项**：几乎不可压材料优先用 UHYPER；UMAT 中不可压用罚法（体积模量约为剪切模量的 10²–10³ 倍量级，原文公式符号在提取文本中缺失）；杂交单元默认用 Lagrange 乘子压力替换 STRESS 压力并改 Jacobian（全量形式超弹可能收敛困难，另有替代全量格式）；壳/梁须自供横向剪切模量/刚度；带沙漏模式单元须给沙漏刚度（总刚度法）。官方强烈建议先在单单元模型上测试。

### 超弹与弹性
**UHYPER**（不变量形式）：
```fortran
      SUBROUTINE UHYPER(BI1,BI2,AJ,U,UI1,UI2,UI3,TEMP,NOEL,
     1 CMNAME,JFLAGS,NUMSTATEV,STATEV,NUMFIELDV,FIELDV,
     2 FIELDVINC,NUMPROPS,PROPS)
```
定义应变能 `U`（U(1)=偏量部分、U(2)=体积部分）及其导数 `UI1(3)`（一阶）、`UI2(6)`（二阶）、`UI3(6)`（三阶，三阶仅某些过程需要）；传入不变量 `BI1,BI2,AJ`；配合并行流变框架时接收网络标识以分网络定义模型（见 What's New 2025 FD01）。
**UHYPER_STRETCH**（主伸长形式）：
```fortran
      SUBROUTINE UHYPER_STRETCH(DLAMBDA,AJ,U,U1,U2,U3,U4,TEMP,NOEL,
     1 CMNAME,INCMPFLAG,NUMSTATEV,STATEVOLD,STATEV,NUMFIELDV,FIELDV,
     2 FIELDVINC,NUMPROPS,PROPS,I_ARRAY,NIARRAY,R_ARRAY,NRARRAY,C_ARRAY,NCARRAY)
```
定义 `U(2)` 及导数 `U1(4),U2(4),U3(4),U4(3)`（对主伸长 DLAMBDA 与 AJ 的各阶导数）；`INCMPFLAG` 不可压标志。
**UHYPEL**——用户定义超弹/弹性（hypoelastic 类）本构：用于壳/梁横向剪切能时须自供横向剪切模量；带沙漏模式单元须给沙漏刚度（总刚度法）。（本分配区间仅含"单元类型特殊考虑"页，接口签名行在提取文本中缺失，详见原文页面。）

### 硬化与 Mullins
**UHARD**：`SUBROUTINE UHARD(SYIELD,HARD,EQPLAS,EQPLASRT,TIME,DTIME,TEMP,DTEMP,NOEL,NPT,LAYER,KSPT,KSTEP,KINC,CMNAME,NSTATV,STATEV,NUMFIELDV,PREDEF,DPRED,NUMPROPS,PROPS)`——定义屈服应力 `SYIELD` 及 `HARD(1)`（对等效塑性应变 EQPLAS 的导数）、`HARD(2)`（对应变率 EQPLASRT）、`HARD(3)`（对温度）的硬化导数。
**UMULLINS**：`SUBROUTINE UMULLINS(NUMPROPS,PROPS,UMAXNEW,UMAXOLD,SEDDEV,ETA,DETADW,DMGDISSOLD,DMGDISSNEW,SENERNEW,NUMSTATEV,STATEV,TEMP,DTEMP,NUMFIELDV,FIELDV,FIELDVINC,CMNAME,LINPER)`——定义损伤变量 `ETA`（η）与 `DETADW`（dη/dŨ，Jacobian 需要，须准确）；可选更新 `DMGDISSNEW`、`SENERNEW`（仅输出用）；传入历史最大主应变能 `UMAXNEW/UMAXOLD` 与偏量主应变能 `SEDDEV`；不用默认 Ogden-Roxburgh 形式时使用。

### 界面与断裂
**UINTER**——用户界面本构（面基接触/粘聚）：
```fortran
      SUBROUTINE UINTER(STRESS,DDSDDR,DVISCOUS,DSTRUCTURAL,FLUX,
     1 DDFDDT,DDSDDT,DDFDDR,STATEV,SED,SFD,SPD,SVD,SCD,PNEWDT,RDISP,
     2 DRDISP,TEMP,DTEMP,PREDEF,DPRED,TIME,DTIME,FREQR,CINAME,SECNAME,
     3 MAINNAME,PROPS,COORDS,ALOCALDIR,DROT,AREA,CHRLNGTH,NODE,NDIR,
     4 NSTATV,NPRED,NPROPS,MCRD,KSTEP,KINC,KIT,LINPER,LOPENCLOSE,
     5 LSTATE,LSDI,LPRINT)
```
定义面力 `STRESS(NDIR)` 与切向刚度 `DDSDDR(NDIR,NDIR)`（相对位移 RDISP/DRDISP 的函数），热耦合时还有 `FLUX(2)` 及交叉导数 DDFDDT/DDSDDT/DDFDDR；频域粘弹给 `DVISCOUS`/`DSTRUCTURAL`。
**UMIXMODEFATIGUE**——混合模式疲劳裂纹扩展准则：定义 `DADN`（da/dN）；能量释放率形式传入 `GI/GII/GIII_MAX/MIN`，应力强度因子形式传入 `KI/KII/KIII_MAX/MIN`（整周最大/最小值）；每完成一个加载循环调用；可用于面基接触脆性界面脱粘与富集单元体材料裂纹。

### 热与质量扩散
**UMATHT**——热材料行为：`SUBROUTINE UMATHT(U,DUDT,DUDG,FLUX,DFDT,DFDG,STATEV,TEMP,DTEMP,DTEMDX,TIME,DTIME,PREDEF,DPRED,CMNAME,NTGRD,NSTATV,PROPS,NPROPS,COORDS,PNEWDT,NOEL,NPT,LAYER,KSPT,KSTEP,KINC)`——定义内能 `U` 及其导数 `DUDT`（对温度）、`DUDG(NTGRD)`（对温度梯度），热流 `FLUX(NTGRD)` 及 `DFDT`、`DFDG(NTGRD,NTGRD)`。
**UMDFLUX**——多个移动/静止热源（增材制造）：
```fortran
      subroutine umdflux(jFlags, amplitude, noel, nElemNodes,
     * iElemNodes, mcrd, coordNodes, uNodes, kstep, kinc, time, dt,
     * jlTyp, temp, npredef, predef, nsvars, svars, sol, dsol,
     * nIntp, volElm, volInt, nHeatEvents, flux, dfluxdT,
     * csiStart, csiEnd)
```
定义热事件数 `nHeatEvents`、各事件功率 `flux`（JT⁻¹，按点热源施加，不做体积积分）、`dfluxdT`、起止等参坐标 `csiStart(3,*)`/`csiEnd(3,*)`（静止时两者相等）；`dt(2)` 可更新建议时间增量比；`amplitude` 为 *DFLUX 上引用的幅值（无引用时为 1）。可访问 event series 数据（见 ch001）。
**UMDFLUXSETUP**：`subroutine umdfluxsetup(lop, cMBFNuElsetName, jFluxActiveElems, nFluxActiveElems, kstep, kinc, time, dt)`——给出当前活动通量单元列表与建议时间增量。
**UINTFLUXGEN**（2025 FD03 新）——多物理场内部产热：`subroutine uintfluxgen(fMech, dfMech_dT, dfMech_dSol, qHeat, dqHeat_dT, dqHeat_dSol, sources, dSources_dT, dSources_dSol, iSourceAssemble, cmname, kstep, lFlags, kinc, time, dtime, noel, npt, nDim, ntens, ndi, nshr, props, nprops, predef, dpredef, npredef, statev, statevOld, nstatev, Temp, dTemp, coords, solutionvar, dsolutionvar, nSolutionVar, i_array, niarray, r_array, nrarray, c_array, ncarray)`；定义机械耗散热 `fMech`、热流 `qHeat`、各物理场源 `sources` 及导数与装配标志 `iSourceAssemble`；仅用于支持电化学分析的过程。

### 流体连接器与管路
三个均为"写一个值、读流量/物性"的紧凑接口：
- **UFLUIDCONNECTORVALVE**：`subroutine ufluidconnectorvalve(valveOpening, coords, flow, rho, visc, dia, area, ndim, jelno, kStep, kInc, time, nIarray, i_array, nRarray, r_array, ncarray, c_array)`——定义阀门开度 `valveOpening`。
- **UFLUIDCONNECTORLOSS**（见 ch003）：定义损耗系数 ak1/ak2。
- **UFLUIDPIPEFRICTION**：`subroutine ufluidpipefriction(friction, flow, rho, visc, rough, dia, area, ndim, jelno, kstep, kinc, time, coords, niarray, i_array, nrarray, r_array, ncarray, c_array)`——定义管摩擦系数 `friction`（可读粗糙度 `rough`）。
- **UFLUIDLEAKOFF**：`SUBROUTINE UFLUIDLEAKOFF(PERM, PGRAD, DN, P_INT, P_BOT, P_TOP, ANM, TANG, TIME, DTIME, TEMP, DTEMP, PREDEF, DPRED, C_BOT, C_TOP, DC_BOT, DC_TOP, STATEV, NSTATV, NOEL, NPT, KSTEP, KINC)`（或 Q_BOT/Q_TOP 版本）——定义漏流系数，用于多孔介质/压裂的流体漏失。

### 指定条件与场
- **UPRESS**：`SUBROUTINE UPRESS(PRESS,KSTEP,KINC,TIME,NODE,COORDS)`——节点指定等效压力（静水/流体静力压力载荷）。
- **UPOREP**：`SUBROUTINE UPOREP(UW0,COORDS,NODE)`——初始孔隙压力 `UW0`。
- **UMASFL**：`SUBROUTINE UMASFL(FLOW,KFLOW,KSTEP,KINC,TIME,NODE,COORDS)`——对流/扩散传热的指定质量流率 `FLOW(KFLOW)`。
- **UMOTION**：`SUBROUTINE UMOTION(U,KSTEP,KINC,TIME,NODE,JDOF)`——腔辐射传热或稳态输运分析中的指定运动 `U`。
- **UPSD**：`SUBROUTINE UPSD(PSD,PSDR,PSDI,FREQ,KSTEP)`——随机响应载荷的功率谱密度频率函数，定义实部 `PSDR`、虚部 `PSDI`。
- **USDFLD**：`SUBROUTINE USDFLD(FIELD,STATEV,PNEWDT,DIRECT,T,CELENT,TIME,DTIME,CMNAME,ORNAME,NFIELD,NSTATV,NOEL,NPT,LAYER,KSPT,KSTEP,KINC,NDI,NSHR,COORD,JMAC,JMATYP,MATLAYO,LACCFLA)`——材料点级重定义场变量 `FIELD` 并可更新 `STATEV`、`PNEWDT`；配 GETVRM 类 utility（经 JMAC/JMATYP/MATLAYO/LACCFLA）读材料点数据；在其他材料子程序之前调用，更新结果随后传入它们。

### 网格运动与自适应
**UMESHMOTION**（ALE 自适应网格）：
```fortran
      SUBROUTINE UMESHMOTION(UREF,ULOCAL,NODE,NNDOF,
     * LNODETYPE,ALOCAL,NDIM,TIME,DTIME,PNEWDT,
     * KSTEP,KINC,KMESHSWEEP,JMATYP,JGVBLOCK,LSMOOTH)
```
定义约束节点网格位移/速度 `ULOCAL(NDIM)`（在 `ALOCAL` 局部系中，传入值为平滑算法结果；全部分量生效，不能选方向）；`LSMOOTH`=1 在施加约束后做表面平滑；可配 utility GETVRN（节点量）、GETVRMAVGATNODE（材料点量外推平均到节点，需先调 GETNODETOELEMCONN 取连接单元表）；`JMATYP/JGVBLOCK` 须原样传给这些 utility；`KMESHSWEEP` 当前扫描号。

### 结果文件与杂项
**URDFIL**：`SUBROUTINE URDFIL(LSTOP,LOVRWRT,KSTEP,KINC,DTIME,TIME)`——每个增量写结果文件后调用；`LSTOP`=1 终止分析；`LOVRWRT`=1 使当前增量可被后续覆盖；配 utility `POSFIL(KSTEP,KINC,ARRAY,JRCD)` 定位增量、`DBFILE(0,ARRAY,JRCD)` 顺序读记录（`ARRAY(513)` 与 `JRRAY(NPRECD,513)` EQUIVALENCE，按 record key 识别内容）。官方示例：Mises 应力（record key=12 的 ARRAY(3)）不再增长即停分析。
**UGENS**——壳截面广义应变-力关系：`SUBROUTINE UGENS(DDNDDE,FORCE,STATEV,SSE,SPD,PNEWDT,STRAN,DSTRAN,TSS,TIME,DTIME,TEMP,DTEMP,PREDEF,DPRED,CENAME,NDI,NSHR,NSECV,NSTATV,PROPS,JPROPS,NPROPS,NJPROP,COORDS,CELENT,THICK,DFGRD,CURV,BASIS,NOEL,NPT,KSTEP,KINC,NIT,LINPER)`；截面力/应变数组先存直接膜项、再剪切膜项、再直接与剪切弯曲项，活动分量数随单元类型而变（三维壳 6 个、轴对称壳 4 个）。
**USETTLING**（水力压裂砂浆沉降）：`SUBROUTINE USETTLING(KSTEP,KINC,NOEL,NPT,COORDS,NDIR,RHOS,RHOW,DIAMP,RMINGAPOVERDP,DCRACK,CVN,JTYPEFLUID,CONSK,ALPHA,TAU,EFFMU,CVTAKENASSOLID,GRAV,VM,VSET,TEMP,FIELD,STATEV,NFIELD,NSTATV,IVSETDIR,I_ARRAY,NIARRAY,R_ARRAY,NRARRAY,C_ARRAY,NCARRAY)`——定义沉降速度 `VSET`；`IVSETDIR`=1（默认）沿重力方向（建议只写 `VSET(1)` 给大小），=2 可在全局系任意定义（不平行裂缝面时会投影到缝面）；传入颗粒/流体密度 RHOS/RHOW、粒径 DIAMP、有效粘度 EFFMU 等。

## 代码示例
```fortran
c     UMAT 多材料分派（官方示例）+ URDFIL 停分析（节选）
      IF (CMNAME(1:4) .EQ. 'MAT1') THEN
         CALL UMAT_MAT1(argument_list)
      ELSE IF(CMNAME(1:4) .EQ. 'MAT2') THEN
         CALL UMAT_MAT2(argument_list)
      END IF
c     --- URDFIL: Mises 应力不再增长即终止 ---
      CALL POSFIL(KSTEP,KINC,ARRAY,JRCD)
      DO K1=1,999999
         CALL DBFILE(0,ARRAY,JRCD)
         IF (JRCD.NE.0) GO TO 110
         IF (JRRAY(1,2).EQ.12) THEN
            IF (ARRAY(3).GT.CURRMAX) CURRMAX=ARRAY(3)
         END IF
      END DO
 110  IF (CURRMAX.LE.OLDMAX) LSTOP=1
      OLDMAX=CURRMAX
      LOVRWRT=1
```
- **说明**：UMAT 借 CMNAME 大写比较分派多个材料模型；URDFIL 用 POSFIL/DBFILE 读结果文件记录（key=12 的 ARRAY(3) 为 Mises），峰值不增即 LSTOP=1，LOVRWRT=1 使结果文件不膨胀。

## 常见误区
- **DDSDDE 给错或不给**：结果仍可能对，但 Newton 收敛严重变慢；大体积变化+几何非线性必须用精确一致 Jacobian。
- **STRESS 忘记更新到增量末**：传入的是增量初值，只算增量不更新是致命错误。
- **有限应变忘记用 DROT 旋转张量状态变量**：应力应变已被 Abaqus 旋转，STATEV 中的张量量必须自己旋转。
- **UMAT 用于不可压超弹**：应优先用 UHYPER；UMAT 罚法体积模量过大会损失精度，杂交单元默认增量格式与全量超弹不一致。
- **PNEWDT<1 却未选自动时间增量**：作业直接终止，不是重试。
- **UMDFLUX 把 flux 当通量密度**：UMDFLUX 的 flux 单位是功率 JT⁻¹（点热源），不是 JT⁻¹L⁻²。

## 要点速记
1. UMAT 三件事：更新 STRESS、更新 STATEV、给准 DDSDDE。
2. 应力/应变/DDSDDE 分量次序：NDI 个直接分量在前，NSHR 个工程剪切分量在后。
3. CMNAME 比较一律大写；材料名不要以 "ABQ_" 开头。
4. 频域粘弹 DDSDDE 用三维数组：(:,:,1) 储能、(:,:,2) 损耗。
5. UMDFLUX 用 csiStart/csiEnd 等参坐标定义热源移动路径，静止时两者相等。
6. USDFLD 先于其他材料子程序调用，其 FIELD/STATEV 更新会被后续子程序看到。
7. URDFIL 配 POSFIL/DBFILE 可在分析中按结果文件内容决策停机。

## 关联
- **ch001**：通用规则（UMAT 的 CMNAME 大写比较、PNEWDT 语义）与 What's New（UHYPER networkID）。
- **ch002**：CREEP/HETVAL 等与 UMAT 的 STATEV 共享与调用次序；FRIC（UINTER 的摩擦替代路径）。
- **ch003**：UELMAT（单元级材料路径）、UECHEMECD*（UINTFLUXGEN 同族）。
- **外部概念**：*USER MATERIAL、*DEPVAR、Hybrid incompressible solid element formulation、Parallel Rheological Framework、ALE Adaptive Meshing。
