# Chapter 003: Spatial Modeling / Element Definition

> 来源：Abaqus Introduction & Spatial Modeling Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Element Definition、Element Foundations、Defining Reinforcement（rebar layers）、Defining Rebar as an Element Property、Orientations

## 核心要点
手工 inp 中的单元体系：单元编号与 connectivity、`*ELSET`、ELGEN/ELCOPY 单元生成、foundation、rebar 两条定义路径（section 内 rebar layer 与 element-based `*REBAR`）、以及 `*ORIENTATION` 局部坐标系。手写网格、定义加强筋或材料方向时查本章。

## 关键概念
- **单元编号**：正整数，上限 999999999，可不连续；重复定义以最后为准。assembly 模型中除 mass/rotary inertia/capacitance/connector/spring/dashpot 可属 assembly 外，单元必须属于 part 或 part instance。
- **connectivity 续行**：行尾逗号表示续行，可用任意多行；C3D27 等变节点数单元的最后一行不得以逗号结尾，否则下一单元被当作续行。
- **`*ELSET`**：成员可为单元或其他单元集；集合内自动升序去重；可增不可删；同名可用于节点集与单元集。
- **rebar 两条路径**：首选——在 section 定义内定义 rebar layers（壳/膜/面单元）或 rebar lines（梁），实体用 embedded 表面/膜单元；旧式 element-based `*REBAR` 仍可用。
- **`*ORIENTATION`**：命名的局部坐标系（rectangular/cylindrical/spherical），供材料方向、截面、连接器、耦合、接触切向等引用；大位移下随材料点平均刚体运动转动（Standard 的 spring/dashpot/gasket 例外，方向固定）。
- **投影算法**：壳/膜/gasket/接触面上，先绕指定转轴加附加转角（默认 1 轴、0°），再按 (1,2,3) 循环把转轴的下一轴投影到面内作为材料 1 向，叉积得另一方向。

## 命令与 API
```text
*ELEMENT, TYPE=类型 [, ELSET=名] [, INPUT=文件]     # 单元定义
*ELGEN, ELSET=名                                    # 行→层→块递增生 成
    主单元号, 行内单元数, 节点增量, 单元增量
    [, 行数, 行节点增量, 行单元增量][, 层数, 层节点增量, 层单元增量]
*ELCOPY, OLD SET=集, NEW SET=集, ELEMENT SHIFT=e, SHIFT NODES=n [, REFLECT]
*ELSET, ELSET=名 [, GENERATE | INSTANCE=名]
*FOUNDATION                                          # 面 + 单位面积刚度
*REBAR, ELEMENT=..., MATERIAL=..., NAME=名 ...        # element-based 加强筋
*ORIENTATION, NAME=名 [, SYSTEM=RECTANGULAR|CYLINDRICAL|SPHERICAL|Z RECTANGULAR|
                         NODES|OFFSET|...] [, DEFINITION=...] 
    a点, b点[, c点] [, 附加转轴, 附加转角]
section 内 rebar layer（壳/膜/面 section 数据行）：
    层名, 面积A, 间距s, [厚度向位置], 材料名, 角度, isoparametric方向
```

## 代码示例
```text
** gasket 单元用 solid connectivity 定义（Standard 读入即转换为 gasket 编号）
*ELEMENT, TYPE=GK3D12M
11, 1,2,3,4,5,6, 1001,1002,1003,1004,1005,1006
** 壳内 rebar layer：每层独立命名，供 prestress 与输出请求引用
*SHELL SECTION, ELSET=plate, MATERIAL=steel
0.2, 5
*REBAR, ...  →  推荐改用 section 内 rebar layer 语法（见 keyword 指南）
** 局部柱坐标 orientation 并加附加转角（螺旋缠绕层）
*ORIENTATION, NAME=spiral, SYSTEM=CYLINDRICAL
0.,0.,0.,  0.,0.,1.
1, 30.
```
- **说明**：element-based 示例示意 gasket connectivity；rebar 推荐写法为 section 内 layer（每层含 层名/A/s/厚度向位置/材料/角度）；orientation 第三数据项"1, 30."表示绕局部 1 轴附加 30°。

## 参考表
`*ORIENTATION` 五种定位方法（points a、b、c）：

| 方法 | 说明 |
| --- | --- |
| 直接坐标（默认） | c=原点（rectangular 默认全局原点），a 在 1 轴上，b 在 1–2 面内；圆柱给极轴两点 a、b；球给球心 a 与极轴点 b |
| 全局节点号 | 三个全局节点定位 a、b、c |
| 局部节点号 | 按单元 connectivity 顺序定位，逐单元变化；c 默认局部节点 1 |
| offset | 相对已有坐标系偏移 |
| two edges | 第一边定 X/R 轴，X–Y 面过第二边 |

注：connector、kinematic/distributing coupling、inertia relief、Standard 接触面切向等场景不能用局部节点号法；distribution 可让 a、b 坐标逐单元变化（c 不支持）。

## 常见误区
- **变节点单元末行加逗号**：C3D27 等会把下一单元吃进 connectivity。
- **ELGEN 的特殊节点**：IRS/drag chain 刚体参考节点与梁截面第一轴方向节点默认不随增量递增，需要时显式要求递增所有节点。
- **ELCOPY 连续体单元绕向**：拷贝生成的单元可能违反逆时针编号约定，必要时应调整节点序列（尤其节点也由 NCOPY 生成时）。
- **rebar 用在不支持单元**：壳/膜不能用三角单元（可用退化四边形，但只用于非关键低应力梯度区）；continuum 不能用于三角/三棱柱/四面体/无限元。
- **Explicit 中 skew rebar 的时长代价**：rebar 稳定时间增量 ∝ 单根长度，斜筋交于相邻边时长度很小，会显著拖慢 Explicit 分析。
- **以为 section orientation 影响 rebar 角度**：壳/膜 section 关联的 orientation 定义对 rebar 角度无影响；rebar 角度始终相对其自己的局部系（未指定时为默认投影局部系）。
- **anisotropic 弹性模拟纤维类材料**：材料方向随平均刚体转动，纤维实际随局部变形剪切转动，误差大——应改用 rebar 或 fabric 材料。
- **2D 实体单元乱转第三方向**：plane stress/strain/无扭转轴对称只允许重定义 X、Y 向；带扭转轴对称（CGAX/CAXA）才可三向全改。
- **foundation 大变形收敛差**：foundation 压力随单元面转动但单元刚度矩阵不含对应载荷刚度项。

## 要点速记
1. 单元集合与命名规则同节点集：字母开头、≤80 字符、可增不可删。
2. 大网格用 `*ELGEN` 行→层→块生成，用 `*ELCOPY` 复制。
3. 加强结构优先用 section 内 rebar layer（壳/膜/面/梁），实体用 embedded 膜/面单元，而不是旧式 `*REBAR`。
4. rebar 层名必须每层唯一；prestress 用 `*PRESTRESS HOLD` 引用。
5. 材料/截面方向统一用命名的 `*ORIENTATION` 引用，可多处复用（如层合壳各层）。
6. 检查局部方向：ODB 自动写局部坐标系（局部/全局节点号法与 ORIENT 子程序定义的除外），材料方向可在 Visualization 中显示。
7. Standard 下复杂局部系可用 user subroutine ORIENT（assembly 模型中相对 assembly 坐标系定义）。

## 关联
- **ch002**：节点定义（connectivity 引用的节点、ELSET/NSET 规则同构）。
- **ch001**：输入语法续行规则、label 命名。
- **ch004**：表面定义（embedded 单元、distribution）。
- **外部概念**：gasket/cohesive 单元、fabric 材料、jointed material、 tire lift equation。
