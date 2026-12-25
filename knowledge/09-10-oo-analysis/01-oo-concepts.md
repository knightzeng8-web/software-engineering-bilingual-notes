---
title_zh: "面向对象基本概念"
title_en: "Object-Oriented Concepts"
chapter: 9
stage: "Object-Oriented Analysis"
priority: "core"
tags: ["oo", "concepts", "inheritance", "polymorphism"]
---

# 面向对象基本概念 / Object-Oriented Concepts

> **阶段 / Stage:** Object-Oriented Analysis  
> **章节 / Chapter:** 9  
> **优先级 / Priority:** 核心 / core

## 中文

- **对象**：有状态、行为和标识的实体；例如一张具体的借用单。
- **类**：对具有相同属性和操作的一组对象的抽象；对象是类的实例。
- **封装**：把状态和操作组织在对象中，通过公开接口提供服务。
- **继承**：子类拥有父类的属性和操作，并可增加或覆盖自己的属性和操作；用于复用公共部分。
- **多态**：同一消息请求可以在不同对象上有不同实现；重载是同一操作名、不同参数表。
- **继承与重用**：子类继承父类代码，只写差异部分；但只有真正存在“一般—特殊”关系时才用继承，滥用会增加耦合。

## English

- **Object**: an entity with state, behaviour, and identity, such as a specific borrowing form.
- **Class**: an abstraction of objects sharing attributes and operations; an object is an instance of a class.
- **Encapsulation**: group state and operations inside an object and expose services through a public interface.
- **Inheritance**: a subclass inherits attributes and operations from its superclass and can add or override its own; used to reuse common parts.
- **Polymorphism**: the same message can have different implementations on different objects; overloading means the same operation name with different parameter lists.
- **Inheritance and reuse**: a subclass inherits code and writes only the differences; use inheritance only for a true general–special relationship, because misuse increases coupling.

---

[← 返回目录 / Back to index](../../README.md)
