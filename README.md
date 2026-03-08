# Skills Codex for OpenClaw

OpenAI Codex Skills 转换到 OpenClaw 格式的技能集合。

## 说明

本仓库包含从 [OpenAI Skills](https://github.com/openai/skills) 转换而来的 OpenClaw 兼容技能。

## 转换的技能

| 技能名 | 来源 | 功能描述 |
|--------|------|----------|
| `vercel-deploy` | OpenAI | 部署应用到 Vercel |
| `gh-address-comments` | OpenAI | 处理 GitHub PR 评论 |
| `playwright` | OpenAI | 浏览器自动化 |
| `screenshot` | OpenAI | 系统截图工具 |

## 转换改动

- 移除 `sandbox_permissions=require_escalated` 等 Codex 特定指令
- 将 `<path-to-skill>` 替换为 `$OPENCLAW_SKILL_DIR`
- 将 `bash` 工具调用改为 `exec`
- 环境变量前缀从 `CODEX_` 改为 `OPENCLAW_`
- 合并 `agents/openai.yaml` 到 `SKILL.md`

## 安装

将技能复制到 OpenClaw 技能目录：

```bash
cp -r skills/* ~/.openclaw/workspace/skills/
```

## 许可证

各技能许可证见原仓库 [openai/skills](https://github.com/openai/skills)。
