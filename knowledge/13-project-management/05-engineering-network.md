---
title_zh: "工程网络图"
title_en: "Engineering Network Diagram"
chapter: 13
stage: "Software Project Management"
priority: "core"
tags: ["project-management", "schedule", "network", "diagram"]
---

# 工程网络图 / Engineering Network Diagram

> **阶段 / Stage:** Software Project Management  
> **章节 / Chapter:** 13  
> **优先级 / Priority:** 核心 / core

## 中文

- **用途**：表示任务之间的依赖关系，计算最早/最迟时刻、关键路径和机动时间。
- **画法**：圆圈表示事件；箭头表示作业；箭头旁写作业名和持续时间；必要时画虚作业（虚线，工期 0）表示依赖。
- **计算**：正推最早时刻 EET，合流取最大；逆推最迟时刻 LET，分叉取最小。
- **关键路径**：从起点到终点持续时间最长的路径，是最短工期；可有多条。

## English

- **Use**: show task dependencies and compute earliest/latest times, the critical path, and float.
- **How to draw**: circles represent events; arrows represent activities; write the activity name and duration beside the arrow; add dummy activities (dashed, duration 0) when needed to express dependencies.
- **Calculation**: forward pass for EET, take the maximum at a merge; backward pass for LET, take the minimum at a split.
- **Critical path**: the longest-duration path from start to finish; its length is the minimum project duration; there may be multiple critical paths.

---

[← 返回目录 / Back to index](../../README.md)
