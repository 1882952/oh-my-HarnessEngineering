# Harness Engineering 缰绳工程

一套面向个人开发者的 AI 辅助开发工程方法论。

## 这是什么

Harness Engineering 是一个工程控制框架，用于解决 "Vibe Coding" 在中大型项目中失控的问题。它不是取代 AI 的创造力，而是为 AI 辅助开发提供结构化的缰绳——约束、流程、验证和持续进化。

**核心命题**：人类不再是代码的编写者，而是工程过程的控制者。AI 的能力越强，工程控制的价值越大。

## 适用场景

- **目标受众**：使用 AI 工具（Cursor、Codex、Claude、ChatGPT 等）独立构建项目的个人开发者
- **项目覆盖**：从命令行小工具到正式 SaaS 产品，按复杂度分级（T1/T2/T3）适配不同深度的控制流程
- **工具无关**：方法论基于通用格式（Markdown、目录结构、检查清单），不绑定特定 IDE 或 AI 工具

## 文件说明

| 文件 | 说明 |
|------|------|
| [METHODOLOGY.md](METHODOLOGY.md) | 完整方法论执行文档（理论 + 实战） |
| [QUICK-REFERENCE.md](QUICK-REFERENCE.md) | 单页速查手册（日常开发时快速回顾） |
| [templates/](templates/) | 可复用模板文件（新项目直接复制使用） |

## 模板清单

| 模板 | 用途 | 对应阶段 |
|------|------|---------|
| [PRD-template.md](templates/PRD-template.md) | 需求规格摘要（六维评审） | Define |
| [feasibility-template.md](templates/feasibility-template.md) | 可行性验证报告 | Define |
| [ADR-template.md](templates/ADR-template.md) | 架构决策记录 | Constrain |
| [AGENTS-template.md](templates/AGENTS-template.md) | AI 上下文地图 | Constrain |
| [ARCHITECTURE-template.md](templates/ARCHITECTURE-template.md) | 架构文档 | Constrain |
| [coding-standards-template.md](templates/coding-standards-template.md) | 编码规范 | Constrain |
| [execution-plan-template.md](templates/execution-plan-template.md) | 执行计划 | Execute |
| [task-prompt-template.md](templates/task-prompt-template.md) | AI 会话任务提示词 | Execute |
| [verify-checklist-template.md](templates/verify-checklist-template.md) | 验证检查清单 | Verify |

## 快速开始

1. 阅读 [METHODOLOGY.md](METHODOLOGY.md) 理解完整方法论
2. 选择下方对应平台的安装方式
3. 按 DCEVE 控制环（Define → Constrain → Execute → Verify → Evolve）逐步推进
4. 开发过程中随时查阅 [QUICK-REFERENCE.md](QUICK-REFERENCE.md)

## 安装

### Claude Code

将本仓库注册为本地 marketplace：

```bash
# 在 ~/.claude/settings.json 中添加 marketplace 和启用插件
# extraKnownMarketplaces 中添加:
"harness-engineering-local": {
  "source": { "source": "directory", "path": "/path/to/oh-my-HarnessEngineering" }
}
# enabledPlugins 中添加:
"harness-engineering@harness-engineering-local": true
```

重启 Claude Code 后技能自动加载。使用 `/define`、`/constrain` 等斜杠命令调用。

### Cursor

在 Cursor Agent chat 中：

```
/add-plugin harness-engineering
```

或搜索插件 marketplace 中的 "harness-engineering"。

### Gemini CLI

```bash
gemini extensions install https://github.com/oh-my-HarnessEngineering/oh-my-HarnessEngineering
```

### Codex

```bash
git clone https://github.com/oh-my-HarnessEngineering/oh-my-HarnessEngineering.git ~/.codex/harness-engineering
mkdir -p ~/.agents/skills
ln -s ~/.codex/harness-engineering/skills ~/.agents/skills/harness-engineering
```

重启 Codex。详细说明见 [.codex/INSTALL.md](.codex/INSTALL.md)。

### OpenCode

在 `opencode.json` 中添加：

```json
{ "plugin": ["harness-engineering@git+https://github.com/oh-my-HarnessEngineering/oh-my-HarnessEngineering.git"] }
```

重启 OpenCode。详细说明见 [.opencode/INSTALL.md](.opencode/INSTALL.md)。

## 方法论来源

本方法论综合了以下输入：
- [OpenAI Harness Engineering 实践报告](https://openai.com/zh-Hans-CN/index/harness-engineering/)
- 个人 AI 辅助开发实践中的痛点总结
- 传统软件工程方法论（需求工程、架构设计、持续集成）的 AI 时代适配
