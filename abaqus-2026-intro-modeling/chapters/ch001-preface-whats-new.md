# Chapter 001: 前言与更新说明

> 来源：Abaqus Introduction & Spatial Modeling Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Guide 概览、What's New、Introduction to Abaqus、Input Syntax Rules、Conventions、Abaqus Model Definition、Parametric Modeling

## 核心要点
Abaqus 体系与输入文件基础的总入口：产品家族、输入文件语法规则（keyword/data/comment 行）、通用约定（自由度编号、单位、应力应变度量、有限转动）、输入文件 model/history 两段式结构，以及参数化输入（parametric input）。写或审 inp 文件前必读。

## 关键概念
- **产品家族**：Abaqus/Standard（隐式，每增量求解方程组）、Abaqus/Explicit（显式时间积分，不组总刚）、Abaqus/CAE、Abaqus/Viewer（仅 Visualization）；add-on：AMS（快速对称特征求解器）、Aqua、Design（DSA）、Foundation、CZone。
- **三类输入行**：keyword lines（首个非空字符为 `*`）、data lines（逗号分隔，空字段取 0 或默认）、comment lines（`**` 开头）；keyword/data 行仅支持 7-bit ASCII，行须以换行结束，≤256 字符。
- **model data vs history data**：第一个 `*STEP` 之前全是 model data（几何+材料必需）；step 内及之后是 history data（response type 必需）；一般步的载荷/边界/输出控制延续到下一一般步，线性摄动步只延续输出控制。
- **sets 与 labels**：set 名 1–80 字符、首字符必须字母；label 不加引号时忽略大小写与空格、不得含句点，不得以双下划线 `__` 起止（内部保留）；材料名即使加引号也必须字母开头。
- **单位自洽**：Abaqus 无内置单位（转动 DOF 用弧度、其他角度用度）；英制注意 lbf/lbm/slug/slinch 换算。
- **应力应变度量**：应力为 Cauchy 应力；剪应变为工程剪应变；Standard 默认输出积分总应变 `E`（小应变壳/梁为 Green 应变），可请求 `LE`（对数）/`NE`（名义）；Explicit 默认 `LE`，无 `E`。应力分量顺序：11, 22, 33, 12, 13, 23（Explicit 内部存储顺序不同，VUMAT 用户注意）。
- **parametric input**：用 Python 语法在 inp 中定义参数，`<param>` 引用，执行前求值替换，生成 `job-name.pes`（去参数版）与 `job-name.par`（参数取值版）。

## 命令与 API
输入语法关键规则：

| 规则 | 内容 |
| --- | --- |
| keyword 行 | `*KEYWORD, PARAM=value, ...`；大小写不敏感；可缩写至可区分；行尾逗号续行 |
| 同一参数重复 | 同一 keyword 行中重复出现只有一个生效 |
| 数据行 | ≤256 字符；逗号分隔；多余项被静默忽略；整数 ≤9 位；字符串 ≤80 字符 |
| 浮点格式 | `-12.345`、`-1234.5E-2`、`-1234.5D-2`、`-1.2345E1` 等价（Python 参数内 `D` 指数不允许） |
| 文件引用 | `INPUT=` 须带扩展名；`FILE=` 多数不带扩展名；含路径全名 ≤256 字符；子结构库必须在提交目录 |
| 外部文件 | 最多 5 层嵌套 include；加密文件须给密码且不能含参数化输入 |
| 数据行排序 | 单变量按自变量升序；多变量按"第一变量变化、其余固定，第二、三…依次升序"；范围外取常值（非线性垫圈厚度损伤行为例外，按最后斜率外推） |

自由度编号：1–3 平动、4–6 转动（全局或局部变换方向）、7 温度以外的耦合场（如孔压/声压为 8——提取文本中 1–8 部分缺失，8 号起依次为孔压、电势 9…温度 11、壳/梁附加温度 12–30 等）；轴对称：1=r、2=z、5=绕 z（带扭转）、6=r–z 面内转动。内部变量（Lagrange 乘子）挂在负编号内部节点上。

参数化输入（Python 3 语法子集）：

| 要素 | 规则 |
| --- | --- |
| 定义 | `*PARAMETER` 块内 `name = expression`；名字字母开头、可含 `_` 和数字、**区分大小写** |
| 类型 | 字符串/整数/实数；混合运算得实数；`int()`/`float()`/`str()` 显式转换 |
| 运算符/函数 | `+ - * / // **`；`abs acos asin atan cos log log10 pow sin sqrt tan`；字符串 `+` 拼接 |
| 续行/注释 | 反斜杠 `\` 续行；`#` 注释（表格定义内用 `**`） |
| 求值顺序 | 按出现顺序顺序执行，无延迟求值；可在文件任何位置定义（参数处理先于其他选项） |
| 表格依赖 | `*PARAMETER DEPENDENCE, TABLE=名, NUMBER=n` 定义表；`*PARAMETER, TABLE=名, DEPENDENT=(...), INDEPENDENT=(...)` 绑定；表中只能实数、因变量列在前 |

## 代码示例
```text
** 参数化三层复合材料壳（表达式依赖）
*PARAMETER
thickness = 10.
layer1_thick = 0.15*thickness
layer2_thick = 0.6*thickness
layer3_thick = 0.25*thickness
*SHELL SECTION, ELSET=comp, COMPOSITE
<layer1_thick>, 3, mat1, ori1
<layer2_thick>, 3, mat2, ori2
<layer3_thick>, 3, mat3, ori3
** 屈服应力依赖场变量且按含碳量表格参数化
*PARAMETER
carbon = 0.01
*PARAMETER DEPENDENCE, TABLE=yield_data, NUMBER=4
ys1a, ys2a, ys3a, 0.01
...
*PARAMETER, TABLE=yield_data, DEPENDENT=(ys_fv1,ys_fv2,ys_fv3), INDEPENDENT=(carbon)
*MATERIAL, NAME=alloy
*PLASTIC, DEPENDENCIES=1
<ys_fv1>, , , fv1
```
- **说明**：展示独立/因变参数、`<>` 替换与表格依赖同场变量依赖的分离写法；提交用常规 `abaqus job=x input=y`，只跑参数处理用 `parametercheck`（不可续跑）。

## 常见误区
- **依赖顺序写反**：`y=x; x=3` 报错——无延迟求值，被依赖者必须先定义；表格也必须先定义后绑定。
- **整数除法陷阱**：参数表达式 `5/4` 在旧语境给 1（厚度 1.25 变 1）；输入处理器只抓部分类型错误，不能依赖它兜底。
- **重启分析引用原参数**：原分析定义的参数在 restart 输入文件中不可用，需重新定义。
- **把参数定义写进非 INCLUDE 辅助文件**：参数只能定义在主 inp 或 INCLUDE 文件（且该文件须含 `*PARAMETER`）；INCLUDE 的文件名本身不能被参数化（其他辅助文件名可以）。
- **加密文件内用参数**：加密输入文件不允许参数化输入。
- **数据行靠空格对齐**：分隔符只有逗号；空字段是合法输入（取 0/默认）而非错误。
- **有限转动按位移型边界累加**：转动不可加，应优先用 velocity-type 边界条件（默认常值幅值 1）；displacement-type 需把前序步的转动输出向量累加进新指定值，且输出的是"从参考构形到当前构形的单次转动"，不跟踪历史，超过 ±π 会跳变。

## 要点速记
1. 牢记 `*STEP` 是 model/history 分界线；step 类型必须同属一个求解器，跨求解器用 import。
2. 命名规范：字母开头、≤80 字符、避免 `__` 前后缀与句点。
3. 单位自洽自己保证；英制密度 lbm/in³ 要换算到一致力-长度-时间系统。
4. 查自由度编号表再写 `*BOUNDARY` 的第二列（DOF 号）。
5. 大应变分析选对应变输出：`E`（Standard 默认）、`LE`（Explicit 默认）、`NE`。
6. 参数化输入先 `parametercheck` 并检查 `.par/.pes` 确认替换结果。
7. 局部表面方向默认：全局 x 轴投影为 1 向（x 接近法向 0.1° 内改用 z 轴投影），1–2–法向成右手系。

## 关联
- **ch002**：节点定义与 `*TRANSFORM`（局部坐标影响 DOF 方向）。
- **ch003**：单元定义与截面（数据行规则的典型应用）。
- **ch004**：表面定义（局部切向约定用于接触滑移分量）。
- **外部概念**：`*UNIT SYSTEM`（与 Simpack FBI、co-simulation 单位换算）；SIM 架构。
