# 软件工程中英双语知识点 / Software Engineering Bilingual Knowledge Points

> 一页一个知识点，共 67 个知识点；中文在前，English 在后。按软件工程生命周期阶段组织，覆盖考纲内的 9 章。
> One knowledge point per page, 67 knowledge points in total; Chinese first, English second. Organised by the software life-cycle stages and covering the 9 exam-scope chapters.

## 范围 / Scope

- 覆盖 / Covered: 第 1、2、3、5、6、7、9、10、13 章（Chapters 1, 2, 3, 5, 6, 7, 9, 10, 13）。
- 不含 / Excluded: 第 4、8、11、12 章（Chapters 4, 8, 11, 12）。
- 形式 / Format: 每个知识点一个 Markdown 文件；中文、English 分节；公式和图中的英文术语保留。

## 结构 / Structure

```text
knowledge/
  01-overview/
  02-feasibility/
  03-requirements/
  05-overall-design/
  06-detailed-design/
  07-implementation/
  09-10-oo-analysis/
  13-project-management/
```

每个文件（Each file）包含：

- 中文要点 / Chinese key points
- English key points
- 阶段、章节、优先级元数据 / stage, chapter, and priority metadata

## 怎么用 / How to use

1. 先读中文，确认概念和例子；再遮住中文，用 English 复述同一段。
2. 画图题（DFD、E-R、状态图、类图、用例图、时序图、结构图）先看“画法/How to draw”类的要点，再在白纸上重画。
3. 计算题（McCabe、Halstead、成本/效益、关键路径）只看公式不够，要写代入步骤和单位。
4. **core** 是优先复习的；**standard** 是常考/次重点；**optional** 是低频/认识即可。

## 知识地图 / Knowledge map

| 阶段 / Stage | 主要图件 / Main diagrams and artifacts |
|---|---|
| 软件定义 / Software Definition | 系统流程图、DFD、数据字典、E-R、状态图、IPO |
| 面向对象分析 / OOA | 用例图、类图、状态图、时序图/事件跟踪图 |
| 总体设计 / Overall Design | 层次图、HIPO、结构图 |
| 详细设计 / Detailed Design | 程序流程图、N-S 图、PAD、判定表/树、控制流图 |
| 实现与测试 / Implementation & Testing | 控制流图、测试用例表 |
| 项目管理 / Project Management | Gantt 图、工程网络图 |

## 目录 / Index

### 第 1 章 软件工程学概述 / Chapter 1 — Software Engineering Overview

- [软件危机 / Software Crisis](knowledge/01-overview/01-software-crisis.md) — 核心 / core
- [软件工程 / Software Engineering](knowledge/01-overview/02-software-engineering.md) — 核心 / core
- [软件生命周期 / Software Life Cycle](knowledge/01-overview/03-software-lifecycle.md) — 核心 / core
- [瀑布模型 / Waterfall Model](knowledge/01-overview/04-waterfall-model.md) — 核心 / core
- [快速原型模型 / Rapid Prototyping Model](knowledge/01-overview/05-prototype-model.md) — 核心 / core
- [增量模型 / Incremental Model](knowledge/01-overview/06-incremental-model.md) — 核心 / core
- [螺旋模型 / Spiral Model](knowledge/01-overview/07-spiral-model.md) — 核心 / core
- [敏捷过程 / Agile Process](knowledge/01-overview/08-agile-process.md) — 常考 / standard
- [其他过程模型 / Other Process Models](knowledge/01-overview/09-other-process-models.md) — 了解 / optional

### 第 2 章 可行性研究 / Chapter 2 — Feasibility Study

- [可行性研究 / Feasibility Study](knowledge/02-feasibility/01-feasibility-study.md) — 核心 / core
- [系统流程图 / System Flowchart](knowledge/02-feasibility/02-system-flowchart.md) — 常考 / standard
- [数据流图（DFD） / Data Flow Diagram (DFD)](knowledge/02-feasibility/03-data-flow-diagram.md) — 核心 / core
- [数据字典 / Data Dictionary](knowledge/02-feasibility/04-data-dictionary.md) — 核心 / core
- [成本/效益分析 / Cost–Benefit Analysis](knowledge/02-feasibility/05-cost-benefit-analysis.md) — 核心 / core

### 第 3 章 需求分析 / Chapter 3 — Requirements Analysis

- [需求分析 / Requirements Analysis](knowledge/03-requirements/01-requirements-analysis.md) — 核心 / core
- [软件需求规格说明书（SRS） / Software Requirements Specification (SRS)](knowledge/03-requirements/02-software-requirements-specification.md) — 核心 / core
- [实体—联系图（E-R 图） / Entity–Relationship Diagram (E-R Diagram)](knowledge/03-requirements/03-entity-relationship-diagram.md) — 核心 / core
- [状态转换图 / State Transition Diagram](knowledge/03-requirements/04-state-transition-diagram.md) — 核心 / core
- [其他需求分析图形工具 / Other Requirements Analysis Tools](knowledge/03-requirements/05-other-requirements-tools.md) — 了解 / optional
- [数据规范化 / Data Normalization](knowledge/03-requirements/06-data-normalization.md) — 了解 / optional

### 第 5 章 总体设计 / Chapter 5 — Overall Design

- [总体设计 / Overall Design](knowledge/05-overall-design/01-overall-design.md) — 核心 / core
- [模块化、抽象与信息隐藏 / Modularity, Abstraction, and Information Hiding](knowledge/05-overall-design/02-modularity-and-information-hiding.md) — 核心 / core
- [耦合 / Coupling](knowledge/05-overall-design/03-coupling.md) — 核心 / core
- [内聚 / Cohesion](knowledge/05-overall-design/04-cohesion.md) — 核心 / core
- [设计启发规则 / Design Heuristics](knowledge/05-overall-design/05-design-heuristics.md) — 常考 / standard
- [层次图、HIPO 图与结构图 / Hierarchy Charts, HIPO, and Structure Charts](knowledge/05-overall-design/06-structure-charts.md) — 核心 / core
- [变换分析与事务分析 / Transform Analysis and Transaction Analysis](knowledge/05-overall-design/07-transform-and-transaction-analysis.md) — 核心 / core

### 第 6 章 详细设计 / Chapter 6 — Detailed Design

- [结构化程序设计 / Structured Programming](knowledge/06-detailed-design/01-structured-programming.md) — 核心 / core
- [人机界面设计 / Human–Computer Interface Design](knowledge/06-detailed-design/02-human-interface-design.md) — 常考 / standard
- [程序流程图 / Program Flowchart](knowledge/06-detailed-design/03-program-flowchart.md) — 核心 / core
- [盒图（N-S 图） / Box Diagram (N-S Diagram)](knowledge/06-detailed-design/04-ns-diagram.md) — 核心 / core
- [PAD 图（问题分析图） / PAD (Problem Analysis Diagram)](knowledge/06-detailed-design/05-pad-diagram.md) — 常考 / standard
- [判定表与判定树 / Decision Tables and Decision Trees](knowledge/06-detailed-design/06-decision-table-and-tree.md) — 常考 / standard
- [Jackson 方法 / Jackson Method](knowledge/06-detailed-design/07-jackson-method.md) — 了解 / optional
- [McCabe 环形复杂度 / McCabe Cyclomatic Complexity](knowledge/06-detailed-design/08-mccabe-complexity.md) — 核心 / core
- [Halstead 度量 / Halstead Metrics](knowledge/06-detailed-design/09-halstead-metrics.md) — 常考 / standard
- [过程设计语言（PDL） / Process Design Language (PDL)](knowledge/06-detailed-design/10-pdl.md) — 了解 / optional

### 第 7 章 实现 / Chapter 7 — Implementation

- [编码风格 / Coding Style](knowledge/07-implementation/01-coding-style.md) — 了解 / optional
- [软件测试基础 / Software Testing Basics](knowledge/07-implementation/02-testing-basics.md) — 核心 / core
- [测试层次与步骤 / Test Levels and Steps](knowledge/07-implementation/03-test-levels.md) — 核心 / core
- [白盒测试 / White-Box Testing](knowledge/07-implementation/04-white-box-testing.md) — 核心 / core
- [黑盒测试 / Black-Box Testing](knowledge/07-implementation/05-black-box-testing.md) — 核心 / core
- [集成测试 / Integration Testing](knowledge/07-implementation/06-integration-testing.md) — 核心 / core
- [Alpha 测试与 Beta 测试 / Alpha and Beta Testing](knowledge/07-implementation/07-alpha-beta-testing.md) — 常考 / standard
- [回归测试 / Regression Testing](knowledge/07-implementation/08-regression-testing.md) — 核心 / core
- [调试 / Debugging](knowledge/07-implementation/09-debugging.md) — 常考 / standard
- [软件可靠性与可用性 / Software Reliability and Availability](knowledge/07-implementation/10-reliability-and-availability.md) — 常考 / standard

### 第 9–10 章 面向对象分析 / Chapters 9–10 — Object-Oriented Analysis

- [面向对象基本概念 / Object-Oriented Concepts](knowledge/09-10-oo-analysis/01-oo-concepts.md) — 核心 / core
- [三种模型与五个层次 / Three Models and Five Layers](knowledge/09-10-oo-analysis/02-three-models-and-five-layers.md) — 核心 / core
- [UML 图概览 / UML Diagram Overview](knowledge/09-10-oo-analysis/03-uml-overview.md) — 常考 / standard
- [用例图 / Use-Case Diagram](knowledge/09-10-oo-analysis/04-use-case-diagram.md) — 核心 / core
- [类图 / Class Diagram](knowledge/09-10-oo-analysis/05-class-diagram.md) — 核心 / core
- [状态图（面向对象动态模型） / State Diagram (OO Dynamic Model)](knowledge/09-10-oo-analysis/06-oo-state-diagram.md) — 核心 / core
- [时序图与事件跟踪图 / Sequence Diagrams and Event-Trace Diagrams](knowledge/09-10-oo-analysis/07-sequence-and-event-trace.md) — 核心 / core
- [建立对象模型的过程 / Building the Object Model](knowledge/09-10-oo-analysis/08-object-modeling-process.md) — 核心 / core
- [建立动态模型与功能模型 / Building the Dynamic and Functional Models](knowledge/09-10-oo-analysis/09-dynamic-and-functional-modeling.md) — 核心 / core
- [定义服务 / Defining Services](knowledge/09-10-oo-analysis/10-defining-services.md) — 常考 / standard

### 第 13 章 软件项目管理 / Chapter 13 — Software Project Management

- [软件项目管理概览 / Software Project Management Overview](knowledge/13-project-management/01-project-management-basics.md) — 常考 / standard
- [估算软件规模 / Software Size Estimation](knowledge/13-project-management/02-size-estimation.md) — 核心 / core
- [工作量与成本估算 / Effort and Cost Estimation](knowledge/13-project-management/03-effort-estimation.md) — 核心 / core
- [Gantt 图 / Gantt Chart](knowledge/13-project-management/04-gantt-chart.md) — 常考 / standard
- [工程网络图 / Engineering Network Diagram](knowledge/13-project-management/05-engineering-network.md) — 核心 / core
- [关键路径与机动时间 / Critical Path and Float](knowledge/13-project-management/06-critical-path-and-float.md) — 核心 / core
- [软件质量保证 / Software Quality Assurance](knowledge/13-project-management/07-quality-assurance.md) — 常考 / standard
- [软件配置管理 / Software Configuration Management](knowledge/13-project-management/08-configuration-management.md) — 常考 / standard
- [能力成熟度模型（CMM） / Capability Maturity Model (CMM)](knowledge/13-project-management/09-capability-maturity-model.md) — 常考 / standard
- [人员组织 / Personnel Organisation](knowledge/13-project-management/10-personnel-organization.md) — 了解 / optional

## 术语表 / Glossary

关键术语的中英对照见 [glossary.md](glossary.md)。

## 来源与说明 / Sources and notes

- 参考教材 / Textbook: 张海藩、牟永敏《软件工程导论（第 6 版）》，清华大学出版社（仅作为知识框架来源，未复制教材原文）。
- 本仓库是个人学习笔记的整理与英文翻译，不是官方答案；教材、课件、考试材料的权利归原作者/机构。
- 不包含历年真题原文、老师课件、PDF 或图片；只保留知识点、定义、画法、公式和简短例子。
- This is a personal study-note project, not official material. Textbook and exam materials remain the property of their respective owners.

## 许可 / License

本仓库的知识点整理与英文翻译采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可；教材概念与名称的权利归原作者。

The notes and English translations in this repository are licensed under CC BY-NC-SA 4.0; concepts and names from the textbook remain the property of their authors.
