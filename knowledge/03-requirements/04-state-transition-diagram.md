---
title_zh: "状态转换图"
title_en: "State Transition Diagram"
chapter: 3
stage: "Requirements Analysis / OOA"
priority: "core"
tags: ["requirements", "diagram", "behavior", "state"]
---

# 状态转换图 / State Transition Diagram

> **阶段 / Stage:** Requirements Analysis / OOA  
> **章节 / Chapter:** 3  
> **优先级 / Priority:** 核心 / core

## 中文

- **定义**：行为模型；描述对象的状态以及引起状态转换的事件。
- **符号**：初态实心圆；终态同心圆；状态用圆角框；转换用箭头；格式 `事件[守卫条件]/动作`。
- **画法**：先确定画哪一个对象 → 找状态 → 找事件 → 画转换 → 标初态/终态 → 检查取消、超时和异常分支。
- **注意**：状态是持续情况，事件是瞬时发生；一张图只画一个对象/类。

## English

- **Definition**: A behavioural model describing an object's states and the events that cause transitions between them.
- **Symbols**: initial state as a filled circle; final state as a bull's-eye; states as rounded rectangles; transitions as arrows; notation `event[guard]/action`.
- **How to draw**: choose one object → list states → list events → draw transitions → mark initial and final states → include cancellation, timeout, and exception branches.
- **Caution**: a state is a lasting condition; an event happens at an instant; one diagram describes one object or class.

---

[← 返回目录 / Back to index](../../README.md)
