# Installing Harness Engineering for Codex

通过 Codex 原生技能发现机制启用 Harness Engineering 技能。

## 前置条件

- OpenAI Codex CLI
- Git

## 安装步骤

1. **克隆仓库：**
   ```bash
   git clone https://github.com/oh-my-HarnessEngineering/oh-my-HarnessEngineering.git ~/.codex/harness-engineering
   ```

2. **创建技能符号链接：**
   ```bash
   mkdir -p ~/.agents/skills
   ln -s ~/.codex/harness-engineering/skills ~/.agents/skills/harness-engineering
   ```

3. **重启 Codex**（退出并重新启动 CLI）以发现技能。

## 验证

```bash
ls -la ~/.agents/skills/harness-engineering
```

应看到指向 harness-engineering skills 目录的符号链接。

## 更新

```bash
cd ~/.codex/harness-engineering && git pull
```

技能通过符号链接即时更新。

## 卸载

```bash
rm ~/.agents/skills/harness-engineering
```

可选删除克隆：`rm -rf ~/.codex/harness-engineering`。

## 可用技能

| 技能 | 触发场景 |
|------|---------|
| **define** | 开始新项目/功能，需求未定义时 |
| **constrain** | 需求已定义但技术栈/架构未选定时 |
| **feature-cycle** | 开发特定功能模块时 |
| **task-session** | 每次AI编码会话开始时 |
| **verify** | 功能模块完成需要验收时 |
| **evolve** | 完成功能模块后复盘/清理/更新文档时 |
