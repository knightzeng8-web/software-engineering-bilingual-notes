---
title_zh: "建立对象模型的过程"
title_en: "Building the Object Model"
chapter: 10
stage: "Object-Oriented Analysis"
priority: "core"
tags: ["oo", "ooa", "object-model", "class-extraction"]
---

# 建立对象模型的过程 / Building the Object Model

> **阶段 / Stage:** Object-Oriented Analysis  
> **章节 / Chapter:** 10  
> **优先级 / Priority:** 核心 / core

## 中文

- **找候选类**：从需求陈述中圈名词；根据领域知识补充隐含的类。
- **筛选**：去掉冗余、无关、笼统、属性、操作、实现相关的候选类。
- **找关联**：从动词找关联；关联描述静态结构，不要把瞬时动作当关联。
- **多重性**：用两句话双向读：对端一个对象，本端有几个。
- **属性与继承**：补标识属性和主要属性；识别一般—特殊关系；反复修改。

## English

- **Find candidate classes**: identify nouns in the requirements and add implicit classes using domain knowledge.
- **Filter**: remove candidates that are redundant, irrelevant, too vague, actually attributes, operations, or implementation-specific.
- **Find associations**: derive associations from verbs; an association describes static structure, not a momentary action.
- **Multiplicity**: read the relationship in both directions: for one object at the other end, how many objects are at this end?
- **Attributes and inheritance**: add identifying and major attributes; identify general–special relationships; iterate.

---

[← 返回目录 / Back to index](../../README.md)
