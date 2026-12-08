## 口述框架：机票查询 MCP 封装开发

以下保留原题标题，正文按实现职责整理；本轮未重新核验项目代码。

### 开场定位（30秒）

将内部国内直飞机票查询封装为 `flight_search` 工具，供 MCP 客户端接入；范围为查询与购票跳转链接，不执行出票。

---

### 第一部分：MCP 协议接入层

职责：接收 MCP 请求，经 SDK 分发到已注册工具。

1. 暴露一个 HTTP 接口：POST /qunar/mcp，这是所有 AI 客户端的统一入口

2. 接入官方 MCP Java SDK：用 McpStatelessSyncServer 来处理 initialize、tools/list、tools/call 三个标准方法，不需要自己手写协议分发

3. 写一个传输桥接类（McpStatelessTransportBridge）：把 HTTP 请求体转给 SDK，再把 SDK 的响应写回 HTTP

4. 写服务注册配置类（McpSdkServerConfig）：在这里声明服务名、版本，并把 flight_search 工具注册进去，定义它的入参 schema（出发城市、到达城市、日期，三个必填项）

---

### 第二部分：鉴权与开关

在请求进入工具逻辑之前，需要做两层拦截：

1. Token 鉴权：支持 X-MCP-Auth Header 或 Authorization: Bearer 两种方式，Token 固定配置在服务端，失败返回 JSON-RPC -32001 unauthorized

2. 服务开关：通过配置项 mcp.external.access.switch 控制，关闭时直接返回 -32002 mcp service disabled

---

### 第三部分：flight_search 工具的核心服务层

核心服务类： FlightMcpService：

参数校验

- 三个入参不能为空

- 日期必须符合 yyyy-MM-dd 格式

- 调 FlightGatewayService 解析城市别名，判断是否为国内站点（非中国/China/CN 的都拒掉），只支持国内航线

请求下游

- 调内部的 third_channel/search 接口（地址和超时都通过配置项控制），传出发城市、到达城市、日期，以及固定的业务参数（离线请求标识、来源标签等）

结果过滤

- 只保留"直飞"分组（DIRECT_FLIGHT），中转分组整体丢掉

- 过滤掉 PTrip 航班

- 过滤掉共享航班（codeshare）

---

### 第四部分：字段映射与转换

`FlightMcpConverter` 将下游响应转换为统一结果：

- 顶层：出发城市、到达城市、日期、航班总数

- 每条航班：航班号、出发/到达机场（含航站楼）、出发/到达时间、飞行时长、价格、航司名称、航司 logo URL、是否经停、跨天描述

- 每条航班生成一个 jumpUrl（去哪儿 App 跳转链接），格式是 qunarphone://flight/ota?...，里面包含城市、日期、航班号、价格等，供用户点击直接购票

---

### 第五部分：返回格式

成功时同时返回两份内容（兼容不同客户端）：

- content[0].text：结果的 JSON 字符串（Cursor 等偏文本的客户端读这个）

- structuredContent：同一份结果的结构化对象（支持结构化输出的客户端读这个）

错误时区分两类：

- 参数错误（城市不合法、日期格式错等）：isError: true + 明确错误文案

- 运行时错误（下游挂了、数据解析失败）：isError: true + internal error

---

### 一句话总结给对方

[[#第一部分：MCP 协议接入层|接入]] → [[#第二部分：鉴权与开关|鉴权]] → [[#第三部分：flight_search 工具的核心服务层|调用与过滤]] → [[#第四部分：字段映射与转换|转换]] → [[#第五部分：返回格式|结果与错误]]。
