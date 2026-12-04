![Cheer · 袁鑫，茶园梯田与落日](./assets/cheer-cover.svg)

# 你好，我是袁鑫。

我在 TUTE 读本科，做 AI Agent 和后端开发，也喜欢摄影和剪片。喝茶时会琢磨水温和出汤时间，剪片时想让电脑帮忙挑镜头。这两件小事，后来都成了这里的项目。

[给我写邮件](mailto:xiny_6502@outlook.com) · [浏览全部仓库](https://github.com/Cheer-Beep?tab=repositories)

## 作品选集

### [茶语 TeaWhisper](https://github.com/Cheer-Beep/Tea_rag_agent)

一个可以在茶桌边用的 AI 助手。选茶、冲泡、记下这一杯的口感，都可以和它聊。

<details>
<summary>手边只有玻璃杯，龙井该怎么泡？</summary>

茶语会根据茶名和器具查茶知识库，把建议写成能直接照做的三个参数：水温、投茶量、出汤时间。喝完再告诉它茶汤的香气和滋味，它还能帮你整理成品鉴笔记。

用到的工具有 LangGraph、FastAPI 和 ChromaDB。

</details>

### [RAG MCP Server](https://github.com/Cheer-Beep/rag_mcp_server)

把自己的文档接入支持 MCP 的 AI 工具。每个检索结果都带上原文出处，方便边读边核对。

<details>
<summary>搜“蜜兰香”时，怎么让原文里的这个词排到前面？</summary>

服务同时跑两路检索。BM25 找到确实写着“蜜兰香”的段落，向量检索补上措辞不同但意思接近的内容，再把两份排名合并。最后由 CrossEncoder 逐段对照问题，给候选结果重新排序。

</details>

### [视频素材切分与打标](https://github.com/Cheer-Beep/WorkFlow_mvp)

把长视频整理成带描述和标签的独立镜头，给后续挑片和剪辑做准备。

<details>
<summary>为什么视频不能只按画面转场来切？</summary>

画面可能在一句口播中间切走。这个原型把语音断句和场景检测得到的时间点放在一起决定切点，再用 FFmpeg 切出片段。遇到没有人声的素材，就只看画面。最后由 Qwen-VL 给清晰的镜头打标签。

</details>

## 工作台之外

相机、剪映和茶具是我的另一套工具。也喜欢打乒乓球、游泳、听歌、看漫威，偶尔下厨。欢迎来信聊 Agent、交换片单，或推荐一款茶。
