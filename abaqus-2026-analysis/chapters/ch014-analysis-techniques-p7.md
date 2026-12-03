# Chapter 014: Analysis Techniques（7/7）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：aStudy.generate、aStudy.output、aStudy=ParStudy、aStudy.report、aStudy.sample（并整合 ch013 的 combine/constrain/define/execute/gather 命令参考）

## 核心要点
本章是 Abaqus 参数化研究（parametric study）Python 命令的完整参考：ParStudy 创建、define/sample/combine/constrain 组织设计空间、generate/execute 跑批、output/gather/report 收集与报告结果。编写 `.psf` 脚本时逐条查签名。

## 关键概念
- **aStudy**：`ParStudy()` 创建的参数化研究对象，后续命令均以 `aStudy.cmd()` 形式调用。
- **设计空间组织**：define（参数性质）→ sample（每参数采样）→ combine（参数样本组合成设计点）→ constrain（剔除违规组合）。
- **结果记录（results record）**：gather 给每个收集结果命名（如 `'n33_u'`），report 按名引用并可取分量（`'n33_u.3'` 为第三分量）。

## 命令与 API
**创建研究**：
```python
aStudy = ParStudy(par=('par1','par2'), name='...', verbose=ON, directory=ON)
```
`par` 必需（独立参数序列）；`directory=ON` 时每个设计在子目录中运行。

**define**：`aStudy.define(CONTINUOUS | DISCRETE | PRINT, par=, domain=, reference=)`
CONTINUOUS 的 domain 为 (min, max)；DISCRETE 的 domain 为值序列，reference 为索引（从 0 起）。

**sample**：`aStudy.sample(INTERVAL | NUMBER | PRINT | REFERENCE | VALUES, ...)`
- INTERVAL：等间隔（interval 必需）；NUMBER：等间隔取 number 个值；REFERENCE：围绕参考值对称取 numSymPairs 对（interval + numSymPairs 必需）；VALUES：直接给 values 序列。

**combine**：`aStudy.combine(CROSS | MESH | TUPLE | PRINT, name='designSetName')`——CROSS/MESH/TUPLE 可命名 design set。

**constrain**：`aStudy.constrain(constraint expression)`——不满足表达式的组合被剔除。

**generate**：`aStudy.generate(template='shell')`——由模板输入文件生成各设计点的 `.inp`（附加唯一 id）。

**execute**：`aStudy.execute(ALL | ...)`；`DISTRIBUTED` 方式需 `queues=` 队列接口（在环境文件 `onDesignStartup()` 中用 `par_Session.Queue` 定义本地/远程队列），`files=` 指定回传文件（默认 `(DAT, FIL, LOG, ODB, SEL)`，可选 DAT/LOG/FIL/SEL/MSG/STA/ODB/IPM/RES/ABQ/PAC）。

**output**：`aStudy.output(file=, instance=, overlay=, request=, step=, frameValue=|inc=|mode=)`
`file=FIL|ODB`（默认 FIL）；`overlay=ON` 在 gather 后释放 odb 内存（省内存；OFF 保速度但文件保持打开）；`request=FIELD|HISTORY`。

**gather**：`aStudy.gather(results=, variable=, step=, frameValue=|inc=|mode=, ...)`
- `results` 必需：结果记录名；`variable` 必需：输出变量标识键（.fil 只支持 U/S 等整体键，不支持 U1/S11；odb field 不给分量、history 必须给分量如 U1/S11；`MODAL` 键收集频率结果）。
- 互斥定位：`frameValue`（step time/frequency 或 LAST）/ `inc`（增量号或 LAST）/ `mode`（模态号）。
- 单元积分点：element +（centroid=ON | int=n | node=n，默认 int=1）；rebar/rbnum/section；全单元：element + int=–1；集合：elset；节点：node；腔辐射面：element+elface；section file 输出：sectionName。rebar 不能从 odb 收集。

**report**：`aStudy.report(FILE | PRINT | XYPLOT, results=(...), par=, designSet=, variations=, truncation=)`
FILE 写带表头 ASCII 表；PRINT 打印到屏幕；XYPLOT 写无表头表供 CAE Visualization 画 X–Y 图。`variations=ON` 时首列为设计名；`truncation=OFF` 全精度。

## 代码示例
```python
def onDesignStartup():                 # Abaqus 环境文件：定义队列接口
    from par_Session import Queue
    import os
    SCRATCH = '/scratch/' + os.environ['USER']
    Queue(name='short_interface', hostName='server',
          driver='abaqus', queueName='short', directory=SCRATCH)
    Queue(name='local_interface', driver='abaqus', queueName='local')
```
- **说明**：分布式参数化研究的队列接口定义（环境文件 `design_startup` 部分）。注意文档旧例为 Python 2 语法，按原文保留；2024 GA 起 Abaqus Python 为 3.10，print 语句等需改写。

## 参考表
**命令速查**：

| 命令 | 作用 |
|---|---|
| `ParStudy(par=,...)` | 创建研究 |
| `define(CONTINUOUS/DISCRETE)` | 参数性质+域+参考值 |
| `sample(INTERVAL/NUMBER/REFERENCE/VALUES)` | 参数采样 |
| `combine(CROSS/MESH/TUPLE)` | 组合设计点 |
| `constrain(expr)` | 剔除违规组合 |
| `generate(template=)` | 生成 inp |
| `execute(ALL/DISTRIBUTED)` | 跑批 |
| `output/gather/report` | 结果定位/收集/报告 |

## 常见误区
- **.fil 收集时分量键**：`.fil` 只接受整体标识键（U、S），分量在 report 中以 `'name.i'` 引用；odb history 则必须给分量键（U1）。
- **inc 用于 odb history 收集**：无效，history 用 frameValue。
- **centroid/int/node 混用**：三者互斥，默认 int=1。
- **overlay=OFF 后想删 odb**：文件保持打开，无法单独操作；用后设 ON。
- **约束表达式引用未采样参数**：constrain 只作用于已组合的参数值。

## 要点速记
1. 脚本骨架顺序：ParStudy → define → sample → combine → constrain → generate → execute → output → gather → report。
2. 结果先 gather 命名，再 report 引用；XYPLOT 输出直接进 CAE 画参数-响应曲线。
3. 分布式执行先在环境文件定义 Queue 接口。
4. 频率步结果用 `variable='MODAL'` 或 mode 定位。
5. 大研究设 `overlay=ON` 防内存爆。

## 关联
- **ch013**：Scripting Parametric Studies 概览与模板文件准备。
- **ch012**：结构优化（正式优化流程，参数化研究为其 DOE 补充）。
- **外部概念**：DOE 设计空间采样、Python 2→3 迁移。
