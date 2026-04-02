# AGENTS.md

> 此文件是 AI 智能体的上下文入口地图。保持在 ~100 行以内。
> 不放具体规则，不放任务信息，只做导航。

## 项目简介

[项目名称] 是一个 [一句话描述项目做什么、为谁做]。

技术栈：[列出核心技术，如 "TypeScript + React + Node.js + PostgreSQL"]

## 代码结构

```
src/
├── modules/           # 业务模块
│   ├── [module-a]/    # [模块A职责描述]
│   ├── [module-b]/    # [模块B职责描述]
│   └── [module-c]/    # [模块C职责描述]
├── shared/            # 共享工具和类型
│   ├── utils/         # 通用工具函数
│   └── types/         # 共享类型定义
├── config/            # 配置
└── [entry-point]      # 应用入口
```

## 架构要点

- 依赖方向：[描述依赖规则，如 "Types → Config → Repo → Service → UI，只能向前依赖"]
- 模块通信：[描述模块间如何通信]
- 数据流：[简述关键数据流方向]

详细架构文档：[ARCHITECTURE.md](ARCHITECTURE.md)

## 到哪里找更多信息

| 需要了解 | 去这里看 |
|---------|---------|
| 产品需求 | [docs/requirements/PRD.md](docs/requirements/PRD.md) |
| 技术可行性 | [docs/requirements/feasibility.md](docs/requirements/feasibility.md) |
| 技术选型决策 | [docs/architecture/tech-decisions/](docs/architecture/tech-decisions/) |
| 模块划分与接口 | [docs/architecture/](docs/architecture/) |
| 编码规范 | [docs/standards/](docs/standards/) |
| 当前开发计划 | [docs/plans/active/](docs/plans/active/) |
| 已完成计划 | [docs/plans/completed/](docs/plans/completed/) |
| 待办与技术债 | [docs/plans/backlog.md](docs/plans/backlog.md) |

## 关键规则（精简）

1. [最重要的规则，如 "所有 API 入口必须做输入校验"]
2. [第二重要的规则，如 "文件不超过 300 行"]
3. [第三重要的规则，如 "不引入未经 ADR 审批的新依赖"]

详细规范：[docs/standards/](docs/standards/)
