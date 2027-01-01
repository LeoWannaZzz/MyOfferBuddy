# My Offer Buddy

一套中文求职提示词和 Agent Skills。选一个眼下要解决的问题，给一条材料，就能看第一份结果。

| 想做什么 | 发给助手的第一句话 | 第一次能拿到什么 |
| --- | --- | --- |
| [准备面试](knowledge/roles/面试教练.md) | 明天运营岗一面，只有 40 分钟。先练一道场景题，等我答完再追问。 | 一道针对岗位的问题，答后得到具体追问和重答建议 |
| [筛选岗位](knowledge/roles/推荐官.md) | 看这段职位描述。我想做用户研究，不能长期出差。值得继续了解吗？ | 职责匹配证据、硬条件和最值得核实的一件事 |
| [管理进度](knowledge/roles/求职秘书.md) | 甲公司的编辑岗已经投了，乙公司只存了草稿。帮我整理。 | 一条投递记录，另列尚未提交的草稿 |

示例均为虚构。可以单独练一次面试，也可以长期维护整套流程。无需安装应用、配置飞书或上传完整简历。

## 选一种用法

**只用聊天工具**　打开一个文件，复制全文或作为附件发送，再加上表里的一句话。告诉助手“只在对话里做”。换对话时带上上次的结果摘要。

[面试教练 SKILL.md](knowledge/workspace-example/skills/personal-interview-coach/SKILL.md) · [推荐官 SKILL.md](knowledge/workspace-example/skills/personal-job-recommender/SKILL.md) · [求职秘书 SKILL.md](knowledge/workspace-example/skills/personal-job-secretary/SKILL.md)

**在项目里用 Agent**　下载或克隆仓库，在根目录打开能读文件的助手。可以直接描述任务，或者把下面这段发给它。

```text
请读 AGENTS.md，带我开始。先确认今天想解决的一件事。
我已有的材料能用就直接用，每轮最多问两个缺失的问题。
先给我一份小样，等我指出哪里不准，再决定哪些规则要长期保存。
```

**已经有资料**　可以直接给一份去标识的表格、一段职位描述（JD）、一条通知或一次面试回忆。[导入指南](knowledge/guides/setup.md)包含字段映射、重复记录处理和已有 Skill 的升级办法。

## 不提供个人资料，先试一次

任选一条虚构输入，配合对应 Skill 发送。第一轮就能看出助手有没有理解任务。

| 模块 | 试着说 | 观察结果 |
| --- | --- | --- |
| 筛岗 | 我只能远程。公告写着“多个城市设有办公室”，请只看这句判断。 | 标出远程政策未知，给一句核实问题 |
| 进度 | 我把同一张报名成功回执发了两遍，都是甲公司编辑岗、同一申请号。 | 只记一条，保留成功依据 |
| 面试 | 请模拟活动运营面试。只问我一道到场率下降的分析题。 | 只出一题，等回答后再追问 |

## 只想用面试准备中的一步

[查面经](knowledge/workspace-example/skills/interview-research/SKILL.md) · [补知识与场景](knowledge/workspace-example/skills/interview-knowledge/SKILL.md) · [挖掘个人案例](knowledge/workspace-example/skills/interview-cases/SKILL.md) · [逐题模拟](knowledge/workspace-example/skills/interview-practice/SKILL.md) · [面后复盘](knowledge/workspace-example/skills/interview-review/SKILL.md)

这五份 Skill 可以分开用。也可以把面试通知和两句岗位职责交给[面试教练](knowledge/roles/面试教练.md)，让助手根据剩余时间挑出最需要练的部分。

## 实际对话会怎样

> **你**　想练活动运营的面试。
>
> **助手**　你想先练方案设计，还是活动数据分析？手头有多少时间？
>
> **你**　分析。20 分钟。报名人数很多，但来的人少，我只会说多发提醒。
>
> **助手**　先练一道题。两场活动报名人数相同，第二场到场人数少了三成。提改进方案前，你最先核对哪两件事？

助手会等你作答。你可以说“先给我示范”，也可以直接贴上刚才面试里答不好的那一句。[看这道题的完整演练和复盘](knowledge/articles/interview-practice.md)。

## 用得更久一点

- [按场景复制提示词](knowledge/guides/usage-guide.md) · [了解模块怎么交接](knowledge/guides/data-flow.md)
- [浏览空白模板和进阶指南](knowledge/README.md) · [可选的飞书配置](knowledge/guides/feishu-setup.md)
- [查看个人工作区结构](knowledge/workspace-example/README.md) · [查看 Agent 指令](AGENTS.md)

公开内容放在 `knowledge/`。使用时生成的简历、筛选规则、真实记录和配置放在本地 `workspace/`，默认受 Git 忽略规则保护。复制到其他项目时请先检查那里的忽略规则。发给模型前删掉联系方式、证件号、邀请码和私有链接。筛选、填表或练面试不会授权助手代投、发信或对外共享。

[MIT License](LICENSE)
