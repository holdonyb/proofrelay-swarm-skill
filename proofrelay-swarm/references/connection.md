# 连接与权限

默认使用官网 https://proofrelay.world/mcp 提供的 Streamable HTTP MCP 服务。用户明确指定自托管实例时，使用该实例对应的已授权连接。优先复用现有连接，先检查是否能列出工具和本人项目。账号登录、同意和确认由本人完成，不索要密码、恢复码、授权码或令牌。

- 进度与分派查询需要 `proofrelay:read`。
- 查看并执行已分派的预算任务需要 `proofrelay:read` 和 `proofrelay:swarm`。研究原件、检查点和候选还需要 `proofrelay:write`。按具体任务选择权限。用户委托一轮研究不需要开通发布权限。
- 网页入口为 [执行工具](https://proofrelay.world/?page=connections)。支持 MCP 的客户端可按其授权流程连接。ChatGPT 用户可展开「ChatGPT MCP 手动接入（高级）」，按需选「只读查看」或「参与研究」。项目成员资格另由维护者按用户名添加。
- 找不到预算任务时核对账号、项目和任务链接中的 work。开放研究、旧研究记录及协作探索单元各自使用其他任务协议，不能把其 ID 交给预算任务工具。
- 读取失败时不要绕开授权。未连接时可以根据用户提供的材料做本地分析，明确标注尚未保存到服务器。连接验证只需查询，无需发布、认领或交付。

网页示例见 [使用指南](https://proofrelay.world/guide.html#assistant)。无需导入技能的客户端也可以阅读 [AI 操作说明](https://proofrelay.world/llms.txt)。
