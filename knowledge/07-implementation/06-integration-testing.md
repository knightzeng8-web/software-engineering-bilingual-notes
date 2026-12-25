---
title_zh: "集成测试"
title_en: "Integration Testing"
chapter: 7
stage: "Implementation / Testing"
priority: "core"
tags: ["testing", "integration", "stub", "driver"]
---

# 集成测试 / Integration Testing

> **阶段 / Stage:** Implementation / Testing  
> **章节 / Chapter:** 7  
> **优先级 / Priority:** 核心 / core

## 中文

- **定义**：把经过单元测试的模块组装起来测试，重点检查接口和模块间协作。
- **自顶向下集成**：从主控制模块开始，用桩（存根）代替尚未接入的下层模块。
- **自底向上集成**：从底层模块开始，用驱动程序模拟上层调用。
- **混合策略**：实际项目常结合两种方法。
- **注意**：集成后要配合回归测试，检查副作用。

## English

- **Definition**: Assemble unit-tested modules and test them together, focusing on interfaces and collaboration.
- **Top-down integration**: start from the main control module and use stubs to replace lower-level modules that are not yet integrated.
- **Bottom-up integration**: start from low-level modules and use drivers to simulate calls from upper layers.
- **Hybrid strategies**: real projects often combine both approaches.
- **Note**: pair integration with regression testing to detect side effects.

---

[← 返回目录 / Back to index](../../README.md)
