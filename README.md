# Skills

收集和维护我的 Claude Code Skills。

每个 Skill 是一个独立目录，包含 SKILL.md（工作流定义）和 README.md（设计介绍）。复制到 `~/.claude/skills/` 即可使用。

## Skill 清单

| Skill | 用途 |
|---|---|
| [design-first](design-first/) | 先设计再开发。互动追问产出专业级架构蓝图，多个程序员可并行开发，逐文件实现并自检 |

## 使用方式

```bash
# 以 design-first 为例，复制到 Claude 的 skills 目录
cp -r design-first ~/.claude/skills/
```

然后在对话中对 AI 说对应 Skill 的触发词（见各 Skill 的 README）。
