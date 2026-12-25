---
title_zh: "建立动态模型与功能模型"
title_en: "Building the Dynamic and Functional Models"
chapter: 10
stage: "Object-Oriented Analysis"
priority: "core"
tags: ["oo", "ooa", "dynamic-model", "functional-model"]
---

# 建立动态模型与功能模型 / Building the Dynamic and Functional Models

> **阶段 / Stage:** Object-Oriented Analysis  
> **章节 / Chapter:** 10  
> **优先级 / Priority:** 核心 / core

## 中文

- **动态模型**：编写脚本（正常流程、特殊情况、出错/取消）→ 提取事件 → 画事件跟踪图 → 画状态图 → 合并和审查。
- **状态图**：只考虑有重要交互行为的对象；事件写箭头；补异常、超时、取消分支。
- **功能模型**：基本系统模型（一个加工）→ 功能级 DFD → 描述加工；也可用用例图表达功能。
- **一致性**：对象模型、动态模型、功能模型中的类、事件、数据流、处理要能对应。

## English

- **Dynamic model**: write scripts (normal flow, special cases, errors/cancellation) → extract events → draw event-trace diagrams → draw state diagrams → merge and review.
- **State diagrams**: consider only classes with important interaction behaviour; write events on arrows; add exception, timeout, and cancellation branches.
- **Functional model**: basic system model (one process) → functional DFD → describe each process; use-case diagrams can also express functions.
- **Consistency**: classes, events, data flows, and processes in the object, dynamic, and functional models must correspond.

---

[← 返回目录 / Back to index](../../README.md)
