---
title_zh: "实体—联系图（E-R 图）"
title_en: "Entity–Relationship Diagram (E-R Diagram)"
chapter: 3
stage: "Requirements Analysis"
priority: "core"
tags: ["requirements", "diagram", "data-model", "er"]
---

# 实体—联系图（E-R 图） / Entity–Relationship Diagram (E-R Diagram)

> **阶段 / Stage:** Requirements Analysis  
> **章节 / Chapter:** 3  
> **优先级 / Priority:** 核心 / core

## 中文

- **定义**：用于建立数据模型，描述实体、属性以及实体之间的联系。
- **符号**：实体用矩形；联系用菱形；属性用椭圆；主键加下划线；联系旁标 `1`、`N`、`M`。
- **画法**：找需要长期记录的业务实体 → 定主键 → 从动词找联系 → 用两句话双向读确定基数 → 属性挂到实体上；联系本身的属性挂到菱形上。
- **基数**：一对一、一对多、多对多；注意“1”写在只对应一个的那一端。
- **检查**：实体名、主键、联系名、基数方向；不要把属性当实体。

## English

- **Definition**: A data-model diagram describing entities, attributes, and relationships between entities.
- **Symbols**: entities as rectangles; relationships as diamonds; attributes as ellipses; primary keys underlined; cardinalities 1, N, and M beside relationships.
- **How to draw**: identify business objects that must be stored → choose primary keys → find relationships from verbs → read the relationship in both directions to set cardinality → attach attributes to entities and attach relationship attributes to diamonds.
- **Cardinality**: one-to-one, one-to-many, many-to-many; place 1 on the side that corresponds to one counterpart.
- **Checks**: entity names, primary keys, relationship names, and cardinality direction; do not model attributes as entities.

---

[← 返回目录 / Back to index](../../README.md)
