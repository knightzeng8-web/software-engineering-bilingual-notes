---
title_zh: "判定表与判定树"
title_en: "Decision Tables and Decision Trees"
chapter: 6
stage: "Detailed Design"
priority: "standard"
tags: ["design", "decision-logic", "table"]
---

# 判定表与判定树 / Decision Tables and Decision Trees

> **阶段 / Stage:** Detailed Design  
> **章节 / Chapter:** 6  
> **优先级 / Priority:** 常考 / standard

## 中文

- **判定表**：上半部分列条件，下半部分列动作；每一列是一条规则；列出条件取值和对应动作，可合并相同规则。
- **判定树**：从根条件开始，按条件取值分支，叶子写动作；自顶向下。
- **用途**：多条件组合逻辑；黑盒测试组合输入也可以用判定表/判定树。
- **区别**：判定表紧凑、便于检查完备性；判定树直观。

## English

- **Decision table**: conditions are listed in the upper part, actions in the lower part; each column is a rule; list condition values and corresponding actions; merge identical rules.
- **Decision tree**: start from a root condition, branch by condition value, and put actions at leaves; draw top-down.
- **Use**: multi-condition logic; test combinations can also be designed with decision tables or trees.
- **Difference**: a decision table is compact and helps check completeness; a decision tree is more intuitive.

---

[← 返回目录 / Back to index](../../README.md)
