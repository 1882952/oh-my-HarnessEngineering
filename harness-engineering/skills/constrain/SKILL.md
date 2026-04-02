---
name: constrain
description: Use after define is complete, or when user asks to choose tech stack, design architecture, or scaffold a project. Also use when user says "选技术栈/做架构/搭建项目". Guides tech selection with ADR, architecture design (modules, interfaces, dependency rules), and context infrastructure setup (AGENTS.md, directory structure, coding standards).
---

# Constrain — "用什么做"与"怎么组织"

## 为什么约束是 AI 的杠杆

AI 在受限空间里的表现远超开放空间。没有约束，AI 的输出是"可能正确的万花筒"；有了约束，AI 的输出是"精确命中靶心的箭"。

约束就是棋盘。没有棋盘，棋手无处落子。

Constrain 阶段做三件事：选定技术栈、设计架构、搭建上下文基础设施。这三件事共同构成 AI 后续所有编码工作的"活动边界"。

## 什么时候使用

- define 阶段完成，PRD 和可行性报告已产出
- 用户说"选技术栈 / 做架构 / 搭建项目 / 初始化项目"
- 用户直接开始讨论技术选型或项目结构

## 前置条件

- PRD 已完成（define 阶段产出）
- 可行性报告已完成（define 阶段产出）

如果没有，建议先完成 define。

---

## The Process

### C1: 技术选型（四步法）

为什么需要结构化选型？因为"我觉得 X 好用"是最常见的隐性技术债。AI 友好度是第一评估维度——你和 AI 都要长期与这个技术栈共处。

**Step 1: 提取决策点**

从 PRD 和可行性报告中提取需要做技术决策的点。常见决策点：

- 前端框架
- 后端框架/运行时
- 数据库
- 部署方式
- 包管理/构建工具

每个决策点单独写一张 ADR。

**Step 2: 每个决策点列出 2-3 个候选方案**

不要只列一个"我已经想好的"。列出备选方案，才能证明选择的合理性。

**Step 3: 五维评分**

对每个候选方案在 5 个维度上打分（1-5 分）：

| 维度 | 含义 | 为什么重要 |
|------|------|-----------|
| AI 友好度 | AI 对该技术的理解深度和代码生成质量 | 直接影响开发效率 |
| 成熟度 | 技术稳定性、版本历史、破坏性变更频率 | 决定维护成本 |
| 生态完整度 | 第三方库、工具链、社区资源 | 决定能走多快 |
| 学习曲线 | 上手难度 | 决定纠错成本 |
| 契合度 | 与项目需求的匹配程度 | 决定绕路成本 |

**Step 4: 撰写 ADR**

为每个决策点写一份 ADR（Architecture Decision Record）。

输出格式参考：[ADR-template.md](ADR-template.md)

### C2: 架构设计（三要素）

为什么需要架构设计？因为"先写代码再整理"的结果永远是面条代码。架构三要素是 AI 生成高质量代码的前提条件。

**要素 1: 模块划分**

每个模块必须回答三个问题：

1. **单一职责**：这个模块做什么？一句话能说清。
2. **公开接口**：这个模块对外暴露什么？类型化的接口定义。
3. **依赖声明**：这个模块依赖谁？显式声明，不隐式引用。

**要素 2: 接口契约**

模块间通信必须通过类型化的接口定义。接口是模块间的"合同"——先定合同，再写实现。

为什么？AI 严格按照接口契约生成代码时，不会产生模块间的隐式耦合。

**要素 3: 依赖规则**

定义层间依赖方向，并强制执行：

- 只允许向前依赖（底层 → 高层）
- 禁止反向依赖
- 禁止循环依赖

依赖规则是架构的"红绿灯"。没有红绿灯，模块间的引用关系会迅速退化为蜘蛛网。

输出格式参考：[ARCHITECTURE-template.md](ARCHITECTURE-template.md)

### C3: 上下文基础设施

什么是上下文基础设施？就是让 AI 在后续每次会话中都能"瞬间进入状态"的文件和结构。

**AGENTS.md**

AI 的项目入口地图。控制在 100 行以内，只说三件事：

1. 这个项目是什么（一句话）
2. 代码怎么组织的（目录结构）
3. 去哪里找更多信息（导航表）

为什么控制在 100 行？因为 AGENTS.md 会在每次 AI 会话开始时被读取。太长 = 浪费 token = 降低 AI 可用上下文窗口。

输出格式参考：[AGENTS-template.md](AGENTS-template.md)

**标准目录结构**

根据架构设计创建项目目录。原则：

- 按功能（模块）组织，不按文件类型组织
- 每个模块一个目录，包含自己的 service / types / test
- 共享代码放在 `shared/`

**编码规范**

制定编码标准。这不仅是给开发者的，更是给 AI 的——AI 会严格遵守你写进规范的每一条规则。

输出格式参考：[coding-standards-template.md](coding-standards-template.md)

---

## Gate Check

在进入 feature-cycle 之前，确认以下条件全部满足：

- [ ] 每个技术决策点都有对应的 ADR，状态为"已采纳"
- [ ] 架构文档完成：模块划分、接口契约、依赖规则已定义
- [ ] AGENTS.md 已创建且不超过 100 行
- [ ] 编码规范已创建
- [ ] 项目目录结构已创建（可以是空目录 + README）
- [ ] 所有文件已提交到版本控制

任何一项未完成，都是后续开发的风险入口。

## Outputs

Constrain 阶段产出以下文件：

| 文件 | 用途 | 模板 |
|------|------|------|
| `docs/architecture/tech-decisions/ADR-001-*.md` ... | 技术选型决策记录 | [ADR-template.md](ADR-template.md) |
| `ARCHITECTURE.md` | 架构顶层设计 | [ARCHITECTURE-template.md](ARCHITECTURE-template.md) |
| `AGENTS.md` | AI 上下文入口地图 | [AGENTS-template.md](AGENTS-template.md) |
| `docs/standards/coding-standards.md` | 编码规范 | [coding-standards-template.md](coding-standards-template.md) |
| 项目目录结构 | 空骨架 + 各目录 README | — |

## 下一步

Constrain 完成后，进入 [feature-cycle](../feature-cycle/SKILL.md) 阶段——按模块迭代开发。
