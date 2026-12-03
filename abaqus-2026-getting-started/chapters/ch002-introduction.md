# Chapter 002: Introduction

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：The Abaqus products、How to use this guide、Conventions used in this guide、Basic mouse actions、Abaqus documentation、Getting help、Technical support、Systems support、Support for academic institutions、Obtaining nodal displacements using implicit methods、Stress wave propagation illustrated

## 核心要点
本章介绍 Abaqus 产品线构成、本书使用方法与排版约定、鼠标操作术语、配套文档体系与技术支持渠道，并用桁架例说明 implicit 与 explicit 求解的本质区别。刚接触 Abaqus 或需要查文档/求支持时查阅。

## 关键概念
- **Abaqus/Standard**：通用分析产品，隐式（implicit）求解——每个 increment 解耦联方程组；覆盖静态、动态、热、电、电磁等线性与非线性问题。
- **Abaqus/Explicit**：显式动态有限元产品，不求解耦联方程组、不组集全局刚度矩阵，按小时间增量逐步推进；适合冲击、爆炸等瞬态动力学及成形等高度非线性接触问题。
- **Abaqus/CAE**（Complete Abaqus Environment）：交互式图形环境，完成几何建模、分区、赋材料/载荷/边界、网格划分、作业提交监控；Visualization module 用于结果后处理。
- **Abaqus/Viewer**：Abaqus/CAE 的子集，仅含 Visualization module 的后处理能力。
- **Abaqus/Aqua / Design / AMS / Foundation**：可选模块——海洋工程载荷、设计灵敏度、AMS 特征值求解器、高效线性分析入口；本书均不讨论。
- **Geometry translators**：CATIA V5/V6、SOLIDWORKS、Pro/ENGINEER、NX 的 Associative Interface 及 Parasolid 几何导入工具。
- **implicit vs. explicit**：implicit 在每个增量末解方程组求节点位移；explicit 不解方程组，运动学地逐步推进（应力波逐单元传播）。

## 命令与工具
- `abaqus cae`：启动 Abaqus/CAE（等宽字体表示需原样键入的命令）。
- **abaqus fetch utility**：从 release 自带压缩包中提取示例 input 文件，可自行运行算例。
- **abaqus findkeyword utility**：按 keyword/功能搜索示例问题数据库（Querying the Keyword/Problem Database）。
- 每个教程算例附 Python 脚本（Example Files 节）与 Abaqus/CAE Plug-in toolset 的 Getting Started Examples 对话框插件脚本，可一键重建完整模型。

## 排版与操作约定

| 约定 | 含义 |
| --- | --- |
| Courier 等宽字体 | 需原样键入的命令，如 `abaqus cae` |
| **粗体** | 菜单选择、对话框选项卡、屏幕标签，如 View→Graphics Options→Contour Plot Options |
| Sketcher 图 | 二维轮廓 sketch 构成 native part 特征几何；主网格线实线、次网格线与坐标轴虚线 |
| View orientation triad | 默认 x-y-z 标注；本书用 1-2-3 以对应自由度与输出标签 |

鼠标术语：click（默认 button 1）、drag、point、select、ShiftClick、CtrlClick。Abaqus/CAE 按三键鼠标设计；双键鼠标可同时按两键模拟 button 2（滚轮键应配置为中键）。

## 文档与技术支持
- 核心指南：Abaqus Analysis User's Guide 类（单元、材料、过程、输入规范）、Abaqus/CAE User's Guide、Example Problems Guide、Benchmarks Guide（NAFEMS 等基准）、Verification Guide、Theory Guide、Keywords Guide、User Subroutines Guide、Release Notes、Configuration Guide。
- 在线资源：www.3ds.com/simulia（FAQ、系统要求、benchmark timing、培训等）。
- 技术支持：http://www.3ds.com/support 的 Submit a request，或 LOCATION DIRECTORY 查区域电话；联系时备好模型描述、错误信息与相关文件，项目早期求助更容易解决问题。
- 学术机构：Academic Software License Agreement 下仅提供许可/安装初期支持；可购买与年度租约配套的技术支持账户；加入 SIMULIA Learning Community。
- 帮助系统：主菜单选 Help 后光标变问号，点击窗口任意部件在浏览器打开对应文档；Linux 下需 Firefox（可用环境文件 `browser_type`、`browser_path` 变量定制）。

## 常见误区
- **以为 explicit 只是 implicit 的变体**：两者数值框架根本不同——implicit 组集并求解全局方程组，explicit 靠小时间步逐节点传播应力波，适用问题类型也不同。
- **忽略示例脚本**：每个算例都可用脚本重建；脚本生成的模型与手工步骤可能略有差异（材料名、节点号等），属正常，可忽略。
- **学术用户指望完整技术支持**：学术许可仅覆盖许可/安装问题初期支持。

## 要点速记
1. 全书算例务必亲手做一遍——大量实用建议只在操作步骤里。
2. 静力学选 Abaqus/Standard，短时冲击/成形选 Abaqus/Explicit。
3. 新功能上手前先在 Example Problems Guide 找相关算例，用 `abaqus fetch` 取 input 文件跑一遍。
4. 报技术支持前收集模型描述、错误信息和文件，尽量在线提交。
5. 视图三角标本书用 1-2-3 标注，与自由度编号对应。

## 关联
- **ch003**：Abaqus Basics 是全书第一个完整算例（overhead hoist），本章的阅读指南直接指向它。
- **ch012 / ch013**：Stress wave propagation 的显式动力学概念在 Nonlinear Explicit Dynamics 章展开。
- **外部概念**：有限元 implicit/explicit 时间积分、SIMULIA 文档体系。
