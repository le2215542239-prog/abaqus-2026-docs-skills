# Chapter 012: Working with Abaqus/CAE Model Databases, Models, and Files（4/4）—— 装配导入补充与全部导出任务页

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Import assembly from Elysium assembly file / Elysium Neutral file / Parasolid file；Import model（input file reader 任务页）；Export sketch（ACIS/IGES/STEP）；Export part（ACIS/IGES/STEP/VDA）；Export assembly to ACIS；Export viewport to VRML / 3D XML / OBJ；Export to Nastran bulk data

## 核心要点
本章收尾导入导出主题：Elysium/Parasolid 装配导入步骤、File→Import→Model 对话框，以及 File→Export 的全部格式（sketch/part/assembly 几何导出与 VRML/3D XML/OBJ 视口导出、Nastran .bdf 导出）；把模型交给其他 CAD/CAE 工具时查本章。

## 关键概念与操作

### 装配导入（File→Import→Assembly 补充格式）
- **Elysium assembly file（.eaf）**：由各 associative interface 生成；part 几何文件必须与 .eaf 同目录（几何文件类型取决于所用的 associative interface）；仅手工 associative import 时使用。
- **Elysium Neutral（.enf，ProE/NX/CATIA V6）**：File Filter 选 `ProE/NX Elysium Neutral (*.enf*)`；对话框中点装配名导入全部实例，或展开勾选部分实例；完成后提示 invalid/imprecise 实例，用 Query toolset 定位。
- **Parasolid 装配（.x_t/.x_b/.xmt）**：流程同上（File Filter 选 `Parasolid (*.x_t*,*.x_b*, *.xmt*)`）。

### 导入模型对话框（File→Import→Model）
文件类型选项与扩展名：Abaqus/CAE Database（.cae）；Abaqus Input File（.inp、.pes）；Abaqus Output Database（.odb）；Nastran Input File（.bdf、.dat、.nas、.nastran、.blk、.bulk）；Ansys Input File（.cdb）。列表随所选类型过滤；选 .cae 时弹出 Import Model from Model Database 选模型。

### 几何导出（File→Export）
- **Sketch**→ACIS / IGES / STEP：草图保存后可随时导出，用于与其他 CAD 交换草图。
- **Part**→ACIS / IGES / STEP / VDA-FS：先把 part 显示在当前 viewport；只导出几何，**orphan elements 不包含**。
- **Assembly**→ACIS：
  - *ACIS part (SAT)*：每个 part 按装配位置变换后的副本写入一个平面 part 文件（无装配结构）；重新导入后逐 part 实例化即可凭位置信息复原装配；不能直接作为装配导入。
  - *ACIS assembly (ASAT)*：真正的 part-instance 信息（part 不重复、独立位置信息、支持 model instance）；**Abaqus/CAE 不支持导入 ASAT**。
  - 变换全部应用；装配级约束（parallel face、coaxial 等）不导出；orphan elements 不导出。

### 视口导出（File→Export→VRML / 3D XML / OBJ，导出当前 viewport 内容）
- **VRML**（标准或压缩版，压缩版显著更小、需解压回 ASCII；单位一律为米；需 Cortona/Cosmo 等插件查看）：不导出动画、二维内容（sketch、layer）、triad 与箭头 annotation；视口文字可能偏小，导出前调大字体；shell/membrane 的 SPOS/SPOS 面标签按导出时视角写入，旋转后标签不再对应。
- **3D XML**（免费 3D XML Player 查看，CATIA V5 可直接看；不能用于向 3DEXPERIENCE 平台传模型）：只显示静态图；一/二维特征（beam/truss、线框图、reference points、sketch、layer）、坐标 triad、文字（annotations、legend、label）不导出；Player 默认 Z 轴朝上而 CAE 默认 Y 朝上，导出时自动绕 X、Z 各转 90° 对齐默认视图；部分 viewer 不支持 texture mapping，contour 图需把 Contour Method 改为 Tessellated；Player 中看线特征选 Shading with Edges。
- **OBJ**：Visualization module 只导出 mesh（按当前 step/frame，未变形图导未变形、变形图导变形）；其他模块显示 mesh 导 mesh，否则导 geometry；质量与文件大小取决于 curve refinement 设置。

### Nastran 导出（Job module）
Job→Export→Nastran（或 Model Tree 中 Jobs 容器右键 job）：把 job 关联的模型与作业数据导出为 Nastran bulk data file（.bdf）；只含选定 history 数据，**不含 parts and assemblies**（Nastran 不支持）；keyword 映射详见 Translating an Abaqus Input File to a Partial Nastran Bulk Data Text File。

## 常见误区
- **想用 SAT 传装配结构**：SAT 是平铺 part 文件，结构靠位置信息复原；ASAT 有结构但 CAE 不能导入。
- **在 3D XML 里找文字标注**：文字不导出，需要文字用打印图像或 VRML（VRML 至少保留 viewport 文字）。
- **VRML 里尺寸不对**：VRML 单位固定为米。
- **导出 part 找不到网格**：part 导出只含几何，orphan mesh 不会出现在几何文件中。

## 要点速记
1. 给 CAD 回传几何：part 用 STEP/ACIS；装配用 ACIS SAT（位置可复原）。
2. 网页/报告嵌 3D：VRML（含文字）或 3D XML（干净模型）。
3. 给渲染/游戏管线：OBJ（Visualization 中只出 mesh）。
4. 给 Nastran 用户：Job module 导 .bdf，别指望装配结构。
5. 导入 Elysium/Parasolid 装配后先查 invalid/imprecise 提示。

## 关联
- **ch011**：part 逐格式导入与 IGES 细节。
- **ch010**：导入概念与 associative interfaces。
- **ch007–ch008**：打印图像导出（2D 图片类输出）。
- **外部概念**：3D XML Player、VRML viewer、Nastran bulk data。
