---
name: abaqus-2026-interactions
description: 'Abaqus 2026 相互作用指南（接触/约束/连接器），定义接触与连接行为时用'
---

<!-- argument-hint: [主题、术语或章节号，如 ch001] -->

# Abaqus Interactions Guide（Abaqus 2026）知识库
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
| [ch001](chapters/ch001-overview-and-whats-new.md) | 前言与更新说明 |
| [ch002](chapters/ch002-contact-interactions-overview.md) | Defining Contact Interactions |
| [ch003](chapters/ch003-general-contact-standard.md) | Defining Contact Interactions / Defining General Contact in Abaqus/Standard |
| [ch004](chapters/ch004-contact-pairs-standard.md) | Defining Contact Interactions / Defining Contact Pairs in Abaqus/Standard |
| [ch005](chapters/ch005-general-contact-explicit.md) | Defining Contact Interactions / Defining General Contact in Abaqus/Explicit |
| [ch006](chapters/ch006-contact-pairs-explicit.md) | Defining Contact Interactions / Defining Contact Pairs in Abaqus/Explicit |
| [ch007](chapters/ch007-contact-property-models.md) | Contact Property Models / Mechanical Contact Properties |
| [ch008](chapters/ch008-contact-initialization.md) | Contact Initialization |
| [ch009](chapters/ch009-contact-formulations-standard.md) | Contact Formulations and Numerical Methods / Contact Formulations, Numerical Methods, and Controls in Abaqus/Standard |
| [ch010](chapters/ch010-contact-formulations-explicit.md) | Contact Formulations and Numerical Methods / Contact Formulations, Numerical Methods, and Controls in Abaqus/Explicit |
| [ch011](chapters/ch011-contact-difficulties-standard.md) | Contact Difficulties and Diagnostics / Resolving Contact Difficulties in Abaqus/Standard |
| [ch012](chapters/ch012-contact-difficulties-explicit.md) | Contact Difficulties and Diagnostics / Resolving Contact Difficulties in Abaqus/Explicit |
| [ch013](chapters/ch013-contact-elements-overview.md) | Contact Elements in Abaqus/Standard |
| [ch014](chapters/ch014-gap-contact-elements.md) | Contact Elements in Abaqus/Standard / Gap Contact Elements |
| [ch015](chapters/ch015-tube-to-tube-contact-elements.md) | Contact Elements in Abaqus/Standard / Tube-to-Tube Contact Elements |
| [ch016](chapters/ch016-slide-line-contact-elements.md) | Contact Elements in Abaqus/Standard / Slide Line Contact Elements |
| [ch017](chapters/ch017-rigid-surface-contact-and-cavity-radiation.md) | Contact Elements in Abaqus/Standard / Rigid Surface Contact Elements |

## 范围与限制

本 skill 只覆盖本分册内容，为提炼总结而非原文；精确语法/签名/参数以原文档（`D:\Program Files\Dassault Systemes\SIMULIA2026doc\English\`）为准。官方示例脚本部分为 Python 2 旧语法，章节按原文保留，Abaqus 2026 实为 Python 3，用时须改写。
