---
title_zh: "估算软件规模"
title_en: "Software Size Estimation"
chapter: 13
stage: "Software Project Management"
priority: "core"
tags: ["project-management", "estimation", "loc", "function-points"]
---

# 估算软件规模 / Software Size Estimation

> **阶段 / Stage:** Software Project Management  
> **章节 / Chapter:** 13  
> **优先级 / Priority:** 核心 / core

## 中文

- **代码行技术**：用 LOC/KLOC（千行代码）估算规模。
- **功能点技术**：先按输入、输出、查询、文件、外部接口等的复杂度加权得到 UFP，再计算 `FP = UFP × (0.65 + 0.01 × DI)`，DI 是 14 项技术因素评分之和。
- **三点估算**：最小 `a`、最可能 `m`、最大 `b`，加权估计 `(a + 4m + b) / 6`。
- **注意**：规模是工作量、进度、成本估算的基础。

## English

- **Lines of code**: estimate size in LOC/KLOC (thousands of lines of code).
- **Function points**: weight inputs, outputs, queries, files, and external interfaces by complexity to get UFP, then `FP = UFP × (0.65 + 0.01 × DI)`, where DI is the sum of 14 technical-factor ratings.
- **Three-point estimate**: minimum `a`, most likely `m`, maximum `b`; weighted estimate `(a + 4m + b) / 6`.
- **Note**: size is the basis for effort, schedule, and cost estimation.

---

[← 返回目录 / Back to index](../../README.md)
