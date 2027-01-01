<p align="center">
  <img src="knowledge/assets/wordmark.svg" width="100%" alt="My Offer Buddy">
</p>

<p align="center">
  <strong>你的 AI 求职搭子</strong><br>
  筛选岗位、跟进投递、准备面试。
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

### [准备面试](knowledge/workspace-example/skills/personal-interview-coach/SKILL.md)　这个岗位会考什么？

> 我要面试一家本地生活平台的活动运营岗。职责里提到了招募用户、管理现场和复盘活动效果。帮我查查这个行业怎么做活动、同类岗位问过什么，以及我该补哪些专业知识。

助手会整理一份[岗位备考清单](knowledge/templates/岗位准备模板.md)，把每道重点题和它背后的业务、知识点、可能的追问放在一起。

## 怎样准备一个岗位

**先弄懂业务。** 以线下活动为例，平台关心报名的人有没有到场，商家还关心到场的人有没有消费。先弄清谁在意什么、每一步怎样记录，才知道“活动效果好”该看哪些数据。

**再查同岗面经。** 把招聘通知、职位描述（JD）和手里的截图交给助手。它会核对官方说明，主动查找同岗同轮的公开面经，合并重复转帖。候选人遇到过的原题和根据职责推演的练习题会分开标注。

**最后按题补知识。** 每道重点题都标出为什么值得准备、要先学什么，以及面试官可能怎样追问。

<details>
<summary><strong>看一份示例 · 活动运营岗该准备哪几道题？</strong></summary>

以下问题来自虚构岗位的职责推演，没有引用真实面经。

**优先准备 · 报名人数涨了，到场人数没变，怎么查？**

先弄懂报名、取消、签到各自怎么算。再区分是漏记了到场人数，还是新渠道带来了更多低意向报名。追问可能是“两个渠道的到场率都提高了，总体还会下降吗？”

**优先准备 · 怎么判断一条提醒真的有效？**

先学会选取可比较的人群，再设计对照。追问可能是“主动订阅提醒的人本来就更愿意参加，怎么排除这个影响？”

**延伸准备 · 商家说现场很热闹，为什么不愿再办？**

沿着到场、消费和复购去找证据，分清平台和商家的目标。没有交易数据时，说明需要再向谁核实什么。

</details>

[查面经](knowledge/workspace-example/skills/interview-research/SKILL.md) · [补专业知识](knowledge/workspace-example/skills/interview-knowledge/SKILL.md) · [讲项目](knowledge/workspace-example/skills/interview-cases/SKILL.md) · [模拟追问](knowledge/workspace-example/skills/interview-practice/SKILL.md) · [面后复盘](knowledge/workspace-example/skills/interview-review/SKILL.md)

## 遇到陌生概念，怎么讲清楚？

备考时碰到一个完全不懂的点，可以单独花 **10–20 分钟**。先用一个例子弄懂原理，合上答案用自己的话讲一遍，再换个条件试试。

> 我第一次听说辛普森悖论。请用活动到场率举例，带我算一次。然后让我用一分钟解释给面试官听，最后换一道题检查我是否真的懂了。

[看完整示范 · 两个渠道都变好了，为什么总体反而变差？](knowledge/articles/interview-practice.md)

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
  <a href="knowledge/README.md">知识库</a> ·
  <a href="knowledge/guides/usage-guide.md">提示词</a> ·
  <a href="knowledge/guides/data-flow.md">交接</a> ·
  <a href="AGENTS.md">指令</a> ·
  <a href="LICENSE">MIT</a>
</p>
