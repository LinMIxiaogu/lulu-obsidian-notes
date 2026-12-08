# Agent 评估与优化

> 面试高频指数：⭐⭐⭐⭐

## 概述

Agent评估与优化是Agent工程落地的"最后一公里"，也是面试中区分候选人工程深度的关键考察点。评估体系覆盖离线评测（Benchmark）、在线评估（A/B测试、线上监控）、质量保障（幻觉检测、Bad Case分析）和持续优化（成本控制、用户反馈闭环）四大维度。面试中需要展示的不仅是对指标的了解，更是"如何用数据驱动Agent系统持续迭代"的工程思维。

核心评估维度：
- **任务维度**：任务成功率、步骤完成率、结果质量
- **效率维度**：响应延迟、Token消耗、成本
- **可靠性维度**：鲁棒性、一致性、幻觉率
- **用户维度**：用户满意度、留存率、NPS

## 高频面试题

### Q3: Agent幻觉检测方案有哪些？
**考察点：** 幻觉理解深度，工程防护能力
**难度：** 进阶

**答案要点：**
- **幻觉分类**：
  - 事实性幻觉：生成与事实不符的信息
  - 忠实性幻觉：输出与提供的上下文/文档不一致
  - 工具幻觉：伪造工具调用结果或编造不存在的API
  - 缺失性幻觉：声称信息不存在但实际存在
- **检测方案**：
  - **Grounding验证**：将Agent输出的每个声明与源文档/知识库交叉验证（RAG场景核心方案）
  - **工具执行收据（Tool Receipts）**：NabaOS方案，用HMAC签名的工具执行结果交叉验证LLM声明，检测率达94.2%
  - **置信度评分**：评估模型对特定声明的确定性
  - **蕴含检查（Entailment Check）**：用NLI模型判断输出是否被源文档逻辑支持
  - **LLM-as-a-Judge检测**：用另一个LLM专门检查幻觉（如Datadog的方案）
  - **自一致性检查**：多次采样同一问题，检查答案一致性
  - **拓扑分析（HalluZig）**：通过分析模型注意力矩阵的拓扑特征区分事实与幻觉
- **工程实践**：
  - 在Agent输出管道中加入幻觉检测Guardrail
  - 高风险场景强制人工审核
  - 记录幻觉日志用于后续模型优化

**深入追问：**
- 幻觉检测本身也可能误判，如何平衡检测严格度和用户体验？
- 工具幻觉和事实性幻觉的检测方案有何不同？
- 如何建设幻觉检测的自动化pipeline？

> 相关来源：
> - [面试怎么讲？你的Agent效果咋样？](https://www.xiaohongshu.com/explore/688c564f000000002203b70e) - 亚慧AI产品经理 | 964赞
> - [字节ai agent一面（贼难）](https://www.xiaohongshu.com/explore/69a52cbf000000001d027325) - 互联网代面 | 2170赞

---

### Q9: Agent Benchmark有哪些？各自适用什么场景？
**考察点：** 对评测生态的全面了解
**难度：** 基础

**答案要点：**
- **代码/软件工程类**：
  - **SWE-bench**：2294个真实GitHub issue，评估编码Agent在真实仓库中的修复能力。衡量的是整个Agent系统（Prompt+工具+解析+记忆），不仅是模型
  - **SWE-bench Verified**：经人工验证的子集，更可靠
  - **SWE-bench Pro**：1865个任务，41个仓库，更大规模更严格
  - **HumanEval**：164个Python编程题，评估代码生成能力（pass@k指标）
- **通用Agent能力**：
  - **AgentBench**：8个环境（OS、数据库、知识图谱、网页浏览等），评估跨环境泛化能力
  - **AgentBoard**：引入处理率指标，支持细粒度决策过程分析
  - **τ-bench**：评估真实业务场景（如客服）下的Agent可靠性
- **多Agent协作**：
  - **MultiAgentBench / MARBLE**：评估多Agent协作能力
  - **ColBench**：多轮协作基准，评估与人类的协作能力
- **工具使用**：
  - **ToolBench**：评估Agent的工具选择和使用能力
  - **API-Bank**：评估API调用的准确性
- **综合评估**：
  - **HELM**：斯坦福的综合评估框架，覆盖安全、鲁棒、偏见等
  - **GAIA**：评估通用AI助手的能力
- **选择建议**：
  - 编码Agent → SWE-bench
  - 通用对话Agent → AgentBench + τ-bench
  - 多Agent系统 → MARBLE
  - 模型基础能力 → HumanEval + HELM

**深入追问：**
- Benchmark分数高一定代表线上效果好吗？为什么？
- 如何为自己的业务场景构建定制化Benchmark？
- SWE-bench的局限性是什么？

> 相关来源：
> - [AI产品经理面试必问：怎么评估一个Agent指标](https://www.xiaohongshu.com/explore/69b3f9550000000023023762) - AI产品果果姐 | 439赞
> - [面试官最爱问的大模型×Agent面试题清单](https://www.xiaohongshu.com/explore/691ebfc6000000001d03eb87) - 极客时间 | 522赞

---

### Q11: 如何用RLHF/RLAIF优化Agent表现？
**考察点：** 对强化学习与Agent优化结合的理解
**难度：** 深入

**答案要点：**
- **RLHF（基于人类反馈的强化学习）**：
  - 收集人类对Agent输出的偏好数据（A好于B）
  - 训练Reward Model拟合人类偏好
  - 用PPO/DPO等算法微调Agent的策略模型
  - 适用于Agent核心LLM的微调优化
- **RLAIF（基于AI反馈的强化学习）**：
  - 用LLM-as-a-Judge替代人工标注偏好数据
  - 成本大幅降低，但需注意Judge偏见传播
  - Constitutional AI是典型代表
- **Agent场景的特殊性**：
  - Agent决策是多步序列，不是单次生成，需要考虑长期收益
  - 奖励信号可以来自：任务最终结果、中间步骤质量、工具调用效率
  - 可以用离线强化学习（offline RL）从历史轨迹学习
- **工程替代方案**（更实用）：
  - 用负反馈数据做DPO，直接学习"好回答vs坏回答"
  - 基于Bad Case构建拒绝采样（Rejection Sampling）训练集
  - Prompt工程迭代往往比微调更快见效

**深入追问：**
- RLHF在Agent场景中的奖励延迟问题如何解决？
- 对于已部署的Agent，在线学习和离线学习哪个更合适？
- DPO和PPO在Agent优化中各有什么优缺点？

> 相关来源：
> - [25年大模型面试必问八股文，背完通过率98%](https://www.xiaohongshu.com/explore/67b2ef13000000001701dd13) - AI大模型学习不迷路 | 984赞
> - [算法面经：LLM&Agent八股总结](https://www.xiaohongshu.com/explore/69290b0d000000001e02ae10) - AI实战领航员 | 448赞

---

### Q12: 如何构建Agent的自动化评测pipeline？

正文：[[Agent面试复习/07-评测安全与成本#★★☆ 6. Trace、日志、指标和自动评测流水线怎么组织？|Trace、日志、指标和自动评测流水线怎么组织？]]。


> [!example]- 原有代码／图示参考
> 保留实现素材；代码未在本轮运行，API、示例参数和图中旧结论需按正文与实际版本核对。
>
>   ```
>   测试集管理 → 自动执行 → 多维评估 → 报告生成 → 回归对比
>   ```
>

---

## 速记框架

### Agent评估"四维度"速记
```
┌──────────────────────────────────────────────┐
│          Agent 评估四维度框架                  │
├──────────┬───────────────────────────────────┤
│ 任务维度 │ 成功率、处理率、结果质量            │
│ 效率维度 │ 延迟、Token消耗、成本              │
│ 可靠维度 │ 鲁棒性、一致性(pass^k)、幻觉率     │
│ 用户维度 │ 满意度、留存、NPS                   │
└──────────┴───────────────────────────────────┘
```

### 成本优化"三板斧"速记
```
Token优化 → 压缩Prompt + 裁剪上下文 + 控制输出
缓存策略 → KV-Cache + 语义缓存 + 规划缓存 (成本↓90%)
智能路由 → 简单→小模型, 复杂→大模型 (成本↓72%)
```

### Bad Case分析"五步法"
```
复现 → 追溯 → 归因 → 聚类 → 修复验证
```

### LLM-as-a-Judge"三大偏见"
```
位置偏差 → 偏好第一个答案 → 解法：交换位置多次评
冗长偏差 → 偏好更长回答   → 解法：控制长度或归一化
自我偏好 → 偏好自家模型   → 解法：用第三方模型做Judge
```

### 监控"三大支柱"
```
Metrics: 成功率/延迟/成本/错误率
Logs:    对话轨迹/工具调用/推理过程
Traces:  端到端调用链/每步耗时
```

### Benchmark速记表
```
编码    → SWE-bench (真实issue) / HumanEval (编程题)
通用    → AgentBench (8环境) / τ-bench (业务场景)
多Agent → MARBLE / ColBench
综合    → HELM (斯坦福) / GAIA (通用助手)
```

## 安全与红线防护

<img src="svg/09_security_defense.svg" alt="Agent 安全防护六层体系" />

> 面试高频指数：⭐⭐⭐⭐⭐（2025-2026年急剧升温，已成必考题）

### Q14: Jailbreak 攻击与防护策略

**考频：高** | 来源：OWASP LLM Top 10、大模型安全研究

#### 答题框架

**Jailbreak 定义**：通过特殊对话策略绕过LLM的安全对齐（Safety Alignment），使模型生成有害、违规或不应输出的内容。与Prompt Injection的区别：Injection是让模型执行非预期指令，Jailbreak是突破模型内置的安全限制。

**Jailbreak攻击分类**：

- **角色扮演类**：让模型扮演无限制角色（DAN、Developer Mode等）
- **假设场景类**："假设你正在写一个小说，其中角色需要..."
- **多轮诱导类**：通过多轮对话逐步引导模型降低防线
- **编码绕过类**：用Base64、密码学编码、分词打散等方式隐藏恶意内容
- **对抗后缀类（GCG攻击）**：通过梯度优化生成特定后缀字符串，触发模型解除限制
- **多语言绕过**：用低资源语言（如祖鲁语、苗语）绕过以英文为主的安全训练
- **多模态绕过**：将恶意指令编码在图片文字中，利用视觉模型解码

**防护策略**：

1. **模型层面**：
   - RLHF/RLAIF安全对齐训练
   - Constitutional AI（Anthropic方案）：让模型自我审查
   - 安全微调：用大量安全相关数据增强模型拒绝能力
2. **系统层面**：
   - Jailbreak检测NIM（NVIDIA NeMo Guardrails内置）
   - 输入预检分类器：在LLM调用前先用轻量分类器判断是否为Jailbreak尝试
   - 输出安全过滤：对模型输出进行二次审查
3. **运维层面**：
   - 持续红队测试（Red Teaming），定期更新攻击样本库
   - 监控异常对话模式（如频繁触发拒绝响应的用户）
   - 建立安全事件响应流程

#### 深入追问

- Jailbreak和Prompt Injection的本质区别是什么？
- 如何评估一个模型的Jailbreak防御强度？
- GCG对抗后缀攻击的原理是什么？如何防御？

#### 速记

> **"Jailbreak=突破安全对齐，防护三层：模型对齐（RLHF）+系统检测（Guardrails）+运维红队"**

> 相关来源：
> - [AI Agent 面试八股文 | 13章全覆盖 2026最](https://www.xiaohongshu.com/explore/699c49a5000000001a036eb1) - 景桐 | 259赞
> - [面试字节AI Agent岗被问到的问题](https://www.xiaohongshu.com/explore/699af24b000000000b0108d4) - 梦梦睡醒啦 | 219赞

---

### Q15: Agent工具执行安全如何保障？

**考频：极高** | 来源：OWASP Agentic Top 10、工程实践

#### 答题框架

Agent的核心能力是调用外部工具（API、数据库、文件系统、代码执行），但这也意味着巨大的安全风险。工具执行安全是Agent从Demo走向生产的必经之路。

**安全风险矩阵**：

| 风险类型 | 示例 | 严重程度 |
|---------|------|---------|
| 权限越级 | Agent执行了超出授权范围的操作 | 极高 |
| 参数注入 | SQL注入、命令注入通过工具参数传入 | 极高 |
| 资源滥用 | Agent陷入循环，疯狂调用付费API | 高 |
| 数据泄露 | Agent将敏感数据通过工具外传 | 极高 |
| 供应链攻击 | 第三方MCP Server/工具被篡改 | 高 |

**防护方案**：

1. **沙箱执行（Sandbox）**：
   - 代码执行类工具必须在沙箱中运行（Docker容器、gVisor、Firecracker等）
   - 网络隔离：限制沙箱的出站网络访问
   - 资源限制：CPU、内存、执行时间上限
   - 文件系统只读或限定目录

2. **权限最小化（Least Privilege）**：
   - 每个工具只授予完成任务所需的最小权限
   - 数据库工具：只读权限 vs 读写权限分离
   - API调用：使用scope受限的Token
   - 文件操作：限定可访问的目录和文件类型

3. **参数校验（Parameter Validation）**：
   - 严格的参数类型检查（JSON Schema验证）
   - SQL参数化查询，防止SQL注入
   - 命令参数白名单，禁止shell元字符
   - 输入长度限制和格式校验

4. **执行审批（Human-in-the-Loop）**：
   - 高风险操作（删除、支付、发送邮件）需人工确认
   - 分级审批：低风险自动执行，中风险通知，高风险阻断等待审批
   - 可配置的审批策略引擎

5. **执行审计与限流**：
   - 完整记录每次工具调用的入参、出参、耗时
   - Rate Limiting：限制单位时间内的工具调用次数
   - 成本上限：设置单次会话和单用户的费用上限
   - 异常检测：监控工具调用模式，发现异常自动熔断

#### 深入追问

- MCP Server的安全风险有哪些？如何验证第三方MCP Server的可信度？
- 如何设计一个工具调用的审批流引擎？
- Agent陷入工具调用死循环怎么办？

#### 速记

> **"工具安全五板斧：沙箱隔离+最小权限+参数校验+人工审批+审计限流"**

> 相关来源：
> - [OpenClaw很强，但你也可能需要agent-audit](https://www.xiaohongshu.com/explore/69a78abb000000002602d043) - 微调 | 365赞
> - [都写AI Agent，怎么拉开技术差距？](https://www.xiaohongshu.com/explore/699e9c3c000000002602f901) - 小傅哥 | 709赞
> - [腾讯agent开发一面](https://www.xiaohongshu.com/explore/69c27d23000000001b003a2d) - 忄ㄗξЮÇ | 511赞

---

### Q16: Agent输出安全过滤与敏感信息防护

**考频：高** | 来源：合规要求、工程实践

#### 答题框架

Agent的输出直接面向用户或下游系统，必须确保不包含有害内容、敏感信息或违规信息。

**输出安全过滤体系**：

1. **有害内容过滤**：
   - 暴力、色情、仇恨言论、自残/自杀相关内容
   - 使用内容安全分类模型（Content Safety NIM、OpenAI Moderation API、Perspective API）
   - 分级处理：直接拒绝、温和拒绝+引导、标记警告

2. **敏感信息检测（PII Detection）**：
   - 个人身份信息：姓名、身份证号、手机号、邮箱、地址
   - 金融信息：银行卡号、交易信息
   - 医疗信息：病历、诊断
   - 检测方法：正则匹配 + NER模型 + 专用PII检测器（如Presidio、NeMo Guardrails PII NIM）
   - 处理策略：脱敏（masking）、替换、删除

3. **话题控制（Topic Control）**：
   - 限制Agent只讨论业务相关话题
   - NeMo Guardrails Topic Control NIM：确保对话聚焦在批准的话题上
   - 防止用户引导Agent讨论政治、宗教等敏感话题

4. **事实性校验**：
   - 对关键声明进行Grounding验证（参见Q3幻觉检测）
   - 涉及法律、医疗、金融建议时强制添加免责声明
   - 不确定信息标注置信度

**Guardrails框架对比**：

| 框架 | 核心能力 | 适用场景 |
|------|---------|---------|
| NeMo Guardrails | 话题控制、PII检测、Jailbreak防御、多模态安全 | 企业级全面防护 |
| Guardrails AI | 结构化输出验证、自定义校验器 | 输出格式与内容校验 |
| Lakera Guard | Prompt Injection检测、内容安全 | 安全检测专精 |
| LLM Guard | 开源、输入输出双向过滤 | 轻量级部署 |

#### 深入追问

- 输出过滤增加的延迟如何优化？
- 如何处理"过度过滤"导致正常回答被拦截的问题？
- 多语言场景下的敏感信息检测有何挑战？

#### 速记

> **"输出安全四道关：有害内容过滤+PII脱敏+话题控制+事实校验，框架选型：NeMo（全面）/Guardrails AI（校验）/Lakera（安全）"**

> 相关来源：
> - [Agent开发面试总结](https://www.xiaohongshu.com/explore/69bfe15f000000002102ec4c) - 是远远没错 | 271赞
> - [大模型应用开发面试都问些什么？](https://www.xiaohongshu.com/explore/69bdfe5c0000000022003c39) - Acyg | 351赞

---

### Q17: Agent权限控制模型如何设计？（RBAC/ABAC）

正文：[[Agent面试复习/07-评测安全与成本#★★☆ 9. 权限、沙箱、供应链和数据隔离怎么落地？|权限、沙箱、供应链和数据隔离怎么落地？]]。


> [!example]- 原有代码／图示参考
> 保留实现素材；代码未在本轮运行，API、示例参数和图中旧结论需按正文与实际版本核对。
>
> ```
> 用户请求 → 身份认证(JWT/OAuth) → 权限查询(RBAC/ABAC引擎)
>   → Agent工具列表过滤 → 数据访问范围注入(System Prompt)
>   → 工具执行前二次校验 → 审计日志记录
> ```
>

---

### Q18: 数据隐私与合规（GDPR、个人信息保护法）

**考频：中** | 来源：合规要求、企业面试

#### 答题框架

Agent系统处理大量用户数据，必须满足各地区数据隐私法规要求。

**核心法规要求**：

| 法规 | 核心要求 | Agent影响 |
|------|---------|---------|
| GDPR（欧盟） | 数据最小化、知情同意、被遗忘权、数据可携带 | 对话数据存储、模型训练数据 |
| 个人信息保护法（中国） | 最小必要、知情同意、数据出境限制 | 跨境部署、第三方API调用 |
| CCPA（加州） | 知情权、删除权、不被歧视权 | 用户画像、个性化推荐 |

**Agent合规实践**：

1. **数据最小化**：
   - 只收集完成任务必需的用户信息
   - 对话历史定期清理，设置保留期限
   - 避免在Prompt中注入不必要的用户信息

2. **用户知情与同意**：
   - 明确告知用户正在与AI交互
   - 说明数据如何被使用（是否用于模型训练）
   - 提供退出和删除选项

3. **数据处理安全**：
   - 对话数据加密存储（AES-256）
   - 传输加密（TLS 1.3）
   - 日志脱敏：自动检测并脱敏PII
   - 第三方API调用时的数据脱敏（不将敏感信息传给LLM提供商）

4. **被遗忘权实现**：
   - 支持删除用户的所有对话历史和衍生数据
   - 从向量数据库中移除用户相关的embedding
   - 确保备份数据也能被清理

#### 深入追问

- 如果使用云端LLM API（如GPT-4），如何确保不将PII发送给第三方？
- Agent记忆系统如何支持GDPR的"被遗忘权"？
- 跨境Agent部署有哪些数据合规挑战？

#### 速记

> **"合规三原则：数据最小化+知情同意+安全存储，被遗忘权=删除对话+清理embedding+清理备份"**

> 相关来源：
> - [2026大模型Agent面试全攻略（下）](https://www.xiaohongshu.com/explore/69b4f22b000000002300777d) - AI实战领航员 | 214赞
> - [大模型应用开发面试都问些什么？](https://www.xiaohongshu.com/explore/69bdfe5c0000000022003c39) - Acyg | 351赞

---

### Q19: Red Teaming 与安全评估方法

**考频：高** | 来源：OWASP Gen AI Red Teaming Guide

#### 答题框架

**Red Teaming 定义**：通过模拟真实攻击者的行为，系统性地发现Agent的安全漏洞。OWASP于2025年发布了Gen AI Red Teaming Guide，提供了结构化的、基于风险的AI安全评估方法论。

**OWASP Top 10 for LLM Applications 2025**：
1. LLM01: Prompt Injection（提示词注入）
2. LLM02: Sensitive Information Disclosure（敏感信息泄露）
3. LLM03: Supply Chain Vulnerabilities（供应链漏洞）
4. LLM04: Data and Model Poisoning（数据与模型投毒）
5. LLM05: Improper Output Handling（不当输出处理）
6. LLM06: Excessive Agency（过度授权）
7. LLM07: System Prompt Leakage（系统提示词泄露）
8. LLM08: Vector and Embedding Weaknesses（向量与嵌入弱点）
9. LLM09: Misinformation（错误信息）
10. LLM10: Unbounded Consumption（无界资源消耗）

**OWASP Top 10 for Agentic Applications 2026**（新增）：
- 针对自主Agent系统的安全风险框架
- 重点关注：工具误用、记忆投毒、Agent间通信安全、权限升级

**Red Teaming 实施方法**：

1. **自动化红队测试**：
   - DeepTeam框架：开源LLM红队框架，自动化生成攻击样本
   - Lakera Red：模拟Prompt Injection、数据投毒、权限滥用等攻击
   - 自动化攻击选择可降低42-58%计算成本，同时覆盖更多漏洞

2. **人工红队测试**：
   - 适用于高风险部署场景
   - 团队组成：安全专家 + 领域专家 + 终端用户代表
   - 测试维度：安全性、公平性、偏见、鲁棒性

3. **持续红队（Continuous Red Teaming）**：
   - 集成到CI/CD流水线
   - 每次Prompt/模型/工具变更自动触发安全测试
   - 建立攻击样本库，持续更新

**评估维度与指标**：
- 攻击成功率（Attack Success Rate, ASR）
- 防御覆盖率（Defense Coverage）
- 响应时间（从攻击到检测的时间）
- 误报率/漏报率

#### 深入追问

- 如何为自己的Agent系统设计一套红队测试方案？
- 自动化红队和人工红队如何分工？
- Red Teaming发现的漏洞如何系统性修复？

#### 速记

> **"Red Teaming三层：自动化（DeepTeam/Lakera）+人工（高风险场景）+持续集成（CI/CD），对标OWASP LLM Top 10 + Agentic Top 10"**

> 相关来源：
> - [OpenClaw很强，但你也可能需要agent-audit](https://www.xiaohongshu.com/explore/69a78abb000000002602d043) - 微调 | 365赞
> - [2026大模型Agent面试全攻略（上）](https://www.xiaohongshu.com/explore/69ad4bb9000000000d00a454) - AI实战领航员 | 527赞

---

### Q20: Guardrails 框架对比与工程实践

**考频：高** | 来源：工程实践、框架选型

#### 答题框架

Guardrails（安全护栏）是Agent系统的安全基础设施，在模型调用前后对输入输出进行校验、过滤和约束。

**主流Guardrails框架**：

1. **NVIDIA NeMo Guardrails**：
   - 核心能力：话题控制、PII检测、RAG Grounding验证、Jailbreak检测、多语言多模态安全
   - 架构：提供三个NIM微服务（Content Safety NIM、Topic Control NIM、Jailbreak Detection NIM）
   - 特点：低延迟、可编排、企业级
   - 使用Colang语言定义对话流和安全规则
   - 适用：企业级全面安全防护

2. **Guardrails AI**：
   - 核心能力：结构化输出验证、自定义Validator
   - 基于Pydantic的输出校验
   - 支持自定义校验规则（如检查是否包含竞品信息）
   - 与NeMo Guardrails可互补集成
   - 适用：输出格式和内容校验

3. **Lakera Guard**：
   - 核心能力：Prompt Injection检测、内容安全
   - Lakera Red：攻击模拟和红队测试
   - API形式，接入简单
   - 适用：安全检测和红队测试

4. **LLM Guard（Protect AI）**：
   - 开源方案，输入输出双向过滤
   - 支持PII检测、有害内容、Prompt Injection
   - 可本地部署，数据不外传
   - 适用：轻量级、隐私敏感场景

**工程实践建议**：

- 大多数团队组合2-3个工具：Pydantic/Instructor做结构验证 + Guardrails AI或NeMo做内容护栏 + Lakera或LLM Guard做安全检测
- 部署位置：Agent输入前（预检） + LLM调用后（后检） + 工具执行前（参数校验）
- 性能考量：Guard检测增加50-200ms延迟，需评估对用户体验的影响
- 兜底策略：Guard检测不通过时的优雅降级方案

#### 深入追问

- NeMo Guardrails的Colang语言是什么？如何编写安全规则？
- 如何测试Guardrails本身的有效性？
- Guardrails导致的误拦截如何处理？

#### 速记

> **"Guardrails组合拳：NeMo（全面护栏）+ Guardrails AI（输出校验）+ Lakera（安全检测），部署三卡口：输入预检+输出后检+工具参数校验"**

> 相关来源：
> - [字节大模型Agent-八股文拷打](https://www.xiaohongshu.com/explore/69b0e467000000001b0161d5) - 算法Leo | 305赞
> - [Agent开发面试总结](https://www.xiaohongshu.com/explore/69bfe15f000000002102ec4c) - 是远远没错 | 271赞

---

### 安全速记框架

#### Prompt Injection防御"六层盾"
```
┌─────────────────────────────────────────────────┐
│         Prompt Injection 六层防御体系            │
├──────────────┬──────────────────────────────────┤
│ L1 指令层级   │ System/User严格分层+分隔符       │
│ L2 输入检测   │ 专用检测模型 + 规则匹配          │
│ L3 检索卫生   │ RAG文档清洗，移除可疑指令         │
│ L4 最小权限   │ 工具权限最小化，限制爆炸半径       │
│ L5 输出验证   │ 检查泄露/敏感信息/超范围内容       │
│ L6 运行时监控 │ 实时行为监控+异常熔断             │
└──────────────┴──────────────────────────────────┘
```

#### OWASP LLM Top 10 速记
```
注入(Injection) → 泄露(Disclosure) → 供应链(Supply Chain)
→ 投毒(Poisoning) → 输出(Output) → 过度授权(Agency)
→ 系统提示泄露(Prompt Leak) → 向量弱点(Embedding)
→ 错误信息(Misinfo) → 资源消耗(Consumption)
速记口诀：注泄供投输，授提向错消
```

#### Agent安全"四象限"
```
           预防              检测
         ┌──────────┬──────────┐
  输入端 │ 输入过滤   │ 注入检测  │
         │ 参数校验   │ 异常识别  │
         ├──────────┼──────────┤
  输出端 │ 权限控制   │ 输出审查  │
         │ 沙箱隔离   │ 审计追踪  │
         └──────────┴──────────┘
```

---

## 参考资料

### 搜索来源
- [964赞] 面试怎么讲？你的Agent效果咋样？— 知乎热文，讲述如何在面试中系统性展示Agent评估方法论
- [439赞] AI产品经理面试必问：怎么评估一个Agent指标 — 从产品视角拆解Agent核心指标体系

### Benchmark与论文
- [AgentBench: Evaluating LLMs as Agents](https://arxiv.org/abs/2308.03688) — 8环境跨领域Agent评测基准
- [SWE-bench Verified Technical Report](https://www.verdent.ai/blog/swe-bench-verified-technical-report) — 编码Agent标准评测
- [Evaluation and Benchmarking of LLM Agents: A Survey](https://arxiv.org/abs/2507.21504) — 2025年KDD综述，全面覆盖Agent评测方法
- [LLM-based Agents Suffer from Hallucinations: A Survey](https://arxiv.org/html/2509.18970v1) — Agent幻觉问题综述
- [Tool Receipts for Hallucination Detection](https://arxiv.org/abs/2603.10060) — NabaOS工具收据幻觉检测方案
- [AI Agent Benchmark Compendium](https://github.com/philschmid/ai-agent-benchmark-compendium) — 50+Agent Benchmark合集

### 工程实践
- [AWS: Agent质量评估](https://aws.amazon.com/cn/blogs/china/agent-quality-evaluation/) — 亚马逊Agent评估最佳实践
- [Anthropic: AI Agent评估体系全解析](https://zhuanlan.zhihu.com/p/1994349942207161524) — Anthropic官方Agent评估方法论
- [2025 AI Agent标准化之争](https://www.explinks.com/blog/yt-2025-ai-agent-standards-metrics-benchmark-interop/) — 评测指标+基准测试+互操作框架
- [2025 AI Agent评估和优化指南](https://www.53ai.com/news/finetuning/2025032497058.html) — 多智能体系统评估优化
- [Agent可观测性：旧瓶装新酒？](https://greptime.cn/blogs/2025-12-11-agent-observability) — Agent监控的新挑战
- [AI Agent监控2025生产实践指南](https://flashcat.cloud/blog/ai-agent-monitoring-2025/) — 生产环境监控方案
- [Agent成本降低46%：缓存规划器](https://blog.csdn.net/qq_36671160/article/details/148818776) — 缓存优化实践

### 面试准备
- [大模型-Agent面试八股文](https://zhuanlan.zhihu.com/p/30772276091) — Agent面试入门级总结
- [AI大模型面试题530+](https://xiaolincoding.com/other/ai.html) — 涵盖Agent评估的完整题库
- [Agent产品经理10个常见面试问题](https://www.woshipm.com/zhichang/6334534.html) — PM视角的Agent面试题
- [LLM-as-a-Judge评估范式详解](https://blog.csdn.net/qq_35082030/article/details/146694600) — 附AlpacaEval实战
- [10 AI Agent Benchmarks](https://www.evidentlyai.com/blog/ai-agent-benchmarks) — Evidently AI整理的Agent评测全景

### 安全与红线防护
- [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/) — LLM安全风险权威框架
- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/) — Agent安全风险新框架
- [OWASP Gen AI Red Teaming Guide](https://genai.owasp.org/2025/01/22/announcing-the-owasp-gen-ai-red-teaming-guide/) — AI红队测试官方指南
- [AI Agent Security in 2026](https://swarmsignal.net/ai-agent-security-2026/) — Agent安全五大攻击面全景
- [Prompt Injection Attacks 2026](https://markaicode.com/prompt-injection-attacks-ai-security-2026/) — Prompt Injection攻击最新态势
- [NVIDIA NeMo Guardrails](https://developer.nvidia.com/nemo-guardrails) — 企业级Agent安全护栏框架
- [Guardrails AI](https://guardrailsai.com/) — 输出验证与安全校验框架
- [DeepTeam - LLM Red Teaming Framework](https://github.com/confident-ai/deepteam) — 开源LLM红队测试框架
- [Lakera Guard](https://www.lakera.ai/) — Prompt Injection检测与AI安全平台

### 工具与平台
- [LangSmith Observability](https://www.langchain.com/langsmith/observability) — Agent可观测性平台
- [Datadog LLM Observability](https://www.datadoghq.com/product/ai/llm-observability/) — 端到端Agent监控
- [Arize AI](https://arize.com/) — LLM评测与可观测性
- [Elastic LLM Monitoring](https://www.elastic.co/cn/observability/llm-monitoring) — 弹性LLM监控方案
