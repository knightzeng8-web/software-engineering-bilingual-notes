---
title_zh: "变换分析与事务分析"
title_en: "Transform Analysis and Transaction Analysis"
chapter: 5
stage: "Overall Design"
priority: "core"
tags: ["design", "dfd", "transform", "transaction"]
---

# 变换分析与事务分析 / Transform Analysis and Transaction Analysis

> **阶段 / Stage:** Overall Design  
> **章节 / Chapter:** 5  
> **优先级 / Priority:** 核心 / core

## 中文

- **变换流**：数据沿输入通路进入，经过变换中心，再沿输出通路离开。
- **变换分析**：判断输入流/变换中心/输出流 → 第一级分解为输入、变换、输出模块 → 第二级分解把 DFD 加工映射成模块。
- **事务流**：数据到达事务中心，按事务类型选择一条处理路径。
- **事务分析**：找出事务中心；结构图顶层为分派模块，下面按不同类型画处理模块。
- **用途**：把 DFD 映射成软件结构图，是 DFD → 结构图的桥梁。

## English

- **Transform flow**: data enters along an input path, passes through a transform centre, and leaves along an output path.
- **Transform analysis**: identify input flow, transform centre, and output flow → first-level decomposition into input, transform, and output modules → second-level mapping of DFD processes to modules.
- **Transaction flow**: data arrives at a transaction centre, which selects a processing path according to the transaction type.
- **Transaction analysis**: identify the transaction centre; the structure chart has a dispatch module on top and one processing module per transaction type below.
- **Use**: mapping a DFD into a software structure chart; it is the bridge from DFD to structure chart.

---

[← 返回目录 / Back to index](../../README.md)
