# 项目知识库

**更新时间：** 2026-12-31（基于提交 7d139ca）
**分支：** master

## 概述
Java 设计模式学习项目，基于 iluwatar/java-design-patterns，Maven 多模块结构，按创建型 → 结构型 → 行为型顺序学习全部设计模式。当前处于创建型阶段，仓库目前只包含 `creational/` 模块（后续阶段模块待添加）。使用 Java 25、Lombok、Spring Boot 4.1.0 父 POM（非 Spring Boot 项目）。

## 结构
```
design-patterns-learning/
├── creational/          # 当前阶段：创建型模式（6 个模式 + 1 个阶段实践项目）
├── pom.xml              # 根 POM，声明 7 个模块
├── LEARNING_PLAN.md     # 学习计划（当前阶段：创建型）
├── AGENTS.md            # 本文件
└── README.md            # 项目说明
```

## 查找指南
| 任务 | 位置 | 备注 |
|------|------|------|
| 学习计划 | `LEARNING_PLAN.md` | 总体路线与当前创建型阶段的学习安排 |
| 模块约定 | `creational/AGENTS.md` | 创建型模块的约定与反模式 |
| 提交规范 | `.agents/skills/git-commit/` | 提交流程、消息格式、hooks 说明（跨工具通用目录） |
| 构建配置 | `pom.xml` | Java 25、Lombok、ASM 9.10.1 |
| 编辑器配置 | `.editorconfig` | Tab 缩进、UTF-8、LF |
| IDE 检查 | IntelliJ Alibaba P3C 插件 | `.idea` 不入库，仅本机生效 |

## 模块地图

| 模块 | 包 | 关键类 |
|------|------|------|
| `creational/singleton` | `com.l7bug.singleton` | 5 种单例：`EagerSingleton` / `LazySingleton` / `DoubleCheckLockingSingleton` / `BillPughSingleton` / `EnumSingleton` |
| `creational/factory-method` | `com.l7bug.factorymethod` | `Notification` 与 `NotificationFactory` 层次（Email/Sms/Push） |
| `creational/abstract-factory` | `com.l7bug.abstractfactory` | `UIFactory`，Light/Dark 产品族（Button/Checkbox/TextField） |
| `creational/builder` | `com.l7bug.builder` | `Computer` 及其内部 Builder |
| `creational/prototype` | `com.l7bug.prototype` | `ShapeCache` + `Circle` / `Rectangle`（clone） |
| `creational/factory-kit` | `com.l7bug.factorykit` | `MessageFactory` + `MessageBuilder` |
| `creational/game-character` | `com.l7bug.gamecharacter` | 实践项目（🚧 进行中）：`GameConfig` 枚举单例、`HeroFactory` / `AgilityHeroFactory`、`AbstractHero`、`Equipment`；待补 App、Builder、Prototype |

代码地图其余通用符号：

| 符号 | 类型 | 位置 | 角色 |
|------|------|------|------|
| `App` | 类 | 各模块 `src/main/.../App.java` | 演示入口（main 方法） |
| `*Test` | 类 | 各模块 `src/test/.../*Test.java` | 单元测试 |

## 约定
- **模块独立**：每个模式一个 Maven 模块，独立 pom.xml，模块内有 README.md（问题/思想/结构/场景）
- **命名**：模块名 `abstract-factory` → 包名 `com.l7bug.abstractfactory`
- **测试**：JUnit 5、package-private 测试类、中文注释、无 Mockito
- **缩进**：Tab（.editorconfig 规定）
- **Java 25**：`maven.compiler.source/target = 25`，需 JDK 25

## 反模式（本项目）
- **POM 重复**：7 个模块各自声明 junit-jupiter + surefire（违反 DRY）
- **非 Spring Boot**：误用 spring-boot-starter-parent 4.1.0 作父 POM

## 命令
```bash
mvn test                 # 运行全部模块测试
mvn -pl creational/singleton test   # 只运行单个模块测试
mvn validate             # 验证项目
mvn compile              # 编译项目
mvn install -N           # 安装父 POM
mvn clean                # 清理构建
```

各模块没有配置 exec 插件，`App.main` 通过 IDE 运行。

## 提交规范（必须）
- **提交前加载 `git-commit` 技能**（`.agents/skills/git-commit/SKILL.md`），按其中流程执行；OpenCode 中也可用 `/commit` 命令触发（定义在 `opencode.json` 的 `commands.commit`）
- 消息格式：Conventional Commits + 中文描述，如 `feat(game-character): 实现英雄工厂与属性成长`
- 改动的 `*.java` 需先经 IDEA MCP 的 `reformat_file` + `lint_files` 处理；**排除** `pom.xml`、`*.properties`（IDE 的 XML 格式化会把 Tab 换成空格）
- 禁止 `git add -A` / `git add .`，必须显式列路径
- `.githooks/` 已启用（`git config core.hooksPath .githooks`）：`commit-msg` 校验消息格式，`pre-commit` 拦截 `~` 目录与 `target/` 产物；不要用 `--no-verify` 绕过

## 注意事项
- **Java 25 环境**：需 JDK 25 + ASM 9.10.1 覆盖
- **Lombok**：provided scope，编译时注解处理
- **无 CI**：无 .github/workflows、无 Maven Wrapper
- **无 codegraph**：jdtls LSP 未安装
- **Alibaba P3C**：IntelliJ 本机已启用约 70 条编码规约检查（配置不入库）
