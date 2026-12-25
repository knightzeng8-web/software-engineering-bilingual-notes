---
title_zh: "状态图（面向对象动态模型）"
title_en: "State Diagram (OO Dynamic Model)"
chapter: 9
stage: "Object-Oriented Analysis"
priority: "core"
tags: ["oo", "uml", "state", "dynamic-model"]
---

# 状态图（面向对象动态模型） / State Diagram (OO Dynamic Model)

> **阶段 / Stage:** Object-Oriented Analysis  
> **章节 / Chapter:** 9  
> **优先级 / Priority:** 核心 / core

## 中文

- **用途**：描述一个对象/类的状态以及触发状态转换的事件。
- **符号**：初态实心圆；终态同心圆；状态圆角框；事件写在箭头旁；可写 `事件[守卫]/动作`。
- **画法**：先选对象 → 列状态 → 列事件 → 画转换 → 标初态/终态 → 补异常、取消、超时分支。
- **注意**：状态是持续条件；事件是瞬时发生；一张图只描述一个对象/类。

## English

- **Use**: describe the states of one object/class and the events that trigger transitions.
- **Symbols**: filled circle for the initial state; bull's-eye for the final state; rounded rectangles for states; events beside arrows; notation `event[guard]/action`.
- **How to draw**: choose the object → list states → list events → draw transitions → mark initial/final states → add exception, cancellation, and timeout branches.
- **Caution**: states are lasting conditions; events happen instantly; one diagram describes one object/class.

---

[← 返回目录 / Back to index](../../README.md)
