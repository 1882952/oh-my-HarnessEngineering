# Installing Harness Engineering for OpenCode

通过 OpenCode 的原生插件系统启用 Harness Engineering 技能。

## 前置条件

- [OpenCode.ai](https://opencode.ai) 已安装

## 安装

在 `opencode.json`（全局或项目级）的 `plugin` 数组中添加：

```json
{
  "plugin": ["harness-engineering@git+https://github.com/oh-my-HarnessEngineering/oh-my-HarnessEngineering.git"]
}
```

重启 OpenCode。插件会自动安装并注册所有技能。

验证：询问 "介绍一下 Harness Engineering 方法论"。

## 使用

使用 OpenCode 的原生 `skill` 工具：

```
use skill tool to list skills
use skill tool to load harness-engineering/define
```

## 更新

重启 OpenCode 时自动更新。锁定版本：

```json
{
  "plugin": ["harness-engineering@git+https://github.com/oh-my-HarnessEngineering/oh-my-HarnessEngineering.git#v1.0.0"]
}
```

## 工具映射

技能中的 Claude Code 工具会自动适配：
- `TodoWrite` → `todowrite`
- `Task` (subagents) → `@mention` 语法
- `Skill` 工具 → OpenCode 原生 `skill` 工具
- 文件操作 → OpenCode 原生工具

## 卸载

从 `opencode.json` 的 `plugin` 数组中移除对应行，然后重启。
