---
title_zh: "白盒测试"
title_en: "White-Box Testing"
chapter: 7
stage: "Implementation / Testing"
priority: "core"
tags: ["testing", "white-box", "coverage"]
---

# 白盒测试 / White-Box Testing

> **阶段 / Stage:** Implementation / Testing  
> **章节 / Chapter:** 7  
> **优先级 / Priority:** 核心 / core

## 中文

- **定义**：知道程序内部结构和处理算法，按内部逻辑设计测试用例（结构测试）。
- **逻辑覆盖**：语句覆盖、判定覆盖、条件覆盖、判定/条件覆盖、条件组合覆盖、点覆盖、边覆盖、路径覆盖。
- **语句覆盖**：每条语句至少执行一次。
- **判定覆盖**：每个判定的真、假结果各出现一次。
- **条件覆盖**：每个简单条件的真、假各出现一次；条件覆盖不一定满足判定覆盖。
- **条件组合覆盖**：每个判定内各种条件组合至少出现一次；是最强的逻辑覆盖之一，但也不一定覆盖所有路径。
- **控制结构测试**：基本路径测试、条件测试、循环测试。

## English

- **Definition**: Knowing the program's internal structure and algorithms, design test cases from internal logic (structural testing).
- **Logic coverage**: statement, decision, condition, decision/condition, condition combination, node, edge, and path coverage.
- **Statement coverage**: every statement executes at least once.
- **Decision coverage**: each decision takes both true and false outcomes at least once.
- **Condition coverage**: each simple condition takes both true and false outcomes at least once; condition coverage does not necessarily imply decision coverage.
- **Condition-combination coverage**: every feasible combination of conditions within a decision appears at least once; one of the strongest logic-coverage criteria, but it still may not cover every path.
- **Control-structure testing**: basis-path testing, condition testing, and loop testing.

---

[← 返回目录 / Back to index](../../README.md)
