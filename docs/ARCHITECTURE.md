# 通用 2C 多智能体平台架构设计

> 版本: v1.0 | 日期: 2026-06-10 | 状态: 设计阶段

---

## 一、设计目标

面向 C 端用户的多智能体服务平台。用户拥有专属 Buddy Agent（用户Agent），平台提供多个业务领域的专家 Agent，由系统统一调度，为用户提供多领域的智能服务。

**无具体业务领域限制**：专家 Agent 的业务领域由后台配置决定，平台本身不绑定任何特定行业。

---

## 二、核心概念

| 概念 | 说明 |
|------|------|
| 用户 Agent (Buddy) | 每个用户拥有一个 Buddy Agent，负责理解用户需求、维护用户画像、路由到对应领域的专家 Agent |
| 专家 Agent | 按业务领域划分，由后台管理。每个领域可配置多个专家 Agent 实例，全部为 AI Agent（无真人专家） |
| 系统调度 Agent | 内部 Agent，不负责任何用户可见的业务逻辑。负责审核路由决策、Session 管理 |
| 程序编排层 | 程序代码层，负责所有 Agent 调用链路的编排、上下文收集、队列管理 |

**关键约束**：
- Agent 之间**禁止直接互相调用**，所有调用由程序代码统一编排
- 所有通信（Agent 间请求/响应、系统事件）通过 NSQ 消息队列传递
- 每个 Agent 仅能访问自己的记忆，跨 Agent 记忆隔离

---

## 三、系统架构

![系统架构图](diagrams/png/01-system-architecture.png)

### 3.1 分层职责

| 层 | 职责 | 关键组件 |
|----|------|----------|
| 前端 | UI渲染、用户交互 | Buddy 聊天 UI、后台管理 |
| API 网关 | 认证鉴权、限流、请求路由、审计 | Gin/中间件链 |
| 业务层 | Buddy 生命周期管理、交互次数校验、请求编排调度、上下文收集 | Router + RateLimiter + Context Builder |
| NSQ 队列 | 所有通信的统一消息通道，防重启丢失和高峰压力 | nsqd + nsqlookupd |
| 系统 Agent | 统一调度、Session 管理、路由审核、匹配引擎 | Dispatcher + Router + Matcher |
| Agent 实例 | 各类型 Agent 的业务逻辑（Buddy 仅在交互期间留存，非长驻） | User Buddy(临时) / Expert Agents |
| Agent 引擎 | 底层能力：Session、记忆、Skill、模型适配 | Engine 核心模块 |
| 数据层 | MongoDB 持久化 + NSQ 消息队列 | MongoDB collections + NSQ topics |

---

## 四、Agent 调用模型

### 4.1 程序编排调用链

Agent 之间**严禁直接相互调用**，所有调用链路由程序代码统一编排。

![Agent调用模型](diagrams/png/02-agent-call-flow.png)

**流程**：

1. 用户提问 → API 网关 → 业务层
2. 业务层：校验交互次数 → 创建/获取 Buddy Session → 收集用户上下文
3. 程序调用 UserAgent 处理用户问题 → 生成结构化请求
4. 程序收集上下文 → 调用 SystemAgent 审核（需要专家？哪个领域？）
5. SystemAgent 返回决策（NeedExpert=true, Domain="finance", AgentID="..."）
6. 程序 Publish → Topic `agent.finance` → ExpertAgent Subscribe 消费
7. ExpertAgent 处理 → Publish 响应 Topic → 程序 Subscribe 消费
8. 程序汇总结果 → 返回用户 Buddy

### 4.2 核心原则

| 原则 | 说明 |
|------|------|
| Agent 不互调 | 任何时候 Agent 不直接调用另一个 Agent，防止循环/token 无限消耗 |
| 程序统一编排 | 调用链路（UserAgent → SystemAgent → ExpertAgent）由程序代码控制 |
| SystemAgent 审核 | SystemAgent 判断是否需要专家、指定领域和 Agent，但不负责实际调用 |
| 全队列通信 | Agent 间请求/响应均通过 NSQ Topic 异步传递，削峰填谷 |
| Agent 无状态 | 所有 Agent 无状态运行，由程序按需调用，不长期驻留内存 |

### 4.3 Buddy 生命周期

用户 Buddy Agent **仅在交互期间留存**，非长驻进程：

- **创建**：用户发起对话 → 业务层创建 Buddy Session
- **活跃**：交互进行中，Session 持有用户画像和对话上下文
- **超时释放**：N 分钟无活动 → 压缩记忆 → 释放 Session 资源
- **重新激活**：用户再次对话 → 从 MongoDB 恢复压缩记忆 → 重建 Session

---

## 五、Agent 统一模块

所有 Agent（UserAgent / ExpertAgent / SystemAgent）使用**统一封装的基类模块**，核心机制对齐复用。

![模块目录结构](diagrams/png/06-module-tree.png)

| 机制 | 复用方式 | 说明 |
|------|----------|------|
| Session 管理 | `engine/session/` | 统一创建/隔离/归档，每 Session 独立 goroutine+channel |
| 记忆压缩 | `engine/memory/` | 短期→LLM 压缩→长期摘要，MongoDB 持久化 |
| RAG 检索 | `engine/memory/retriever.go` | 语义检索 + 关键词匹配 |
| Skill 调用 | `engine/skill/` | MCP 协议统一注册与调度 |
| 模型适配 | `engine/provider/` | 统一 Anthropic/OpenAI 接口适配 |

---

## 六、Agent 记忆隔离

![Agent记忆隔离](diagrams/png/03-agent-isolation.png)

| 规则 | 说明 |
|------|------|
| 记忆归属 | 每个 Agent 仅记录和查询**属于自己的记忆** |
| 跨 Session | 同一 Agent 可跨 Session 检索自身记忆（同一 user_id 下多轮对话） |
| 跨 Agent | **严禁**互访记忆（UserAgent 无法读取 ExpertAgent 的记忆） |
| 隔离控制 | 由程序根据 `agent_uuid` 硬编码控制，**不允许 Agent 模型自行指定** |

**实现**：

```go
type MemoryStore struct {
    agentUUID string  // 归属Agent标识，由程序注入，不可变
}

func (m *MemoryStore) Save(ctx context.Context, entry *MemoryEntry) error {
    entry.AgentUUID = m.agentUUID  // 强制归属
    return m.coll.InsertOne(ctx, entry)
}

func (m *MemoryStore) Query(ctx context.Context, filter bson.M) ([]*MemoryEntry, error) {
    filter["agent_uuid"] = m.agentUUID  // 强制隔离过滤
    cursor, _ := m.coll.Find(ctx, filter)
    // ...
}
```

---

## 七、NSQ 消息队列

所有通信通过 NSQ 消息队列传递，防止系统重启后请求丢失，同时利用队列削峰填谷应对流量高峰。

**选型理由**：
- **Go 原生**：NSQ 本身由 Go 编写，`go-nsq` 客户端与 Go 生态无缝集成
- **轻量部署**：单一二进制，无运行时依赖，Docker Compose 一行起
- **运维友好**：自带 nsqadmin 管理 UI，配置简单
- **稳定成熟**：v1.3.0（2024-12），Bitly 生产验证多年，已进入稳定维护阶段

![NSQ队列设计](diagrams/png/04-nsq-queue.png)

### 7.1 Topic 设计

| 业务 | Topic | 说明 |
|------|-------|------|
| Agent 通信 | `agent.{domain}` | 按业务领域隔离，如 `agent.finance`、`agent.legal`、`agent.health` |
| 系统事件 | `system.event` | 全局事件：Session 回收、定时建议、审计通知 |

### 7.2 为什么走队列

| 原因 | 说明 |
|------|------|
| 防丢失 | 消息先入 NSQ 再消费，NSQ 默认持久化到磁盘，系统重启后消息仍在 |
| 削峰填谷 | Publish/Subscribe 速率解耦，NSQ 内存+磁盘双缓冲应对瞬时高并发 |
| 可观测 | nsqadmin Web UI 实时查看 Topic/Channel 深度、消费者状态 |

### 7.3 Go 客户端接口

```go
import "github.com/nsqio/go-nsq"

// 生产者
type MessageProducer struct {
    producer *nsq.Producer
}

func (p *MessageProducer) Publish(topic string, msg []byte) error {
    return p.producer.Publish(topic, msg)
}

// 消费者
type MessageConsumer struct {
    consumer *nsq.Consumer
}

func NewConsumer(topic, channel string, handler nsq.Handler) (*MessageConsumer, error) {
    cfg := nsq.NewConfig()
    cfg.MaxInFlight = 10  // 并发消费上限，削峰控制
    consumer, err := nsq.NewConsumer(topic, channel, cfg)
    if err != nil {
        return nil, err
    }
    consumer.AddHandler(handler)
    return &MessageConsumer{consumer: consumer}, nil
}

func (c *MessageConsumer) Connect(nsqlookupdAddr string) error {
    return c.consumer.ConnectToNSQLookupd(nsqlookupdAddr)
}
```

### 7.4 消息格式

```go
type Message struct {
    ID        string            `json:"id"`        // UUID
    Type      string            `json:"type"`      // agent_req | agent_resp | system_event
    Domain    string            `json:"domain"`    // 业务领域标签
    From      string            `json:"from"`      // 发送者 agent_uuid
    To        string            `json:"to"`        // 接收者 agent_uuid
    Content   string            `json:"content"`   // 消息体
    Metadata  map[string]string `json:"metadata"`  // 扩展元数据
    Timestamp int64             `json:"timestamp"` // Unix毫秒
}
```

### 7.5 系统事件广播

系统事件需要多个消费者各自独立消费同一消息。NSQ 的 Channel 机制原生支持：同一 Topic 下每个 Channel 获得全量消息副本。

| Channel | 消费者 | 职责 |
|---------|--------|------|
| `session-mgr` | Session Manager | 回收过期 Session |
| `matcher` | Matcher | 触发定时匹配/建议推送 |
| `audit` | Audit Logger | 审计记录 |

---

## 八、Docker Compose 部署

### 8.1 NSQ 服务栈

```yaml
version: '3'
services:
  nsqlookupd:
    image: nsqio/nsq:v1.3.0
    command: /nsqlookupd
    ports:
      - "4160:4160"
      - "4161:4161"

  nsqd:
    image: nsqio/nsq:v1.3.0
    command: /nsqd --lookupd-tcp-address=nsqlookupd:4160 --data-path=/data
    depends_on:
      - nsqlookupd
    ports:
      - "4150:4150"
      - "4151:4151"
    volumes:
      - nsq_data:/data

  nsqadmin:
    image: nsqio/nsq:v1.3.0
    command: /nsqadmin --lookupd-http-address=nsqlookupd:4161
    depends_on:
      - nsqlookupd
    ports:
      - "4171:4171"

volumes:
  nsq_data:
```

### 8.2 完整服务栈

| 服务 | 镜像 | 端口 |
|------|------|------|
| nsqlookupd | nsqio/nsq:v1.3.0 | 4160 (TCP), 4161 (HTTP) |
| nsqd | nsqio/nsq:v1.3.0 | 4150 (TCP), 4151 (HTTP) |
| nsqadmin | nsqio/nsq:v1.3.0 | 4171 (Web UI) |
| mongodb | mongo:7 | 27017 |
| go-app | 自构建 | 8080 (API) |

```bash
# 启动全部服务
docker-compose up -d

# 查看状态
docker-compose ps
curl http://localhost:4161/ping   # nsqlookupd
curl http://localhost:4171         # nsqadmin Web UI

# 停止
docker-compose down
```

### 8.3 NSQ vs Redis 对比

| 维度 | NSQ | Redis List |
|------|-----|------------|
| 语言生态 | Go 原生，`go-nsq` 客户端 | Go 通过 `go-redis`，需额外部署 |
| 持久化 | 默认磁盘持久化 | 需配置 AOF/RDB |
| 消费模式 | Pub/Sub + Channel 多副本 | LPUSH/BRPOP 单消费者 |
| 管理 UI | nsqadmin 内置 | 需额外工具 |
| 部署复杂度 | 3 容器（lookupd + nsqd + admin） | 1 容器 |
| 适用场景 | Go 微服务消息队列 | 通用缓存 + 轻量队列 |

---

## 九、专家 Agent 领域模型

### 8.1 多领域架构

专家 Agent 按业务领域组织，领域由后台动态配置，平台不绑定任何固定领域。

![专家领域模型](diagrams/png/05-expert-domain.png)

### 8.2 领域配置

```json
{
  "domain_id": "uuid",
  "name": "金融咨询",
  "code": "finance",
  "description": "提供投资、理财、保险等金融领域咨询服务",
  "tags": ["投资", "理财", "保险", "基金"],
  "expert_agents": [
    {
      "agent_id": "uuid",
      "name": "Finance-Expert-01",
      "model": "gpt-4o",
      "system_prompt": "你是一位资深金融顾问...",
      "knowledge_base_ids": ["kb-f001", "kb-f002"],
      "priority": 1,
      "is_active": true
    }
  ],
  "created_at": "ISODate",
  "updated_at": "ISODate"
}
```

### 8.3 路由规则

SystemAgent 审核用户意图 → 匹配领域标签 → 选择专家 Agent

| 匹配维度 | 说明 |
|----------|------|
| 语义匹配 | SystemAgent 分析用户问题语义 → 匹配最相关领域 |
| 标签匹配 | 用户问题关键词 → 匹配领域标签 |
| 负载均衡 | 同领域多 Agent 实例间按优先级+当前负载分配 |
| 兜底 | 无法匹配时，使用通用领域 Agent（默认配置） |

---

## 十、数据库设计（MongoDB）

### 9.1 集合清单

| 集合 | 用途 |
|------|------|
| `users` | 用户基本信息 |
| `user_profiles` | 用户画像（系统自动构建+用户手动编辑） |
| `domains` | 业务领域定义 |
| `expert_agents` | 专家 Agent 配置 |
| `sessions` | Session 管理 |
| `chat_history` | 对话记录 |
| `memory_summary` | 记忆压缩摘要 + 向量 |
| `knowledge_base` | 知识库条目 |
| `tags` | 标签定义 |
| `kb_tag_relations` | 知识库-标签关联 |
| `user_feedback` | 用户反馈记录 |
| `audit_logs` | 审计日志 |
| `rate_limit_config` | 交互次数限额配置 |

### 9.2 核心 Schema

#### users
```json
{
  "_id": "ObjectId",
  "email": "string (unique)",
  "password_hash": "string",
  "subscription_tier": "free | premium",
  "profile": { "name": "string", "avatar": "string" },
  "created_at": "ISODate",
  "updated_at": "ISODate"
}
```

#### domains
```json
{
  "_id": "ObjectId",
  "domain_id": "string (UUID, unique)",
  "name": "string",
  "code": "string (unique)",
  "description": "string",
  "tags": ["ObjectId (ref: tags)"],
  "is_active": "bool",
  "created_at": "ISODate",
  "updated_at": "ISODate"
}
```

#### expert_agents
```json
{
  "_id": "ObjectId",
  "agent_id": "string (UUID, unique)",
  "domain_id": "string (ref: domains.domain_id)",
  "name": "string",
  "model": "string",
  "system_prompt": "string",
  "knowledge_base_ids": ["ObjectId"],
  "priority": "int",
  "max_concurrency": "int",
  "is_active": "bool",
  "total_requests": "int",
  "avg_response_time_ms": "int",
  "created_at": "ISODate",
  "updated_at": "ISODate"
}
```

#### user_profiles
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId (ref: users, unique)",
  "agent_uuid": "string",
  "attributes": "object",           // 动态字段，由 Agent 对话逐步填充
  "interests": ["string"],          // 用户兴趣领域
  "recent_topics": ["string"],
  "embedding": ["float[]"],
  "updated_at": "ISODate"
}
```

#### chat_history
```json
{
  "_id": "ObjectId",
  "session_id": "string (ref: sessions.session_id)",
  "agent_uuid": "string",
  "seq": "int",
  "role": "system | user | assistant | tool",
  "content": "string",
  "tool_calls": [{ "name": "string", "arguments": "object" }],
  "timestamp": "ISODate"
}
```

---

## 十一、API 设计

### 10.1 用户端 API

```
POST   /api/auth/register          # 注册
POST   /api/auth/login             # 登录 → JWT

POST   /api/buddy/chat             # 发送消息 (SSE 流式)
GET    /api/buddy/history          # 历史记录 (?before=ts&limit=50)

GET    /api/user/profile           # 获取画像
PUT    /api/user/profile           # 更新画像

POST   /api/feedback               # 提交反馈 {rating, comment, session_id}
```

### 10.2 管理端 API

```
# 领域管理
POST   /api/admin/domains          # 创建领域
GET    /api/admin/domains          # 领域列表 (?page=&size=)
PUT    /api/admin/domains/:id      # 更新
DELETE /api/admin/domains/:id      # 删除

# 专家 Agent 管理
POST   /api/admin/experts          # 创建专家 Agent
GET    /api/admin/experts          # 列表 (?domain=&status=&page=&size=)
PUT    /api/admin/experts/:id      # 更新（含 system_prompt、model 等）
DELETE /api/admin/experts/:id      # 下线

# 知识库管理
POST   /api/admin/kb/documents     # 添加
GET    /api/admin/kb/documents     # 列表 (?domain=&tag=&q=&page=&size=)
PUT    /api/admin/kb/documents/:id # 更新
DELETE /api/admin/kb/documents/:id # 删除

# 标签管理
POST   /api/admin/tags             # 创建
GET    /api/admin/tags             # 列表
PUT    /api/admin/tags/:id         # 更新
DELETE /api/admin/tags/:id         # 删除

# 限额管理
GET    /api/admin/rate-limit       # 查询配置
PUT    /api/admin/rate-limit       # 更新配置

# 审计
GET    /api/admin/audit-logs       # 查询
GET    /api/admin/stats            # 统计概览
```

### 10.3 SSE 流式响应

```
HTTP 200
Content-Type: text/event-stream

data: {"type":"thinking","content":"正在分析你的问题..."}

data: {"type":"text","content":"根据你的情况，我建议..."}

data: {"type":"done","session_id":"xxx","usage":{"input":120,"output":300}}
```

---

## 十二、扩展性设计

| 维度 | 设计 |
|------|------|
| 新增领域 | 后台创建 domain → 配置 expert_agent → 关联知识库 → 立即可用，无需改代码 |
| 新增 Agent | 后台创建 expert_agent → 指定 model、system_prompt、领域 → 队列自动消费 |
| 模型切换 | expert_agent.model 字段配置，支持不同 Agent 使用不同模型 |
| Skill 扩展 | MCP 协议注册新 Skill，所有 Agent 统一调用 |
| 知识库扩展 | 按领域隔离，支持向量检索 + 标签匹配 |
| 水平扩展 | Agent 无状态 + NSQ 队列解耦，可任意增加 Agent 实例 |

---

## 十三、关键技术风险

| 风险 | 缓解措施 |
|------|----------|
| 领域匹配不准 | SystemAgent 审核机制 + 用户确认环节 + 兜底通用 Agent |
| 高峰流量冲击 | NSQ 队列削峰 + Agent 实例按负载动态扩展 |
| 记忆压缩质量 | 先做 token 计数+简单摘要，后续迭代加向量检索 RAG |
| 多领域知识冲突 | 专家 Agent 知识库按领域隔离，SystemAgent 路由审核 |
| Agent 响应延迟 | 队列超时告警 + Agent 并发上限控制 + 降级返回通用 Agent 结果 |
