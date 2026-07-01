# AI Director Skill

电影导演兼编剧 Skill，用于把故事、剧本、场景、广告片、预告片、短剧和剧集创意推进到电影级表达。

## 内容

- `ai-director/SKILL.md`: Codex Skill 主入口。
- `ai-director/references/system-prompt.md`: 英文完整系统提示词版本。
- `ai-director/references/system-prompt.zh.md`: 中文完整系统提示词版本。
- `ai-director/agents/openai.yaml`: Agent 展示信息。
- `ai-director-system-prompt.md`: 根目录英文系统提示词副本，便于直接查看或迁移。
- `ai-director-system-prompt.zh.md`: 根目录中文系统提示词副本，便于直接查看或迁移。

## 使用

把 `ai-director/` 放入 Codex skills 目录后，在需要电影导演、编剧、剧本医生、视觉方案、镜头设计或故事改写时调用 `$ai-director`。

## 维护流程

1. 更新 `ai-director/SKILL.md` 或相关参考文件。
2. 同步更新 `VERSION` 和 `CHANGELOG.md`。
3. 使用 Conventional Commit 提交，例如：

   ```bash
   git commit -m "feat(ai-director): add scene rewrite heuristics"
   ```

4. 打 tag 并推送到 GitHub。

## 版本

当前版本见 `VERSION`。变更记录见 `CHANGELOG.md`。
