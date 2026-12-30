![Edenzty · AI 产品作品集](./cover.svg)

我在找 **AI 产品经理实习**。验收 AI 助手时，我最关心的是，**用户照着回答做，能把事办成吗？**

### [InsightAgent](https://github.com/Edenzty/InsightAgent) · 技术手册问答与查证

技术支持排查 `HTTP 403`，却只选了网络连接手册。找不到依据时，页面保留原问题，提供「改查全部可见手册」按钮。用户确认后，系统按当前权限重查，点击引文即可核对手册版本和原文。

[查看操作截图](https://github.com/Edenzty/InsightAgent#选错手册时用户如何找到依据)　·　[两部门三账号演练](https://github.com/Edenzty/InsightAgent/blob/main/docs/TEAM_ACCESS.md)　·　[FastAPI 与 LangGraph 实现](https://github.com/Edenzty/InsightAgent/blob/main/docs/PROJECT_MAP.md)

<details>
<summary><strong>200 题对照</strong>　为什么检索到了正确段落，仍有 40 题找不到引文？</summary>

在 CMRC 2018 开发集抽取的 200 题中，标注段落全部进入 BM25 前三名，但有 40 题的模型引文无法在指定段落里找到。我改了分工，让模型给出答案并选择来源。答案在来源中能唯一定位时，程序才截取引文。

两版都用本地 Qwen3.5 4B 和同一批检索结果。**答案精确匹配、引文通过校验且命中标注段**的题数从 **67/200** 变为 **92/200**。逐题看，45 题新增通过，20 题从通过变成未通过。两版的提示词也有变化，不能把差异全部归给引文处理。

[评测方法](https://github.com/Edenzty/InsightAgent/blob/main/docs/PUBLIC_RETRIEVAL.md#本地问答对照) · [逐题记录](https://github.com/Edenzty/InsightAgent/blob/main/docs/public-evaluation/cases.csv)

</details>

### [会议室预约助手](https://github.com/Edenzty/MeetingRoomAssistant) · 需求取舍与答复验收

还有 **29 分钟**开会，助手一边说“至少提前 30 分钟”，一边建议自助取消。我把时限交给规则判断，再检查回复正文。本人预约正好剩 30 分钟可自助取消，剩 29 分钟则引导联系服务台。

[从 10 条模拟反馈到 6 张需求卡](https://github.com/Edenzty/MeetingRoomAssistant/blob/main/docs/PRODUCT_REVIEW.md)　·　[29 分钟错例](https://github.com/Edenzty/MeetingRoomAssistant/blob/main/docs/REPLAY.md#b02-为什么要加时限规则)　·　[14 道自编题复判](https://github.com/Edenzty/MeetingRoomAssistant/blob/main/docs/REPLAY.md#14-道题逐题复判)

<details>
<summary><strong>验收复盘</strong>　为什么基础版有一道题从通过改判为失败？</summary>

用户说一小时后开会，助手却答“已不足 30 分钟”。旧评分器看到了正确的规则编号和“预约系统”“取消”等关键词，漏掉了相反的建议。补上正文检查后，基础版从 10 题通过改为 9 题通过。

用同一标准复核两版各 14 份存档答复，基础版通过 **9/14**，规则版通过 **14/14**。这次复核没有重新调用模型，助手只给操作指引。[查看原答复与改判理由](https://github.com/Edenzty/MeetingRoomAssistant/blob/main/docs/REPLAY.md#c03-为什么算错)

</details>

### [Agent 记忆迁移](https://github.com/Edenzty/AgentMemoryChecks) · 合作项目中的权限验证

接收人失去查看项目主题的权限后，还能查到截止日期吗？我用 **24 组本地合成用例**核对了迁移结果。在 8 组部分撤权的用例中，重建摘要并重开接收库后，仍能读到授权字段，读不到已撤权的字段。

[查看部分撤权案例](https://github.com/Edenzty/AgentMemoryChecks#一条记忆三种处理)　·　[逐组结果](https://github.com/Edenzty/AgentMemoryChecks/blob/main/evidence/cases.csv)　·　[个人分工与复核方法](https://github.com/Edenzty/AgentMemoryChecks/blob/main/docs/METHOD.md)

<details>
<summary><strong>权限验证</strong>　为什么测了 24 组，最终只导入 16 组？</summary>

8 组全部撤权，预期就是停止交付。8 组部分撤权，只用仍有权限的来源重建摘要。其余 8 组保留全部内容，其中 4 组直接交付，4 组因其他接收人的权限变化而重新封装。

我参与权限验证，补充了 Windows、macOS 和 Linux 的复现说明。本次回归在 Windows 上完成。公开仓库包含合成记录和[离线复核程序](https://github.com/Edenzty/AgentMemoryChecks/blob/main/verify.py)，团队原型保留在合作仓库。

</details>
