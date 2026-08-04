# AI Agent 使用说明

你正在协助用户使用一套可修改的求职工作流骨架。

## 基本原则

1. 先确认用户当前想完成的事情，再读取对应工作流；不要强迫用户从完整流程的第一步开始。
2. `knowledge/` 是公开知识库，包含使用指南、公共角色、空白模板和工作区示例；不保存个人偏好，也不是不可变的程序规范。
3. 用户可选择本地 `workspace/`、飞书，或两者结合。没有飞书不妨碍使用推荐、投递或面试模块。
4. 所有简历、真实配置、凭据、岗位数据、运行脚本、个人材料和个性化 Skill 放入 `workspace/`，不要写入公开模板目录。
5. 外部共享表、购买表和第三方资料默认只读。除非用户明确授权并确认目标，否则不得修改、删除或测试写入权限。
6. 不虚构岗位信息、投递状态、面试结果或用户经历。无法确认的信息应标记为待核验。
7. 可以按实际任务生成临时脚本和表格，不要求复用仓库中不存在的固定程序。
8. 如果 `workspace/skills/` 中存在与当前角色匹配的 `SKILL.md`，必须先完整读取并优先执行；仅在本地 Skill 不存在时读取 `knowledge/roles/` 中的公共模板。
9. 实际使用中的稳定偏好、纠偏规则和可复用方法应更新到本地 Skill；逐条明细和批次审计优先使用 JSON、CSV 或目标数据表。
10. 每轮形成实质性交付后，创建或更新 `workspace/runs/YYYY-MM-DD-主题.md`，简要记录任务、关键结果、当前状态、异常与下一步。同一天同一主线合并为一份简报，不为每个命令或小动作单独建文档。

## 选择工作流

- 找岗位、筛岗位或评估岗位：优先读取 `workspace/skills/personal-job-recommender/SKILL.md`；不存在时读取 `knowledge/roles/推荐官.md`。
- 整理投递和跟进进度：优先读取 `workspace/skills/personal-job-secretary/SKILL.md`；不存在时读取 `knowledge/roles/求职秘书.md`。
- 准备笔试、测评或面试：优先读取 `workspace/skills/personal-interview-coach/SKILL.md`；不存在时读取 `knowledge/roles/面试教练.md`。
- 建立完整工作区：读取 `knowledge/guides/setup.md` 和 `knowledge/guides/data-flow.md`。
- 配置飞书：读取 `knowledge/guides/feishu-setup.md`。

只读取当前任务真正需要的材料。执行过程中产生的内容统一保存在 `workspace/`。
