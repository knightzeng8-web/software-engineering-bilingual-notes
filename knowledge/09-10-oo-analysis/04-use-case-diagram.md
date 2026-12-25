---
title_zh: "用例图"
title_en: "Use-Case Diagram"
chapter: 9
stage: "Object-Oriented Analysis"
priority: "core"
tags: ["oo", "uml", "use-case", "diagram"]
---

# 用例图 / Use-Case Diagram

> **阶段 / Stage:** Object-Oriented Analysis  
> **章节 / Chapter:** 9  
> **优先级 / Priority:** 核心 / core

## 中文

- **用途**：功能模型，描述参与者和系统提供的用例。
- **符号**：系统边界方框；参与者在框外；用例椭圆在框内；参与者与用例用关联线连接。
- **参与者**：与系统交互的人或外部系统，代表角色，不是具体某个人。
- **关系**：可画 include（包含）和 extend（扩展）；include 箭头从基用例指向被包含用例；extend 箭头从扩展用例指向基用例。
- **画法**：找参与者 → 找用例 → 放系统边界 → 连线 → 检查用例名（动宾）和参与者角色。

## English

- **Use**: functional model describing actors and the use cases the system provides.
- **Symbols**: system-boundary rectangle; actors outside; use-case ellipses inside; association lines connect actors to use cases.
- **Actor**: a person or external system interacting with the system; an actor is a role, not a specific individual.
- **Relationships**: use include and extend when needed; an include arrow goes from the base use case to the included use case; an extend arrow goes from the extending use case to the base use case.
- **How to draw**: find actors → find use cases → draw the system boundary → connect → check use-case names (verb + object) and actor roles.

---

[← 返回目录 / Back to index](../../README.md)
