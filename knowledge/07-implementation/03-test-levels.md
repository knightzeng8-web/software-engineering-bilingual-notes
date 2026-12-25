---
title_zh: "测试层次与步骤"
title_en: "Test Levels and Steps"
chapter: 7
stage: "Implementation / Testing"
priority: "core"
tags: ["testing", "levels", "integration"]
---

# 测试层次与步骤 / Test Levels and Steps

> **阶段 / Stage:** Implementation / Testing  
> **章节 / Chapter:** 7  
> **优先级 / Priority:** 核心 / core

## 中文

- **五个步骤**：模块测试（单元测试）→ 子系统测试 → 系统测试 → 验收测试（确认测试）→ 平行运行。
- **集成测试**：子系统测试和系统测试合称集成测试，重点检查模块接口和协作。
- **单元测试**：检查单个模块的接口、局部数据、重要路径、出错处理和边界。
- **验收测试**：用户在真实/实际数据下确认系统满足需求。
- **平行运行**：新旧系统同时运行，比较结果，降低切换风险。

## English

- **Five steps**: module testing (unit testing) → subsystem testing → system testing → acceptance testing (validation) → parallel operation.
- **Integration testing**: subsystem and system testing together are integration testing; the focus is module interfaces and collaboration.
- **Unit testing**: checks a module's interface, local data, important paths, error handling, and boundaries.
- **Acceptance testing**: users confirm that the system satisfies their needs, often with real or realistic data.
- **Parallel operation**: run the old and new systems together and compare results to reduce transition risk.

---

[← 返回目录 / Back to index](../../README.md)
