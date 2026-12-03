# Chapter 001: 前言与更新说明

> 来源：Abaqus Configuration Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：What's New、Abaqus Configuration Guide

## 核心要点
介绍 Abaqus Configuration Guide 的内容范围与 2024–2026 各版本的配置相关更新。内容很少，快速浏览即可。

## 关键概念
- **Abaqus Configuration Guide 定位**：面向 Abaqus 2026 的定制（customizing）指南；安装过程本身见 SIMULIA Installation Guide。
- **environment file**：定制 Abaqus 安装的核心机制，尤其重要的是指定存放 scratch 文件的文件系统。
- **定制三大主题**：环境文件与本地默认（Customizing the Abaqus environment）、批队列定义、CAE/Viewer 用户界面/打印机/显卡调优。

## 命令与 API
本章无具体命令。

## 常见误区
- **在本册找安装步骤**：安装过程在 SIMULIA Installation Guide，本册只讲安装后的定制。
- **忽视 scratch 文件系统选择**：官方在概览中特别点名 scratch 文件系统"particularly important"，直接影响分析性能。

## 要点速记
1. 记住版本动态：2026 GA、2025 FD02–FD04、2025 GA、2024 FD02–FD04、2024 GA 在配置方面均为"no enhancements"。
2. 唯一实质更新是 2024 FD01：新增 `threads_per_mpi_process` 并行参数，可在 pure MPI（DMP）、pure threads（SMP）、hybrid（HMP）三种模式间选择。
3. 2025 FD01 起各指南 PDF 随 HTML 版本同步更新，可从各指南概览页直接下载。
4. 调并行执行模式时查 ch002 的 Parallelization parameters。

## 关联
- **ch002**：`threads_per_mpi_process` 所在的 parallelization parameters。
- **ch005/ch006**：CAE/Viewer 界面与显卡调优，对应概览提到的第三主题。
- **外部概念**：SIMULIA Installation Guide（安装）、Abaqus Execution Guide（环境文件在执行侧的用法）。
