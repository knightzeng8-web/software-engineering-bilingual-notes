---
title_zh: "层次图、HIPO 图与结构图"
title_en: "Hierarchy Charts, HIPO, and Structure Charts"
chapter: 5
stage: "Overall Design"
priority: "core"
tags: ["design", "diagram", "structure-chart", "hipo"]
---

# 层次图、HIPO 图与结构图 / Hierarchy Charts, HIPO, and Structure Charts

> **阶段 / Stage:** Overall Design  
> **章节 / Chapter:** 5  
> **优先级 / Priority:** 核心 / core

## 中文

- **层次图**：描述软件的层次结构，模块用方框表示，上下级用线连接。
- **HIPO 图**：层次图加每个模块的 IPO 图；HIPO = Hierarchy plus Input-Process-Output。
- **结构图**：描述模块及调用关系；方框是模块，连线/箭头表示调用；是总体设计的核心图。
- **结构图画法**：先判断变换流或事务流；变换流按输入/变换/输出分解，再做第二级分解；事务流在事务中心按类型分派。
- **检查**：顶层控制模块、模块名、调用方向、输入输出边界；不要与 DFD 混淆。

## English

- **Hierarchy chart**: shows the software hierarchy; modules are boxes connected by lines to their subordinates.
- **HIPO**: hierarchy chart plus an IPO chart for each module; HIPO = Hierarchy plus Input-Process-Output.
- **Structure chart**: shows modules and their call relationships; boxes are modules, lines/arrows are calls; it is the key overall-design diagram.
- **How to draw**: decide whether the flow is transform or transaction; for transform flow, decompose into input/transform/output and then perform second-level decomposition; for transaction flow, dispatch by transaction type at the transaction centre.
- **Checks**: top control module, module names, call direction, input/output boundaries; do not confuse it with a DFD.

---

[← 返回目录 / Back to index](../../README.md)
