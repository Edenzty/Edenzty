<picture>
  <source media="(max-width: 640px)" srcset="https://raw.githubusercontent.com/Edenzty/Edenzty/main/assets/mobile.svg">
  <img width="1080" src="./cover.svg" alt="tangyun zhu · Edenzty · 北京交通大学通信工程硕士在读 · 2028 届 · 宝可梦爱好者">
</picture>

![查手册时，怎样才能少翻几页？任务中断了，能从上一步继续吗？权限变了，Agent 该忘掉什么？](./assets/typing.svg)

## 兴趣与研究

- **AI 产品与应用开发**　我喜欢做能省掉几步操作的小工具。比如查技术手册时，点一下回答里的引文，就能看到原文对应的那一行。
- **嵌入式与通信**　我想试试在开发板上跑一个小型助手，看看断网时，哪些任务还能靠设备自己完成。
- **研究方向**　我关注 Agent 记忆与访问控制。一个人调岗后失去了部分文档的访问权，助手以前记下的摘要里，哪些内容还能告诉他？

[![Python](./assets/python.svg)](https://github.com/Edenzty/InsightAgent/blob/main/docs/PROJECT_MAP.md) [![FastAPI](./assets/fastapi.svg)](https://github.com/Edenzty/InsightAgent/blob/main/docs/PROJECT_MAP.md) [![LangGraph](./assets/langgraph.svg)](https://github.com/Edenzty/InsightAgent/blob/main/docs/PROJECT_MAP.md#任务中断后如何继续) [![SQLite](./assets/sqlite.svg)](https://github.com/Edenzty/InsightAgent/blob/main/docs/PROJECT_MAP.md#任务中断后如何继续) [![Promptfoo](./assets/promptfoo.svg)](https://github.com/Edenzty/MeetingRoomAssistant/blob/main/docs/REPLAY.md) [![RICE](./assets/rice.svg)](https://github.com/Edenzty/MeetingRoomAssistant/blob/main/docs/PRODUCT_REVIEW.md)

<details>
<summary>更多关于我</summary>

- **教育经历**　北京交通大学通信工程专业硕士在读，预计 2028 年 6 月毕业。本科就读于九江学院电子信息工程专业，2026 年 6 月毕业。
- **产品实践**　把业务规则拆成操作流程和验收用例，用 RICE 排需求优先级，用 Promptfoo 复核答复，从采纳看板回查原始问题。
- **技术实践**　在开源项目基础上，借助 Codex 搭建原型。用 FastAPI 提供问答接口，Deep Agents 调用检索工具，LangGraph 将任务进度保存在 SQLite。对比过 BM25 关键词检索、BGE 向量检索和 RRF 排名融合。
- **研究实践**　参与了 [Agent 记忆迁移的权限验证](https://github.com/Edenzty/AgentMemoryChecks/blob/main/docs/METHOD.md)，也按论文给出的实验条件复现过车联网安全研究。
- **语言与工具**　通过大学英语六级和计算机二级，具备 Python 与 SQL 基础，使用 Git 管理版本。
- **实习意向**　对 AI 产品设计和应用开发都感兴趣。优先考虑北京、上海、苏州、杭州、深圳、广州，其他城市也可以。

</details>

## 项目实践

[![CMRC 2018 本地问答，答案与出处均匹配的题数从 67/200 变为 92/200](./assets/qa.svg)](https://github.com/Edenzty/InsightAgent/blob/main/docs/PUBLIC_RETRIEVAL.md#本地问答对照) [![会议室预约助手，两版存档答复按同一标准复判，分别通过 9/14 和 14/14](./assets/room.svg)](https://github.com/Edenzty/MeetingRoomAssistant/blob/main/docs/REPLAY.md) [![记忆权限验证，24 组合成用例中 8 组未导入，8 组重建，8 组完整保留](./assets/memory.svg)](https://github.com/Edenzty/AgentMemoryChecks/blob/main/evidence/cases.csv)

### [InsightAgent](https://github.com/Edenzty/InsightAgent) · 技术手册问答与查证

排查 `HTTP 403` 时，技术支持人员只选了网络连接手册。找不到依据时，页面保留原问题，等用户点击「改查全部可见手册」后，按当前权限重查。点开引文就能核对手册版本和原文第 7 行。

问答任务中断后，怎么接着查？我用 LangGraph 把进度保存在 SQLite 里，恢复时沿用原来的手册版本。[恢复机制](https://github.com/Edenzty/InsightAgent/blob/main/docs/PROJECT_MAP.md#任务中断后如何继续) · [进程中断测试](https://github.com/Edenzty/InsightAgent/blob/main/tests/test_recovery.py#L74-L87)

[操作截图](https://github.com/Edenzty/InsightAgent#选错手册时用户如何找到依据)　·　[两部门三账号演练](https://github.com/Edenzty/InsightAgent/blob/main/docs/TEAM_ACCESS.md)　·　[技术实现](https://github.com/Edenzty/InsightAgent/blob/main/docs/PROJECT_MAP.md)　·　[采纳看板](https://github.com/Edenzty/InsightAgent#回答有没有被采用)

<details>
<summary>查看两步查证过程</summary>

**第一步**　保留原问题，改查当前账号有权阅读的手册。

<img src="https://raw.githubusercontent.com/Edenzty/InsightAgent/main/docs/images/retry.png" alt="查不到依据时可改查全部可见手册" width="565">

**第二步**　打开引文，核对《HTTP 接口排查手册》r1 第 7 行。

<img src="https://raw.githubusercontent.com/Edenzty/InsightAgent/main/docs/images/local-source.png" alt="原文高亮显示第 7 行的权限排查说明" width="565">

</details>

<details>
<summary><strong>200 题对照</strong>　为什么检索到了正确段落，仍有 40 题找不到引文？</summary>

在 CMRC 2018 开发集抽取的 200 题中，标注段落全部进入 BM25 前三名，但有 40 题的模型引文无法在指定段落里找到。我让模型给出答案并选择来源，再由程序定位原文。答案在来源中能唯一定位时，程序才截取引文。

两版都用本地 Qwen3.5 4B 和同一批检索结果。**答案精确匹配、引文通过校验且命中标注段**的题数从 **67/200** 变为 **92/200**。逐题看，45 题新增通过，20 题从通过变成未通过。两版的提示词也有变化，不能把差异全部归给引文处理。

[评测方法](https://github.com/Edenzty/InsightAgent/blob/main/docs/PUBLIC_RETRIEVAL.md#本地问答对照) · [逐题记录](https://github.com/Edenzty/InsightAgent/blob/main/docs/public-evaluation/cases.csv)

</details>

### [会议室预约助手](https://github.com/Edenzty/MeetingRoomAssistant) · 需求排序与答复验收

还剩 29 分钟开会，模型能说出“至少提前 30 分钟”的规则，却建议员工自己取消。我把时限交给规则判断，再核对回复正文。正好 30 分钟可自助取消本人的预约，剩 29 分钟则联系服务台。

[10 条模拟反馈与 6 张需求卡](https://github.com/Edenzty/MeetingRoomAssistant/blob/main/docs/PRODUCT_REVIEW.md)　·　[29 分钟错例](https://github.com/Edenzty/MeetingRoomAssistant/blob/main/docs/REPLAY.md#b02-为什么要加时限规则)　·　[14 道自编题复判](https://github.com/Edenzty/MeetingRoomAssistant/blob/main/docs/REPLAY.md#14-道题逐题复判)

<details>
<summary>查看一条未通过验收的答复</summary>

这条合成反例选了「转服务台」，正文却仍建议自助取消。验收时需要同时检查动作和正文。

<img src="https://raw.githubusercontent.com/Edenzty/MeetingRoomAssistant/main/docs/images/cancel-review.png" alt="还剩 29 分钟的取消建议未通过本地验收" width="620">

</details>

<details>
<summary><strong>验收复盘</strong>　为什么基础版有一道题从通过改判为失败？</summary>

用户说一小时后开会，助手却答“已不足 30 分钟”。旧评分器看到了正确的规则编号和“预约系统”“取消”等关键词，漏掉了相反的建议。补上正文检查后，基础版从 10 题通过改为 9 题通过。

用同一标准复核两版各 14 份存档答复，基础版通过 **9/14**，规则版通过 **14/14**。这次复核没有重新调用模型，助手只给操作指引。[查看原答复与改判理由](https://github.com/Edenzty/MeetingRoomAssistant/blob/main/docs/REPLAY.md#c03-为什么算错)

</details>

### [Agent 记忆迁移](https://github.com/Edenzty/AgentMemoryChecks) · 合作项目中的权限验证

一条摘要里同时有项目主题、截止日期和进度。接收人失去查看主题的权限后，还能查到截止日期吗？我参与验证了 24 组本地合成用例。在 8 组部分撤权用例中，重建摘要、重新打开接收库后，授权字段仍可读取，已撤权字段均未出现。

[部分撤权案例](https://github.com/Edenzty/AgentMemoryChecks#一条记忆三种处理)　·　[24 组记录](https://github.com/Edenzty/AgentMemoryChecks/blob/main/evidence/cases.csv)　·　[个人分工与复核方法](https://github.com/Edenzty/AgentMemoryChecks/blob/main/docs/METHOD.md)

<details>
<summary><strong>权限验证</strong>　为什么测了 24 组，最终只导入 16 组？</summary>

8 组全部撤权，预期就是停止交付。8 组部分撤权，只用仍有权限的来源重建摘要。其余 8 组保留全部内容，其中 4 组直接交付，4 组因其他接收人的权限变化而重新封装。

我参与权限验证，补充了 Windows、macOS 和 Linux 的复现说明。本次回归在 Windows 上完成。公开仓库包含合成记录和[离线复核程序](https://github.com/Edenzty/AgentMemoryChecks/blob/main/verify.py)，团队原型保留在合作仓库。

</details>
