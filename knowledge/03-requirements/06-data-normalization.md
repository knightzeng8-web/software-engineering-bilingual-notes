---
title_zh: "数据规范化"
title_en: "Data Normalization"
chapter: 3
stage: "Requirements Analysis"
priority: "optional"
tags: ["requirements", "data-model", "normalization"]
---

# 数据规范化 / Data Normalization

> **阶段 / Stage:** Requirements Analysis  
> **章节 / Chapter:** 3  
> **优先级 / Priority:** 了解 / optional

## 中文

- **目标**：减少数据冗余和更新异常，使数据模型更稳定。
- **函数依赖**：一个属性值能决定另一个属性值，例如学号决定姓名。
- **范式**：第一范式（属性不可再分）、第二范式（非主属性完全依赖于主键）、第三范式（非主属性不传递依赖于主键）。
- **权衡**：范式越高冗余越少，但表更多、连接更复杂；实际常用第三范式。

## English

- **Goal**: reduce data redundancy and update anomalies, making the data model more stable.
- **Functional dependency**: one attribute value determines another; for example, a student ID determines a student name.
- **Normal forms**: 1NF (atomic attributes), 2NF (non-key attributes fully depend on the primary key), 3NF (no transitive dependency on the primary key).
- **Trade-off**: higher normal forms reduce redundancy but create more tables and joins; 3NF is common in practice.

---

[← 返回目录 / Back to index](../../README.md)
