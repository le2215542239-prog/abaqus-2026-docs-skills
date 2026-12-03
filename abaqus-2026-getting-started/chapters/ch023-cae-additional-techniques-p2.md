# Chapter 023: Using Additional Techniques to Create and Analyze a Model in Abaqus/CAE（2/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Constraining the pin / Modifying the boundary condition applied to the pin / Constraining the solid hinge piece / Applying a load to the solid hinge / Deciding what needs to be partitioned / Partitioning the flange with the lubrication hole / Assigning mesh controls / Assigning the Abaqus element type / Seeding the part instances / Meshing the assembly / Creating and submitting a job / Displaying and customizing a contour plot / Using display groups / Summary

## 核心要点
本章是进阶 CAE 教程下半：铰链模型的 BC 跨步修改、压力加载、分区（partition）实现六面体网格、单元/种子/网格属性指派、作业监控与 DOF 监视图、云图定制与 display group。查本章的场景：接触模型分步约束管理、网格分区决策、后处理子集显示。

## 关键概念
- **特殊管理器（Manager）**：BC/load/interaction 等按步生效的对象用管理器跨步修改状态（Created → Propagated → Modified/Inactive）。
- **分区（partition）**：把 cell 切成可结构化/扫掠网格的区域；切割面三选法（点+法向 / 三不共线点 / 边+边上点），切割面无限延伸，不必在被切 cell 内。
- **网格颜色编码**：绿=structured、黄=sweep、橙=六面体默认形状无法划分需继续分区（或改用 tet 自由网格）。
- **dependent instance 约束**：所有依赖实例几何（含分区）与网格必须与原始 part 一致——分区必须在原 part 上做，网格属性也指派给原 part。
- **display group**：Results Tree 中按 instance/set 替换显示子集；右键 Replace。
- **CPRESS**：接触压力变量，配合 display group 查看被遮挡接触面结果。

## 命令与 API（CAE 操作路径）
- BC 跨步修改：Boundary Condition Manager → 选中 BC 在 Load 步的单元格 → Edit，放开指定自由度（销钉放开 1 向平动与绕 2 轴转动；实体铰链单节点放开 1 向）。
- 载荷：Load 步 Pressure，幅值 −1.E6（负压 = 箭头指出面外，即 1 向拉）。
- 分区：`Tools → Partition` → Type=Cell、Method=Define cutting plane → 3 points 选三点竖向切开 flange；区域变黄即完成。
- 网格属性（对每个 hinge part 分别做）：Mesh Controls 查看技术；Element Type = Standard / Linear / 3D Stress / Hex / Reduced Integration → C3D8R；Global Seeds 0.004（Learning Edition 用 0.008）；最后 Mesh → Part。解析刚体面不能划分网格、不能赋种子/单元类型。
- 作业：Jobs → PullHinge；右键 Monitor 看 Errors/Warnings 页签；DOF Monitor 的 X–Y 图在独立窗口实时更新；Completed 后右键 Results 进 Visualization。
- 云图定制：Options → Common → Deformation Scale Factor = Uniform, 100；无结果面默认白色，在 Results Tree 的 Surface Sets 中右键 Remove 去掉；Field Output toolbar 切变量（S11、Max. Principal、Mises）。
- 接触压力云图：display group 只留 HINGE-HOLE-1 → Result → Field Output → toggle List only variables with results: at surface nodes → 选 CPRESS。

## 常见误区
- **分区后旧表面失效**：分区可能使 flange 面/孔面上的表面不可用——手工 contact pair 需重定义表面；自动定义的删除重建即可。作业提交前的相关警告要处理。
- **分区使 coaxial 定位约束失效**：若定位约束未转为绝对位置，分区后需回 Assembly 重建 coaxial 约束。
- **在实例上分区**：dependent 实例不允许；必须回原始 part 操作。
- **橙色区域硬上六面体**：要么继续分区，要么换 tet 自由网格。
- **变形显示误读**：默认 deformation scale factor 夸大变形；几何线性分析中 CAE 自动缩放，要设 Uniform + 明确值（或 1.0）。

## 要点速记
1. 接触模型 BC 分两步：第一步全约束建立接触，第二步放开加载方向自由度。
2. 网格颜色是分区决策依据：绿/黄可直接划，橙必处理。
3. 分区、种子、单元类型都对原 part 做，不对实例做。
4. 提交后开 Monitor；DOF Monitor 实时跟踪关键自由度。
5. 看接触面结果先建 display group 剥掉遮挡件，再画 CPRESS。

## 关联
- **ch022**：本章上半——铰链建模与接触定义。
- **ch021**：基础建模流程。
- **ch024**：Visualization 模块全部绘图类型的系统教程。
- **外部概念**：structured/sweep/free 网格技术、deformation scale factor、CPRESS/COPEN。
