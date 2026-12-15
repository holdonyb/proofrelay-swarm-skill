# 研究和审核操作

## 判断执行权

先读 `list_work_tasks` 的 `current_actor_id` 和 `get_work_bundle` 的 `task`。工作 ID 用链接的 work。已分派时要求 `task.claim.actor_id` 与本人相同、`expires_at` 未过期、`task.status` 为 `claimed` 且 `available_actions` 包含 `deliver`。不重复领取。校对本轮 `workflow.review_mode` 与用户给出的身份、版本限制和交付范围。

下列示例只用于说明参数形状，实例中的 ID 与数字均须替换为本次读取的值。只读委托不调用写工具。

```jsonl
{"name":"get_project_coordination","arguments":{"project_id":"project-example"}}
{"name":"get_work_bundle","arguments":{"task_id":"work-example"}}
```

每个写工具的 `payload` 须有独立的 `idempotency_key`。用户允许领取且任务可领时，`claim_work_task` 使用工作 ID 与 `payload.expected_version = task.version`，完成后重取工作包。`renew_work_claim` 与 `release_work_task` 还要传本人 `claim_id`，分别用于延长仍有效的执行权或移交。续期会更新工作版本。到期后先保留成果，不得冒用新持有人的身份。

## 研究

从 `research_bundle.task` 读取研究 ID、version、base_state_version、latest_checkpoint_id。使用研究任务版本和冻结基线保存研究材料。完整检查协议原件、已有推导、声明、假设和依赖。记录有证据支持的结果，不编造证明或形式化校验。

1. 用 `submit_evidence` 的 payload 保存本次原件，提供 project_id、关联研究 task_id、name、content。保留内容和返回的证据 ID。
2. 保存进展时用 `submit_checkpoint`，外层 task_id 是研究 ID。payload 使用 task_version、base_state_version、parent_checkpoint_id、summary、derivation、open_questions、next_step、evidence_ids。parent_checkpoint_id 绑定最新检查点，第一次为空。写入后读回核对。
3. 完整候选用 `submit_contribution`，外层仍为研究 ID。payload 使用 task_version、base_state_version、title、statement、proof、evidence_ids 和 dependency_ids，保存返回的候选 ID 与 proof_digest。
4. 完整交付前重新取工作包，核实同一执行人、任务、目标、版本与权限。`deliver_work_task` 外层 task_id 换回工作 ID，payload 使用工作 expected_version、report、candidate_id、expected_proof_digest。只有用户允许用检查点作最终交付时才单独提交 checkpoint_id，可信模式下这将关闭本轮并退回未使用预算。普通保存检查点保留继续研究的机会。

## 审核

使用 `review_bundle` 中的完整证明、原件及依赖，核对 `task.target_candidate_id`、`task.target_proof_digest` 与实际候选。检查作者与审核席位是否回避。逐项复算，注明范围、可定位的证据、反例或缺口。缺件、目标更换或上下文变更时不得继续沿用原有结论。

交付工具为 `deliver_work_task`，外层 task_id 为本席工作 ID。payload 使用工作 expected_version、report、expected_proof_digest、scope 和 verdict。若工作包有 `review_bundle.expected_context_digest`，一并绑定。全范围审核用 `full`，部分核验写明实际范围。verdict 按实际结论选 `pass`、`revise` 或 `blocked`。有异议也可以结算。不要用旧版 `submit_review` 代交预算工作。

## 核对交付

从返回的 task 及最新工作包区分 `delivered`（已提交）、`accepted`（已验收）和 `settlement_status = paid`（已付款）。查工作流的 budget_pool、automation_blocked 和合并阶段的 mathematical_status。只有两席完整通过且权限、基线、原件、依赖、质疑等条件都满足才会自动合并。可信模式按规则验收，数学正确性和形式化验证需单独说明。
