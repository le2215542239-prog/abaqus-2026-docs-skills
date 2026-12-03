---
name: abaqus-2026-scripting-reference
description: 'Abaqus 2026 脚本命令参考（Python/C++ 全部命令对象签名速查），写脚本查 API 签名/参数时用'
---

<!-- argument-hint: [主题、术语或章节号，如 ch001] -->

# Abaqus Scripting Reference Guide（Abaqus 2026）知识库
**来源**：Abaqus 2026 官方文档（本机 SIMULIA2026doc）· **生成**：2026-09-27
**定位**：技术细节速查。精确语法/签名以原文档为准；全局规划与验收以用户项目记忆为准。

## 如何使用

- **无参数** — 加载本页与章节索引
- **按主题** — 提问相关术语，按章节索引定位章节文件后阅读回答
- **按章节** — 说章节号（如 `ch012`）直接加载对应章节
- 章节文件在 `chapters/` 下按需加载，不一次占满上下文

---

## 章节索引

| # | 章节 |
|---|---|
| [ch001](chapters/ch001-preface-whats-new.md) | 前言与更新说明 |
| [ch002](chapters/ch002-cae-display-preferences.md) | Python commands / Abaqus/CAE Display Preferences commands |
| [ch003](chapters/ch003-adaptivity.md) | Python commands / Adaptivity commands |
| [ch004](chapters/ch004-amplitude.md) | Python commands / Amplitude commands |
| [ch005](chapters/ch005-animation.md) | Python commands / Animation commands |
| [ch006](chapters/ch006-annotation.md) | Python commands / Annotation commands |
| [ch007](chapters/ch007-assembly.md) | Python commands / Assembly commands |
| [ch008](chapters/ch008-basic-geometry.md) | Python commands / Basic geometry commands |
| [ch009](chapters/ch009-beam-section-profile.md) | Python commands / Beam Section profile commands |
| [ch010](chapters/ch010-boundary-condition-1.md) | Python commands / Boundary Condition commands（1/2） |
| [ch011](chapters/ch011-boundary-condition-2.md) | Python commands / Boundary Condition commands（2/2） |
| [ch012](chapters/ch012-calibration.md) | Python commands / Calibration commands |
| [ch013](chapters/ch013-canvas.md) | Python commands / Canvas commands |
| [ch014](chapters/ch014-connector.md) | Python commands / Connector commands |
| [ch015](chapters/ch015-constraint.md) | Python commands / Constraint commands |
| [ch016](chapters/ch016-customkernel.md) | Python commands / CustomKernel module |
| [ch017](chapters/ch017-datum.md) | Python commands / Datum commands |
| [ch018](chapters/ch018-display-group-p1.md) | Python commands / Display Group commands（1/2） |
| [ch019](chapters/ch019-display-group-commands-p2.md) | Python commands / Display Group commands（2/2） |
| [ch020](chapters/ch020-display-options-commands.md) | Python commands / Display Options commands |
| [ch021](chapters/ch021-edit-mesh-commands.md) | Python commands / Edit mesh commands |
| [ch022](chapters/ch022-engineering-feature-commands.md) | Python commands / Engineering Feature commands |
| [ch023](chapters/ch023-feature-commands.md) | Python commands / Feature commands |
| [ch024](chapters/ch024-field-commands.md) | Python commands / Field commands |
| [ch025](chapters/ch025-field-report-commands.md) | Python commands / Field Report commands |
| [ch026](chapters/ch026-filter-commands.md) | Python commands / Filter commands |
| [ch027](chapters/ch027-input-file-parser-commands.md) | Python commands / Input File Parser commands |
| [ch028](chapters/ch028-interaction-commands-p1.md) | Python commands / Interaction commands（1/4） |
| [ch029](chapters/ch029-interaction-commands-p2.md) | Python commands / Interaction commands（2/4） |
| [ch030](chapters/ch030-interaction-commands-p3.md) | Python commands / Interaction commands（3/4） |
| [ch031](chapters/ch031-interaction-commands-p4.md) | Python commands / Interaction commands（4/4） |
| [ch032](chapters/ch032-job-commands.md) | Python commands / Job commands |
| [ch033](chapters/ch033-load-and-load-case-commands-p1.md) | Python commands / Load and Load Case commands（1/4） |
| [ch034](chapters/ch034-load-and-load-case-commands-p2.md) | Python commands / Load and Load Case commands（2/4） |
| [ch035](chapters/ch035-load-and-load-case-commands-p3.md) | Python commands / Load and Load Case commands（3/4） |
| [ch036](chapters/ch036-load-and-load-case-commands-p4.md) | Python commands / Load and Load Case commands（4/4） |
| [ch037](chapters/ch037-material-commands-p1.md) | Python commands / Material commands（1/6） |
| [ch038](chapters/ch038-material-commands-p2.md) | Python commands / Material commands（2/6） |
| [ch039](chapters/ch039-material-commands-p3.md) | Python commands / Material commands（3/6） |
| [ch040](chapters/ch040-material-commands-p4.md) | Python commands / Material commands（4/6） |
| [ch041](chapters/ch041-material-commands-p5.md) | Python commands / Material commands（5/6） |
| [ch042](chapters/ch042-material-commands-p6.md) | Python commands / Material commands（6/6） |
| [ch043](chapters/ch043-mdb-commands.md) | Python commands / Mdb commands |
| [ch044](chapters/ch044-mesh-commands.md) | Python commands / Mesh commands |
| [ch045](chapters/ch045-messaging-commands.md) | Python commands / Messaging commands |
| [ch046](chapters/ch046-model-commands.md) | Python commands / Model commands |
| [ch047](chapters/ch047-odb-commands-p1.md) | Python commands / Odb commands（1/2） |
| [ch048](chapters/ch048-odb-commands-p2.md) | Python commands / Odb commands（2/2） |
| [ch049](chapters/ch049-odb-display-commands.md) | Python commands / Odb Display commands |
| [ch050](chapters/ch050-optimization-commands-p1.md) | Python commands / Optimization commands（1/3） |
| [ch051](chapters/ch051-optimization-commands-p2.md) | Python commands / Optimization commands（2/3） |
| [ch052](chapters/ch052-optimization-commands-p3.md) | Python commands / Optimization commands（3/3） |
| [ch053](chapters/ch053-part-commands.md) | Python commands / Part commands |
| [ch054](chapters/ch054-path-and-probe-commands.md) | Python commands / Path and Probe commands |
| [ch055](chapters/ch055-plot-options-p1.md) | Python commands / Plot Options commands（1/2） |
| [ch056](chapters/ch056-plot-options-p2.md) | Python commands / Plot Options commands（2/2） |
| [ch057](chapters/ch057-predefined-field.md) | Python commands / Predefined field commands |
| [ch058](chapters/ch058-print.md) | Python commands / Print commands |
| [ch059](chapters/ch059-property.md) | Python commands / Property commands |
| [ch060](chapters/ch060-region.md) | Python commands / Region commands |
| [ch061](chapters/ch061-section-p1.md) | Python commands / Section commands（1/2） |
| [ch062](chapters/ch062-section-p2.md) | Python commands / Section commands（2/2） |
| [ch063](chapters/ch063-session.md) | Python commands / Session commands |
| [ch064](chapters/ch064-sketcher.md) | Python commands / Sketcher commands |
| [ch065](chapters/ch065-step-p1.md) | Python commands / Step commands (step)（1/2） |
| [ch066](chapters/ch066-step-p2.md) | Python commands / Step commands (step)（2/2） |
| [ch067](chapters/ch067-step-misc-p1.md) | Python commands / Step commands (miscellaneous)（1/2） |
| [ch068](chapters/ch068-step-misc-p2.md) | Python commands / Step commands (miscellaneous)（2/2） |
| [ch069](chapters/ch069-step-output.md) | Python commands / Step commands (output) |
| [ch070](chapters/ch070-table-collection.md) | Python commands / Table Collection commands |
| [ch071](chapters/ch071-text-representation.md) | Python commands / Text Representation commands |
| [ch072](chapters/ch072-utility-view.md) | Python commands / Utility and View commands |
| [ch073](chapters/ch073-xy-commands.md) | Python commands / XY commands |
| [ch074](chapters/ch074-amplitude-commands.md) | C++ commands / Amplitude commands |
| [ch075](chapters/ch075-beam-section-profile-commands.md) | C++ commands / Beam Section profile commands |
| [ch076](chapters/ch076-connector-commands.md) | C++ commands / Connector commands |
| [ch077](chapters/ch077-filter-commands.md) | C++ commands / Filter commands |
| [ch078](chapters/ch078-material-commands-p1.md) | C++ commands / Material commands（1/5） |
| [ch079](chapters/ch079-material-commands-p2.md) | C++ commands / Material commands（2/5） |
| [ch080](chapters/ch080-material-commands-p3.md) | C++ commands / Material commands（3/5） |
| [ch081](chapters/ch081-material-commands-p4.md) | C++ commands / Material commands（4/5） |
| [ch082](chapters/ch082-material-commands-p5.md) | C++ commands / Material commands（5/5） |
| [ch083](chapters/ch083-odb-commands-p1.md) | C++ commands / Odb commands（1/2） |
| [ch084](chapters/ch084-odb-commands-p2.md) | C++ commands / Odb commands（2/2） |
| [ch085](chapters/ch085-property-and-section-commands-p1.md) | C++ commands / Property and Section commands（1/2） |
| [ch086](chapters/ch086-property-and-section-commands-p2.md) | C++ commands / Property and Section commands（2/2） |
| [ch087](chapters/ch087-infrastructure-commands.md) | C++ commands / Infrastructure commands |

## 范围与限制

本 skill 只覆盖本分册内容，为提炼总结而非原文；精确语法/签名/参数以原文档（`D:\Program Files\Dassault Systemes\SIMULIA2026doc\English\`）为准。官方示例脚本部分为 Python 2 旧语法，章节按原文保留，Abaqus 2026 实为 Python 3，用时须改写。
