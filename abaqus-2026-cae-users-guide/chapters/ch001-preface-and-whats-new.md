# Chapter 001: 前言与更新说明

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/CAE User's Guide（概览）、What's New

## 核心要点
本章交代本册定位（Abaqus/CAE 图形界面的完整使用参考，涵盖建模、分析与结果可视化）以及 Abaqus 2026 各版本的 GUI 新增功能；升级用户先查本章确认旧流程是否有新入口。

## 关键概念
- **Abaqus/CAE User's Guide**：Abaqus/CAE 的完整使用参考，属于 Abaqus 文档集的一部分；Abaqus/Viewer 用户应查阅本册中 Visualization module 相关内容。
- **PDF 版本**：可从本指南概览页下载 `Abaqus/CAE User's Guide.pdf`；自 2025 FD01 起 PDF 与 HTML 版随每次发布同步更新。
- **What's New 页面**：按发布批次（GA、FD01–FD04）列出 Abaqus/CAE 的功能增强，每条含 Benefits 与 Related topics 链接。

## 2026 GA（2025 年 11 月）主要更新
- 新增预定义场 GUI 支持：Fluid Electric Potential、Solid Electric Potential、Ion Concentration predefined field，均无需再用 keywords editor。
- 新增边界条件/载荷：Electric Potential Electrolyte、Ion Concentration 边界条件；Distributed Ion Concentration Body Flux、Ion Concentration Flux 载荷；耦合热电化学分析中的 Fluid Surface Current。
- Tie constraints 支持更多自由度（temperature、pore pressure、electric potential in solid/fluid、ion concentration in fluid）；Coupling constraints 支持 **Uniform** 耦合类型。
- GUI 支持定义 coupled thermal-electrochemical、coupled thermal-electrochemical structural、coupled thermal-electrochemical structural pore pressure 分析步。
- 支持在单元演化面（evolving face）上定义 surface film condition 与 surface radiative interaction。
- 接触属性：新增 gap diffusivity；gap electrical conductance 与 gap heat generation 扩展选项（Type=solid/liquid 等）。
- 新增 Step Control 的 GUI 定义；pre-tension section 支持 follower 参数（大位移中法向随动更新）。
- 新插件：View Cut along a Path（Visualization module 中沿用户定义路径移动剖切面）。

## 近期历史版本要点
- **2025 FD01**：动画可保存/加载 MP4 与 animated GIF（MP4 支持 MPEG-4 codec；系统装有支持 H.264 的 FFmpeg 时可用 H.264）。
- **2025 GA**：AutoCAD DXF 草图导入增强（polylines、splines、ellipses 等）；wear surface property 与 general contact 中的磨损建模；rotordynamic loads 作为 rotational body force；fluid inflator/fluid exchange 支持按步激活；dependent part instance 上可创建 seam。
- **2024 FD03**：Transient Modal Dynamic 默认改用 state space solver（传统求解器需用 keywords editor）；3DEXPERIENCE Platform Connector 启动时可选云端 SIM Unit 许可。
- **2024 GA**：Abaqus Python 升级到 Python 3.10（原 2.7）；continuum particle 单元渲染样式；Abaqus/Standard general contact 可在任意分析步定义；contact mass scaling；Property module 新增 channel 与 hat 梁截面；*BEAM SECTION 支持 beam section offset；discrete fasteners/coupling 支持 rotational coupling；静力摄动步支持 linearized contact（LCP）。

## 常见误区
- **仍用 keywords editor 写新功能**：2026 中电化学相关的预定义场/边界条件/载荷、step control 等已可在 GUI 直接定义，不必再手写 keyword。
- **沿用旧默认求解器认知**：2024 FD03 起 transient modal dynamic 默认 state space solver，复现旧结果时注意差异。

## 要点速记
1. 升级后先读 What's New，按 GA/FD 批次核对常用功能入口变化。
2. 2026 电化学（ion concentration / electric potential）全流程已 GUI 化。
3. PDF 指南随每次发布更新，可直接从概览页下载。
4. Python 3.10 是脚本基线，勿再按 Python 2.7 写脚本。

## 关联
- **ch016–ch018**：Property module 材料定义，涉及 What's New 中 channel/hat 截面等新功能。
- **外部概念**：Abaqus Scripting（Python 3.10）、keywords editor、SIM Unit 许可。
