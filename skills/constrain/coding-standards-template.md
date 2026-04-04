# 编码规范

> **项目**：[项目名称]
> **最后更新**：[YYYY-MM-DD]

---

## 命名约定

### 文件命名

| 类型 | 规则 | 示例 |
|------|------|------|
| 组件文件 | [PascalCase / kebab-case] | UserProfile.tsx |
| 工具函数文件 | [camelCase / kebab-case] | formatDate.ts |
| 类型定义文件 | [描述规则] | user.types.ts |
| 测试文件 | [描述规则] | *.test.ts |

### 代码命名

| 类型 | 规则 | 示例 |
|------|------|------|
| 变量 | camelCase | `userName` |
| 常量 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| 函数 | camelCase，动词开头 | `getUserById` |
| 类/接口/类型 | PascalCase | `UserService` |
| 布尔值 | is/has/should/can 前缀 | `isLoading` |

---

## 文件组织

### 单文件大小限制

- **硬性上限**：300 行（超过必须拆分）
- **建议上限**：200 行

### 目录结构规则

- 每个模块一个目录
- 模块目录内按功能组织，不按文件类型组织
- 共享代码放在 `shared/`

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

- [缩进方式、引号风格、分号、行宽上限]

### 函数规则

- 单个函数不超过 50 行
- 函数参数不超过 4 个，超过用对象参数
- 纯函数优先，副作用函数明确标注

### 错误处理

- 所有 API 入口必须对输入做 schema 校验
- 使用自定义错误类型，不直接抛出原生 Error
- 异步操作必须有错误处理，不允许静默吞掉错误

### 日志规则

- 使用结构化日志
- 日志级别：error / warn / info / debug
- 不在日志中输出敏感信息

---

## 依赖管理

- 不引入未经 ADR 审批的新第三方依赖
- 优先使用语言/框架内置功能
- 依赖版本遵循 semver，不使用 `latest` 或 `*`

---

## 测试规范

- 每个公开函数/接口必须有对应测试
- 测试命名格式：`should [expected behavior] when [condition]`
- 测试数据使用工厂函数或 fixtures，不硬编码

---

## 提交规范

```
<type>(<scope>): <description>

type: feat | fix | refactor | test | docs | chore
scope: 模块名或功能名
```

---

## AI 特定规则

> 以下规则约束 AI 生成代码的行为，随 Evolve 阶段持续增长。

- [规则1]
- [规则2]
- [规则3]

---

## 变更记录

| 日期 | 变更内容 | 原因 |
|------|---------|------|
| [YYYY-MM-DD] | 初始版本 | 项目创建 |
