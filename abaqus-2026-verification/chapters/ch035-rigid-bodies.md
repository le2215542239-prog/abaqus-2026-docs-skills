# Chapter 035: Constraints / Rigid bodies

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Rigid body mass properties；Tie and pin node sets；Rigid body as an MPC；Rigid body constraint；Including deformable element types in a rigid body；Coupling constraints；Kinematic coupling constraint；Shell-to-solid coupling constraints；Coupling of acoustic and structural elements；Mesh-independent spot welds；Embedded element technique

## 核心要点
本章验证刚体（rigid body）与各类耦合约束：刚体质量属性、TIE/PIN NSET 连接、刚体当 MPC 用、刚体作边界条件、刚体内含可变形单元、kinematic/distributing coupling、shell-to-solid coupling、声-固耦合界面（ASI 单元）、mesh-independent spot weld、embedded element。查耦合约束语义与刚体行为时用本章。

## 关键概念
- **刚体质量属性**：Abaqus 自动按组成单元的 section 属性与密度计算刚体的质量、质心、转动惯量；参考节点置于质心；通过 .dat 文件打印值及纯力/纯力矩加载分析双重验证（5 种几何组合：2D/3D/轴对称/含点质量）。
- **TIE NSET / PIN NSET**：刚体与可变形体的连接方式。TIE 传递力矩与转角（板随刚体一起转）；PIN 只传平动，连接节点处不传力矩，刚片与板间出现大相对运动；PIN 节点转角对外加正力矩响应为负（物理直觉结果）。
- **刚体作为 MPC**：把成对节点放入 TIE NSET 构成刚体，效果等价于 BEAM-type MPC（位移+转角全约束）；Explicit 与 Standard 在转角上有因列式差异的小差别。
- **刚体约束作边界条件**：用刚体 TIE/PIN NSET 包住板边节点，在参考节点施加锯齿速度历史，结果与直接在边节点施加等价 BC 一致。
- **刚体内含可变形单元（Explicit）**：C3D8R/B31/S4R/T3D2/F3D4 可作为刚体一部分（网球拍斜击球算例：拍框刚体，T3D2 弦线 + surface-based fluid cavity 球内空气）。
- **kinematic coupling**：可选择性约束自由度；等效 BEAM/revolute/universal MPC 时行为一致；局部坐标系可用 cylindrical/rectangular/spherical/ORIENT 子程序定义；与 MPC 混用时存在内部 constraint sorting（参考节点出现在消除其自由度的约束之后时自动重排）。
- **distributing coupling**：载荷按归一化权重 w 与耦合节点排列惯性张量分配（公式符号在提取文本中缺失）；默认权重按节点 tributary area；可指定 weighting method（uniform/linear/quadratic/cubic）与 influence region（部分 facet 用 participation factor 0.5）；支持 moment release 与 dimensional coupling（梁-壳/梁-实体接口应力失真最小）。
- **collinear cloud nodes**：耦合节点共线时参考节点力矩可能无法传递——Abaqus 打印警告并指明轴；共线时参考节点绕共线轴的转动仅当 cloud 节点有转动自由度参与时才被约束（默认 rotational structural coupling）。
- **structural vs continuum distributing coupling**：fastener 场景下 structural coupling 在连接区附近不产生接触（符合预期），continuum coupling 会产生接触。
- **Explicit 单 facet 自动转换**：distributing coupling 的 cloud nodes 恰好是单一单元面时，Explicit 自动转成 node-to-face tie，减少多重耦合带来的附加质量（参考节点连 connector 时除外）。
- **shell-to-solid coupling**：壳边与实体面耦合；覆盖 S3R/S4R/S8R/S9R5/STRI3/STRI65 与 C3D4/C3D8/C3D10(HS/M)/C3D20R/C3D27R/CSS8/SC8R 组合，支持 node-based surface 与 SHELL SECTION OFFSET；六步加载（线性扰动±载荷、NLGEOM±载荷、卸载、端部规定转角）。
- **ASI 声-固界面单元**（ASI1/ASI2/ASI2A/ASI3/ASI3A/ASI4/ASI8）：100 高、截面 400 的流体柱（bulk modulus 2×10⁹，密度 1000），顶部零压自由面，底部经界面单元连结构自由度并施加正弦加速度；各单元在 node 1 的压力结果一致。
- **mesh-independent spot weld / fastener**：三种焊面定义方式（不指定/单面/显式列表）；支持投影方向、fastener 属性、参考节点选项、释放转动约束、T 形交叉、不同单元类型/网格密度；可用于 model change、submodeling、substructures；connector 建模 fastener 时局部坐标系复合：T_connector(final) = T_connector ∘ T_fastener（HINGE/TRANSLATOR 算例验证）。
- **embedded element**：被嵌单元（truss/membrane/surface/rebar 等）节点约束到 host 实体单元；结果与等效 MPC 模型相同，Standard/Explicit 均测。

## 命令与 API
- `*RIGID BODY`（TIE NSET / PIN NSET 参数）；`*COUPLING` + `*KINEMATIC` / `*DISTRIBUTING`（weighting method、influence region、moment release）
- `*SHELL TO SOLID COUPLING`；`*EMBEDDED ELEMENT`；`*FASTENER`（mesh-independent spot weld）；`*ORIENT` 用户子程序
- 声学界面：ASI 系列单元
- 代表输入文件：`xkcbeam.inp`、`xkcrevo.inp`（revolute 有限转动）、`xkcuniv.inp`（universal）、`xcouplingk_std_orient_*.inp`、`HingeDcoupRotCoupling.inp`、`PlateDcoupRotCoupling.inp`、`xshell2solid_<shell>_<solid>_<std|xpl>.inp` 系列、`xembedele*_std.inp` 系列

## 常见误区
- **把 PIN 连接当成能传力矩**：PIN 节点处刚体只有平动自由度，力矩不传递。
- **忽略 collinear cloud nodes 警告**：共线布置时某些力矩分量根本不被传递，需检查警告信息。
- **在 fastener 场景误用 continuum distributing coupling**：会在连接区产生虚假接触；应选 structural coupling。
- **connector 模拟 fastener 时忽略坐标系复合**：connector 截面坐标系作用于 fastener 坐标系之上，方向定义须相对 fastener 局部系。
- **刚体质量属性未核对 .dat 打印值**：验证流程要求同时做打印值核查与纯力/纯力矩加载分析。

## 要点速记
1. 选 TIE NSET 传力矩、PIN NSET 只传平动；刚体 TIE NSET ≈ BEAM MPC。
2. kinematic coupling 与等效 MPC 行为一致时优先引用 ch034 的 MPC 验证。
3. distributing coupling 默认权重 = tributary area；验证用非均匀网格 + 均布面载对比均布压力加载的位移。
4. shell-to-solid 耦合支持 continuum shell（SC8R/CSS8）作为实体侧接口。
5. embedded element 的正确性判据是"与等效 MPC 模型结果相同"。
6. spot weld 在 perturbation、NLGEOM、restart、substructure、submodeling 下均有验证算例，可直接引用。

## 关联
- **ch034**：Constraints（MPC 语义与 tie 约束）
- **ch036**：Constraints / Miscellaneous（overconstraint 检查）
- **ch008**：Connector element verification（fastener 的 connector 实现）
- **ch021**：Submodeling（spot weld 与 submodeling 联用）
- **外部概念**：tributary area weighting、fastener local coordinate system composition
