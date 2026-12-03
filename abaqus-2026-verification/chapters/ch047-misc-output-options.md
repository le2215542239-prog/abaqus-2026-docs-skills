# Chapter 047: Miscellaneous Options / Miscellaneous output options

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Writing element matrix output records；Substructure matrix output request；Integrated output variables；Rigid body motion output variables；Element nodal forces in beam section orientation

## 核心要点
本章验证特殊输出功能：单元矩阵输出/回读、子结构矩阵与载荷向量输出/回用、积分输出变量（SOF/SOM/SOAREA）、刚体运动输出变量、梁截面方向单元节点力（NFORCSO）。配置这些输出或解读其结果时查阅。

## 关键概念
- **单元矩阵输出与回用**：写出的单元矩阵的有效性通过"用矩阵解线性问题"验证（输出模型 `xemo*o.inp` 与回用模型 `xemo*u.inp` 对照）。基准值：B21 梁最大位移 332.04；C3D8 最大位移 −2.0×10⁻⁴（节点 3、7）；DS3/DS4 板温度底 0.0/中 746(.2)/顶 994.7(.69)；S4R5 与 S4 最大位移 −8.6667×10⁻⁵（节点 4）。注意 S4R5 差异：回用矩阵的模型缺节点 1 转角——首算中该转角由特殊过程在施加边界/载荷时激活，预算刚度矩阵不具备此能力；S4 无此条件激活，两运行完全一致。
- **子结构矩阵输出**：写出的子结构矩阵与 load case 向量可被重新输入并再次使用；有效性同样通过用生成矩阵解线性问题验证（子结构 + 线性用户单元）。
- **integrated output（SOF/SOM/SOAREA）**：SOF/SOM 为穿过给定面（通常是切过可变形体的横截面）的总力/总力矩；SOAREA 为面沿平均法向的投影面积。矢量输出默认在整体系，力矩默认对整体原点取；可定义 integrated output section 以在运动坐标系输出并对可平动/转动的锚点取矩。仅能作为 history output 请求到 output database；属 whole element set 变量（对位于面下的单元 facet 求和）。验证：均匀初始应力 + 大转动刚体运动，应力不变 → SOF/SOM 应保持恒定。
- **刚体运动输出变量**：写往 .fil 与 .dat；仅 direct-integration implicit dynamic 可用；whole element set 变量（不给单元集则对全模型求和）；单元集可含无质量单元（SPRING/DASHPOT 等）但求和时被忽略；全部单元无质量则警告。验证：单元素网格施加 90° 平面转动（3D 实体为斜转动），逐单元集请求输出。
- **NFORCSO**：应力引起的单元节点力，在截面力/力矩所用坐标系（梁截面方向）输出；与 NFORC 的差别仅在坐标系（梁系 vs 整体系）。L 形悬臂梁（每段 10 in、0.10 in 方截面、E=30×10⁶ psi）；横向剪切刚度定义中加 SCF 标签让细长梁的 slenderness correction 从弹性材料定义计算，改善线性 Timoshenko 梁（B21/B31）结果。NFORCSO 给出单元两端弯矩，从而描绘线性变化弯矩分布（线性 Timoshenko 梁长向单积分点）；二次梁 B22/B32 中心节点处 NFORCSO 分量如预期为零。

## 命令与 API
- 单元矩阵输出/输入（element matrix output records）
- 子结构矩阵与 load case 向量输出请求
- 输出变量：`SOF`、`SOM`、`SOAREA`（integrated output section 配套）；刚体运动输出变量；`NFORCSO` vs `NFORC`
- 横向剪切刚度定义中的 `SCF` 标签

## 参考表

| 输出功能 | 考核设置 | 验证结论 |
|---|---|---|
| 单元矩阵回用（B21） | 输出矩阵→回读解线性问题 | 最大位移 332.04 两模型一致 |
| 单元矩阵回用（S4R5） | 同上 | 位移一致，但回用模型缺节点 1 转角（条件激活能力丢失） |
| SOF/SOM | 初始应力 + 刚体大转动 | 总力/总力矩保持恒定且对应初始应力 |
| 刚体运动输出 | 单元素刚体转动，按元素集请求 | 各单元集输出正确；无质量单元被忽略 |
| NFORCSO | L 形梁端部集中载荷 | 梁系内力；B22/B32 中心节点分量为零 |

## 常见误区
- **在非 direct-integration implicit dynamic 中请求刚体运动输出**：不支持。
- **对全无质量单元集请求刚体运动输出**：只得警告，无有效结果。
- **期望回用的单元矩阵保留条件激活的自由度**：S4R5 算例表明预算矩阵不具备该能力。
- **把 NFORC 当梁系内力读**：要梁截面方向分量须用 NFORCSO。
- **integrated output 请求到 .fil 或场输出**：只允许 history output 到 ODB。

## 要点速记
1. 矩阵类输出的验证方法固定：写出→回读→解线性问题→与单元模型对照。
2. SOF/SOM 默认整体系、对原点取矩；要随动系/锚点须定义 integrated output section。
3. 细长梁模型加 SCF 标签改善线性 Timoshenko 梁精度。
4. 刚体运动输出是 whole element set 变量，求和忽略无质量单元。

## 关联
- **ch016**：Substructuring（子结构生成与使用）
- **ch046**：Miscellaneous modeling options（matrix input、cutting surface——SOF/SOM 常配 cutting surface）
- **ch043**：UEL（线性用户单元与子结构矩阵回用）
- **外部概念**：whole element set variable、integrated output section
