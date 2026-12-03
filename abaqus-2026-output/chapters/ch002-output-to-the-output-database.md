# Chapter 002: Output to the Output Database

> 来源：Abaqus Output Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Requesting Output to the Output Database、Controlling the Frequency of Output、Controlling the Precision、Requesting Output in Multiple Steps、Preselected Output Requests、Writing Default Output、Element/Nodal/Tracer Particle/Integrated/Total Energy/Sensor/Filter/Modal/Surface/Incrementation/Radiation Output、Examples、Error Indicator Output

## 核心要点
本章是 ODB 输出请求的总参考：field/history/diagnostic 三类信息、频率与精度控制、多 step 传播与替换规则、各类输出（element/nodal/surface/integrated/energy/modal/radiation/incrementation/tracer/sensor/filter/error indicator）的请求方式与限制。写 `*OUTPUT` keyword 或在 CAE 建 Field/History Output Request 时查本章。

## 关键概念
- **field output**：面向大范围模型、较低频率；用于云图、变形图、符号图、X–Y 图。可作为 field 的输出：contact surface、element、nodal、radiation。
- **history output**：小范围、高频率；用于 X–Y 曲线。可含 contact surface、element、energy、integrated、time incrementation、modal、nodal、radiation。
- **diagnostic information**：message/status 文件诊断信息的子集默认写入 ODB，供 CAE 交互查看。
- **preselected output**：按 procedure 类型预选的常用变量集（`VARIABLE=PRESELECT`），首 step 默认启用。
- **time marks**：Abaqus/Explicit 中结果写出的时刻；n 个区间 → 写 n+1 次（含 step 起点）。
- **sensor**：由 history 输出请求定义的命名实体，与唯一标量输出变量关联（U1、CTF3 等），可在 UAMP/VUAMP 中反馈为 actuation。
- **error indicator**：Abaqus/Standard 专有，度量离散化误差，如 MISESERI 对应 MISESAVG；仅供 Abaqus/Standard。

## 命令与 API
| 用途 | 用法 |
| --- | --- |
| 输出精度 | 命令行 `abaqus job=job-name output_precision=single|full`；CAE：Job editor → Precision → Nodal output precision（element 精度仅 Standard 命令行可控） |
| 关闭默认 ODB 输出 | 环境文件参数 `odb_output_by_default`（restart 分析中被忽略） |
| 替换/新增请求 | `*OUTPUT, FIELD|HISTORY, OP=REPLACE|ADD`；新请求默认移除旧请求；替换需同类型同频率 |
| 节点平均分区 | 环境参数 `average_by_section=ON` 使平均分区考虑属性值（默认 OFF 性能更好） |
| 传感器 | 在 history 输出定义中命名 sensor；node/element set 只能含一个成员；每增量计算，按用户频率写盘 |

## 代码示例
```text
*STEP
*STATIC
*OUTPUT, FIELD, FREQUENCY=2
*ELEMENT OUTPUT, VARIABLE=PRESELECT
PEQC,
*ELEMENT OUTPUT, ELSET=SMALL
PE,
*NODE OUTPUT, NSET=NSMALL
U, RF
*OUTPUT, HISTORY, FREQUENCY=1
*ENERGY OUTPUT
ALLKE, ALLSE, ALLWK
*ENERGY OUTPUT, ELSET=SMALL
ALLPD
*END STEP
*STEP
*STATIC
*OUTPUT, HISTORY, OP=REPLACE, FREQUENCY=1
*ENERGY OUTPUT, ELSET=SMALL
ALLKE, ALLPD, ALLSE
*OUTPUT, FIELD, OP=ADD, FREQUENCY=1
*ELEMENT OUTPUT
ELEN
*END STEP
```
- **说明**：Step 1 同时请求 field（每 2 增量，preselected+PEQC，附加 SMALL 集塑性应变、NSMALL 集 U/RF）与 history（每增量，全模型能量+SMALL 集 ALLPD）；Step 2 用 OP=REPLACE 替换 history 请求，用 OP=ADD 追加单元能量 field 输出。

## 参考表
**输出频率控制（按求解器/分析域）：**

| 场景 | 控制方式 | 默认 |
| --- | --- | --- |
| Standard 时域 | 增量数 / 区间数 n / 规则时间间隔 / 时间点 | 每增量（dynamic/modal dynamic 每 10 增量） |
| Standard 频域 | 仅按增量数（0 抑制） | 同上 |
| Standard 模态域 | 选择模态列表 | 全部模态 |
| Explicit field | 区间数 / 时间间隔 / 时间点 | 20 个等间距区间 |
| Explicit history | 增量数或时间间隔 | 200 个等间距区间 |

要点：时域中区间/间隔/时间点方式下 Standard 会调整时间增量以精确命中时刻（甚至可能违反最小时间增量，但 consolidation、瞬态传热/扩散/耦合类分析不违反）；输出总在零增量与末增量写出；history 输出每 10 增量缓冲一次才写盘。

**滤波器不变量（Applying Bounding Values to Invariants）：**

| 类别 | 第一不变量 | 第二不变量 | MaxP | IntermP | MinP |
| --- | --- | --- | --- | --- | --- |
| 全部节点向量输出 | Magnitude | – | — | — | — |
| 应力单元输出 | Mises | Press | SP3 | SP2 | SP1 |
| 对数应变 | – | – | LEP3 | LEP2 | LEP1 |
| 名义应变 | – | – | NEP3 | NEP2 | NEP1 |
| 热应变 | – | – | THE3 | THE2 | THE1 |

**Error indicator 与基解变量对应表：**

| 解量 | 误差指示变量 | 基解变量 |
| --- | --- | --- |
| 单元能量密度 | ENDENERI | ENDEN |
| Mises 应力 | MISESERI | MISESAVG |
| 接触压力 | CPRESSERI | CPRESS |
| 接触剪应力 | CSHEARERI | CSHEAR |
| 等效塑性应变 | PEEQERI | PEEQAVG |
| 塑性应变 / 蠕变应变 | PEERI / CEERI | PEAVG / CEAVG |
| 热通量 / 电通量 / 电位梯度 | HFLERI / EFLERI / EPGERI | HFLAVG / EFLAVG / EPGAVG |

## 常见误区
- **大量 history 请求拖垮性能**：>1000 个请求时 Standard 可能、Explicit 必然性能下降；张量逐分量计请求数（C3D10M 的 S 即 24 个）。尽量选单个分量。
- **以为替换请求能改频率**：不行；无匹配请求时会被当作新增。移除旧请求的方法是用同类型同频率但不带变量的请求替换。
- **Explicit 中对滤波/限值不设检查**：cutoff frequency 须大于物理频率范围且小于采样频率一半，否则不滤波；Abaqus 不替你校验。
- **滤波阶数越高越好**：阶数高计算贵且相位滞后明显；多数应用 2 或 4 阶足够（最高 20，奇数自动进位为偶数）。
- **把 error indicator 当成加密后的真实解**：它是近似、非保守估计，粗网格上尤其差；超过基解约 10% 时只说明"此区域可能不准/网格太粗/可能有奇异"。
- **integrated/section output 面只部分切开网格**：自由体图不成立，结果错误；面必须完全切穿网格、闭合或位于体外，单元不得跨越截面。
- **surface/integrated 输出含体载荷时信任总力**：SOF/SOM 仅由单元内力计算，不含惯性力、重力、离心力等分布体载荷的贡献。
- **在 Standard 频率提取的 linear perturbation step 中请求 contact history 输出**：不能保存。

## 要点速记
1. 先想清楚要 field 还是 history：大范围低频用 field，单点高频曲线用 history。
2. 默认输出可用 `odb_output_by_default` 关闭；大模型务必审查默认变量必要性。
3. 新 step 中定义新请求默认清掉所有旧请求；要保留用 OP=ADD，要换掉用 OP=REPLACE。
4. 零增量帧表示 step 起点状态（一般非平衡态），顺序热-应力与 submodel 分析必须有它。
5. 收玫困难时 Standard 会为最后收敛增量重写一帧，ODB 尾部可能出现重复帧。
6. Explicit 滤波用内建 antialiasing（cutoff=时间频率的 1/6，二阶 Butterworth）无需定义滤波器；自定义用 Butterworth/Chebyshev I/II 型 IIR 低通。
7. Error indicator 仅 Standard；ENDENERI 每增量都累计（降频率不省时），其余可降频率省时间。

## 关联
- **ch001**：输出文件总体概念与 .dat/.fil 打印输出。
- **ch003 / ch004**：各输出变量标识符的完整定义（Standard / Explicit）。
- **ch004**：The Postprocessing Calculator（Explicit 积分点数据转移位置、tracer 插值）。
- **外部概念**：`*OUTPUT` keyword、UAMP/VUAMP 子程序、Adaptive Remeshing（Abaqus/CAE 用 error indicator 驱动网格加密）。
