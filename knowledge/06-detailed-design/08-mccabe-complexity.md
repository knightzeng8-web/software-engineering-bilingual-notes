---
title_zh: "McCabe 环形复杂度"
title_en: "McCabe Cyclomatic Complexity"
chapter: 6
stage: "Detailed Design / White-Box Testing"
priority: "core"
tags: ["design", "complexity", "mccabe"]
---

# McCabe 环形复杂度 / McCabe Cyclomatic Complexity

> **阶段 / Stage:** Detailed Design / White-Box Testing  
> **章节 / Chapter:** 6  
> **优先级 / Priority:** 核心 / core

## 中文

- **控制流图**：结点表示语句/语句块，边表示控制流；一个顺序结构可以合并成一个结点。
- **公式 1**：`V(G) = E − N + 2`，其中 E 是边数，N 是结点数。
- **公式 2**：全是二路判定时，`V(G) = P + 1`，P 为判定结点数。
- **区域法**：V(G) 等于流图中线性无关的区域数（包括外部区域）。
- **用途**：度量测试难度、基本路径数；通常建议 `V(G) ≤ 10`。复合条件先拆分。

## English

- **Control-flow graph**: nodes represent statements or statement blocks; edges represent control flow; a sequential block can be merged into one node.
- **Formula 1**: `V(G) = E − N + 2`, where E is the number of edges and N is the number of nodes.
- **Formula 2**: when all decisions are binary, `V(G) = P + 1`, where P is the number of decision nodes.
- **Region method**: V(G) equals the number of linearly independent regions in the graph, including the outer region.
- **Use**: measure test difficulty and the number of basis paths; `V(G) ≤ 10` is often recommended. Split compound conditions first.

---

[← 返回目录 / Back to index](../../README.md)
