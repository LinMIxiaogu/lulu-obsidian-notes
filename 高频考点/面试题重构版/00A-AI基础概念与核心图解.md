---
title: AI 基础概念词典与核心图解
tags: [AI面试, 基础概念, 概念词典, 核心图解, 重构版]
---

# AI 基础概念词典与核心图解

> [!abstract] 文档定位
> 这是一份集中维护的 **AI 基础概念词典**，只负责解释术语的定义、组成、基本流程和概念层级，不承担具体面试题、项目选型或故障场景追问。其他笔记第一次出现术语时，应链接到这里；深入的“为什么、怎么选、生产中怎么做”留在对应专题。

## 概念导航

| 领域 | 基础概念 |
|---|---|
| 模型基础 | [[#AI、机器学习、深度学习、生成式 AI 与 LLM\|AI / ML / DL / GenAI / LLM]]、[[#Transformer\|Transformer]]、[[#Attention、Self-Attention 与 QKV\|Attention / QKV]]、[[#Token、Tokenizer、Embedding 与 Context\|Token / Embedding / Context]]、[[#Encoder、Decoder 与三类 Transformer 架构\|Encoder / Decoder]] |
| 提示与推理 | [[#Prompt 与消息角色\|Prompt / System / User / Assistant]]、[[#Logits、Softmax、Temperature 与 Top-p\|Logits / Softmax / Temperature / Top-p]] |
| Agent | [[#Agent\|Agent]]、[[#Agent 完整运行流程\|运行流程]]、[[#Workflow、Agent 与 Agentic Workflow\|Workflow / Agentic Workflow]]、[[#Planner、Router、ReAct 与 Observation\|Planner / Router / ReAct]]、[[#Context、State、Memory、Checkpoint 与 Trace\|State / Memory / Checkpoint / Trace]] |
| 工具与协议 | [[#API 与 RPC\|API / RPC]]、[[#Tool 与 Function Calling\|Tool / Function Calling]]、[[#MCP\|MCP]]、[[#Skill 与渐进式披露\|Skill]]、[[#A2A\|A2A]]、[[#Harness 与 Agent Runtime\|Harness]] |
| RAG | [[#RAG、Chunk、Embedding Model、Vector Database 与 Reranker\|RAG / Chunk / Vector Database / Reranker]] |
| 通信与可靠性 | [[#SSE 与 WebSocket\|SSE / WebSocket]]、[[#超时、重试、限流、熔断与降级\|超时 / 重试 / 熔断 / 降级]] |
| 训练与对齐 | [[#预训练、SFT、PEFT、RLHF 与 RAG\|预训练 / SFT / PEFT / RLHF]]、[[#LoRA\|LoRA]]、[[#SFT 完整训练链路\|SFT 训练链路]] |

## 一、大模型基础概念

---

### AI、机器学习、深度学习、生成式 AI 与 LLM

> [!abstract] 核心定义
> 这组概念描述了从“人工智能”到“大语言模型”的范围关系：AI 是总称，机器学习与深度学习是实现路径，生成式 AI 按能力分类，LLM 则聚焦语言生成。

- **AI（人工智能）**：让机器完成通常需要人类智能的任务，是最上层概念。
- **机器学习（ML）**：AI 的一种实现方式，让系统从数据中学习规律，而不是完全依赖人工规则。
- **深度学习（DL）**：机器学习的一个分支，主要使用多层神经网络学习复杂表示。
- **生成式 AI（GenAI）**：能够生成文本、图片、音频或代码等新内容的 AI 系统。
- **大语言模型（LLM）**：以大规模文本训练为主、通过预测 Token 建模语言的生成式 AI 模型。

关系可以记成：`AI ⊃ 机器学习 ⊃ 深度学习`；生成式 AI 是按能力划分的类别，LLM 是其中以语言为核心的一类模型。LLM 是 Agent 的推理组件，但 LLM 本身不等于 Agent。

---

### Transformer

> [!abstract] 核心定义
> **Transformer 是一种以 Attention 为核心的神经网络架构。** 它不依赖 RNN 按时间步串行传递隐藏状态，而是让序列中的 token 直接计算彼此关系，因此更适合并行训练和长距离依赖建模。

一个典型 Transformer Block 包含：

1. Multi-Head Attention（多头注意力）：聚合序列中相关 token 的信息。
2. Feed-Forward Network（前馈神经网络）：对每个位置的表示做非线性变换。
3. Residual Connection（残差连接）：保留原信息并帮助深层网络训练。
4. Layer Normalization（层归一化）：稳定数值分布和训练过程。

![[assets/外部资料原图/大模型本质与自注意力-小红书.webp|760]]

---

### Attention、Self-Attention 与 QKV

> [!abstract] 核心定义
> **Attention** 根据 Query 与 Key 的匹配程度，对 Value 做加权汇总，使模型能够聚焦当前任务最相关的信息。

- **Query（Q）**：当前位置想找什么信息。
- **Key（K）**：每个位置提供什么匹配线索。
- **Value（V）**：匹配后真正取回的内容表示。
- **Self-Attention**：Q、K、V 来自同一个序列。
- **Cross-Attention**：Q 来自一个序列，K、V 来自另一个序列。
- **Multi-Head Attention**：并行学习多组不同的关系模式，再合并结果。

核心计算可简化为：

```text
Attention(Q, K, V) = softmax(QKᵀ / √dₖ) V
```

---

### Token、Tokenizer、Embedding 与 Context

> [!abstract] 核心定义
> 文本先经 Tokenizer 切成 Token，再映射为 Embedding 向量供模型计算；本轮模型实际可见的全部信息称为 Context，其容量上限是 Context Window。

- **Tokenizer**：负责把原始文本切成 token，并在 token 与 token id 之间转换。
- **Token**：模型真正处理的离散文本单位，不等于字符，也不一定等于单词。
- **Embedding**：把离散的 token id 映射成连续向量，使模型可以用向量运算表达语义和关系。
- **Context**：本轮推理时模型能够看到的全部输入，包括系统指令、用户问题、历史消息、检索结果和工具结果。
- **Context Window**：一次推理可处理的最大 token 范围。窗口更大不等于模型一定能有效利用所有信息。

```mermaid
flowchart LR
    A["原始文本"] --> B["Tokenizer"]
    B --> C["Token IDs"]
    C --> D["Embedding 向量"]
    D --> E["Transformer Blocks"]
    E --> F["下一个 Token 概率"]
    F --> G["采样 / 解码"]
    G --> H["输出文本"]
```

---

### Encoder、Decoder 与三类 Transformer 架构

> [!abstract] 核心定义
> **Encoder 侧重理解和表示输入，Decoder 侧重逐步生成输出。** 二者的不同组合形成 Encoder-only、Decoder-only 和 Encoder-Decoder 三类主流架构。

**Encoder 的职责是理解输入。** 它读取完整输入序列，生成包含上下文语义的表示。因为整个输入已知，Encoder 的 Self-Attention 通常可以双向关注。

**Decoder 的职责是生成输出。** 它根据已经生成的 token 预测下一个 token。自回归生成时必须使用 Causal Mask，不能偷看未来 token。

| 架构 | 核心能力 | 典型训练目标 | 常见场景 |
|---|---|---|---|
| Encoder-only | 表示与理解 | Masked Language Modeling | 分类、检索、Embedding、序列标注 |
| Decoder-only | 自回归生成 | Next Token Prediction | 对话、代码、通用生成、Tool Calling |
| Encoder-Decoder | 输入理解后生成 | Seq2Seq | 翻译、摘要、结构化转换 |

![[assets/外部资料原图/Transformer三种架构-小红书.webp|760]]

> [!warning] 易错点
> Encoder/Decoder 是功能角色，不等于“把文本编码成数字/把数字还原成文本”的普通编解码器。Tokenizer 才负责文本与 token id 的转换。

**Decoder-only 为什么也能“理解”输入？** 因为它虽然只能看当前位置左侧的 token，但 system prompt、用户问题和已经生成的回答都位于左侧上下文中。每一层 Causal Self-Attention 都会基于这些已知 token 形成上下文表示，再预测下一个 token；“不能看未来”不等于“不能理解过去”。

```mermaid
flowchart LR
    A["System + User 文本"] --> B["Tokenizer"]
    B --> C["Token IDs"]
    C --> D["Token Embedding + Position"]
    D --> E["多层 Decoder Block<br/>Causal Self-Attention + FFN"]
    E --> F["最后位置 Hidden State"]
    F --> G["LM Head 得到 Logits"]
    G --> H["Softmax / Sampling"]
    H --> I["下一个 Token"]
    I --> J["追加到序列"]
    J --> E
```

> [!summary] 一句话记忆
> Encoder-only 擅长把整段输入编码成表示；Decoder-only 擅长在左侧上下文条件下持续生成；Encoder-Decoder 先编码输入，再让 Decoder 对编码结果做条件生成。

---

### Prompt 与消息角色

> [!abstract] 核心定义
> **Prompt 是提供给模型、用于约束或引导本轮生成的上下文。** 它不只是一句用户问题，还可能包含角色、目标、规则、示例、外部资料和输出格式。

常见消息角色：

- **System**：定义全局角色、规则、安全边界和行为约束。
- **User**：用户当前的请求、补充信息或反馈。
- **Assistant**：模型已经生成的回复，也构成后续多轮上下文。
- **Tool**：应用执行工具后返回给模型的结构化结果。

Prompt Engineering 主要优化一轮输入怎么写；Context Engineering 进一步管理哪些历史、状态、检索结果和工具结果应进入上下文，以及如何压缩、排序和隔离来源。

---

### Logits、Softmax、Temperature 与 Top-p

> [!abstract] 核心定义
> 模型先输出候选 Token 的 Logits，经 Softmax 转成概率，再由 Temperature、Top-k、Top-p 等解码参数控制候选范围与随机程度。

- **Logits**：模型对词表中每个候选 token 输出的未归一化分数。
- **Softmax**：把 logits 转成总和为 1 的概率分布。
- **Temperature**：调整概率分布的平滑程度；越低越集中和确定，越高越分散和随机。
- **Top-k**：只在概率最高的 k 个 token 中采样。
- **Top-p**：选择累计概率达到 p 的最小候选集合，再从中采样。
- **Greedy Decoding**：每一步直接选概率最大的 token。

这些参数控制的是生成策略，不会给模型增加新知识，也不能替代事实校验。

---

### 预训练、SFT、PEFT、RLHF 与 RAG

> [!abstract] 核心定义
> 预训练负责获得通用能力，SFT、PEFT 与 RLHF 负责进一步塑造任务行为或偏好；RAG 则在推理阶段补充外部知识，不修改模型参数。

- **预训练（Pre-training）**：在大规模通用语料上学习语言规律和世界知识，得到基础模型。
- **SFT（Supervised Fine-Tuning）**：使用“输入—期望输出”监督样本继续训练，让模型学会任务行为、回答风格和输出格式。
- **PEFT**：只训练少量新增或选定参数的参数高效微调方法族；LoRA 是其中一种。
- **RLHF**：利用人类偏好信号优化模型，使输出更符合人类期望和安全边界。
- **RAG**：推理时检索外部知识并放入上下文，解决私有知识、时效性和可追溯问题，不改变模型参数。

```mermaid
flowchart LR
    A["海量通用语料"] --> B["预训练"]
    B --> C["Base Model"]
    D["指令 / 任务样本"] --> E["SFT 或 PEFT"]
    C --> E
    E --> F["Instruction Model"]
    G["人类偏好数据"] --> H["RLHF / DPO"]
    F --> H
    H --> I["Aligned Model"]
    J["外部知识库"] --> K["RAG：推理时检索"]
    I --> K
    K --> L["有依据的业务回答"]
```

## 二、Agent 基础概念

---

### Agent

> [!abstract] 核心定义
> **Agent 是以模型为决策核心，围绕目标进行规划、调用工具、读取观察结果、维护状态并持续推进任务的执行系统。**

普通 LLM 调用通常是一次“输入 → 输出”；Agent 多了可循环的行动闭环：

```text
目标 → 判断/规划 → 行动 → 观察 → 更新状态 → 再判断
```

模型负责理解和决策，真正的权限、安全、执行、重试、幂等、状态持久化和终止条件必须由系统代码负责。

---

### Agent 完整运行流程

> [!abstract] 核心定义
> Agent 的本质是一个持续推进目标的行动闭环；生产级实现还需要风控、状态、恢复、校验与可观测性共同支撑。

![[assets/外部资料原图/AI-Agent运行全流程-小红书.webp|760]]

一个生产级 Agent 不是“LLM 加几个工具”。完整链路通常还包括入口风控、上下文组装、规划、工具路由、执行校验、任务状态、Checkpoint、失败恢复、输出校验和 Trace。

> [!warning] 面试时不要照图机械背诵
> 图中的 Skill、MCP 和工具是常见实现组合，不是 Agent 必须同时具备的固定三层架构。更通用的口述主线仍是：**目标 → 上下文 → 规划/决策 → 行动 → 观察 → 状态更新 → 继续或终止**。

---

### Workflow、Agent 与 Agentic Workflow

> [!abstract] 核心定义
> 三者的核心差异在于执行路径由代码预先确定，还是由模型根据现场信息动态决定；生产系统通常采用确定性主流程与局部 Agent 决策相结合的方式。

- **Workflow**：路径预先确定，节点和转移由代码定义，强调确定性。
- **Agent**：目标明确但路径不确定，模型可以根据观察动态决定下一步。
- **Agentic Workflow**：主流程由 Workflow/状态机控制，局部不确定节点交给 Agent，是生产系统最常见的组合。

![[assets/Workflow-Agent-Agentic-Workflow对比图.png|900]]

---

### Planner、Router、ReAct 与 Observation

> [!abstract] 核心定义
> 这组概念共同描述 Agent 如何拆解目标、选择路径、执行动作、读取反馈，并判断任务应继续还是终止。

- **Planner**：把目标拆成步骤，或根据最新状态更新计划。
- **Router**：在模型、RAG、Skill、Tool 或子 Agent 之间选择下一条处理路径。
- **ReAct**：Reason + Act 的循环范式，即根据当前信息推理，执行动作，读取观察结果，再继续推理。
- **Action**：Agent 决定执行的外部动作，例如调用工具或委托子任务。
- **Observation**：动作执行后返回给 Agent 的环境反馈。
- **Observation Adapter**：把工具原始结果清洗、裁剪、脱敏并转成模型容易消费的结构。
- **Termination Condition**：明确任务何时完成、失败、超预算或需要人工介入。

## 三、工具与协议基础概念

---

### API 与 RPC

> [!abstract] 核心定义
> API 与 RPC 都是系统对外提供或远程调用能力的接口方式；SDK 提供客户端封装，JSON Schema 则描述结构化参数约束。

- **API**：软件组件向外暴露能力的接口约定，常见实现包括 HTTP/REST API。
- **RPC**：让调用方像调用本地函数一样调用远程服务，通常有明确的服务、方法和强类型消息定义。
- **SDK**：对 API 或协议的客户端封装，帮助开发者处理鉴权、序列化、重试和类型定义。
- **JSON Schema**：用结构化规则描述 JSON 参数的字段、类型、必填项和约束，常用于 Function Calling 和工具参数校验。

API/RPC 是业务能力的真实调用接口；Function Calling 是模型表达调用意图的方式；MCP 是 Agent 应用接入外部能力的标准协议层。三者可以同时存在。

---

### Tool 与 Function Calling

> [!abstract] 核心定义
> Tool 是外部能力本身；Function Calling / Tool Calling 是模型用结构化结果表达“想调用哪个工具、传什么参数”的机制。

- **Tool**：模型可使用的一项外部能力，例如查订单、搜索知识库或创建工单。
- **Function Calling / Tool Calling**：应用把工具名称、描述和参数 Schema 提供给模型；模型输出“建议调用哪个工具及参数”；应用校验并执行，再把结果返回模型。

模型不会因为输出了 function call 就自动执行函数。**模型提出调用，应用决定是否执行。**

![[assets/外部资料原图/Prompt与Function-Calling-小红书.webp|760]]

---

### MCP

> [!abstract] 核心定义
> **MCP（Model Context Protocol）是 LLM 应用连接外部工具和上下文的一套开放协议。** 它解决的不是“模型如何决定调用函数”，而是不同 Agent 应用如何用统一方式发现、连接和调用外部能力。

MCP 的三个常见 Server Primitive：

- **Tools**：模型可调用的动作。
- **Resources**：可读取的数据和上下文。
- **Prompts**：可复用的提示模板或工作流入口。

![[assets/MCP架构与能力流-GPT-Image.png|900]]

---

### MCP 与 Function Calling 的层级关系

> [!abstract] 核心定义
> Function Calling 位于模型与应用之间，MCP 位于应用与外部能力之间，API/RPC 则是业务能力的实际服务接口。

```mermaid
flowchart TB
    U["用户目标"] --> L["LLM 决策"]
    L --> FC["Function Calling：模型输出工具名和参数"]
    FC --> APP["应用执行层"]
    APP --> API["直接调用内部 API / RPC"]
    APP --> MCP["通过 MCP Client 调 MCP Server"]
    API --> R["工具结果"]
    MCP --> R
    R --> L
```

| 概念 | 它回答的问题 | 所在层次 |
|---|---|---|
| Function Calling | 模型如何表达“我要调用这个工具和这些参数”？ | 模型—应用交互机制 |
| MCP | 应用如何标准化发现、连接和调用外部工具/资源？ | 工具与上下文接入协议 |
| API/RPC | 真实业务能力如何被系统调用？ | 后端服务接口 |

> [!warning] 易错点
> MCP 不是 Function Calling 的替代品，也不是必须重写公司所有 API。常见做法是保留现有 API/RPC，只为需要被 Agent 复用的能力增加 MCP 适配层。

---

### Skill 与渐进式披露

> [!abstract] 核心定义
> **Skill 是完成一类任务的可复用操作手册或能力包。** 渐进式披露则让系统只在需要时加载对应层级的信息，减少上下文噪声和规则冲突。

Skill 通常包含触发条件、输入要求、步骤、约束、工具使用方式、示例、失败处理和输出规范。

Skill 不等于 Tool：Tool 是一个动作，Skill 描述完成整类任务的方法，并可能编排多个 Tool。

**渐进式披露** 是按需加载 Skill 信息：

1. Registry：先暴露名称、简短描述、适用和排除条件，用于路由。
2. Summary：命中候选后加载输入要求、关键步骤和风险边界。
3. Detail：确认使用后才加载完整手册、模板、脚本和示例。

它的目的不是隐藏知识，而是减少上下文噪声、误路由和规则冲突。

---

### A2A

> [!abstract] 核心定义
> **A2A（Agent-to-Agent）描述 Agent 之间发现能力、委托任务、跟踪进度和交换结果的协作协议或模式。** 被委托方不是一个简单函数，而是能够独立维护任务状态、执行多步工作并返回产物的 Agent。

---

### Harness 与 Agent Runtime

> [!abstract] 核心定义
> Agent Runtime 是运行行动循环的执行环境；Harness 是包围模型、约束其安全可靠运行的一整套工程支架。

- **Agent Runtime**：真正运行 Agent 循环的执行环境，负责模型调用、节点调度、工具执行、状态读写和中断恢复。
- **==Harness**：围绕模型构建的一整套能力约束与运行支架，通常包含 Prompt/Context、Tool、Skill、Memory、Sandbox、权限、安全、Trace、Eval 和恢复机制==。
- **Tool Registry**：集中登记工具名称、描述、Schema、权限、风险和版本的目录。
- **Skill Registry**：集中登记 Skill 元数据、适用边界和版本的目录。
- **Sandbox**：隔离代码、Shell、文件或浏览器操作的受限执行环境。

一句话记忆：**Tool 是动作，Skill 是方法，MCP 是接入协议，A2A 是跨 Agent 协作。**

## 四、状态、记忆与恢复

---

### Context、State、Memory、Checkpoint 与 Trace

> [!abstract] 核心定义
> Context 供本轮模型阅读，State 驱动当前任务，Memory 支撑长期复用，Checkpoint 用于恢复，Trace 用于回看、排障与审计。

| 概念         | 定义          | 典型内容                 | 主要用途         |
| ---------- | ----------- | -------------------- | ------------ |
| Context    | 本轮送给模型看的输入  | Prompt、历史摘要、RAG、工具结果 | 支撑本轮推理       |
| State      | 任务当前的结构化事实  | 当前步骤、槽位、计划、状态码       | 驱动流程继续运行     |
| Memory     | 跨轮或跨会话可复用信息 | 用户偏好、长期事实、经验         | 个性化与长期复用     |
| Checkpoint | 某个执行时刻的状态快照 | State、下一节点、元数据、父快照   | 中断恢复、回放、时间旅行 |
| Trace      | 一次运行的过程记录   | Prompt 版本、工具调用、耗时、错误 | 排障、评测、审计     |

---

### Checkpoint 的最小组成

> [!abstract] 核心定义
> Checkpoint 不只是保存一份 JSON，而是记录任务在某一时刻可安全恢复所需的状态、下一节点、版本与副作用信息。

- `thread_id / task_id / checkpoint_id`：定位一次任务和某个快照。
- 当前结构化 State：槽位、计划、完成步骤、中间结果引用。
- `next`：恢复后应该执行哪个节点。
- 节点写入与版本元数据：模型、Prompt、工具 Schema、代码版本。
- 错误、重试次数、审批状态和幂等键。

恢复时最难的不是读取 JSON，而是处理外部副作用：上一步是否已扣款、已发消息、已创建工单。写操作必须依赖幂等键、执行记录或补偿机制，不能只靠恢复 State 后重新调用。

## 五、稳定性工程基础概念

---

### 超时、重试、限流、熔断与降级

> [!abstract] 核心定义
> 这些机制分别约束等待时间、瞬时失败、流量压力、持续故障和不可用时的替代策略，共同防止局部问题演变为系统性故障。

- **超时**：限制一次调用最多等多久，避免无限占用线程和连接。
- **重试**：处理网络抖动、瞬时 5xx 等短暂故障；应有次数上限、指数退避和抖动。
- **限流**：控制进入系统或下游的请求速率，保护容量并保证租户公平性。
- **熔断**：下游持续失败时停止继续调用并快速失败，避免重试风暴和级联故障。
- **降级**：核心依赖不可用或过载时，返回缓存、简化结果、备用模型或转人工，优先保证核心链路。

![[assets/外部资料原图/微服务熔断降级限流-小红书.webp|760]]

限流不是熔断：限流处理“请求太多”，熔断处理“依赖持续不健康”。降级不是简单报错，而是提前定义的替代服务策略。

## 六、RAG 基础概念

---

### RAG、Chunk、Embedding Model、Vector Database 与 Reranker

> [!abstract] 核心定义
> RAG 先把文档解析、切块并建立索引，再对用户问题进行召回和重排，最后把高相关证据送入 LLM 生成可追溯回答。

- **RAG（Retrieval-Augmented Generation）**：先从外部知识源检索与问题相关的证据，再把证据放入模型上下文生成回答。
- **Document Loader / Parser**：读取 PDF、Word、网页等文件并提取文本、结构和元数据。
- **Chunk**：为了索引和检索而切分出的文档片段。
- **Embedding Model**：把 query 或 chunk 编码成向量，用于计算语义相似度。
- **Vector Database**：保存向量及元数据，并执行近似最近邻检索。
- **Dense Retrieval**：使用向量相似度做语义召回。
- **Sparse Retrieval / BM25**：基于关键词和词频做召回。
- **Hybrid Search**：组合 Dense 与 Sparse 的召回结果。
- **Reranker**：对初步召回的少量候选重新精排，提高相关性。
- **Query Rewrite**：把用户问题改写成更适合检索的查询。
- **Citation**：记录答案所依据的文档、chunk 和位置，支持追溯。

```mermaid
flowchart LR
    D["文档"] --> P["解析与 Chunk"]
    P --> E["Embedding"]
    E --> V["Vector Database"]
    Q["用户问题"] --> QR["Query Rewrite"]
    QR --> R["Dense / Sparse / Hybrid Retrieval"]
    V --> R
    R --> RR["Reranker"]
    RR --> C["Context Assembly"]
    C --> L["LLM 生成带引用回答"]
```

## 七、通信与流式输出基础概念

---

### SSE 与 WebSocket

> [!abstract] 核心定义
> **SSE 适合服务器向客户端持续单向推送文本事件；WebSocket 适合客户端与服务器在同一条长连接上频繁双向通信。**

**SSE（Server-Sent Events，服务器发送事件）** 是服务器通过一个持续的 HTTP 连接，不断向客户端推送文本事件。数据通道是单向的：**Server → Client**。客户端仍可以用普通 HTTP 请求向服务器发送指令，只是 SSE 这条流本身不承载反向消息。浏览器原生的 `EventSource` 提供事件解析和断线重连，实现相对简单。

**WebSocket（网络套接字协议）** 在客户端和服务器之间建立持续的全双工连接，双方都能随时主动发送文本或二进制消息：**Client ↔ Server**。它的交互能力更强，但心跳、重连、消息协议和连接状态管理通常需要应用自行设计。

| 对比项 | SSE | WebSocket |
|---|---|---|
| 通信方向 | 服务器单向推送 | 客户端与服务器双向通信 |
| 数据形式 | 文本事件 | 文本或二进制消息 |
| 实现复杂度 | 较低，基于 HTTP | 较高，需管理长连接状态 |
| 典型场景 | LLM token、Agent 进度、日志推送 | 实时语音、协同编辑、双向控制 |

选型时只问一个核心问题：**是否需要在同一条连接上进行频繁的双向通信？** 不需要时优先 SSE；需要时选 WebSocket。

## 八、训练微调概念图解

---

### LoRA

> [!abstract] 核心定义
> **LoRA 冻结原始权重 `W`，只训练低秩增量 `ΔW = B × A`，以更少的可训练参数适配下游任务。**

核心计算：

```text
y = W x + (α / r) B A x
```

![[assets/LoRA低秩适配原理-GPT-Image.png|900]]

> 该图由 GPT Image 根据 LoRA 论文公式重新绘制。外部 LoRA 帖主要面向 Stable Diffusion，参数配置不适合直接迁移到 LLM，因此没有作为本节主图。

低秩假设是：下游任务所需的权重变化不必覆盖完整高维空间，可以由较小的 rank 表达。LoRA 减少的是可训练参数、梯度和优化器状态；底座模型权重仍需加载。

---

### SFT 完整训练链路

> [!abstract] 核心定义
> SFT 的完整链路覆盖数据准备、监督训练、离线评测、部署验证和失败样本回流，而不只是启动一次训练任务。

![[assets/SFT完整训练链路-GPT-Image.png|900]]

若评测结果未优于基线，应回到数据清洗或样本构造环节继续迭代；上线后收集的失败样本和回归数据，再回流到下一轮数据准备。

面试回答卡数和训练时长时，不要只报数字，要给出：模型规模、数据量和平均长度、全参/LoRA/QLoRA、GPU 型号和卡数、global batch、epoch、学习率、精度、并行策略、实际耗时以及验证集结果。

## 参考资料

- [OpenAI Function Calling 官方文档](https://developers.openai.com/api/docs/guides/function-calling)
- [Model Context Protocol Architecture](https://modelcontextprotocol.io/specification/2025-06-18/architecture)
- [LangGraph Persistence / Checkpoint](https://docs.langchain.com/oss/python/langgraph/persistence)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
- [AWS Circuit Breaker Pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/circuit-breaker.html)
- [Azure Cloud Design Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
