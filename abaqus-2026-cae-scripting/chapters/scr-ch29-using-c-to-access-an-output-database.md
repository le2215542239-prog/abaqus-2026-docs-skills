# Chapter scr-29: Accessing an Output Database / Using C++ to access an output database

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About the C++ interface / What do you need to access the output database?

## 核心要点
介绍 ODB 的 C++ 接口定位：与 Abaqus Scripting Interface（Python）紧密对应，差异仅源于两种语言本身的差别；C++ 接口面向有高性能需求的用户，其余用户应优先使用 Python 接口。

## 关键概念
- **C++ ODB API**：与 Python 接口对象模型对应的 C++ 类库（类名形如 `odb_Odb`、`odb_Step`），用于高性能后处理程序。
- **适用人群**：高性能需求（大模型批量数据处理）；一般用途推荐 Python 的 Abaqus Scripting Interface。
- **前置知识**：
  1. Abaqus 输出数据基础——instance、field、history 概念；
  2. C++ 编程；
  3. C++ API 的 utility interface（`odb_String`、`odb_Sequence*` 等工具类）；
  4. Abaqus 对象的使用方式；
  5. C++ 源码的编译与链接。
- **接口差异来源**：仅由 Python 与 C++ 语言本质差异造成（如内存管理、迭代器、引用语义），概念模型一致。

## 命令与 API
本章为概览页，不含具体签名；后续章节展开：`odb_API.h` 头文件、`openOdb(...)`、`ABQmain` 入口、编译链接（见 scr-ch31/32）。

## 常见误区
- **默认选 C++**：没有性能瓶颈时应先用 Python 接口，C++ 只在高性能场景必要。
- **忽略 utility interface**：C++ API 的字符串/序列都用 `odb_*` 工具类，不是 STL，须先学习。

## 要点速记
1. 默认用 Python 接口，只有高性能需求才选 C++。
2. 学 C++ API 前先掌握 utility interface 与编译链接流程。
3. Python 与 C++ 的对象模型一一对应，概念可互相迁移。

## 关联
- **scr-ch31**：C++ 版 ODB 对象模型与编译链接。
- **scr-ch32/33/34**：从现有应用接入、API 架构、utility 类。
- **scr-ch35–39**：C++ 版读/写/运算/效率/示例。
- **外部概念**：Python↔C++ 双 API 同构设计。
