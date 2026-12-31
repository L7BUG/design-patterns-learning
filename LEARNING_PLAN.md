# Java 设计模式学习计划

> 基于 [iluwatar/java-design-patterns](https://github.com/iluwatar/java-design-patterns) 项目
> 制定日期：2026-08-17
> 目标：系统学习设计模式，通过阅读源码 + 动手实践，掌握核心设计模式的应用

---

## 一、学习前准备

### 1.1 环境准备
- JDK 17+
- Maven 3.8+
- IntelliJ IDEA（已安装）
- 克隆参考仓库（只读参考，不要直接在上面改代码）

```bash
# 参考仓库克隆到其他目录
git clone https://github.com/iluwatar/java-design-patterns.git ~/java-design-patterns-reference
```

### 1.2 设计原则预习（1天）
在学习具体模式之前，先通读以下设计原则，它们是所有设计模式的基础：

| 原则 | 简要说明 | 参考链接 |
|------|---------|---------|
| **S** - 单一职责原则 | 一个类只负责一件事 | [SRP](https://java-design-patterns.com/principles/#single-responsibility-principle) |
| **O** - 开闭原则 | 对扩展开放，对修改关闭 | [OCP](https://java-design-patterns.com/principles/#open-closed-principle) |
| **L** - 里氏替换原则 | 子类可以替换父类 | [LSP](https://java-design-patterns.com/principles/#liskov-substitution-principle) |
| **I** - 接口隔离原则 | 接口要小而专 | [ISP](https://java-design-patterns.com/principles/#interface-segregation-principle) |
| **D** - 依赖倒置原则 | 依赖抽象而非具体实现 | [DIP](https://java-design-patterns.com/principles/#dependency-inversion-principle) |
| **DRY** | 不要重复自己 | [DRY](https://java-design-patterns.com/principles/#dry) |
| **KISS** | 保持简单 | [KISS](https://java-design-patterns.com/principles/#kiss) |
| **YAGNI** | 你不会用到它 | [YAGNI](https://java-design-patterns.com/principles/#yagni) |
| **迪米特法则** | 最少知识原则 | [LoD](https://java-design-patterns.com/principles/#law-of-demeter) |

### 1.3 学习方法（每个模式）
每个设计模式按以下步骤学习：

```
步骤1：阅读模式简介    → 理解决决什么问题（Why）
步骤2：阅读 UML/类图   → 理解结构关系（What）
步骤3：阅读参考源码    → 理解实现方式（How）
步骤4：在本项目中实现  → 动手写代码（Practice）
步骤5：写学习笔记      → 总结应用场景和心得（Consolidate）
```

### 1.4 项目结构约定
每个模式在本项目中创建独立模块：

```
design-patterns-learning/
├── pom.xml                          # 父 POM
├── creational/
│   ├── singleton/
│   ├── builder/
│   └── ...
└── LEARNING_PLAN.md                 # 本文件
```

---

## 二、学习路线图：创建型模式

### 🟢 第一阶段：创建型模式（Creational）— 第 1 周

> 创建型模式关注"对象怎么创建"，将对象的创建和使用分离。

| 序号 | 模式 | 难度 | 预计时间 | 重要度 | 说明 |
|------|------|------|---------|--------|------|
| 1 | **Singleton 单例** | ⭐ | 0.5天 | ⭐⭐⭐⭐⭐ | 最基础，理解线程安全实现 |
| 2 | **Factory Method 工厂方法** | ⭐⭐ | 0.5天 | ⭐⭐⭐⭐⭐ | 最常用的创建模式 |
| 3 | **Abstract Factory 抽象工厂** | ⭐⭐ | 1天 | ⭐⭐⭐⭐ | 工厂方法的升级，创建产品族 |
| 4 | **Builder 建造者** | ⭐⭐ | 1天 | ⭐⭐⭐⭐⭐ | 复杂对象构建，如 StringBuilder |
| 5 | **Prototype 原型** | ⭐⭐ | 0.5天 | ⭐⭐⭐ | 克隆对象，理解浅拷贝与深拷贝 |
| 6 | **Factory Kit** | ⭐⭐⭐ | 0.5天 | ⭐⭐ | 工厂的变体，函数式风格 |

**阶段实践项目**：实现一个「游戏角色创建系统」
- 用 Singleton 管理游戏配置
- 用 Factory Method 创建不同类型的角色（战士/法师/刺客）
- 用 Builder 构建复杂角色装备
- 用 Prototype 克隆已有角色模板

---

## 三、学习节奏与时间安排

### 每日学习时间建议
```
周一至周五：每天 2-3 小时
周末：每天 3-4 小时（实践项目日）
```

### 每日学习流程
```
📖 30min  — 阅读模式原理（书籍/博客/官方文档）
💻 60min  — 阅读参考源码，理解实现
🔨 60min  — 在本项目中动手实现
📝 20min  — 写学习笔记，总结关键点
```

### 时间线总览

| 周 | 阶段 | 模式数 | 核心产出 |
|----|------|--------|---------|
| 第 1 周 | 创建型模式 | 6 个 | 游戏角色创建系统 |

---

## 四、学习资源

### 核心参考
- 📖 **源码参考**：`~/java-design-patterns-reference`（克隆的参考仓库）
- 🌐 **官方文档**：https://java-design-patterns.com/patterns/
- 📚 **书籍**：《Head First 设计模式》（入门） → 《Effective Java》（进阶）

### 各模式快速学习链接
每个模式都可以在以下位置找到详细解释：
1. **官方页面**：`https://java-design-patterns.com/patterns/{pattern-name}/`
2. **源码中的 README.md**：每个模式目录下都有详细说明
3. **Intent / Problem / Solution / Structure / Participants** 标准格式

### 推荐学习顺序（按重要度排序）
```
必学（面试+工作都用）：
  Singleton → Factory Method → Abstract Factory → Builder

补充（理解创建型全貌）：
  Prototype → Factory Kit
```

---

## 五、笔记模板

每学完一个模式，建议按以下模板记录笔记：

```markdown
# [模式名称] ([中文名])

## 解决什么问题？
> 一句话描述这个模式要解决的问题

## 核心思想
> 用一句话概括模式的本质

## 类图/结构
> 画出关键类的关系图

## 代码实现
> 核心代码片段

## 适用场景
- 场景 1
- 场景 2
- 场景 3

## 与相似模式的区别
> 比如 Factory Method vs Abstract Factory

## 个人理解与心得
> 用自己的话复述，加深记忆
```

---

## 六、进度追踪

| 序号 | 模式 | 状态 | 完成日期 | 笔记链接 | 备注 |
|------|------|------|---------|---------|------|
| 1 | Singleton | ⬜ 未开始 | | | |
| 2 | Factory Method | ⬜ 未开始 | | | |
| 3 | Abstract Factory | ⬜ 未开始 | | | |
| 4 | Builder | ⬜ 未开始 | | | |
| 5 | Prototype | ⬜ 未开始 | | | |
| 6 | Factory Kit | ⬜ 未开始 | | | |

---

> 💡 **学习建议**：不要贪多，每天专注 1-2 个模式。理解比记住更重要，实践比阅读更有效。
