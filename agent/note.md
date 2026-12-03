- 流程
    - 1. 概念
    - 2. 练习
    - 3. 前沿

# agent
- 概念
    - Agent（智能体）是能感知环境、自主决策、采取行动以达成目标的实体
    - 定义：能自主规划、调用工具、执行多步任务并观察反馈的智能体，核心是「大模型 + 工具 + 循环」
        - 1. 自主规划：llm拆解任务、制定步骤并决策下一步，而非固定流程

- 任务分解：把复杂目标拆成可执行的子任务，按依赖排序逐步解决
- 思维链（CoT）：让LLM分步推理、显式写出中间过程，提升复杂问题正确率
    - 在提示词中添加一些推理逻辑（或范例），引导llm按流程分步思考，最终得到更准确的答案
    - 思维树（ToT）

- 范式
    - ReAct：让LLM交替进行推理（Thought）和行动（Action），观察结果再推理，循环直到完成
    - Plan-and-Execute
    - Reflection
    - 多智能体协作

- 工具调用
    - Agent 不直接生成最终答案，而是让 LLM 输出结构化调用指令（函数名+参数），由程序执行工具并回传结果
    - 具体实现：
        - Function Calling（OpenAI 等提供的机制）

- 经典架构
    - Single Agent
        - user--->Agent---> llm--->答案
        - 简单问答、信息查询、轻量级任务
    - ReAct
        - 单一llm循环执行“思考-执行-观察”
    - Plan-and-Execute
        - 先计划在执行，必要时重新思考
    - Reflexion 
        - 执行后自我反思、并将失败原因存入记忆，用于重试改进
    - Multi-agent
    - router + skill
    - blackboard
    - graph/workflow
    - ReWOO：规划阶段一次性想好所有工具调用，执行时不再调用大模型推理
    - CodeAct：将行动统一为生成并执行代码，而非逐个调用工具
    - LATS（Language Agent Tree Search）是把蒙特卡洛树搜索（MCTS）引入语言模型智能体的框架
- router
- user 
    ---> Router ---> Agent A/B/C
    ---> Tools ---> MCP/RAG/Memory
    ---> workflow ---> ERP/CRM/MES/数据库

- 如何判断某个环节是不是适合agent
    - 1. 可描述：能写成 SOP，不靠老师傅直觉
    - 2. 可验证：结果能自动判对错（对账、编译、格式校验）
    - 3. 可容错：错了能回滚或有人兜底
    - 4. 工具可达：需要的信息和操作有 API/系统接口
    - 5. 够高频：收益盖过 token 成本与延迟
## 多智能体（MAS）
- 

## dsh-superagent 源码学习（DeepSeek Harness Bundle）
- 本地路径：`开源项目/dsh-superagent`（zip 拉取；非完整 git 历史）
- 仓库：https://github.com/deepseek-ai/dsh-superagent-prototype
- 定位：面向「一个 GitHub 仓库」的主动编码 Agent；研究原型，非官方产品
- 一句话：听 GitHub（可选飞书）→ Policy 评估是否开工 → 开 Ticket → 独立 Worker Session 干活 → 原对话回复（常是 PR）

### 第0课：哲学（注意力经济学）
- 核心原则：占用尽可能少的人注意力，给出尽可能多的价值
- Agent 侧：
    - 只在被点名/白名单请求，或团队写明的规则允许时行动
    - 只在「人必须决策」或「结果可用」时说话；干活时闭嘴
    - 一次只问一个具体问题；按影响停下（可评审结果 vs 需设计决策）
- 设计侧：少概念、少配置；面板只展示待人工项
- 对照你已有笔记：这是对 Multi-agent / Router 的「运营约束」，不是新推理范式

### 第1课：领域模型（必背 12 词）
- Source：事件流（GitHub / Feishu 一种实现 + 一份配置）
- Trigger：一条不可变事件（审计与幂等单位）
- Thread：按时间排的 Trigger 序列；其上 Eval 串行
- Eval：对一批 Trigger 做判断 → Decision（accept / stop / ignore / unavailable）
    - Gate（准入，确定性）+ Assessment（研判，模型）
- Policy：谁可发起、接受模式、规则版本；变了要作废进行中的 Eval
- Mandate：接单授权快照（不可变：强度/范围/策略版本/匹配规则）
- Ticket：已授权工作单元（open ↔ ended；人消息可 resume）
- Assignment：Ticket ↔ 某次 Executor 实例的绑定
- Subscription：Ticket 订阅 Thread；后续消息扇出为上下文，不再走 Eval
- Channel：Thread 的写侧（评论/回复/PR）
- Executor：域外执行端口（DSH Worker Session + 每 Ticket 目录）
- Main Session（orchestrator）vs Executor Session（worker）：路由研判 vs 真干活

### 主流程（对照经典 Agent 范式）
```
Source → Trigger → Thread
              ├─ Subscription fan-out → 已有 Ticket（上下文/续聊）
              └─ Eval(Gate→Assessment) → accept+Mandate → Ticket → Assignment → Executor
                                                              └─ Channel 回 Source
```
- 相对 ReAct：ReAct 是单会话 Thought-Act-Observe；dsh 把「是否该做」和「怎么做」拆成 Router/Worker 两层 Session
- 相对 Plan-and-Execute：Mandate+Ticket 更像「授权边界下的执行」，计划在 Worker 内，接单在 Orchestrator
- 相对 Multi-agent：明确隔离——每 Ticket 独立目录与 Session，避免共享上下文互相污染

### 代码地图（下一课按此读）
- `src/app/runtime.ts`：组装根；启停、锁、Store
- `src/core/engine.ts`：域规则唯一写入口（Trigger/Thread/Decision/Ticket/Assignment）
- `src/core/model.ts` / `stage.ts`：类型与阶段
- `src/executor/`：DshExecutor，Worker 派工
- `src/sources/`：GitHub / Feishu Source 插件
- `docs/000`→`008`：官方阅读顺序（已读 000/001/007 开头）

### 学习节奏
- 已完成：拉源码 + 哲学 + 领域模型
- 下一课：002 Authorization（observe/auto、explicit vs inferred）+ 对照 `src/core` Intake/Evals
- 再下一课：003 Execution + Executor 代码；自己画一张「一条 @mention 如何变成 PR」时序图

## 
- 实现可衡量结果与有价值应用
- 明确能力边界、场景路径和商业回报
- 一站式智能体方案
