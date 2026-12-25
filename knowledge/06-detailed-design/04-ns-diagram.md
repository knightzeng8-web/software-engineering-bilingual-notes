---
title_zh: "盒图（N-S 图）"
title_en: "Box Diagram (N-S Diagram)"
chapter: 6
stage: "Detailed Design"
priority: "core"
tags: ["design", "diagram", "ns-diagram"]
---

# 盒图（N-S 图） / Box Diagram (N-S Diagram)

> **阶段 / Stage:** Detailed Design  
> **章节 / Chapter:** 6  
> **优先级 / Priority:** 核心 / core

## 中文

- **定义**：使用嵌套矩形表示程序结构的图形工具，没有箭头。
- **画法**：顺序上下排列；选择用 IF-THEN-ELSE 分左右；循环用带边界的循环框。
- **特点**：强制使用结构化控制结构；层次清楚；没有流程线。
- **检查**：嵌套关系与伪代码一致；不要画成程序流程图。

## English

- **Definition**: A graphical tool that represents program structure with nested rectangles and no arrows.
- **How to draw**: sequence is stacked top-to-bottom; selection splits IF-THEN-ELSE; loops use bounded loop boxes.
- **Features**: forces structured control constructs; clear hierarchy; no flow lines.
- **Checks**: nesting matches the pseudocode; do not draw it as a program flowchart.

---

[← 返回目录 / Back to index](../../README.md)
