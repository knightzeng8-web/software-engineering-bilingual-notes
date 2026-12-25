---
title_zh: "Halstead 度量"
title_en: "Halstead Metrics"
chapter: 6
stage: "Detailed Design"
priority: "standard"
tags: ["design", "complexity", "halstead"]
---

# Halstead 度量 / Halstead Metrics

> **阶段 / Stage:** Detailed Design  
> **章节 / Chapter:** 6  
> **优先级 / Priority:** 常考 / standard

## 中文

- **变量**：N1 为运算符总次数，N2 为操作数总次数；n1 为不同运算符个数，n2 为不同操作数个数。
- **程序长度**：`N = N1 + N2`。
- **预测长度**：`H = n1 log2 n1 + n2 log2 n2`。
- **预测错误数**：`E = N log2(n1 + n2) / 3000`。
- **注意**：这里的 E 是预测错误数，不要和 McCabe 的边数 E 混淆。

## English

- **Variables**: N1 is the total number of operator occurrences, N2 the total number of operand occurrences; n1 is the number of distinct operators, n2 the number of distinct operands.
- **Program length**: `N = N1 + N2`.
- **Predicted length**: `H = n1 log2 n1 + n2 log2 n2`.
- **Predicted number of errors**: `E = N log2(n1 + n2) / 3000`.
- **Caution**: here E is the predicted number of errors, not the number of edges in McCabe's graph.

---

[← 返回目录 / Back to index](../../README.md)
