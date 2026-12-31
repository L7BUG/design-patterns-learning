# Java 设计模式学习计划

> 基于 [iluwatar/java-design-patterns](https://github.com/iluwatar/java-design-patterns) 项目
> 制定日期：2026-08-17
> 目标：系统学习 Java 设计模式（创建型 → 结构型 → 行为型），通过阅读源码 + 动手实践掌握核心设计模式
> 当前阶段：**创建型模式（Creational）**，后续依次学习结构型、行为型模式

---

## 一、学习前准备

### 1.1 环境准备
- JDK 25 + Maven 3.8+（项目 `pom.xml` 要求 Java 25）
- IntelliJ IDEA（已安装）
- 可选：克隆参考仓库（只读参考，不要直接在上面改代码）

```bash
git clone https://github.com/iluwatar/java-design-patterns.git ~/java-design-patterns-reference
```

验证环境：在项目根目录运行 `mvn test`，应全部通过。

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
每个模式在本项目中对应一个独立模块：

```
design-patterns-learning/
├── pom.xml                          # 父 POM
├── creational/
│   ├── singleton/                   # 模式模块（README.md + src/main + src/test）
│   ├── builder/
│   └── ...
├── LEARNING_PLAN.md                 # 本文件
└── README.md
```

- 模块 `README.md`：记录该模式的问题 / 核心思想 / 类图 / 适用场景
- `App.java`：演示入口（IDE 中运行 `main`）
- `*Test.java`：单元测试，`mvn -pl creational/<模块> test` 运行

---

## 二、当前阶段：创建型模式（Creational）

> 创建型模式关注"对象怎么创建"，将对象的创建和使用分离。

| 序号 | 模式 | 难度 | 预计时间 | 重要度 | 说明 | 模块 |
|------|------|------|---------|--------|------|------|
| 1 | **Singleton 单例** | ⭐ | 0.5天 | ⭐⭐⭐⭐⭐ | 最基础，理解线程安全实现 | [`creational/singleton`](creational/singleton/README.md) |
| 2 | **Factory Method 工厂方法** | ⭐⭐ | 0.5天 | ⭐⭐⭐⭐⭐ | 最常用的创建模式 | [`creational/factory-method`](creational/factory-method/README.md) |
| 3 | **Abstract Factory 抽象工厂** | ⭐⭐ | 1天 | ⭐⭐⭐⭐ | 工厂方法的升级，创建产品族 | [`creational/abstract-factory`](creational/abstract-factory/README.md) |
| 4 | **Builder 建造者** | ⭐⭐ | 1天 | ⭐⭐⭐⭐⭐ | 复杂对象构建，如 StringBuilder | [`creational/builder`](creational/builder/README.md) |
| 5 | **Prototype 原型** | ⭐⭐ | 0.5天 | ⭐⭐⭐ | 克隆对象，理解浅拷贝与深拷贝 | [`creational/prototype`](creational/prototype/README.md) |
| 6 | **Factory Kit** | ⭐⭐⭐ | 0.5天 | ⭐⭐ | 工厂的变体，函数式风格 | [`creational/factory-kit`](creational/factory-kit/README.md) |

**阶段实践项目**：实现一个「游戏角色创建系统」 → [`creational/game-character`](creational/game-character/README.md)（🚧 进行中）
- 用 Singleton 管理游戏配置
- 用 Factory Method 创建不同类型的角色（战士/法师/刺客）
- 用 Builder 构建复杂角色装备
- 用 Prototype 克隆已有角色模板

> 当前进度：已有 `GameConfig` 单例、`HeroFactory` / `AgilityHeroFactory`、英雄类与 `Equipment`；
> 待完成 `App` 演示入口、Builder 装备构建、Prototype 模板克隆，并补齐测试（验收要求至少 8 个用例）。

> 完成创建型阶段后，依次进入结构型（Structural）、行为型（Behavioral）阶段；对应模块在进入该阶段时再添加。

---

## 三、学习节奏与时间安排

预计约 1 周：原则预习 1 天 + 6 个模式约 4 天 + 实践项目 1 天。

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

---

## 四、学习资源

### 核心参考
- 🌐 **官方文档**：https://java-design-patterns.com/patterns/
- 📖 **可选参考仓库**：`~/java-design-patterns-reference`（克隆的 iluwatar 仓库）
- 📚 **书籍**：《Head First 设计模式》（入门） → 《Effective Java》（进阶）

### 各模式快速学习链接
每个模式都可以在以下位置找到详细解释：
1. **官方页面**：`https://java-design-patterns.com/patterns/{pattern-name}/`
2. **本项目模块 README.md**：`creational/<模式>/README.md`
3. **Intent / Problem / Solution / Structure / Participants** 标准格式

### 推荐学习顺序
```
Singleton → Factory Method → Abstract Factory → Builder → Prototype → Factory Kit → 游戏角色实践项目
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

当前阶段：**🔄 创建型模式学习中**——6 个模式模块 ✅ 已实现、`mvn test` 通过；实践项目 🚧 进行中。下表用于记录学习完成情况（学完一个勾一个，笔记写在各模块 README 或个人笔记里）。

| 序号 | 模式 | 模块代码 | 学习完成 | 笔记 |
|------|------|---------|---------|------|
| 1 | Singleton | ✅ `creational/singleton` | ☐ | |
| 2 | Factory Method | ✅ `creational/factory-method` | ☐ | |
| 3 | Abstract Factory | ✅ `creational/abstract-factory` | ☐ | |
| 4 | Builder | ✅ `creational/builder` | ☐ | |
| 5 | Prototype | ✅ `creational/prototype` | ☐ | |
| 6 | Factory Kit | ✅ `creational/factory-kit` | ☐ | |
| 实践 | 游戏角色创建系统 | 🚧 `creational/game-character`（进行中） | ☐ | |

---

> 💡 **学习建议**：不要贪多，每天专注 1-2 个模式。理解比记住更重要，实践比阅读更有效。
