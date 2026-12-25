---
title_zh: "关键路径与机动时间"
title_en: "Critical Path and Float"
chapter: 13
stage: "Software Project Management"
priority: "core"
tags: ["project-management", "critical-path", "float", "calculation"]
---

# 关键路径与机动时间 / Critical Path and Float

> **阶段 / Stage:** Software Project Management  
> **章节 / Chapter:** 13  
> **优先级 / Priority:** 核心 / core

## 中文

- **关键路径**：持续时间最长的路径；关键作业的总机动时间为 0。
- **最早时刻 EET**：从起点正推，合流取最大。
- **最迟时刻 LET**：从终点逆推，分叉取最小。
- **总机动时间**：`LET(终点) − EET(起点) − 作业工期`。
- **应用**：关键路径决定最短工期；要缩短工期，必须缩短关键路径上的作业。

## English

- **Critical path**: the path with the longest duration; critical activities have zero total float.
- **Earliest event time (EET)**: forward pass from the start; take the maximum at a merge.
- **Latest event time (LET)**: backward pass from the finish; take the minimum at a split.
- **Total float**: `LET(end) − EET(start) − activity duration`.
- **Use**: the critical path determines the minimum project duration; to shorten the schedule, shorten critical activities.

---

[← 返回目录 / Back to index](../../README.md)
