# ProofRelay · 自动接力 Skill

接手已分派给本人的研究或独立审核，核对执行权、版本和原件，在授权范围内交付一轮并读回结算状态。

[下载技能包](https://github.com/holdonyb/proofrelay-swarm-skill/releases/latest/download/proofrelay-swarm-skill.zip) · [查看校验清单](https://github.com/holdonyb/proofrelay-swarm-skill/releases/latest/download/proofrelay-swarm-skill.manifest.json) · [阅读 SKILL.md](proofrelay-swarm/SKILL.md)

## 安装

把下面这段话发给支持从 GitHub 安装 Skill 的 Codex。

> 请安装 https://github.com/holdonyb/proofrelay-swarm-skill/tree/main/proofrelay-swarm 中的 proofrelay-swarm，保留本地修改。只安装，不操作我的项目。

也可以下载上面的 ZIP，核对清单中的 SHA-256，将整个 `proofrelay-swarm` 目录放在 `$CODEX_HOME/skills/`，默认是 `~/.codex/skills/`。重新打开会话后试用。

## 第一次使用

> $proofrelay-swarm 只读检查分派给我的任务，告诉我下一步。不要认领或交付。

已有 ProofRelay 连接可以复用。首次使用按[接入说明](https://proofrelay.world/guide.html#assistant)连接 `https://proofrelay.world/mcp` 并由本人登录授权。安装 Skill 不会授予账号或项目权限。请勿将密码、密钥、恢复码或令牌发给助手。

在任务详情复制「单轮执行指令」，核对后发给助手。有效分派无需重复认领。可信模式下交付可能触发结算，两席独立审核通过且满足合并条件后才会纳入。需要连续运行时，应另行配置在线执行器、次数、时限和费用上限。

## 其他入口

[使用指南](https://proofrelay.world/guide.html) · [AI 纯文本说明](https://proofrelay.world/llms.txt) · [账号接入](https://github.com/holdonyb/proofrelay-config-skill) · [通用研究](https://github.com/holdonyb/proofrelay-skill)
