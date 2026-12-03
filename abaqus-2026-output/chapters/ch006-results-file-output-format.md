# Chapter 006: File Output Format / Results File Output Format

> 来源：Abaqus Output Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Results File（记录格式）、Records Written for Any File Output Request、Record per Eigenvalue、Records per Increment、Element/Node/Modal/Element Matrix/Energy/Contour Integral/Crack Propagation/Surface/Cavity/View Factor/Radiation/Section 各记录、Procedure type keys、Accessing the Results File Information、Utility Routines for Accessing the Results File

## 核心要点
本章定义 Abaqus results file（.fil）的完整记录格式（record key 体系）与 Fortran 访问例程（INITPF/DBRNU/DBFILE/DBFILW/POSFIL）。编写读取 .fil 的后处理程序或解析二进制结果文件时查本章。

## 关键概念
- **记录结构**：每条记录 = [记录长度, record type key, 属性…]；所有字等长（双精度 8 字节），整型/浮点/字符同长。
- **record key**：标识记录内容的整数键（如 1900 单元定义、101 位移、11 应力、2000 增量头、2001 增量结束）。
- **512 字分块**：二进制格式每增量按 512 字块写出，末块不足时 record 2001 补零；ASCII 格式补满 80 字符逻辑记录后加一条 80 空白记录。
- **单元相关属性**：应力分量数目/次序依单元类型而变（查 Abaqus Elements Guide）；稳态动态复数值按"全部实部后全部虚部"存储。
- **procedure type key**：record 2000 中标识分析步类型的整数（见参考表）。

## 命令与 API
**Fortran 访问例程（必须用 Abaqus 数据管理例程读 .fil）：**

| 例程 | 接口 | 作用 |
| --- | --- | --- |
| INITPF | `CALL INITPF(FNAME,NRU,LRUNIT,LOUTF)` | 初始化；FNAME 为根名（CHARACTER*80）；LRUNIT(2,NRU)：(1,K)=Fortran 单元号（8=.fil，15–18 或 >100），(2,K)=2 二进制/1 ASCII；LOUTF≠0 时写 .fin 输出文件 |
| DBRNU | `CALL DBRNU(JUNIT)` | 设定当前读取的 results file 单元号；须在首个 DBFILE 之前调用 |
| DBFILE | `CALL DBFILE(LOP,ARRAY,JRCD)` | 读下一条记录；LOP=0 读、LOP=2 回绕（须先读到 EOF）；JRCD≠0 表示 EOF；ARRAY 一般 500 字够（用户单元/大子结构例外）；URDFIL 中可调 |
| DBFILW | `CALL DBFILW(LOP,ARRAY,JRCD)` | 以 .fil 格式写记录到 unit 9（.fin）；JRCD：0 成功/1 失败 |
| POSFIL | `CALL POSFIL(NSTEP,NINC,ARRAY,JRCD)` | 仅 Standard；定位到指定 step/increment（0=首个可用），返回 record 2000 值；只能前进不能后退；URDFIL 中可调 |

编译链接：`abaqus make job=postproc`（程序须以 `SUBROUTINE ABQMAIN` 开头，不得含 PROGRAM 语句），运行 `abaqus postproc`。含 `aba_param.inc` 以自动适配单/双精度（定义 NPRECD=1/2）。合并多次运行的 .fil 用 `abaqus append`；二进制转 ASCII 用 `abaqus ascfil`。

## 代码示例
```fortran
      SUBROUTINE ABQMAIN
      INCLUDE 'aba_param.inc'
      CHARACTER*80 FNAME
      DIMENSION ARRAY(513),JRRAY(NPRECD,513),LRUNIT(2,1)
      EQUIVALENCE (ARRAY(1),JRRAY(1,1))
      FNAME='TEST'
      NRU=1
      LRUNIT(1,1)=8
      LRUNIT(2,1)=2
      LOUTF=0
      CALL INITPF(FNAME,NRU,LRUNIT,LOUTF)
      JUNIT=8
      CALL DBRNU(JUNIT)
      STRESS=0.
      DO 100 K1=1,99999
        CALL DBFILE(0,ARRAY,JRCD)
        IF(JRCD.NE.0) GO TO 110
        KEY=JRRAY(1,2)
        IF(KEY.EQ.1) THEN          ! 单元头记录：取单元/积分点/截面点号
          JEL=JRRAY(1,3)
          JPNT=JRRAY(1,4)
          JSPNT=JRRAY(1,5)
        ELSE IF(KEY.EQ.12) THEN    ! Standard 应力不变量记录
        ELSE IF(KEY.EQ.75) THEN    ! Explicit Mises 应力记录
          IF(ARRAY(3).GT.STRESS) THEN
            STRESS=ARRAY(3); KEL=JEL; KPNT=JPNT; KSPNT=JSPNT
          END IF
        END IF
  100 CONTINUE
  110 CONTINUE
      WRITE(6,120) KEL,KPNT,KSPNT,STRESS
  120 FORMAT(5X,'ELEMENT',I5,5X,'POINT',I4,5X,'SECTION POINT',
     1 I4,5X,'STRESS',1PG12.3)
      STOP
      END
```
- **说明**：官方示例——扫描 results file 全部记录，用 record key 1（element header）、12（SINV，Standard）、75（MISES，Explicit）找出最大 von Mises 应力及其位置。通过 EQUIVALENCE 用 JRRAY 读整型属性、ARRAY 读浮点。

## 参考表
**任何输出请求都写的记录：**

| key | 内容 |
| --- | --- |
| 1900 | 单元定义（单元号、类型 A8、节点列表；Explicit 退化单元按三角/四面体/楔形写出，如 C3D8R→C3D6） |
| 1901 | 节点定义（节点号+坐标） |
| 1902 | 激活自由度位置（各 DOF 在节点数组中的位置，未激活为 0） |
| 1910/1911 | 子结构 enter/leave 记录 |
| 1921 | 输出请求头（输出类型标志 0 单元/1 节点/2 模态/3 单元集能量，集名，单元类型） |
| 1922 | 作业头（Abaqus 版本、日期、时间、单元/节点总数、典型单元长度） |
| 1931/1933 | 节点集/单元集定义（Explicit 只写模型定义中的集） |
| 1940 | 标签引用 |

**每增量/每特征值记录：**

| key | 内容 |
| --- | --- |
| 1980 | Modal：特征值号、特征值、广义质量、复合阻尼、各 DOF 参与因子与有效质量（buckling 步不写广义质量；复特征值步不写此记录） |
| 2000 | 增量头：总时间、step 时间、蠕变率比、解相关幅值、procedure type key、step/increment 号、线性摄动标志、Riks LPF、频率、时间增量、step 子标题 |
| 2001 | 增量结束（无属性；二进制补零凑满 512 字块） |

**单元输出记录（节录；record 1 为 element header：单元/节点号、积分点号、截面点号、位置标识 0–5、rebar 名、NDI、NSHR、NDIR、NSFC）：**
11-S 应力、12-SINV 应力不变量（Mises/Tresca/静水压/第三不变量）、13-SF 截面力、14-ENER 能量密度、21-E 总/无穷小应变、22-PE 塑性应变（Standard 带 PEEQ+AC YIELD 标志）、23-CE 蠕变、24-IE 非弹性、25-EE 弹性、27-STH、28-HFL、29-SE、30-DG 变形梯度（NDI+2×NSHR 排列）、61-STATUS、73-PEEQ、74-PRESS、75-MISES、79-RATIOC/ERV、80-AMPCU、83-SSAVG、85-局部方向记录（仅前两方向）、86-ALPHA、87-UVARM、88-THE、89-LE、90-NE、91-ER；主值记录 401-SP、403-EP、404-NEP、405-LEP、411-PEP 等（NDI=1 时分量数=NDI+NSHR，NDI=2 仅面内）；连接器 495–563（CTF/CEF/CVF/…/CALPHAF）；cohesive 252-DMICRT、235-SDEG；等效刚体 52–59（XC/UC/VC/HC/HO/RI/MASS/VOL）；体积 76-IVOL、77-SVOL、78-EVOL。

**节点/模态/能量/其他记录（节录）：** 101-U、102-V、103-A、104-RF、105-EPOT、106-CF、107-COORD、108-POR、109-RVF、110-RVT、136-PCAV、137-CVOL、145-VF、146-TF、151-PABS、201-NT、204-RFL、206-CFL、214-RFLE、221-NNC、237-MOT、320-CFF；模态 301-GU、302-GV、303-GA、304-BM、305-GPU、306-GPV、307-GPA、308-SNE、309-KE、310-T；能量记录按固定次序列 ALLKE/ALLSE/ALLWK/ALLPD/ALLCD/ALLVD/ALLKL/ALLAE/ALLQB/ALLEE/ALLIE/ETOTAL/ALLFD/ALLJD/ALLSD/ALLDMD（Explicit 次序略不同）；断裂 1991-J 积分、1992-C 积分、1995-应力强度因子、1993-裂纹尖端位置（判据标志 1 长度/2 临界应力/3 COD/5 VCCT）；接触 1503 请求定义、1504 节点头、1511-CSTRESS、1512-CDSTRESS、1521-CDISP、1522-CFN；面/空腔/辐射 1501 面定义头、1601 空腔头、1602 空腔 facet 次序、1603/1608 输出请求、1604 facet 头、1605/1606 角系数矩阵（按行存储）、231/232 辐射通量；截面 1580 请求定义、1581 截面头（坐标系 1-全局/2-局部、更新标志）；单元矩阵 1001–1011 等（头、DOF、记录大小、对称刚度矩阵…）。

**Procedure type keys（record 2000 属性 5；节录）：** 1 静力自动增量、2 静力直接增量、4/5 direct cyclic、11–13 隐式动态、17 Explicit 动态、21/22 准静态、31–33 传热、34–36 质量扩散、41 频率提取、42 屈曲、51 子结构生成、61 geostatic、62–65 孔隙流体-应力耦合、71–74 热-应力耦合、75–77 热-电耦合、85/86 steady-state transport、91 response spectrum、92 modal dynamic、93 steady-state dynamic、94 random response、95 direct-solution steady-state dynamic、98 annealing、101 时谐电磁、102–104 电-热-位移耦合。

## 常见误区
- **自己解析二进制而不用官方例程**：.fil 由内部数据管理例程写成以最小化 I/O；后处理程序必须用同一套例程（INITPF/DBRNU/DBFILE）。
- **程序里含 PROGRAM 语句或对保留单元号 OPEN**：链接会错；必须以 SUBROUTINE ABQMAIN 开头，单元 8/15–18/>100 之外被 Abaqus 保留，错误消息写 unit 6。
- **用 POSFIL 往回找增量**：不支持后退，找不到时报错并停在文件尾；回绕要用 DBFILE(LOP=2) 且须先读到 EOF。
- **忘记数组精度**：双精度系统写出的文件，ARRAY 必须声明双精度；用 aba_param.inc 自动适配。
- **restart 后两段 .fil 直接后处理**：须先用 DBFILW 合并或 `abaqus append` 使文件连续。
- **按单元类型假定应力分量数**：记录属性依单元类型而定，须对照 Abaqus Elements Guide。

## 要点速记
1. 记录 = 长度 + key + 属性；所有字 8 字节等长。
2. 先 INITPF 再 DBRNU 再循环 DBFILE；JRCD≠0 即 EOF。
3. record 2000 是增量头，属性 5 为 procedure type key；2001 结束增量。
4. element header（key 1）的属性 6 位置标识区分积分点/质心/节点/rebar/平均/整单元数据。
5. key 85 局部方向记录只含两个方向，第三方向取叉积；桁架、二维梁、轴对称壳膜、节点平均值无此记录。
6. 主值记录（401–412）分量数规则：NDI=1 时为 NDI+NSHR，NDI=2 仅面内。
7. 分析内读 .fil 用 URDFIL，其中只能调 DBFILE 与 POSFIL。

## 关联
- **ch001 / ch005**：results file 的总体概念、二进制/ASCII 格式与 ascfil 转换。
- **ch003 / ch004**：各 record 对应的输出变量标识符定义。
- **外部概念**：URDFIL 用户子程序；FJOIN 与 `abaqus append`；abaqus make 工具。
