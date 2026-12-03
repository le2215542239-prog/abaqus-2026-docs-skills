# Chapter 064: Viewing results（4/11）

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：contour 颜色/限值/tick mark 定制、symbol 图、material orientation 图、X–Y 数据对象概念与读取

## 核心要点
本章继续 Visualization module：contour 图的颜色光谱与极值注记、symbol 图（矢量/张量箭头）与 material orientation 图的生成定制，以及 X–Y 数据对象的概念、命名规则与从 ODB 读取数据的方法。

## 关键概念
- **Color spectrum**：contour 色谱，默认 Rainbow（红=max→蓝=min）；7 个预定义光谱不可改名/删除；自定义光谱会话内有效、不写入 ODB，至少 2 色。
- **Symbol plot**：箭头显示矢量/张量大小与全局方向；张量图中箭头朝内=压、朝外=拉；不能对"存于节点的单元量"画符号图。
- **Material orientation plot**：在单元积分点画材料方向 triad；仅对请求了场输出的 shell 单元及定义了局部方向的 solid 单元有效；也支持 membrane/shell/surface 的加强层。
- **X–Y data object**：两列有序数对（X 列/Y 列），可来自 ODB、ASCII 文件、键盘或运算派生。
- **Quantity type**：描述某列数据的类别（80+ 预定义，如 time/stress/strain），用于 X–Y 报告与默认轴标签。

## 操作路径
**Contour 颜色与限值**：
- **Spectrum**（Contour Plot Options→Color & Style→Spectrum）：选预定义或新建光谱；正负极值等价的循环数据（如复数相位角 ±180°）选 **Wraparound**（两端皆绿）。legend 默认降序（max 在顶），可反转升序。超出限值的值默认灰色显示，可自定义颜色或在 legend 中隐藏（tick mark 图只画限值内曲线）。
- **新建光谱**（主菜单或 Results Tree）：Create Spectrum 对话框以上次修改/应用的光谱为底；可增删/移动/修改颜色；光谱色数与间隔数不一一对应时 CAE 自动映射。
- **极值注记**：toggle **Show location** 标注 `Min: value`/`Max: value` 并连线指向节点/面（quilt）/单元质心；注记自动生成、不能用 Annotation Manager 编辑，字体颜色随 legend；激活 view cut 时极值位置随显示更新；overlay plot 中不显示。显示注记会激活 legend 的 Show min/max values。
- **Tick mark 定制**：tick 轴长度、云图曲线颜色、与单元相交的 tick 值、梁单元法向；line-type 图的逐线样式也会体现在 tick 轴上。

**Symbol 图**（Plot→Symbols；ODB 用 Symbol Variable、MDB 用 Primary Variable）：
- 箭头画在结果位置：节点量在节点、积分点量在积分点。view cut 时对 nodal 变量从最近节点插值在切面上画箭头（切下/切上部分不插值）。默认最大值=最大箭头，其余按比例缩放。
- **Symbol Plot Options**：
  - **Color & Style**：`Uniform`（矢量单色；张量全部主分量可分别设 Maximum/Mid/Minimum principal 色，直接分量设 11/22/33 色，单分量设 Color）或 `Spectrum`（按箭头长度着色，选光谱+间隔数）。**Size** 滑块 0–30（默认 6），最大箭头尺寸，矢量/张量共享一个设置；**Basis** 选 `Screen size`（随 viewport 缩放）或 `Model size`（随模型缩放）。
  - **Limits**：指定 max 只显示 ≤max 的箭头，指定 min 只显示 >min 的箭头，legend 同步。
  - **Labels**：toggle `Display value next to vector symbol`；可设文本颜色/字体/数字格式（`Scientific` 5.01e5 / `Fixed` 501000.00 / `Engineering` 501E3）与小数位。
- **FREEBODY 符号图**：`FREEBODY` 变量=节点各 NFORCn 分量之和取反方向，表示当前 display group 对象的失衡力；默认只计入显示单元（NFORC1 contour 则考虑全模型）——这是唯一对 display group 敏感的情形。
- 复数形式在 Result Options 的 Complex Form tab 选择。

**Material orientation 图**（Plot→Material Orientations）：先选 step/frame 与 section point；top+bottom 同显时只显示 bottom。小应变壳单元的材料方向不随变形转动。复材可显示整个 layup 或单个 ply 的方向。**Material Orientation Plot Options**：triad 各轴的显隐、颜色、长度、粗细、箭头样式。

**X–Y 数据对象**：
- **命名三种形式**：`Temp-n`（在对话框点 Plot 生成的临时数据——不能编辑/复制/改名/删除/运算/出报告，须先 Save As；重画未保存数据曲线样式复位）；`XYData-n`（ASCII/Keyboard 对话框 Save As 的默认名）；meaningful name（保存时覆盖默认或事后改名；History Output/ODB Field Output 来源自动生成有意义的默认名）。
- **保存与持久化**：保存的对象仅会话内有效；跨会话须 copy to ODB（XY Data Manager 的按钮）或保存到 XML/MDB；ODB 中的对象打开即可画图，但编辑/改名/删除/运算前须 **load to current session**。非 history 来源的数据须先保存才能与其他对象同图。
- **插值**：combine/sum 等多对象运算及同表报告要求 X 坐标匹配；不匹配时 CAE 自动构造匹配 X 值并算 Y 值的临时数据点（不写入原对象）。
- **创建途径**（Tools→XY Data→Create）：ODB history output（选变量/步/读取频率/复数形式）；ODB field output；Thickness（壳厚度方向）；Free body（所有 active free body 的 NFORC）；Operate on X–Y data（表达式）；ASCII file（多列逗号/空格/tab 分隔，指定 X/Y 列与读取频率）；Keyboard（表编辑器，也可从文件读）；Path（路径结果）。还可在 Property module 材料表编辑器中创建。
- **Operate on XY Data 表达式语法**：函数多参数逗号分隔；数据对象名加引号；括号分组；默认校验表达式（数据量大可 toggle `Skip checks`）。
- **XY Data from ODB Field Output**：Position 下拉选输出位置（列表只列该位置可读的变量，quaternion 变量除外）；勾选变量/分量或 Edit 文本输入。Elements/Nodes tab 四种 Selection Method：`Pick from viewport`（注意点 Done 会退出 pick 且选择丢失，须重选方法）、`Element/Node labels`（选 part instance + 逗号或 `1:4` 范围，Highlight Items in Viewport 验证）、`Element/Node sets`（不含内部集）、`Internal sets`。X 值=总时间（时间分析），Y=变量值；节点处的单元数据受 averaging 控制，unique nodal 位置时平均恒为 100%。多变量×多位置时每个组合生成单独数据对象。

## 常见误区
- **对 Temp-n 数据做运算**：临时数据必须先 Save As。
- **以为 MDB 的 symbol 图受 Symbol Variable 控制**：MDB 用 primary variable，改 symbol variable 无效。
- **光谱色数=间隔数**：不要求，CAE 自动映射。
- **在 overlay plot 找 min/max 注记**：不显示。
- **忘了小应变壳材料方向不转动**：变形图中 triad 不随动是正常行为。

## 要点速记
1. 固定区间+固定光谱再做多模型/多帧对比。
2. 相位角类循环数据用 Wraparound 光谱。
3. symbol 图箭头大小用 Size+Basis 统一控制。
4. 材料方向图先选对 section point。
5. 要跨会话来回复用 X–Y 数据就 copy to ODB。

## 关联
- **ch063**：contour 类型与限值基础
- **ch065**：X–Y 数据读取进阶（thickness/free body/ASCII/keyboard）与运算
- **外部概念**：NFORC/FREEBODY、quantity type、Temp-n
