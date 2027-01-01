<p align="center">
  <img src="knowledge/assets/wordmark.svg" width="100%" alt="My Offer Buddy">
</p>

<p align="center">
  <strong>你的 AI 求职搭子</strong><br>
  筛岗位、记进度、练面试，按需选用。
</p>

<p align="center">
  <a href="knowledge/roles/推荐官.md">岗位筛选</a>　·　
  <a href="knowledge/roles/求职秘书.md">投递管理</a>　·　
  <a href="knowledge/roles/面试教练.md">面试准备</a>
</p>

## 今天想先做什么？

点开下方任一 Skill，把文件全文和对应的示例一起发给 AI 助手。示例均为虚构，无需上传简历或配置飞书。

### [筛选岗位](knowledge/workspace-example/skills/personal-job-recommender/SKILL.md)　这份工作值得投吗？

> 我想做用户研究，可以短期出差。岗位写着“定期走访异地客户”，帮我判断要不要投。

助手会区分已知条件和待确认的风险，再给你一句可以直接问招聘方的话。

### [管理投递](knowledge/workspace-example/skills/personal-job-secretary/SKILL.md)　哪些事需要跟进？

> 甲公司的编辑岗约了周五一面，乙公司的申请只存了草稿。帮我整理一下。

助手会分开列出面试安排和未提交的申请，提醒你核对具体时间。

### [准备面试](knowledge/workspace-example/skills/personal-interview-coach/SKILL.md)　20 分钟先练什么？

> 明天面试活动运营。遇到“到场率下降”我只会说多发提醒。先让我答，再追问。

助手会先出一道题，等你答完再追问。想看示范，可以直接说“这一题你会怎么答？”

<details>
<summary><strong>展开看一轮模拟对话</strong></summary>

**面试官**　两场活动报名人数相同，第二场到场人数少了三成。你最先核对哪两件事？

**你**　我会先查提醒发没发到，再问没来的人是什么原因。

**面试官**　如果第二场临时开了一个免扫码入口，你怎么判断有多少人其实到场了？

**教练点评**　你提到了可以核实的提醒记录，但把“没扫码”当成了“没到场”。再答一次，先讲怎样用入口计数和人工签到交叉核对。

[看完整的 20 分钟演练与复盘 →](knowledge/articles/interview-practice.md)

</details>

## 面试专项练习

只想练一项？直接打开对应的 Skill 就能开始。

- [搜面经](knowledge/workspace-example/skills/interview-research/SKILL.md)　查同岗同轮的经验，合并转载，区分原题和推演题。
- [补知识](knowledge/workspace-example/skills/interview-knowledge/SKILL.md)　把一个概念讲清楚，再用反例和变式检验理解。
- [讲项目](knowledge/workspace-example/skills/interview-cases/SKILL.md)　分清团队成果和个人贡献，把真实经历讲具体。
- [练口答](knowledge/workspace-example/skills/interview-practice/SKILL.md)　一次只练一道题，根据你的回答继续追问。
- [做复盘](knowledge/workspace-example/skills/interview-review/SKILL.md)　对照原答和改答，留一道下次检验的题。

## 在本地长期使用

下载或克隆仓库，在项目根目录打开能读取文件的 Agent，复制这段话开始。

```text
请读 AGENTS.md，带我开始。
先问我今天想解决哪件事。
每轮最多问两个问题，已有信息直接用。
先试做一次，再根据反馈保存长期偏好。
```

有旧表格、面试通知或个人 Skill？可以[导入现有资料](knowledge/guides/setup.md)，也可以[接入飞书](knowledge/guides/feishu-setup.md)。

> [!NOTE]
> 个人资料放在本地 [`workspace/`](knowledge/workspace-example/README.md)，仓库默认忽略这个目录。发给 AI 前请移除联系方式、证件号和私有链接。整理材料不代表授权助手提交申请或联系招聘方。

---

<p align="center">
  <a href="knowledge/README.md">知识库与模板</a> ·
  <a href="knowledge/guides/usage-guide.md">常用提示词</a> ·
  <a href="knowledge/guides/data-flow.md">模块交接</a> ·
  <a href="AGENTS.md">Agent 指令</a> ·
  <a href="LICENSE">MIT</a>
</p>
