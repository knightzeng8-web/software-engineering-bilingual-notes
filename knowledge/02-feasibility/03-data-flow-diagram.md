---
title_zh: "数据流图（DFD）"
title_en: "Data Flow Diagram (DFD)"
chapter: 2
stage: "Feasibility Study / Requirements Analysis / OOA"
priority: "core"
tags: ["feasibility", "requirements", "diagram", "dfd"]
---

# 数据流图（DFD） / Data Flow Diagram (DFD)

> **阶段 / Stage:** Feasibility Study / Requirements Analysis / OOA  
> **章节 / Chapter:** 2  
> **优先级 / Priority:** 核心 / core

## 中文

- **定义**：用外部实体、加工、数据存储、数据流四种元素描述数据如何进入系统、被处理、保存和输出。
- **符号**：外部实体用方框；加工用圆角矩形；数据存储用开口长框或平行线；数据流用带箭头的线。
- **顶层图**：整个系统只画一个加工，表示系统边界和外部输入输出。
- **分解**：把上层加工拆成若干子加工；补数据存储；父图与子图边界输入输出必须平衡。
- **规则**：外部实体不直接连数据存储；存储只能经加工读写；不画控制流；加工名用“动词+名词”，数据流名用名词。

## English

- **Definition**: Describes how data enters a system, is processed, stored, and sent out, using external entities, processes, data stores, and data flows.
- **Symbols**: external entities as rectangles; processes as rounded rectangles; data stores as open-ended rectangles or parallel lines; data flows as arrows.
- **Context diagram**: one process represents the whole system and defines its boundary and external inputs/outputs.
- **Decomposition**: split a process into subprocesses, add data stores, and balance boundary flows between parent and child diagrams.
- **Rules**: no direct external-entity-to-data-store flow; stores are read/written only through processes; no control flow; process names use verb + noun, data-flow names use nouns.

---

[← 返回目录 / Back to index](../../README.md)
