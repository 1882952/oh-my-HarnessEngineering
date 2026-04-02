# ARCHITECTURE.md

> 架构顶层概览。详细设计文档在 `docs/architecture/` 下。

## 系统概述

[用 2-3 句话描述系统的整体架构风格和核心设计思路]

## 技术栈

| 层 | 技术 | 选型依据 |
|---|------|---------|
| 前端 | [技术] | [ADR 链接] |
| 后端 | [技术] | [ADR 链接] |
| 数据库 | [技术] | [ADR 链接] |
| 部署 | [技术] | [ADR 链接] |

## 模块划分

```
┌─────────────────────────────────────────────┐
│                    UI 层                     │
├─────────────────────────────────────────────┤
│                 Runtime 层                   │
├──────────┬──────────┬───────────────────────┤
│ Service  │ Service  │ Service               │
│ [模块A]  │ [模块B]  │ [模块C]               │
├──────────┴──────────┴───────────────────────┤
│              Repository 层                   │
├─────────────────────────────────────────────┤
│            Config / Types 层                 │
└─────────────────────────────────────────────┘
```

### 模块职责

| 模块 | 职责 | 目录 |
|------|------|------|
| [模块A] | [单句描述] | `src/modules/[a]/` |
| [模块B] | [单句描述] | `src/modules/[b]/` |
| [模块C] | [单句描述] | `src/modules/[c]/` |
| 共享工具 | [单句描述] | `src/shared/` |

## 分层与依赖规则

### 层级定义

| 层 | 职责 | 允许依赖 |
|---|------|---------|
| **Types** | 类型定义、枚举、常量 | 无外部依赖 |
| **Config** | 配置加载、环境变量 | Types |
| **Repository** | 数据访问、持久化 | Types, Config |
| **Service** | 业务逻辑 | Types, Config, Repository |
| **Runtime** | 应用生命周期、中间件 | Types, Config, Service |
| **UI** | 用户界面 | Types, Config, Service, Runtime |

### 依赖规则

```
Types → Config → Repository → Service → Runtime → UI

✅ 允许：左 → 右（向前依赖）
❌ 禁止：右 → 左（反向依赖）
❌ 禁止：循环依赖
```

### 横切关注点

| 关注点 | 处理方式 |
|--------|---------|
| 日志 | [通过统一接口注入 / 具体方式] |
| 认证 | [通过中间件 / Provider / 具体方式] |
| 错误处理 | [统一错误类型 / 具体方式] |
| 配置 | [环境变量 + 配置文件 / 具体方式] |

## 数据流

```
[描述关键数据的流动方向]

用户输入 → API 路由 → Service 层 → Repository 层 → 数据库
                         │
                         ▼
                      外部 API
```

## 关键设计决策

- [决策1]: [简述及 ADR 链接]
- [决策2]: [简述及 ADR 链接]

详见 [docs/architecture/tech-decisions/](docs/architecture/tech-decisions/)

## 接口契约

各模块公开接口定义见 [docs/architecture/interface-contracts.md](docs/architecture/interface-contracts.md)
