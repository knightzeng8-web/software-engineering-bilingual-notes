---
title_zh: "设计启发规则"
title_en: "Design Heuristics"
chapter: 5
stage: "Overall Design"
priority: "standard"
tags: ["design", "heuristics"]
---

# 设计启发规则 / Design Heuristics

> **阶段 / Stage:** Overall Design  
> **章节 / Chapter:** 5  
> **优先级 / Priority:** 常考 / standard

## 中文

- **规则**：改进软件结构以提高模块独立性；模块规模适中；深度、宽度、扇入和扇出适当。
- **作用域和控制域**：模块的作用域应在控制域之内。
- **接口**：力争降低模块接口的复杂度；设计单入口、单出口的模块。
- **可预测性**：模块功能应可预测，但不要过分局限。

## English

- **Rules**: improve the structure to increase module independence; keep module size moderate; choose appropriate depth, width, fan-in, and fan-out.
- **Scope and control**: the scope of a module's effect should lie within its control domain.
- **Interfaces**: keep module interfaces simple; design single-entry, single-exit modules.
- **Predictability**: module behaviour should be predictable without being overly restrictive.

---

[← 返回目录 / Back to index](../../README.md)
