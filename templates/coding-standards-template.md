# 编码规范

> **项目**：[项目名称]  
> **最后更新**：[YYYY-MM-DD]  
> **变更日志**：本文件随项目 Evolve 阶段持续更新

---

## 命名约定

### 文件命名

| 类型 | 规则 | 示例 |
|------|------|------|
| 组件文件 | [PascalCase / kebab-case] | [UserProfile.tsx / user-profile.tsx] |
| 工具函数文件 | [camelCase / kebab-case] | [formatDate.ts / format-date.ts] |
| 类型定义文件 | [描述规则] | [types.ts / user.types.ts] |
| 测试文件 | [描述规则] | [*.test.ts / *.spec.ts] |
| 配置文件 | [描述规则] | [config.ts] |

### 代码命名

| 类型 | 规则 | 示例 |
|------|------|------|
| 变量 | camelCase | `userName`, `isActive` |
| 常量 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `API_BASE_URL` |
| 函数 | camelCase，动词开头 | `getUserById`, `validateInput` |
| 类/接口/类型 | PascalCase | `UserService`, `AuthConfig` |
| 枚举 | PascalCase（成员 UPPER_SNAKE_CASE） | `enum Status { ACTIVE, INACTIVE }` |
| 布尔值 | is/has/should/can 前缀 | `isLoading`, `hasPermission` |

---

## 文件组织

### 单文件大小限制

- **硬性上限**：300 行（超过必须拆分）
- **建议上限**：200 行

### 目录结构规则

- 每个模块一个目录
- 模块目录内按功能组织，不按文件类型组织
- 共享代码放在 `shared/` 目录

```
✅ 正确：按功能
src/modules/auth/
├── auth.service.ts
├── auth.types.ts
├── auth.test.ts
└── auth.utils.ts

❌ 错误：按类型
src/
├── services/auth.service.ts
├── types/auth.types.ts
└── tests/auth.test.ts
```

---

## 代码风格

### 通用规则

- [缩进方式：空格/Tab，几个空格]
- [引号风格：单引号/双引号]
- [分号：必须/省略]
- [行宽上限：80/100/120 字符]
- [尾随逗号：必须/禁止]

### 函数规则

- 单个函数不超过 50 行
- 函数参数不超过 4 个，超过用对象参数
- 纯函数优先，副作用函数明确标注

### 错误处理

- 所有 API 入口必须对输入做 schema 校验
- 使用自定义错误类型，不直接抛出原生 Error
- 异步操作必须有错误处理，不允许静默吞掉错误
- 错误信息面向调试有用，包含上下文

### 日志规则

- 使用结构化日志（JSON 格式）
- 日志级别：error / warn / info / debug
- 不在日志中输出敏感信息（密码、Token、个人数据）

---

## 依赖管理

- 不引入未经 ADR 审批的新第三方依赖
- 优先使用语言/框架内置功能，其次考虑第三方库
- 依赖更新遵循 semver，不使用 `latest` 或 `*` 版本

---

## 测试规范

- 每个公开函数/接口必须有对应测试
- 测试命名格式：`should [expected behavior] when [condition]`
- 测试数据使用工厂函数或 fixtures，不硬编码
- 关键路径必须有集成测试

---

## 提交规范

提交信息格式：

```
<type>(<scope>): <description>

type: feat | fix | refactor | test | docs | chore
scope: 模块名或功能名
description: 简洁描述变更内容
```

---

## AI 特定规则

> 以下规则专门用于约束 AI 生成代码的行为，会在每次 AI 会话中作为上下文注入。

- [规则1：从实践中提炼，如"不使用 any 类型"]
- [规则2：从实践中提炼，如"所有异步函数必须处理错误"]
- [规则3：从实践中提炼，如"不使用 console.log，使用统一的 logger"]

*(此列表随 Evolve 阶段持续增长)*

---

## 变更记录

| 日期 | 变更内容 | 原因 |
|------|---------|------|
| [YYYY-MM-DD] | 初始版本 | 项目创建 |
