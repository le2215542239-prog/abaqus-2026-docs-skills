# Chapter 028: Analysis Procedures and Techniques / Transferring results between Abaqus/Standard and Abaqus/Explicit

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Explicit↔Standard、Standard↔Standard、Explicit↔Explicit 结果传递，以及梁/壳通用截面、单元增删、刚性/质量/连接单元、hourglass 力、材料切换、塑性/损伤/超弹性/超泡沫/黏弹性/PRF、带孔板拉伸、orientation、节点温度与场变量、多次导入与多分析来源导入等杂项

## 核心要点

本章系统验证结果传递（import）能力：把前一分析的变形构型与材料状态导入后续分析，支持 Standard↔Explicit 任意组合、Standard→Standard、Explicit→Explicit。核心判据：导入材料状态且不更新参考构型时，第二次分析结果必须与第一次分析连续一致。

## 关键概念

- **UPDATE（reference configuration）**：参考构型是否重置为导入构型。更新后第二次分析起点位移/应变从零计；不更新则位移、应变、能量连续。
- **STATE（material state）**：是否导入材料状态。导入则应力、弹性应变、等效塑性应变连续；不导入则弹性应变、应力、等效塑性应变置零（可用于施加新的初始应力/速度）。
- **Enhanced hourglass control**：Standard 与 Explicit 的 hourglass 力计算不同会影响导入后的力平衡；两端都用 enhanced hourglass control 可最小化差异。
- **文件命名约定**：`xs_` = Explicit→Standard，`sx_` = Standard→Explicit，`ss_`/`xx_` = 同求解器；`_y`/`_n` 表示 UPDATE/STATE 参数 yes/no。
- **Sequential import**：多段链式传递（如 Standard→Explicit→Standard）。

## 命令与 API

- 单元覆盖：梁 B21/22/31/32、实体 C3D4–C3D27（含 H/I/R/M/HS 变体）、轴对称 CAX 系、平面 CPE/CPS 系、膜 M3D、壳 S3R/S4R/S4/SAX1/SC6R/SC8R、桁架 T2D2/T3D2、黏聚 COH2D4/COHAX4/COH3D6/COH3D8、刚性 R2D2/R3D3/R3D4、MASS/ROTARYI、CONN2D2/CONN3D2。
- 通用梁/壳截面：general beam section（B21/B31，非线性轴向/弯曲/扭转行为）与 general shell section（S4R，线弹性或正交各向异性分层）的截面属性传递。
- 材料传递：Mises 塑性（各向同性硬化、组合等向/随动硬化含多 backstress、绝热塑性）、损伤（ductile/shear/FLD/FLSD/MSFLD 起始判据 + 位移或能量演化）、超弹性（polynomial/Ogden/Arruda-Boyce/van der Waals/Marlow）、hyperfoam、黏弹性（小/有限应变时域）、parallel rheological framework（平衡网络 + Mullins + 三个非线性黏弹网络：power law/strain hardening/hyperbolic-sine creep）。
- import-misc 规则：Standard 中被删除（inactive）的单元不会导入 Explicit；频率定义可传递；原分析考虑几何非线性时导入分析默认继承且不可改，未考虑时导入第一步也不考虑且参考构型不更新（可改设置）。
- import-addrem 规则：UPDATE=YES 且 STATE=NO 时，导入节点/单元的节点定义与连接关系可重定义；可施加初始应力；STATE=YES 导入 Explicit 时可给导入单元施加初始速度。
- 多次导入：同一分析模型可从 Standard 多次导入 Explicit/Standard，导入时可绕 z 轴旋转 90°/180°/−90° 重定位；也可从多个先前分析（multilibraries）合并导入（如 1/4 圆板 ×4 拼成整圆 + 刚性轴）。
- 连接单元：CONN 单元只能导入 Explicit，不能导入 Standard；导入后质量/转动惯量单元需重新定义。

## 验证结论

- Explicit→Standard：拉伸/剪切/弯曲加载后导入 Standard 卸载；导入材料状态+更新参考构型时单元回到原构型（springback 型验证）；不导入材料状态则保持变形构型。壳/膜厚度差异：Explicit 按泊松比计算厚度变化，Standard 默认按体积不变假设。
- Standard→Standard：两单元第一步不等载、第二步等载；从第一步末导入后继续加载，结果与第一分析末一致；应力/弹性应变/等效塑性应变在 STATE 导入时连续。
- Explicit→Explicit：覆盖非线性与线性几何、温度（T 单元）、声学（AC 单元无材料状态，只有压力自由度随 UPDATE 导入或置零）、接触（接触应力一致；UPDATE 时相对滑移因参考构型更新而不同）、rebar 层与 embedded 单元（应力/rebar 取向/应变准确传递）。
- 带孔超弹性薄板大拉伸（CPS4R，Standard→Explicit→Standard 三段）：最终结果与全程 Standard 分析吻合。
- orientation：正交弹性 + 非默认局部方向（45° 倾斜、随平均刚体运动旋转）及三层复合壳（截面 45° + 层内 15°/30°/45°）的方向定义成功传递。
- 节点温度与场变量：表格化温度/场变量依赖弹性材料的导入结果一致（含 full model input 变体）。
- 刚性/质量单元：刚性体与参考节点定义随单元传递，接触定义不导入需重建；MASS/ROTARYI 无单元状态，只传递桁架/梁状态。
- PRF、损伤、塑性、超弹性、hyperfoam、黏弹性：均成功在 Standard↔Explicit 间传递。

## 常见误区

- **忘记重建边界与接触**：Standard 分析中所有边界条件须重新定义；接触定义不随导入传递。
- **混用 hourglass 控制**：两端求解器 hourglass 力不一致会破坏平衡，统一用 enhanced hourglass control。
- **误以为声学单元有材料状态**：声学单元只有压力自由度，STATE 导入对其无效。
- **把 CONN 单元导入 Standard**：不支持，只能导入 Explicit。

## 要点速记

1. 判据一句话：STATE=YES + UPDATE=NO → 第二分析与第一分析完全连续。
2. UPDATE=YES 则位移/总应变从零起算；STATE=NO 则应力/弹性应变/等效塑性应变置零。
3. 壳膜厚度变化算法两求解器不同（泊松比 vs. 体积不变），大变形弹性回弹时会有差异。
4. 链式传递 Standard→Explicit→Standard 已验证，可做"成形-回弹"类流程。
5. 多次导入 + 旋转重定位可拼装周期结构全模型。
6. UPDATE=YES/STATE=NO 组合允许重定义连接关系与施加初始应力。

## 关联

- **ch021**：submodeling 是另一类全局→局部结果利用。
- **ch023**：model change 与导入的单元增删（addrem）相关。
- **外部概念**：成形-回弹链式分析、预应力导入、结果映射。
