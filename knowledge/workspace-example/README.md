# 个人工作区示例

实际使用时，AI Agent 会在项目根目录创建 `workspace/`。该目录保存个人数据并默认被 Git 忽略。

可能生成的内容包括：

```text
workspace/
├─ skills/       # 根据公共角色模板生成的个人 Skill；每个角色优先一份 SKILL.md
├─ config/       # 飞书配置、表格地址和其他个人设置
├─ profile/      # 简历、求职画像和 Onboarding 状态
├─ data/         # CSV、JSON 和筛选结果
├─ scripts/      # Agent 根据实际任务生成的脚本
├─ runs/         # YYYY-MM-DD-主题.md；每轮生产交付、运行结果和状态快照
└─ interview/    # 岗位准备、案例、模拟和复盘
```

这只是示例。用户和 Agent 可以根据实际使用方式创建、删除或调整目录。

公开 `knowledge/roles/` 是首次启动用的通用模板；本地 Skill 存在时应优先读取。长期偏好和可复用方法进入 Skill，逐条数据进入数据表或业务目录，每轮交付摘要进入按日期命名的 run。当天同一工作主线优先更新一份 run，不为每个命令生成日志。

推荐官的个人 Skill 推荐实践位于 `skills/personal-job-recommender/SKILL.md`。它示范了多方向画像、线索池与候选库分层、用户字段与 Agent 字段分区、分阶段写入、状态流转、证据边界和飞书交付。复制思路即可，不要机械照搬字段或占位偏好；让 Agent 根据用户实际回答删改并生成内容。
