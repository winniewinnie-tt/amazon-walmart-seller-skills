# 安装单个 Skill

每个 ZIP 根目录只包含一个 Skill。

```bash
unzip Sorftime-Skill-<skill-name>-2026.12.08-guarded.zip
mkdir -p ~/.codex/skills
cp -R <skill-name> ~/.codex/skills/
```

宿主目录：

- Codex：`~/.codex/skills` 或 `~/.agents/skills`
- Claude Code：`~/.claude/skills`
- WorkBuddy：`~/.workbuddy/skills`

安装后重启或刷新 Agent。

## 完整性

把 `SHA256SUMS.txt` 和 ZIP 放在同一目录：

```bash
shasum -a 256 -c SHA256SUMS.txt
```

## 联系方式

Winnie 19112120817（微信同号）  
Sorftime 服务入口：https://open.sorftime.com/home?tag=MDIz  
优惠码：`023`
