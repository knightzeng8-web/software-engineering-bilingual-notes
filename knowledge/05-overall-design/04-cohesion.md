---
title_zh: "内聚"
title_en: "Cohesion"
chapter: 5
stage: "Overall Design"
priority: "core"
tags: ["design", "cohesion", "module-independence"]
---

# 内聚 / Cohesion

> **阶段 / Stage:** Overall Design  
> **章节 / Chapter:** 5  
> **优先级 / Priority:** 核心 / core

## 中文

- **定义**：一个模块内部各元素彼此结合的紧密程度；越高越好。
- **七种内聚（由高到低）**：功能内聚、顺序内聚、通信内聚、过程内聚、时间内聚、逻辑内聚、偶然内聚。
- **功能内聚**：模块内所有元素共同完成一个单一功能，是最理想的内聚。
- **顺序内聚**：前一步的输出是后一步的输入。
- **记忆**：高内聚、低耦合；模块只做一件事。

## English

- **Definition**: The degree to which the elements inside a module belong together; higher is better.
- **Seven types (high to low)**: functional, sequential, communicational, procedural, temporal, logical, and coincidental cohesion.
- **Functional cohesion**: all elements contribute to one single function; the strongest form.
- **Sequential cohesion**: the output of one step is the input to the next.
- **Memory aid**: high cohesion and low coupling; a module should do one thing well.

---

[← 返回目录 / Back to index](../../README.md)
