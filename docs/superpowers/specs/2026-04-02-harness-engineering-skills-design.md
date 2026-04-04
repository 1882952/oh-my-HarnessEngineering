# Harness Engineering Skills 设计文档

> **日期**: 2026-04-02
> **状态**: 设计评审中
> **目标**: 将 Harness Engineering 方法论转化为独立可安装的 Claude Code skill pack

---

## 1. 背景与目标

### 问题

Harness Engineering 是一套面向个人开发者的 AI 辅助开发工程方法论，当前以静态 Markdown 文档和模板形式存在。开发者需要手动阅读方法论文档、手动复制模板、手动执行 DCEVE 控制环的每一步。

这违反了方法论自身的核心原则 **P4（机械化优于自觉）**——方法论应该编码为可重复执行的规则，而不是依赖人的记忆和自律。

### 目标

将 DCEVE 方法论转化为 Claude Code skill pack：
- **独立 skill pack**：与 superpowers 并行安装、独立运行
- **全流程覆盖**：DCEVE 五阶段完整覆盖
- **两者兼顾**：先自用验证，后续公开发布
- **可选集成**：支持与 superpowers 的特定 skill 链式调用，但不做强制依赖

---

## 2. 与 Superpowers 的关系定位

| 维度 | Superpowers | Harness Engineering |
|------|------------|-------------------|
| 解决的问题 | "怎么写好代码" | "怎么控制 AI 来写代码" |
| 核心关注 | TDD、调试、代码审查、Git 工作流 | 需求定义、约束设计、上下文基建、验证闭环 |
| 关系 | 正交的，不是替代关系 | 正交的，不是替代关系 |

一个开发者在一次开发中可能同时需要两套：Harness 管"做什么、不做什么"，Superpowers 管"怎么把每一步写好"。

**设计决策**：独立 skill pack，但声明可选链入点。

---

## 3. Skill Pack 架构

### 3.1 插件结构

```
harness-engineering/
  .claude-plugin/
    plugin.json                    # name: "harness-engineering", version
  hooks/
    hooks.json                     # SessionStart → 注入 using-harness（可选，受 bug #16538 影响）
    session-start                  # 输出 using-harness SKILL.md 内容的 shell 脚本
  skills/
    using-harness/
      SKILL.md                     # 元技能：技能发现与调用规则
    define/
      SKILL.md                     # 六维评审 + 可行性验证
      PRD-template.md              # PRD 模板参考
      feasibility-template.md     # 可行性报告模板参考
    constrain/
      SKILL.md                     # 技术选型 + 架构 + 上下文基建
      ADR-template.md              # ADR 模板参考
      AGENTS-template.md           # AGENTS.md 模板参考
      ARCHITECTURE-template.md     # 架构文档模板参考
      coding-standards-template.md # 编码规范模板参考
    feature-cycle/
      SKILL.md                     # 特性级 DCEVE 完整循环
      execution-plan-template.md   # 执行计划模板参考
    task-session/
      SKILL.md                     # 任务级 DCEVE：结构化会话控制
      task-prompt-template.md      # 任务提示词模板
    verify/
      SKILL.md                     # 分级验证矩阵
      verify-checklists.md         # T1/T2/T3 三级检查清单
    evolve/
      SKILL.md                     # 文档同步 + 规则进化 + 债务清理
```

### 3.2 调用链

```
项目启动:
  using-harness → define → constrain
                    ↓
特性开发:
  feature-cycle → task-session ×N
                    ↓
里程碑:
  verify → evolve → (下一轮 feature-cycle 或 define)
```

### 3.3 项目分级适配

| 项目级别 | 使用哪些 Skill | 控制深度 |
|---------|---------------|---------|
| T1 | define（简化）+ task-session | 核心三维评审 + 单次会话控制 |
| T2 | define + constrain + feature-cycle + task-session + verify | 全链路 |
| T3 | T2 全部 + evolve（完整四动作）+ verify（T3 验证矩阵） | 最深 |

---

## 4. 各 Skill 详细设计

### 4.1 using-harness（元技能）

**触发条件**: 会话启动时自动注入（见下方注入机制说明）

**SKILL.md Frontmatter**:
```yaml
---
name: using-harness
description: Use when starting any conversation with a project that uses Harness Engineering methodology - establishes how to find and use harness skills, requires Skill tool invocation before any response
---
```

**注入机制**（双保险设计）:

1. **主路径**：通过 `description` 自动发现。`using-harness` 的 description 覆盖常见触发词（"做项目"、"写需求"、"技术选型"等），ClaCode 的 skill 匹配机制会自动加载。
2. **增强路径**：通过 SessionStart hook 注入。定义 `hooks/hooks.json` 和 `hooks/session-start` 脚本。**已知限制**：Claude Code 存在 SessionStart hook 的 `additionalContext` 未正确传递给 Claude 的 bug（参考 issue #16538）。因此 hook 作为可选增强，不作为唯一依赖。

**核心内容**:

1. **技能发现规则**
   - 列出所有 7 个 skill 的名称和触发条件（简表）
   - 规则：如果有 1% 的可能性某个 skill 适用，就必须调用

2. **调用优先级**
   - Harness 的流程 skill（define → constrain → execute）优先于实现 skill
   - 如果用户同时装了 superpowers，Harness 管"做什么"，Superpowers 管"怎么写好"

3. **项目分级适配**（见 3.3）

4. **与 superpowers 的可选集成声明**（见第 6 节）

5. **反合理化表**（仅在用户明确试图跳过步骤时引用，不要主动说教）

| 念头 | 现实 |
|------|------|
| "需求很清楚，直接写代码" | 跳过 define 是 Harness 第一大浪费源 |
| "这个项目太小不需要方法论" | T1 项目只需 define(简化)+task-session，成本很低 |
| "我记住了流程，不用 skill" | 方法论的核心原则就是 P4：机械化优于自觉 |
| "架构文档太浪费时间" | P2：约束即杠杆。没有棋盘的棋手无从落子 |

6. **流程顺序保护**（建议性执行）
   - 顺序规则：define → constrain → feature-cycle → task-session → verify → evolve
   - 当用户试图乱序调用时（如未完成 define 就要求 constrain），提醒用户先完成前置步骤
   - 这是建议性约束（基于 skill 指令），不是硬性阻断（Claude Code 无此机制）

---

### 4.2 define

**SKILL.md Frontmatter**:
```yaml
---
name: define
description: Use when starting a new project or feature and requirements are not yet defined, or when user says "我要做/开发/构建" without a PRD. Guides six-dimension requirement review and feasibility validation.
---
```

**触发条件**: 用户说"我要做/开发/构建一个项目/功能"时，或需求未定义就准备写代码时

**流程**:

```
Step 0: 项目分级判断
   - 自动询问 4 条分级规则，确定项目级别 T1/T2/T3
   - 根据级别决定后续步骤的执行深度

Step 1: 六维评审引导（逐一维度提问，每次只问一个）
   - 用户维度：谁在用？什么场景？使用频率？
   - 功能维度：核心流程？分支流程？异常流程？
   - 数据维度：输入输出？数据量级？持久化？格式？
   - 约束维度：性能底线？兼容性？安全？法规？
   - 边界维度：极端输入？并发？网络异常？降级？
   - 依赖维度：外部服务？模块关联？不可控依赖？
   T1 简化：只做用户、功能、数据三维

Step 2: 产出 PRD.md → docs/requirements/PRD.md

Step 3: 可行性验证（T1 跳过此步骤）
   - 约束声明：前提条件 + 技术假设 + 已知限制 + 潜在风险 + 信心级别
   - 技术探针 (Spike)：最小代码验证可行性
   - 备选方案 (Plan B)：切换触发条件 + 备选方案

Step 4: 产出 feasibility.md → docs/requirements/feasibility.md

Step 5: 门控检查：六维无待定，Spike 全部完成
```

**T1 简化模式**: 跳过 Spike 和 Plan B，只做核心三维（用户、功能、数据）的快速评审。

**关键规则**: 不允许在 define 未完成时进入 constrain。

**产出物**:
- `docs/requirements/PRD.md`
- `docs/requirements/feasibility.md`（T2/T3）

---

### 4.3 constrain

**SKILL.md Frontmatter**:
```yaml
---
name: constrain
description: Use after define is complete, or when user asks to choose tech stack, design architecture, or scaffold a project. Guides tech selection (ADR), architecture design, and context infrastructure setup.
---
```

**触发条件**: define 完成后，或用户说"选技术栈/做架构/搭建项目"时

**流程**:

```
1. 技术选型四步法
   - 技术需求提取：从 PRD 提炼关键决策点
   - 候选方案列举：每个决策点 2-3 个候选
   - 评估矩阵：AI友好度 / 成熟度 / 生态完整度 / 学习曲线 / 契合度（1-5分）
   - 决策记录 (ADR)：每个选型一份 → docs/architecture/tech-decisions/ADR-*.md

2. 架构设计三要素
   - 模块划分：职责 + 公开接口 + 依赖声明
   - 接口契约：类型定义显式声明
   - 依赖规则：定义依赖方向，禁止循环
   → 产出 ARCHITECTURE.md + docs/architecture/

3. 上下文基建
   - 标准 AGENTS.md（≤100行，只描述三件事：项目是什么、代码结构、到哪找信息）
   - 标准 docs/ 目录结构初始化
   - 编码规范 → docs/standards/
```

**门控检查**:
- 所有关键技术决策点均有 ADR
- 架构文档完成：模块划分清晰、接口已定义、依赖方向已画出
- 编码规范至少覆盖：命名约定、文件组织、代码风格
- AGENTS.md 已创建，不超过 100 行
- 所有文档已提交版本控制

**产出物**:
- `docs/architecture/tech-decisions/ADR-*.md`
- `ARCHITECTURE.md` + `docs/architecture/`
- `AGENTS.md`
- `docs/standards/` 编码规范文件

---

### 4.4 feature-cycle（特性级 DCEVE）

**SKILL.md Frontmatter**:
```yaml
---
name: feature-cycle
description: Use when developing or implementing a specific feature module. Orchestrates the full feature-level DCEVE cycle: spec → constraints → task decomposition → task delegation → acceptance.
---
```

**触发条件**: 用户说"开发/实现某个功能模块"时，或 constrain 完成后按模块推进时

**角色**: 编排者——不做编码，只分解任务、引导 task-session 流程、做验收

**关于 task-session 协调的说明**: feature-cycle 通过 SKILL.md 内的指令引导 Claude 按 task-session 的流程执行每个原子任务。这不是程序化的 skill 调用，而是通过指令让 Claude 遵循 task-session 的结构化流程（结构化任务描述 → 三条铁律 → 渐进式生成 → 即时验证）。task-session 的流程指引被内联到 feature-cycle 中，同时 task-session 也可以被用户独立调用。

**角色**: 编排者——不做编码，只分解任务、协调 task-session、做验收

**流程**:

```
1. Feature-Define：功能规格细化
   - 功能描述、输入/输出定义、模块交互、验收标准

2. Feature-Constrain：模块约束声明
   - 接口锁定、范围边界（不做什么）、技术约束、文件边界

3. Feature-Execute：任务分解
   - 拆解为单次 AI 会话可完成的原子任务
   - 按依赖排序
   - 逐个调用 task-session

4. Feature-Verify：功能验收
   - 逐条检查验收标准
   - 运行该模块全部测试
   - 检查接口一致性
   - 检查代码是否越出文件边界

5. Feature-Evolve：模块级反思（~10分钟）
   - 新模式是否应加入编码规范？
   - 架构约束是否需要调整？
```

**产出物**:
- 功能代码 + 测试
- `docs/plans/active/` 执行计划（带进度标记）

---

### 4.5 task-session（任务级 DCEVE）

**SKILL.md Frontmatter**:
```yaml
---
name: task-session
description: Use at the start of every AI coding session for a specific task. Provides structured task definition, three iron rules, incremental generation guidance, and instant verification checklist.
---
```

**触发条件**: 每次 AI 会话开始一个具体编码任务时

**这是最频繁调用的 skill。**

**流程**:

```
1. 结构化任务描述
   - 任务目标（一句话）
   - 上下文（项目/模块/前置完成/相关文件）
   - 约束（技术栈/编码规范/不要做）
   - 验收标准（可测试条件）

2. 三条铁律声明
   - 只改指定文件
   - 遵守接口契约
   - 不引入新依赖

3. 渐进式生成指导
   - 分步生成：先数据结构 → 确认 → 核心逻辑 → 确认 → 错误处理 → 确认
   - 每步快速扫描确认方向
   - 发现偏离立刻纠正

4. 即时验证清单
   | 验证项   | 方法         | 通过标准     |
   |---------|-------------|-------------|
   | 代码能运行 | 实际运行/编译 | 无报错       |
   | 功能正确   | 对照验收标准 | 全部满足     |
   | 测试通过   | 运行相关测试 | 全部通过     |
   | 约束遵守   | 检查越界修改 | 无越界       |
   | 代码质量   | 审阅可读性   | 无明显坏味道 |

5. 会话收尾（~3分钟）
   - 更新 docs/plans/active/ 进度
   - 记录发现的问题或模式
   - 标注"下次从哪里继续"
```

**特色机制——越界检测**: 引导用户在每次 AI 生成代码后检查是否只改了指定文件、接口是否被擅自修改、是否引入了未声明的依赖。

**验证失败处理**:
- 小问题 → 当前会话修复
- 中问题 → 回到 Task-Define 重新描述
- 大问题 → 暂停 Execute，回到 Constrain 修正

**辅助文件**: `task-prompt-template.md` — 结构化任务提示词模板

---

### 4.6 verify（分级验证）

**SKILL.md Frontmatter**:
```yaml
---
name: verify
description: Use when a feature module or entire project is complete and needs acceptance testing, or when user says "验收/检查/测试". Runs tiered verification matrix (T1/T2/T3).
---
```

**触发条件**: 一个功能模块或整个项目完成后，或用户说"验收/检查/测试"时

**分级验证矩阵**:

**T1 轻量级**:
- [ ] 端到端运行：手动走通核心流程
- [ ] 需求对照：逐条核对 PRD

**T2 标准级**:
- T1 全部 +
- [ ] 主要分支流程（含异常）
- [ ] 边界维度需求对照
- [ ] 接口一致性：对照接口契约检查实际实现
- [ ] 数据流贯通：追踪关键数据的完整路径
- [ ] 依赖方向检查：对照架构文档检查 import 关系

**T3 复杂级**:
- T2 全部 +
- [ ] 性能基线：关键路径响应时间测量
- [ ] 安全审查：认证/授权/数据保护/输入校验
- [ ] 错误传播链：模拟各层级故障
- [ ] 部署验证：目标环境中实际部署

**验证失败回退规则**: 问题出在哪个层级，回到那个层级处理。

**辅助文件**: `verify-checklists.md` — 三级检查清单

---

### 4.7 evolve（持续进化）

**SKILL.md Frontmatter**:
```yaml
---
name: evolve
description: Use after completing feature modules or milestones, or when user says "复盘/清理/更新文档". Performs doc sync, rule evolution, tech debt cleanup, and methodology review.
---
```

**触发条件**: 功能模块完成后、里程碑后，或用户说"复盘/清理/更新文档"时

**四大动作（按 ROI 优先级排列）**:

1. **规则进化**（最高 ROI）
   - 反复出现的问题 → 编码为编码规范
   - AI 反复犯的错误 → 上下文文件中增加明确禁止
   - 过于严格/宽松的规则 → 调整

2. **文档同步**
   - PRD 和实际实现是否一致？
   - 架构文档的模块划分是否仍然准确？
   - 接口契约和实际代码是否一致？
   - AGENTS.md 是否仍然准确且精简？

3. **技术债清理**（每 2-3 个模块后执行一次）
   - 重复代码 → 提取共享工具函数
   - 命名不一致 → 统一命名
   - 死代码 → 删除
   - 过大文件（>300行）→ 拆分
   - 缺失测试 → 补充关键路径测试
   - 依赖方向违反 → 重构消除

4. **方法论复盘**（里程碑级别）
   - 六维评审框架是否好用？
   - 可行性验证时间盒是否合适？
   - 任务分解粒度是否恰当？
   - DCEVE 哪个环节最有价值？

**执行节奏**:

| 时机 | 投入 | 做什么 |
|------|------|--------|
| 每次会话结束 | 3 min | 更新进度、记录发现 |
| 每个模块完成 | 15 min | 文档同步、规则进化 |
| 每个里程碑 | 30-60 min | 全量四动作 |

---

## 5. 模板处理策略

### 嵌入 skill 内部的模板

| 原始模板 | 目标位置 | 原因 |
|---------|---------|------|
| `task-prompt-template.md` | `task-session/task-prompt-template.md` | 每个 task-session 都需要引用 |
| `verify-checklist-template.md` | `verify/verify-checklists.md` | verify skill 的核心执行工具 |

### 由 skill 引导生成的模板（以参考文件形式包含在 skill 目录中）

| 原始模板 | skill 目录中的参考文件 | 由哪个 Skill 引导 | 产出位置 |
|---------|--------------------|-----------------|---------|
| `PRD-template.md` | `define/PRD-template.md` | define | `docs/requirements/PRD.md` |
| `feasibility-template.md` | `define/feasibility-template.md` | define | `docs/requirements/feasibility.md` |
| `ADR-template.md` | `constrain/ADR-template.md` | constrain | `docs/architecture/tech-decisions/ADR-*.md` |
| `AGENTS-template.md` | `constrain/AGENTS-template.md` | constrain | `AGENTS.md` |
| `ARCHITECTURE-template.md` | `constrain/ARCHITECTURE-template.md` | constrain | `ARCHITECTURE.md` |
| `coding-standards-template.md` | `constrain/coding-standards-template.md` | constrain | `docs/standards/` |
| `execution-plan-template.md` | `feature-cycle/execution-plan-template.md` | feature-cycle | `docs/plans/active/` |

**设计原则**: 模板以参考文件形式存在于 skill 目录中。skill 在引导 AI 生成内容时引用这些参考文件的结构，但最终产出是 AI 根据项目实际情况定制的文档，不是简单复制模板。实现者不需要回溯 METHODOLOGY.md 即可完成实现。

---

## 6. 与 Superpowers 的可选集成点

**集成机制说明**: Claude Code 插件间没有程序化的 skill 调用接口。集成通过 **指令引导** 实现——在 Harness skill 的 SKILL.md 中写明"如果已安装 superpowers 插件，建议在 X 阶段考虑使用 Y skill"。Claude 根据指令决定是否实际调用，用户也可以通过 slash command 手动触发。

| Harness Skill | 可建议的 Superpowers Skill | 时机 | 性质 |
|--------------|--------------------------|------|------|
| feature-cycle | test-driven-development | Feature-Execute 阶段 | 可选建议 |
| verify | verification-before-completion | 执行验证时 | 可选建议 |
| evolve | requesting-code-review | 债务清理/复盘时 | 可选建议 |

用户不安装 superpowers 也能完整使用 Harness Engineering skill pack 的全部功能。

---

## 7. 已知限制与设计决策

### 7.1 SessionStart Hook Bug

Claude Code 存在已确认的 bug（issue #16538）：插件定义的 SessionStart hook 执行成功，但 `additionalContext` 输出不会传递给 Claude。

**应对方案**: `using-harness` 的注入不依赖 hook 作为唯一路径。主要通过 `description` 的丰富描述实现 skill 自动发现。hook 作为可选增强——bug 修复后用户体验会更好，但不影响核心功能。

### 7.2 流程顺序执行

Claude Code skills 是基于提示的指令系统，没有硬性的流程顺序强制机制。

**应对方案**: 在 `using-harness` 和每个 skill 的前置条件中声明建议性顺序。当用户试图乱序调用时，Claude 会提醒但不会阻断。

### 7.3 Skill 间协调

`feature-cycle` 需要"调用" `task-session`，但 Claude Code 没有程序化的 skill 间调用 API。

**应对方案**: `feature-cycle` 将 task-session 的核心流程（结构化任务描述、三条铁律、渐进式生成、即时验证）内联到自己的 SKILL.md 中作为执行指引。`task-session` 作为独立 skill 也可以被用户直接调用。两者共享相同的流程逻辑，但 `feature-cycle` 额外包含编排逻辑（任务分解、依赖排序、整体验收）。
