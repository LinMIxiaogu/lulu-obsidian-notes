# 科目四回放系统：Mutation、Replay Mock 与 Operation

> [!summary] 一句话概括
> 系统先用 **Mutation** 把真实录制切分成业务阶段，再用 **Replay Mock** 决定请求如何取得或加工响应，最后用 **Operation** 记录学员在训练中真正执行过的操作。

本文重点回答：

1. 三份配置分别是什么，和数据库表有什么区别？
2. Mutation 如何生成并推进 Action？
3. Replay Mock 为什么不是接口回放白名单？
4. Operation 如何支持教练核验、日志生成和页面状态恢复？

---

## 一、先分清：哪些是配置，哪些是数据

Mutation、Replay Mock 和 Operation 都有对应的 **QConfig 静态配置**；Snapshot 和学员操作记录则是运行过程中产生的 **数据库数据**。

| 名称 | 类型 | 载体 | 主要作用 |
| --- | --- | --- | --- |
| **Mutation** | 静态配置 | `recorder_mutation_rules_flight.json`、`recorder_mutation_rules_hotel.json` | 识别哪些请求会改变业务阶段 |
| **Replay Mock** | 静态配置 | `replay-mock-flight.json`、`replay-mock-hotel.json` | 决定某个请求怎样选择、兜底或加工响应 |
| **Operation** | 静态配置 | `recorder_operation_rules_flight.json`、`recorder_operation_rules_hotel.json` | 识别哪些请求需要记录为学员操作 |
| **原始录制** | 动态数据 | `training_operation_raw_snapshot` | 保存录制期间捕获的原始请求和响应 |
| **Action Snapshot** | 动态数据 | `training_operation_snapshot` | 保存按 Action 切分后的接口快照 |
| **学员操作记录** | 动态数据 | `training_operation_log` | 保存学员本次训练实际提交的请求和收到的响应 |
| **当前 Action 游标** | 动态状态 | `training_session.replay_action` | 保存训练会话当前处于哪个 Action |

> [!important] 不要混为一谈
> **配置文件定义规则，不保存每次训练产生的数据。** 例如 Operation 配置不会随着学员操作不断新增内容；命中配置后的实际操作写入 `training_operation_log`。

```text
Mutation 配置：什么请求会改变 Action？
Replay Mock 配置：这次请求应该怎样返回？
Operation 配置：什么请求需要记录为学员操作？

Snapshot 数据：参考工单当时返回了什么？
Operation 数据：学员这次实际做了什么？
Action 游标：当前训练已经推进到哪个阶段？
```

---

## 二、三份配置如何协作

### 2.1 录制阶段

```mermaid
flowchart LR
    A["原始 HTTP 请求流"] --> B["Mutation 识别业务边界"]
    B --> C["切分为多个 Action"]
    C --> D["生成每个 Action 的完整 Snapshot"]
    D --> E["写入 training_operation_snapshot"]
```

### 2.2 训练回放阶段

```mermaid
flowchart TD
    A["学员操作页面"] --> B["replay-browser 拦截原业务请求"]
    B --> C["训练后端 /api/replay/resolve"]
    C --> D["Mutation 计算目标 Action"]
    D --> E["Replay Mock 选择响应策略"]
    E --> F["返回录制、配置或 Handler 响应"]
    F --> G["Operation 识别学员操作"]
    G --> H["写入 training_operation_log"]
```

三份配置关注三个不同问题：

- **Mutation 关注状态阶段；**
- **Replay Mock 关注接口响应；**
- **Operation 关注学员行为证据。**

同一个请求可能同时命中三类规则，但三类规则的职责相互独立。

---

## 三、Mutation：定义业务阶段

### 3.1 Mutation 的两个作用

#### 作用一：录制完成后切分 Action

Mutation 根据 URL、HTTP 方法和请求参数，从按时间排列的原始请求流中识别真正改变业务阶段的请求。

```json
{
  "urlPattern": ".*/callcenter/flow/submit.*",
  "method": "POST",
  "param": {"buttonEnum": "close"},
  "action": "CLOSE",
  "desc": "关单"
}
```

这条规则表示：当请求满足条件时，从该请求开始进入 `CLOSE` 阶段。

#### 作用二：训练时推进当前 Action

训练中，学员再次发出同类型请求时，系统复用同一套 Mutation 规则计算目标 Action，并推进回放游标。

```text
录制时如何切分状态
        =
回放时如何推进状态
```

### 3.2 一个 Action 保存什么

> [!important] 核心结论
> 一个 Action **不是只保存触发 Mutation 的那个接口**，而是保存该阶段可见的一整组接口快照。

一个 Action 通常包括：

- 从前一个 Action 继承的接口响应；
- 触发当前 Action 的请求和响应；
- 当前 Action 开始后、下一个 Mutation 之前产生的接口响应；
- 同一接口多次出现时，该阶段结束前的最新响应。

### 3.3 Action 快照如何生成

系统按时间遍历原始请求，同时维护：

```text
currentAction：当前阶段，初始为 CREATED
running：截至当前时刻已经出现过的接口快照集合
```

```text
按时间遍历每一条请求：
    1. 判断请求是否命中 Mutation
    2. 如果进入新 Action：
       - 保存旧 Action 对应的 running 副本
       - 切换 currentAction
    3. 把当前请求写入 running

全部请求处理结束：
    保存最后一个 Action 对应的 running 副本
```

切换 Action 时 **不会清空 `running`**，所以后一个 Action 会继承前一个 Action 已经出现过的接口。

系统先保存旧 Action，再切换 Action，最后写入触发请求。因此：

> **触发 Mutation 的请求属于新 Action。**

### 3.4 同一个接口如何保存

普通接口按下面的结构保存：

```text
bucketKey → SnapshotEntry
```

同一个 `bucketKey` 多次出现时，默认由后一次响应覆盖前一次响应。

```text
第一次 GET /flow/detail → “处理中”
第二次 GET /flow/detail → “已关单”

最终保存“已关单”响应
```

所以 Action 默认保存的是 **该阶段结束时接口的最新快照**，不是接口的全部历史响应。

### 3.5 回放特点：允许跳桶，只进不退

假设录制顺序为：

```text
CREATED → CREATE_FLOW → PROCESS → CLOSE
```

回放允许：

```text
CREATED → PROCESS
PROCESS → CLOSE
```

但不允许：

```text
PROCESS → CREATE_FLOW
CLOSE → PROCESS
```

- **允许跳桶：** 学员可以跳过非必要的中间 Action，直接进入后续阶段；
- **只进不退：** 一旦进入后面的 Action，就不能因为再次命中历史 Mutation 而退回旧阶段。

---

## 四、Replay Mock：定义特殊响应策略

### 4.1 Replay Mock 不是接口回放白名单

> [!important] 核心结论
> 普通接口即使没有 Replay Mock 规则，只要当前 Action 的 Snapshot 中存在相同 `bucketKey`，仍然可以直接返回真实录制响应。

例如，当前已经进入 `CLOSE`，而 `CLOSE` Snapshot 中存在 `/callcenter/flow/detail`：

```text
没有 Replay Mock 规则
        ↓
直接查找 CLOSE 中的 /callcenter/flow/detail
        ↓
返回真实录制响应
```

Replay Mock 主要解决：

- 不想使用录制响应，需要强制返回固定值；
- 当前 Action 的录制缺失，需要安全兜底；
- 请求需要由训练后端动态处理；
- 需要在录制响应上叠加学员训练数据；
- 同一路径需要根据请求参数选择不同策略。

```text
Snapshot 解决“录制了什么”
Replay Mock 解决“这次请求怎样使用或加工这些数据”
```

### 4.2 三种主要响应策略

| 策略 | 是否使用录制 | 录制缺失时 | 典型场景 |
| --- | --- | --- | --- |
| **PRE_RECORD** | 不使用，配置强制覆盖 | 仍返回配置响应 | 权限开关、固定弹窗、稳定成功响应 |
| **POST_RECORD** | 优先使用当前 Action 录制 | 静态兜底，或执行后置加工 | 工单详情、日志、附件列表 |
| **MOCK_HANDLE** | 不使用录制 | 由训练后端 Handler 动态处理 | 文件上传、状态提交、Agent 审核 |

### 4.3 PRE_RECORD：固定配置覆盖录制

`PRE_RECORD` 的语义是：无论当前 Action 是否存在真实录制，都直接使用配置中的 `respBody`。

适合场景：

- 录制结果与原坐席权限、账号或环境强绑定；
- 录制结果可能阻断训练流程；
- 训练时只需要一个稳定结果；
- 不能让请求访问真实业务系统；
- 录制数据已过期，不适合作为训练真值。

#### 示例：转接白名单

```json
{
  "id": "flight-transfer-white-user",
  "method": "GET",
  "path": "/callcenter/tuoxt/isNewXcdRemarkWhiteUser",
  "level": "PRE_RECORD",
  "respStatus": 200,
  "respBody": "{\"ret\":true,\"errcode\":0,\"data\":true}"
}
```

参考工单的原坐席可能不在白名单中，录制响应为 `data=false`。如果直接回放，学员看不到转接入口。

训练要求所有学员都能练习转接，因此固定返回 `data=true`。这属于：

> **训练规则必须覆盖历史录制事实。**

#### 弹屏创建工单的二级分类

如果产品要求“无论参考工单当时返回什么，都展示一套固定、稳定的二级分类”，那么从设计语义上适合使用 `PRE_RECORD`。

不过当前代码对 `/callcenter/problemGuide/choose` 还存在另一种处理：录制 Miss 时，从 `/callcenter/flowProblem/list` 的 Snapshot 中读取分类树，再根据 `problem1Id` 动态提取二级分类。

```text
固定分类配置覆盖录制 → PRE_RECORD
根据录制分类树动态组装 → Snapshot 派生兜底
```

只有确认对应 QConfig 确实配置了 `PRE_RECORD + respBody`，才能把它作为项目现有的 PRE_RECORD 实例。

### 4.4 POST_RECORD：录制优先，再兜底或加工

```text
当前 Action 有录制响应
    → 使用录制响应

当前 Action 没有录制响应，并配置了 respBody
    → 使用静态兜底

配置了 postHandlerCode
    → 在基础响应上继续加工
```

它适合“录制响应的大部分字段都要保留，但部分字段要根据训练过程更新”的接口。

例如工单详情：

```json
{
  "method": "GET",
  "path": "/callcenter/flow/detail",
  "level": "POST_RECORD",
  "postHandlerCode": "worksheet-flow-detail"
}
```

处理方式：

1. 取得真实录制的工单详情；
2. 查询学员本次训练的 Operation；
3. 覆盖问题分类、预约时间、锁单信息等动态字段。

这里不使用 `PRE_RECORD`，是因为工单详情的大部分真实录制字段都需要保留，系统只修改少量训练状态。

### 4.5 MOCK_HANDLE：训练后端完全接管

`MOCK_HANDLE` 不表示前端改调一个新业务接口。页面仍调用原接口，只是请求被 replay-browser 拦截并交给训练后端。

```text
页面调用原业务接口
        ↓
replay-browser 拦截
        ↓
调用训练后端 /api/replay/resolve
        ↓
匹配 Replay Mock
        ↓
根据 handlerCode 找到 ReplayLocalHandler
        ↓
训练后端动态生成响应
```

其含义是：

```text
不使用录制响应
不使用静态 respBody
由训练后端根据请求和训练上下文生成响应
```

#### 示例：本地附件上传

```json
{
  "method": "POST",
  "path": "/callcenter/flow/attachment/upload",
  "level": "MOCK_HANDLE",
  "handlerCode": "worksheet-local-attachment-upload"
}
```

Handler 负责：

- 解析学员选择的真实文件；
- 校验文件类型和大小；
- 上传到训练系统自己的 OSS；
- 返回与原业务接口一致的文件名和 URL。

文件来自学员本次选择，无法用参考工单的录制响应替代，所以必须动态处理。

---

## 五、Operation：记录学员实际做过什么

### 5.1 配置文件不保存操作

Operation QConfig 是静态的 **操作识别规则目录**。

```json
{
  "path": "/callcenter/flow/submit",
  "method": "POST",
  "param": {"buttonEnum": "close"},
  "operator": "CLOSE",
  "desc": "关单",
  "compareFields": [],
  "evidenceFields": ["lastRemark", "flowChannel"]
}
```

这条配置表示：

```text
POST /callcenter/flow/submit
并且 buttonEnum=close
    ↓
识别为一次 CLOSE 操作
```

真正的保存链路是：

```text
学员发起请求
    ↓
Operation 配置匹配请求
    ↓
向 training_operation_log 新增记录
```

| 数据字段 | 含义 |
| --- | --- |
| `flow_no`、`session_id` | 本次训练和工单范围 |
| `operator`、`description` | 操作编码和中文含义 |
| `request_params` | 学员本次实际提交的参数 |
| `snapshot_request_params` | 参考工单录制时的请求参数 |
| `response_params` | 本次回放返回给学员的响应 |
| `create_time` | 学员执行操作的真实时间 |

> [!important] 核心结论
> Operation 配置不会持续增加。学员每操作一次，增加的是 `training_operation_log` 数据，而不是 QConfig 内容。

### 5.2 Operation 数据的用途

1. **教练实时核验：** 判断学员是否执行退款、关单、转接等操作；
2. **最终训练评估：** 判断操作步骤、参数和执行结果是否正确；
3. **页面状态恢复：** 刷新后重新展示学员修改的分类、附件和预约时间；
4. **动态日志生成：** 在录制日志基线上追加学员产生的备注、暂缓、转接和关单日志。

### 5.3 compareFields 与 evidenceFields

这两个字段都 **不控制数据库是否保存完整请求**。完整请求始终保存在 `request_params` 中；它们控制教练工具如何解释参数。

| 字段 | 是否比较参考值 | 回答的问题 | 适合内容 |
| --- | --- | --- | --- |
| **compareFields** | 是 | 学员选择是否与参考操作一致？ | 退款原因、乘机人、赔付金额、处理方案 |
| **evidenceFields** | 否 | 学员当时具体填写或选择了什么？ | 备注、转接节点、预约时间、问题分类 |

#### compareFields 示例：发起退款

```json
{
  "operator": "REFUND",
  "compareFields": ["refundReason", "pids", "processMode"]
}
```

参考操作：

```text
退款原因：航班取消
乘机人：P1、P2
处理方式：非自愿退款
```

学员操作：

```text
退款原因：个人原因
乘机人：P1
处理方式：自愿退款
```

教练工具逐字段输出参考值、学员值和是否一致，最终得到：

```text
requestMatchStatus = DIFF
```

这些字段需要比较，是因为不同选择会改变退款规则、费用和业务结果。

#### evidenceFields 示例：转接

```json
{
  "operator": "TRANSFER",
  "compareFields": [],
  "evidenceFields": ["nodeId", "lastRemark"]
}
```

系统只向教练展示学员转给了哪个节点、填写了什么备注，不要求备注和参考坐席逐字相同，也不简单认定只能选择唯一节点。

```text
compareFields：学员做得和参考答案一样吗？
evidenceFields：学员当时具体做了什么？
```

---

## 六、页面状态恢复：Snapshot 基线 + Operation 增量

### 6.1 页面状态恢复不是什么

页面状态恢复不是：

- 恢复浏览器窗口位置；
- 修改原始录制 Snapshot；
- 把 Action 游标退回历史阶段。

它解决的是：

> 学员在训练期间修改的数据不存在于参考工单的 Snapshot 中，页面刷新后怎样继续展示学员自己的操作结果？

### 6.2 如何配置和实现

页面状态恢复主要由 Replay Mock 的 `postHandlerCode` 完成，但数据来源是 Operation 表。

```mermaid
flowchart TD
    A["学员执行写操作"] --> B["Operation 规则命中"]
    B --> C["training_operation_log 保存增量事件"]
    C --> D["页面刷新并重新发起 GET"]
    D --> E["POST_RECORD 取得 Snapshot 基础响应"]
    E --> F["postHandlerCode 查询 Operation"]
    F --> G["覆盖或追加学员产生的状态"]
    G --> H["返回当前页面应展示的结果"]
```

它需要两类配置配合：

1. **Operation 配置写在操作请求上：** 识别并保存学员做了什么；
2. **Replay Mock 配置写在后续查询上：** 使用 `POST_RECORD + postHandlerCode` 重建页面状态。

### 6.3 四个具体例子

| 学员操作 | Operation 保存什么 | 刷新后查询 | 后置处理结果 |
| --- | --- | --- | --- |
| 修改问题分类 | `problem1Id`、`problem2Id` | `GET /callcenter/flow/detail` | 覆盖录制详情中的问题分类 |
| 上传附件 | 成功响应中的文件名和 URL | `GET /callcenter/flow/attachment/list` | 把学员附件追加到录制附件列表 |
| 提交暂缓 | 学员选择的预约时间 | `GET /callcenter/flow/detail` | 恢复预约时间和倒计时 |
| 保存备注、转接、关单 | 操作类型、请求参数和结果 | `GET /callcenter/flowLog/list` | 生成训练日志并合并到录制日志 |

#### 示例：修改问题分类

原始 Snapshot：

```text
一级分类：机票
二级分类：退票
```

学员修改为：

```text
一级分类：机票
二级分类：航变退款
```

```text
取得录制的 flow/detail
        ↓
worksheet-flow-detail 查询最新成功的 UPDATE_PROBLEMS
        ↓
覆盖 problem1Id/problem2Id 及名称
        ↓
页面继续显示“航变退款”
```

如果没有这层处理，刷新后页面会重新显示参考工单原来的“退票”，学员刚才的操作看起来就消失了。

### 6.4 动态日志不会修改原始录制日志

```text
录制日志基线
    +
training_operation_log 中的学员操作
    +
外部沟通记录
    =
本次返回给页面的日志列表
```

例如学员保存备注后，`flow-log-list` 根据 Operation 临时生成“保存备注”日志，再合并到响应中。

原始 Snapshot 不会被修改；重复刷新也不会反复写入 Operation。后置处理器只根据已经保存的数据稳定重建响应。

> [!tip] 准确定义
> 页面状态恢复就是：**以 Snapshot 作为页面基础状态，以 Operation 作为学员训练期间的增量事件，通过 Replay Mock 后置处理器重建页面当前状态。**

---

## 七、完整案例：学员执行关单

学员提交：

```text
POST /callcenter/flow/submit
buttonEnum=close
lastRemark=已与用户确认处理方案
```

### 第一步：Mutation 推进阶段

Mutation 识别 `buttonEnum=close`，把状态推进到 `CLOSE`。如果已经处于 `CLOSE`，则保持当前状态；不会退回更早 Action。

### 第二步：选择接口响应

- `CLOSE` Snapshot 中有该接口：返回真实录制响应；
- 命中 Replay Mock：执行覆盖、兜底或 Handler；
- 没有 Replay Mock 但有 Snapshot：仍然可以正常回放。

### 第三步：Operation 保存学员操作

Operation 把请求识别为 `CLOSE`，向 `training_operation_log` 写入：

```text
operator = CLOSE
request_params = 学员本次提交内容
snapshot_request_params = 参考工单请求内容
response_params = 本次回放响应
```

### 第四步：刷新后恢复结果

- 工单详情先使用 Snapshot，再叠加当前训练状态；
- 工单日志根据 `CLOSE` Operation 生成学员本次关单日志；
- 原始录制数据保持不变。

```text
Mutation：把状态推进到 CLOSE
Replay Mock：决定关单请求和后续查询如何返回
Operation：记录学员确实执行了关单，以及提交了什么
```

---

## 八、面试表达

> 我们把回放系统拆成三类配置和两类核心运行数据。Mutation 配置负责识别改变业务状态的请求，在录制后把原始 HTTP 流切分成多个 Action，在训练时复用同一规则推进当前 Action。每个 Action 保存的不是单个触发接口，而是该阶段完整可见的接口 Snapshot；后一个 Action 继承前一个阶段，同接口由最新响应覆盖。状态推进允许跳过中间 Action，但只进不退。
>
> Replay Mock 配置不是回放接口白名单。普通接口只要当前 Action 中存在 Snapshot，即使没有 Replay Mock 规则也能返回录制响应。Replay Mock 只处理特殊策略：PRE_RECORD 用固定配置覆盖录制；POST_RECORD 优先保留录制，再通过静态数据兜底或后置处理叠加训练状态；MOCK_HANDLE 则由训练后端完全接管，例如真实文件上传。
>
> Operation 配置是一套静态的学员操作识别规则，配置文件本身不保存训练数据。请求命中规则后，系统把学员实际请求、参考录制请求和本次响应写入 `training_operation_log`。`compareFields` 用于比较存在标准答案的关键参数，`evidenceFields` 用于保留备注、节点等没有唯一答案的现场证据。
>
> 页面刷新时，我们以录制 Snapshot 作为基础状态，以 Operation 作为学员操作增量，再由 Replay Mock 后置处理器重建当前页面。这样既保留真实系统的完整响应结构，又能持续展示学员自己修改的分类、附件、预约时间和操作日志，而且不会污染原始录制数据。

---

## 九、最后记住这组对应关系

```text
Mutation       → 业务阶段规则
Snapshot       → 参考工单录制数据
Replay Mock    → 接口响应策略
Operation Rule → 学员操作识别规则
Operation Log  → 学员实际操作数据
Post Handler   → Snapshot + Operation 的页面状态重建器
```
