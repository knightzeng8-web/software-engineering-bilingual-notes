---
title_zh: "黑盒测试"
title_en: "Black-Box Testing"
chapter: 7
stage: "Implementation / Testing"
priority: "core"
tags: ["testing", "black-box", "equivalence", "boundary"]
---

# 黑盒测试 / Black-Box Testing

> **阶段 / Stage:** Implementation / Testing  
> **章节 / Chapter:** 7  
> **优先级 / Priority:** 核心 / core

## 中文

- **定义**：把程序看成黑盒子，不考虑内部结构，只按功能和输入输出设计测试用例（功能测试）。
- **等价类划分**：先分有效等价类和无效等价类，再从每个类取代表值；多个无效因素尽量分别测。
- **边界值分析**：取上、下限的“内侧、边界、外侧”三点；边界附近最容易出错。
- **错误推测法**：凭经验猜测可能出错的情况。
- **输入组合**：可用判定表/判定树（或因果图）列出。
- **测试用例表**：编号、输入、覆盖等价类/边界、预期输出。

## English

- **Definition**: Treat the program as a black box; ignore internal structure and design test cases from function and input/output behaviour (functional testing).
- **Equivalence partitioning**: divide inputs into valid and invalid equivalence classes and pick a representative from each; test multiple invalid factors separately.
- **Boundary-value analysis**: test the inside, boundary, and outside points of both lower and upper limits; errors cluster near boundaries.
- **Error guessing**: use experience to guess likely failure cases.
- **Input combinations**: use decision tables or decision trees (or cause-effect graphs).
- **Test-case table**: number, input, covered equivalence class/boundary, and expected output.

---

[← 返回目录 / Back to index](../../README.md)
