---
title_zh: "耦合"
title_en: "Coupling"
chapter: 5
stage: "Overall Design"
priority: "core"
tags: ["design", "coupling", "module-independence"]
---

# 耦合 / Coupling

> **阶段 / Stage:** Overall Design  
> **章节 / Chapter:** 5  
> **优先级 / Priority:** 核心 / core

## 中文

- **定义**：一个软件结构内不同模块之间相互依赖、相互联系的程度；越低越好。
- **五种耦合**：数据耦合、控制耦合、特征耦合、公共环境耦合、内容耦合。
- **从低到高**：数据 → 控制 → 特征 → 公共环境 → 内容。
- **设计原则**：尽量使用数据耦合；少用控制耦合和特征耦合；限制公共环境耦合；完全不用内容耦合。
- **例子**：只传必要参数是数据耦合；传标志决定分支是控制耦合；访问对方内部数据是内容耦合。

## English

- **Definition**: The degree to which different modules depend on each other; lower is better.
- **Five types**: data coupling, control coupling, stamp (feature) coupling, common-environment coupling, and content coupling.
- **Low to high**: data → control → stamp → common environment → content.
- **Design rule**: prefer data coupling; use control and stamp coupling sparingly; limit common-environment coupling; avoid content coupling.
- **Examples**: passing only necessary parameters is data coupling; passing a flag that selects a branch is control coupling; accessing another module's internal data is content coupling.

---

[← 返回目录 / Back to index](../../README.md)
