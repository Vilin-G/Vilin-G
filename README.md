# 方晓航 · Vilin-G

AI 应用开发，方向是检索、工具调用和 Agent 编排。

每个项目都自带评测集和分数迭代记录——**跑通不算数，分数才算**。

📍 求职方向：成都（随时到岗）　✉️ vilingarcia1016@gmail.com　📄 [在线简历](https://vilin-g.github.io/resume/)

---

## 项目

### [DataPilot](https://github.com/Vilin-G/datapilot) — 零售数据自然语言查询

106 万行零售数据，用中文提问直接出结论。模型只拿到两个受限工具：描述表结构、执行只读查询。

自建 10 道业务题做 5 轮评测，**7/10 → 10/10**。

过程中查出的问题比分数更值钱：

- **「取消单」被算成了正常销售** —— 修正为 `ABS(SUM(Quantity*Price)) WHERE Invoice LIKE 'C%'`
- **自动判分脚本把模型举的反例判成了正确** —— 最后改成人工复核
- **模型在正确答案旁边编了一个不存在的数字** —— 所以答案必须带 SQL 和原始结果

失败样本和每轮分数都留在仓库里。

`Python` `SQLite` `LangChain Tool` `FastAPI` `Vue 3`

---

### [LLM Compass](https://github.com/Vilin-G/LLM_COMPASS) — 文档知识库问答

把 Markdown 笔记变成可提问、可溯源的知识库。向量检索与 BM25 稀疏召回经 RRF 融合，回答带来源引用，证据不足时按阈值拒答，闲聊经意图路由拦截。

自建 30 题分层评测，**命中@4 从 25/30 提升到 27/30**，关键词类 14/14 全中。

已容器化部署：`Dockerfile` + `compose.yaml`，向量库挂卷持久化，缺 API Key 时拒绝启动。

`LangGraph` `Chroma` `BM25` `RRF` `FastAPI` `Docker`

---

### [DeepResearch](https://github.com/Vilin-G/deepresearch) — 多智能体研究系统（参与研发）

负责工作流编排、任务队列、流式交互三个模块：

- LangGraph 子图拆分（规划 / 检索 / 写作），各自循环与退出条件
- `Send` 扇出 6 路并行检索，reducer 合并结果
- Redis Streams 消费组（`XREADGROUP` / `XACK`），未确认消息留存
- SSE 推送 token 与图执行事件，事件流保留 86400 秒，`Last-Event-ID` 支持断线重连回放

`LangGraph` `Redis Streams` `SSE` `FastAPI`

---

## 技术栈

`Python`　`LangGraph`　`RAG`　`BM25`　`RRF`　`Function Calling`　`MCP`　`FastAPI`　`Redis Streams`　`SSE`　`Chroma`　`Docker`　`Vue 3`　`SQL`

## 关于

攀枝花学院 电子信息工程 2025 届，专业排名 3/94。

做过通信网络优化和电气设备调试，2026 年下半年起全职做 AI 应用。那两段现场工作留下的习惯是：**先缩小问题范围，再动手**。
