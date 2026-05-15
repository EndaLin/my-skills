<div align="center">

# 🧰 My Skills

#### 我个人维护的一些可复用 skills

![Skills](https://img.shields.io/badge/Skills-1-10B981?style=for-the-badge)
![AgentSkills](https://img.shields.io/badge/AgentSkills-Standard-8B5CF6?style=for-the-badge)

![Codex](https://img.shields.io/badge/Codex-Skill-10B981?style=flat-square&logo=openai&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-D97706?style=flat-square&logo=anthropic&logoColor=white)
![OpenCode](https://img.shields.io/badge/OpenCode-Skill-3B82F6?style=flat-square)

</div>

## Skills

| 名字 | 版本 | 一句话 |
|---|---|---|
| 🗂️ [**multi-service-governance**](./multi-service-governance/) | `v0.1.1` | 帮你管理同一个项目下多个服务的迭代推进、关联关系和结果沉淀。 |

## 安装方式

首次使用建议在空白文件夹里接入这个 skill，再逐步把真实仓库和服务信息补进来。

安装 `multi-service-governance` 到本地 `~/.agent/skills`：

```bash
tmp_dir="$(mktemp -d)" && \
git clone --depth 1 https://github.com/EndaLin/my-skills.git "$tmp_dir/my-skills" && \
mkdir -p "${AGENT_SKILLS_HOME:-$HOME/.agent/skills}/multi-service-governance" && \
rsync -a --delete "$tmp_dir/my-skills/multi-service-governance/" "${AGENT_SKILLS_HOME:-$HOME/.agent/skills}/multi-service-governance/" && \
rm -rf "$tmp_dir"
```

手动安装：

```bash
git clone https://github.com/EndaLin/my-skills.git
cp -R my-skills/multi-service-governance "${AGENT_SKILLS_HOME:-$HOME/.agent/skills}/"
```
