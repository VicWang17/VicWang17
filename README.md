<img src="./assets/handheld/vic.png" width="100%" alt="Vic Wang · Backend / AI Agents · LV. 04">

<p align="center">
  <strong>Vic Wang · 闪电杰尼</strong>　/　香港理工大学 · 计算机科学　/　<a href="#projects">项目</a> · <a href="mailto:vicwang7@foxmail.com">联系我</a>
</p>

<p align="center">
  <a href="#rednote"><img src="./assets/handheld/rednote.svg" width="49%" alt="小红书 · Agent 应用开发"></a>
  <a href="#bilibili"><img src="./assets/handheld/bilibili.svg" width="49%" alt="哔哩哔哩 · AI 语音与全栈开发"></a>
</p>

<a name="rednote"></a>

## 小红书 · Agent 应用开发

**研发实习生**　<code>2026&nbsp;–&nbsp;至今</code>

负责企业级 Agent 应用的**文档审阅、知识问答与自动化内容生成**，开发从模型调用、工具执行到人工确认与结果交付的完整工作流。

- **文档审阅**　适配不同模型的工具调用参数，打通初审、复核、人工采纳和修订版导出。用户可以逐条决定保留哪些修改，最终拿到可继续编辑的文档。
- **知识检索**　基于 PostgreSQL 和 pgvector 实现按账号隔离的知识库混合检索，在数据库端计算向量相似度，减少向应用层传输完整向量。验证候选召回与重排，区分个人与企业模板权限。
- **自动化内容生成**　串联多来源采集、候选筛选、精读、合并与发布。用户可以回查入选和排除的条目，追溯原始来源，也能跨日期合并报告。
- **工具执行**　按任务分配隔离沙箱，首次调用时再创建，输入未变化时复用。处理任务取消与工具返回之间的竞争，拦截取消后迟到的写回结果。
- **长任务恢复**　持久化 LangGraph 执行进度与子任务消息，补齐知识库构建任务的重启调度。通过强制中断测试，验证不同账号下未完成的构建任务能在重启后继续执行。
- **多实例并发**　用任务租约和条件写入协调多个实例，阻止过期任务覆盖新结果。将耗时采集移到独立线程池，解决后台任务阻塞在线请求的问题。

<a name="bilibili"></a>

## 哔哩哔哩 · AI 语音组

**全栈开发实习生**　<code>2026.04&nbsp;–&nbsp;2026.08</code>

面向纪录片出海与引进业务，**独立负责 AI 翻译与配音工具的前后端迭代、测试、上线和运维**。系统日均处理 **1,000+ 个生成任务**，覆盖字幕处理、多语种配音、多轨编辑和成片素材交付。

- **语音任务调度**　统一语音识别与合成任务的轮询调度，用 Redis ZSet 管理下次查询时间，用 Hash 保存任务状态。补齐轮询退避、超时清理、上游熔断和进程内队列降级。
- **长音频编辑**　针对长片多轨波形渲染卡顿，先提取波峰，再按显示精度二次降采样，用 Canvas 绘制。结合缓存与音频资源释放，降低反复剪辑、试听时的内存压力。
- **编辑器状态**　用 Zustand 拆分编辑状态，以增量快照支持撤销、重做和自动保存。后端区分字段修改与结构变更，减少重复提交，修复恢复后音轨偏移和候选配音丢失。
- **多语种交付**　接入日语、西语、阿语等配音引擎，统一单句与批量生成参数。重构批量配音流程，支持候选试听、选择与替换，导出双语字幕时保留样式、图层和时间信息。
- **生产排障**　用任务 ID 串联 API、调度器和上游日志，增加慢任务与临近超时告警，将线上任务异常的定位时间缩短到**分钟级**。

## 早期实习

### <img align="left" width="58" src="./assets/handheld/slot-2.svg" alt="存档 02"> 玄峰科技 · Python 实习生　<code>2025.05&nbsp;–&nbsp;2025.08</code>

为编程 Agent 开发代码检索和长任务记忆。组合 Tree-sitter 符号提取、向量与路径检索、HyDE 和重排序，代码检索**召回率达到 70% 以上**。持久化任务清单和进度，支持中断后续跑。

### <img align="left" width="58" src="./assets/handheld/slot-1.svg" alt="存档 01"> 北冥星眸 · AI 实习生　<code>2023.06&nbsp;–&nbsp;2023.08</code>

基于 GPT 相关论文设计提示词，落地 3 个 AI 功能模块。使用 Flask 开发 **50+ 个 REST API**，测试环境下响应时间控制在 200 ms 以内。

<a name="projects"></a>

## 个人项目

### [OneTake · 一条过](https://github.com/VicWang17/OneTake)　AI 视频创作工作台

用 LangGraph 把选题、大纲、脚本、分镜、配音和剪辑串成可暂停的创作流程。用户可以在关键节点确认或修改内容，单独重做不满意的分镜。底层实现模型调度、熔断和断点续跑。

### [Lightning Super League](https://github.com/VicWang17/Lightning-Super-League)　在线足球经理

为 **32 个联赛、256 支 AI 球队**构建赛季模拟。Python 后端按虚拟时间推进赛程，在开球前冻结阵容、战术和随机种子。独立 Go 引擎推演控球、体能与比赛事件，赛果再影响积分、伤病和俱乐部经营。

### [MoonNotes · 月笺](https://github.com/VicWang17/moon-notes)　macOS 本地笔记

把 Markdown、待办和技术复盘放在同一个桌面应用里。从编程对话与 Git 变更中提取当天的工作，整理成可以继续编辑的笔记。文件保存在本地，离线也能打开。

<details>
<summary>查看月笺的真实界面 · 演示数据</summary>

<a href="https://github.com/VicWang17/moon-notes"><img src="./assets/projects/moon-notes.png" width="100%" alt="月笺深色界面，左侧为笔记目录，中间是日报，右侧是待办"></a>

</details>

<img src="./assets/handheld/continue.svg" width="100%" alt="To be continued…">
