# design-patterns-learning

> 系统学习 Java 设计模式 — 基于 [iluwatar/java-design-patterns](https://github.com/iluwatar/java-design-patterns)，当前聚焦**创建型模式（Creational）**

## 项目结构

```
├── creational/       # 创建型模式（6 个模式 + 1 个阶段实践项目）
├── pom.xml           # 父 POM（Java 25、Lombok、ASM 9.10.1）
├── LEARNING_PLAN.md  # 学习计划：学习方法、路线、笔记模板
└── AGENTS.md         # 项目知识库：约定、命令、提交规范
```

## 模块一览

| 模块 | 模式 | 代码 |
|------|------|------|
| `creational/singleton` | 单例（5 种实现对比） | ✅ 已实现 |
| `creational/factory-method` | 工厂方法 | ✅ 已实现 |
| `creational/abstract-factory` | 抽象工厂 | ✅ 已实现 |
| `creational/builder` | 建造者 | ✅ 已实现 |
| `creational/prototype` | 原型 | ✅ 已实现 |
| `creational/factory-kit` | 工厂套件 | ✅ 已实现 |
| `creational/game-character` | 阶段实践项目：游戏角色创建系统 | 🚧 进行中 |

## 运行

环境：JDK 25 + Maven 3.8+。

```bash
mvn test                            # 运行全部模块测试
mvn -pl creational/singleton test   # 只运行单个模块测试
```

演示入口是各模块的 `App.java`，在 IDE 中直接运行 `main` 即可（项目未配置 exec 插件）。

## 学习计划

详见 [LEARNING_PLAN.md](LEARNING_PLAN.md)。

## 学习进度

| 阶段 | 内容 | 模块代码 | 学习状态 |
|------|------|---------|---------|
| 创建型模式 | 6 个模式 + 游戏角色实践项目 | 6 个模式 ✅ / 实践项目 🚧 | 🔄 学习中 |
