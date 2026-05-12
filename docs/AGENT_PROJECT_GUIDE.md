# FastAPI + LangGraph 旅行规划 Agent 项目学习文档

这份文档面向第一次上手 Agent 应用项目的同学。目标不是只告诉你“怎么跑”，而是让你能把代码从入口读到核心逻辑，并能在面试里讲清楚这个项目的架构、调用链、关键技术点和可改进空间。

## 1. 项目一句话介绍

这是一个基于 FastAPI、LangGraph、LangChain、PostgreSQL、Redis、RAG 和 MCP 的旅行规划 Agent 后端项目。

用户注册登录后，可以创建会话，通过 SSE 流式接口和旅行规划 Agent 对话。Agent 会按“需求收集 -> 目的地推荐 -> 交通规划 -> 住宿规划 -> 餐饮规划 -> 行程生成 -> 预算汇总 -> Markdown 报告生成”的流程，调用工具、检索知识库、查询外部 MCP 服务，并把对话状态和用户长期偏好持久化。

## 2. 你应该先掌握的主线

初学者不要一开始陷进每个 Prompt 和每个工具细节。先抓住这条线：

1. `app/main.py` 创建 FastAPI 应用，并在启动时初始化 Checkpointer、Store、MCP。
2. `app/api/v1/users.py` 负责注册、登录和 JWT 鉴权。
3. `app/api/v1/conversations.py` 负责创建和管理会话。
4. `app/api/v1/chat.py` 提供 SSE 流式聊天接口。
5. `app/agents/handoffs/travel_agent.py` 创建主旅行 Agent。
6. `app/core/state.py` 定义 Agent 的状态结构和规划步骤。
7. `app/core/middleware.py` 与 `app/agents/handoffs/step_config.py` 根据当前步骤动态切换 Prompt 和工具。
8. `app/tools/state_transition.py` 里的工具负责推进或回退旅行规划状态。
9. `app/rag/*` 提供目的地知识库检索。
10. `app/mcp_core/*` 提供外部实时工具接入。
11. `app/core/checkpointer.py` 和 `app/core/store.py` 分别负责短期状态和长期记忆。

## 3. 本地运行方式

当前项目已经在本机跑通过。建议从项目根目录执行：

```powershell
cd D:\PY1\FastAPIProject9\FastAPIProject9
.\.venv-run\Scripts\python.exe -m app.run
```

启动成功后访问：

- 健康检查：http://127.0.0.1:8000/
- Swagger 文档：http://127.0.0.1:8000/docs

注意：不要用下面这个命令启动：

```powershell
python app\run.py
```

原因是直接运行文件时，Python 的模块搜索路径可能找不到顶层 `app` 包。用 `python -m app.run` 会按包模块方式启动，更稳定。

如果你用 `curl` 测试本地接口，并且机器上配置了系统代理，建议加上：

```powershell
curl.exe --noproxy "*" http://127.0.0.1:8000/
```

## 4. 运行依赖和环境注意事项

项目依赖这些基础服务：

- PostgreSQL：业务表、LangGraph Checkpointer、LangGraph Store 都依赖它。
- Redis：项目配置中存在 Redis，当前本地 Redis 没有密码，所以 `.env` 里 `REDIS_PASSWORD` 应为空。
- 大模型 API：通过 OpenAI 兼容接口调用通义千问，配置来自 `.env`。
- MCP 外部服务：例如高德、12306、航班、酒店等，依赖对应 API key 和网络。
- RAG 本地向量库：使用 Chroma，数据位于 `data/vectorstore`。

`.env` 中比较关键的配置：

```text
DASHSCOPE_API_KEY=...
QWEN_MODEL_NAME=...
QWEN_BASE_URL=...
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=5432
POSTGRES_DB=travel
POSTGRES_USER=...
POSTGRES_PASSWORD=...
REDIS_PASSWORD=
AMAP_API_KEY=...
TAVILY_API_KEY=...
```

数据库初始化脚本：

```powershell
.\.venv-run\Scripts\python.exe -m scripts.init_db
```

当前本机环境里 `pgvector` 扩展没有安装，所以初始化到 `CREATE EXTENSION vector` 时会报错。但主应用已经可以启动，用户表、会话表、消息表、Checkpointer 表、Store 表均已创建。这个问题主要影响基于 PostgreSQL 向量能力的扩展搜索，不影响 Chroma 版 RAG 主流程。

## 5. 总体架构

```mermaid
flowchart TD
    U["用户 / 前端"] --> API["FastAPI"]
    API --> Auth["JWT 鉴权"]
    API --> Conv["会话管理"]
    API --> Chat["SSE 聊天接口"]
    Chat --> Agent["Travel Agent"]
    Agent --> LLM["通义千问 ChatOpenAI 兼容接口"]
    Agent --> Tools["业务工具"]
    Agent --> CP["PostgreSQL Checkpointer"]
    Agent --> Store["PostgreSQL Store 长期记忆"]
    Tools --> RAG["RAG 知识库"]
    Tools --> MCP["MCP 实时工具"]
    Tools --> DB["业务数据库"]
    RAG --> Chroma["Chroma 向量库"]
    MCP --> Weather["天气/搜索/地图/火车/航班/酒店"]
```

你可以这样理解这个系统：

- FastAPI 是“外壳”：负责 HTTP、鉴权、数据库会话、SSE 输出。
- Agent 是“大脑”：决定下一步问什么、调用什么工具、如何回复用户。
- Tools 是“手脚”：真正修改状态、查数据、查天气、查交通、生成报告。
- Checkpointer 是“短期记忆”：保存某个会话当前聊到哪一步。
- Store 是“长期记忆”：保存用户偏好、去过哪里、饮食禁忌等跨会话信息。
- RAG 是“资料库”：从本地目的地文档中找知识。
- MCP 是“外部能力插座”：统一接入天气、搜索、酒店、地图等外部工具。

## 6. 目录结构说明

| 路径 | 作用 |
| --- | --- |
| `app/main.py` | FastAPI 应用入口，注册路由，初始化生命周期资源 |
| `app/run.py` | 本地启动脚本，封装 uvicorn 启动逻辑 |
| `app/config.py` | 读取 `.env` 配置 |
| `app/api/v1/users.py` | 用户注册、登录、获取当前用户 |
| `app/api/v1/conversations.py` | 会话 CRUD |
| `app/api/v1/chat.py` | SSE 流式聊天接口 |
| `app/models/*` | SQLAlchemy 数据库模型 |
| `app/schemas/*` | Pydantic 请求/响应模型 |
| `app/core/state.py` | Agent 状态结构和规划步骤 |
| `app/core/middleware.py` | 根据当前步骤动态注入 Prompt 和工具 |
| `app/core/checkpointer.py` | LangGraph PostgreSQL Checkpointer |
| `app/core/store.py` | LangGraph PostgreSQL Store 和长期记忆服务 |
| `app/agents/handoffs/travel_agent.py` | 主旅行 Agent 创建逻辑 |
| `app/agents/handoffs/step_config.py` | 每个规划步骤的 Prompt、工具、依赖配置 |
| `app/tools/state_transition.py` | 推进流程、回退流程、生成报告等状态工具 |
| `app/tools/router_query.py` | 目的地信息查询工具 |
| `app/tools/transport_query.py` | 交通方案查询工具 |
| `app/tools/memory_tools.py` | 用户长期记忆更新工具 |
| `app/tools/mcp_tools.py` | MCP 工具筛选和分类 |
| `app/rag/*` | RAG 文档加载、切分、检索、重排、Pipeline |
| `app/mcp_core/*` | MCP 客户端、自建 MCP Server、适配器 |
| `scripts/init_db.py` | 数据库初始化 |
| `scripts/init_rag.py` | RAG 知识库初始化 |
| `data/documents/destinations` | 目的地 Markdown 知识文档 |
| `data/vectorstore` | Chroma 向量库持久化目录 |
| `tests/*` | API、Agent、MCP、RAG 相关测试 |

## 7. FastAPI 启动过程

入口文件是 `app/main.py`。

FastAPI 创建时传入 `lifespan`：

```python
app = FastAPI(
    title="LangGraph 旅行规划系统",
    description="企业级多 Agent 旅行规划服务",
    version="1.0.0",
    lifespan=lifespan
)
```

`lifespan` 启动顺序：

1. 初始化 `checkpointer_lifespan()`。
2. 初始化 `store_lifespan()`。
3. 初始化 `MCPClientManager.get_instance()`。
4. 应用运行。
5. 应用关闭时释放 MCP、Store、Checkpointer 连接资源。

为什么这些资源要在启动时初始化？

- Checkpointer 和 Store 都需要数据库连接池，不适合每次请求都重新创建。
- MCP 工具加载可能比较慢，提前加载能避免第一次聊天时卡顿。
- 全局资源统一放在 lifespan 中，便于关闭时清理连接。

## 8. API 路由层

项目注册了三个主要路由：

```python
app.include_router(users.router, prefix="/api/v1")
app.include_router(conversations.router, prefix="/api/v1")
app.include_router(chat.router, prefix="/api/v1")
```

### 8.1 用户注册登录

文件：`app/api/v1/users.py`

核心职责：

- `POST /api/v1/users/register`：注册用户，密码 bcrypt 哈希后入库，返回 JWT。
- `POST /api/v1/users/login`：校验用户名和密码，返回 JWT。
- `GET /api/v1/users/me`：通过 JWT 获取当前用户。

鉴权依赖在 `app/api/dependencies.py`：

1. 从 HTTP Bearer Token 里取 JWT。
2. 调用 `decode_access_token` 解码。
3. 读取 `sub` 字段作为用户 ID。
4. 查询数据库确认用户存在。

面试时可以这样说：

> 这个项目用 JWT 做无状态登录认证。FastAPI 通过依赖注入 `Depends(get_current_user)` 在需要登录的接口里自动完成身份解析和用户查询。

### 8.2 会话管理

文件：`app/api/v1/conversations.py`

会话表 `Conversation` 和用户表 `User` 是一对多关系：一个用户可以有多个旅行规划会话。

会话的意义不仅是保存聊天历史，更重要的是作为 LangGraph 的 `thread_id`。也就是说，同一个 `conversation_id` 会对应同一条 Agent 状态时间线。

### 8.3 SSE 聊天接口

文件：`app/api/v1/chat.py`

核心接口：

```text
POST /api/v1/chat/stream/{conversation_id}
```

它返回 `StreamingResponse`，媒体类型是：

```text
text/event-stream
```

请求流程：

1. 通过 JWT 获取当前用户。
2. 校验这个 `conversation_id` 是否属于当前用户。
3. 保存用户消息到 `message` 表。
4. 调用 `create_travel_agent()` 创建 Agent。
5. 用 `agent.astream_events(...)` 获取 LangGraph 事件流。
6. 捕获模型 token，向前端发送 SSE：

```json
{"type": "token", "content": "..."}
```

7. 捕获工具调用事件，向前端发送：

```json
{"type": "tool_call", "tool": "工具名"}
```

8. Agent 完成后保存助手回复。
9. 发送：

```json
{"type": "done"}
```

最关键的一行配置是：

```python
config={
    "configurable": {
        "thread_id": conversation_id
    }
}
```

它告诉 LangGraph：这次对话属于哪个线程。Checkpointer 会用它来恢复和保存该会话的 Agent 状态。

## 9. 从一次用户消息到 Agent 回复的完整调用链

```mermaid
sequenceDiagram
    participant FE as 前端
    participant API as FastAPI chat.py
    participant DB as PostgreSQL
    participant AG as Travel Agent
    participant LLM as Qwen LLM
    participant TOOL as Tools
    participant CP as Checkpointer

    FE->>API: POST /chat/stream/{conversation_id}
    API->>DB: 校验会话归属
    API->>DB: 保存用户消息
    API->>AG: create_travel_agent()
    API->>AG: astream_events(input, thread_id)
    AG->>CP: 读取该会话历史状态
    AG->>LLM: 发送消息 + 当前步骤 Prompt + 可用工具
    LLM-->>AG: 流式 token 或 tool call
    AG->>TOOL: 调用工具推进状态
    TOOL-->>AG: Command(update={...})
    AG->>CP: 保存新状态
    AG-->>API: on_chat_model_stream / on_tool_start
    API-->>FE: SSE token / tool_call
    API->>DB: 保存助手消息
    API-->>FE: done
```

面试时你可以说：

> 聊天接口没有一次性等待 Agent 完成，而是通过 `astream_events` 订阅 LangGraph 的事件流。模型输出 token 时直接推给前端，工具开始调用时也推一个工具事件。这样用户能看到实时输出，体验更像真正的流式 Agent。

## 10. Agent 是怎么创建的

文件：`app/agents/handoffs/travel_agent.py`

主函数：

```python
async def create_travel_agent():
    llm = get_llm()
    all_mcp_tools = await get_all_mcp_tools()
    step_config_middleware = await create_step_config_middleware()
    checkpointer = await get_checkpointer()

    agent = create_agent(
        model=llm,
        tools=all_tools,
        state_schema=TravelState,
        middleware=[step_config_middleware],
        checkpointer=checkpointer,
    )
    return agent
```

这个 Agent 由五部分组成：

| 组成 | 项目代码 | 作用 |
| --- | --- | --- |
| LLM | `get_llm()` | 调用通义千问模型 |
| Tools | `all_tools` | 给 Agent 可执行能力 |
| State | `TravelState` | 保存规划过程中的结构化状态 |
| Middleware | `StepConfigMiddleware` | 根据当前阶段切换 Prompt 和工具 |
| Checkpointer | `get_checkpointer()` | 按会话持久化状态 |

初学者可以把它理解成：

> Agent = 大模型 + 工具列表 + 状态结构 + 记忆系统 + 决策约束。

## 11. TravelState：Agent 的共享工作台

文件：`app/core/state.py`

`TravelState` 是整个 Agent 工作流最重要的数据结构。它继承 LangChain/LangGraph 的 `AgentState`，并扩展了旅行规划需要的字段。

核心字段包括：

| 字段 | 含义 |
| --- | --- |
| `current_step` | 当前规划步骤 |
| `user_requirement` | 用户需求，如出发地、日期、人数、预算、风格 |
| `selected_destination` | 已选择目的地 |
| `destination_options` | 候选目的地 |
| `selected_transport` | 已选择交通方式 |
| `transport_options` | 候选交通方案 |
| `selected_accommodation_types` | 住宿偏好 |
| `selected_food_types` | 餐饮偏好 |
| `itinerary` | 每日行程 |
| `budget` | 预算拆分 |
| `report` | 最终 Markdown 报告 |
| `order_id` | 订单 ID，当前不是主流程 |
| `user_id` | 当前用户 ID |
| `session_id` | 会话 ID |

规划步骤 `PlanningStep` 包括：

```text
requirement_collection
destination_recommendation
transport_planning
accommodation_planning
food_planning
itinerary_generation
budget_summarization
report_generation
order_generation
```

注意：当前主流程是生成 Markdown 报告，即 `report_generation`。`order_generation` 是保留的订单能力，不是这条旅行规划主线的终点。

## 12. 旅行规划状态机

```mermaid
flowchart LR
    A["需求收集"] --> B["目的地推荐"]
    B --> C["交通规划"]
    C --> D["住宿规划"]
    D --> E["餐饮规划"]
    E --> F["行程生成"]
    F --> G["预算汇总"]
    G --> H["Markdown 报告生成"]

    H -.可回退.-> G
    G -.可回退.-> F
    F -.可回退.-> E
    E -.可回退.-> D
    D -.可回退.-> C
    C -.可回退.-> B
    B -.可回退.-> A
```

这个状态机不是写成传统 `if current_step == ...` 的大分支，而是由两部分共同实现：

1. `step_config.py`：定义每个步骤的 Prompt、工具和前置依赖。
2. `state_transition.py`：工具被调用后返回 `Command(update={...})`，更新 `current_step` 和相关字段。

## 13. StepConfigMiddleware：动态切换 Agent 行为

文件：`app/core/middleware.py`

这个中间件会在模型请求前读取当前状态：

- 当前是需求收集，就注入需求收集 Prompt，只允许需求收集相关工具。
- 当前是目的地推荐，就注入目的地推荐 Prompt，只允许目的地、搜索、记忆相关工具。
- 当前是交通规划，就注入交通规划 Prompt，只允许交通查询和回退工具。

这样做的好处：

- 降低大模型乱跳步骤的概率。
- 降低工具选择空间，提高工具调用准确率。
- 每个阶段 Prompt 更聚焦，便于维护。
- 更像真实业务流程，而不是一个万能 Prompt 到底。

面试时可以这样说：

> 这个项目用 Middleware 做阶段控制。它根据 `TravelState.current_step` 动态决定系统提示词和可用工具，相当于用状态机约束 Agent 的行为，让 Agent 在复杂多步骤任务中更稳定。

## 14. 状态推进工具

文件：`app/tools/state_transition.py`

这类工具不是去查外部数据，而是修改 Agent 状态。

典型工具：

| 工具 | 作用 | 下一步 |
| --- | --- | --- |
| `record_requirement_tool` | 记录完整需求 | `destination_recommendation` |
| `select_destination_tool` | 记录目的地 | `transport_planning` |
| `select_transport_tool` | 记录交通方式 | `accommodation_planning` |
| `select_accommodation_tool` | 记录住宿偏好 | `food_planning` |
| `select_food_tool` | 记录餐饮偏好 | `itinerary_generation` |
| `generate_itinerary_tool` | 生成行程 | `budget_summarization` |
| `summarize_budget_tool` | 汇总预算 | `report_generation` |
| `generate_report_tool` | 生成 Markdown 报告 | `report_generation` |

这些工具通常返回：

```python
Command(update={
    "current_step": "next_step",
    "some_field": some_value
})
```

`Command` 是 LangGraph 里用来更新状态的机制。工具调用不是只返回一句文本，而是能直接修改图状态。

### 关于报告和订单的澄清

原项目主流程是用 `generate_report_tool` 生成 Markdown 格式旅行报告。之前如果把主流程改成 `generate_order_tool`，逻辑就会偏离原设计，因为“生成订单”和“生成旅行规划报告”是两种不同业务动作。

现在主流程应保持：

```text
budget_summarization -> report_generation -> generate_report_tool
```

`generate_order_tool` 可以作为额外能力存在，但不应该替换最终报告生成逻辑。

## 15. 回退工具

同样在 `app/tools/state_transition.py`。

用户可能说：

- “预算太贵了，住宿换便宜点。”
- “目的地想换。”
- “交通不要飞机了。”
- “重新规划。”

这时 Agent 需要回到对应步骤。项目提供了多个回退工具：

- `go_back_to_requirement`
- `go_back_to_destination`
- `go_back_to_transport`
- `go_back_to_accommodation`
- `go_back_to_food`
- `go_back_to_itinerary`
- `go_back_to_budget`
- `go_back_to_step`
- `check_current_progress`

回退工具通常会清理后续步骤产生的状态，避免旧数据污染新规划。

面试时可以说：

> 多步骤 Agent 必须考虑回退。这个项目用回退工具把状态退回到某个阶段，并清理后续字段，这比单纯让模型“重新说一遍”更可靠。

## 16. 短期记忆：Checkpointer

文件：`app/core/checkpointer.py`

Checkpointer 使用：

```python
AsyncPostgresSaver
```

作用：保存某个 LangGraph thread 的状态快照。

本项目里：

```python
thread_id = conversation_id
```

所以同一个会话里的多轮聊天可以恢复上一次的状态。例如用户第一轮说预算，第二轮说日期，第三轮确认目的地，Agent 不会忘记前面已经收集过的信息。

相关数据库表包括：

- `checkpoints`
- `checkpoint_blobs`
- `checkpoint_writes`
- `checkpoint_migrations`

面试回答：

> Checkpointer 解决的是会话级短期状态持久化。它保存的是 Agent 工作流状态，不只是普通聊天消息。普通聊天消息存在业务表 `message`，而 LangGraph 的内部状态存在 checkpoint 表。

## 17. 长期记忆：Store

文件：`app/core/store.py`

Store 使用：

```python
AsyncPostgresStore
```

长期记忆和短期记忆不同：

| 类型 | 保存什么 | 生命周期 | 代码 |
| --- | --- | --- | --- |
| 短期记忆 | 当前会话走到哪一步、已选目的地、预算等 | 单个会话 | `checkpointer.py` |
| 长期记忆 | 用户偏好、饮食禁忌、住店偏好、去过哪里 | 跨会话 | `store.py` |

长期记忆的 namespace 设计：

```python
("user_profiles", user_id), key="profile"
("travel_history", user_id), key="history"
```

`UserMemoryService` 提供的能力：

- 获取用户画像。
- 保存用户画像。
- 更新旅行风格偏好。
- 更新饮食禁忌。
- 更新口味偏好。
- 更新住宿偏好。
- 添加已完成旅行记录。
- 把记忆格式化为 Prompt 文本。

`app/tools/memory_tools.py` 把这些能力包装成 Agent 工具。例如用户说“我海鲜过敏”“我喜欢慢节奏旅行”，Agent 可以调用工具把这些偏好写入长期记忆。

## 18. RAG 知识库

RAG 相关文件在 `app/rag` 和 `app/tools/rag_tools.py`。

知识文档位于：

```text
data/documents/destinations
```

当前有：

- `chengdu.md`
- `hangzhou.md`
- `xian.md`

RAG 初始化大致流程：

```mermaid
flowchart TD
    Docs["Markdown 目的地文档"] --> Loader["DocumentLoader"]
    Loader --> Splitter["Parent/Child 切分"]
    Splitter --> Embedding["DashScope Embeddings"]
    Embedding --> Chroma["Chroma 向量库"]
    Chroma --> Pipeline["AdvancedRAGPipeline"]
```

运行时检索流程：

```mermaid
flowchart LR
    Q["用户问题"] --> Opt["查询改写/扩展"]
    Opt --> Hybrid["混合检索 BM25 + 向量"]
    Hybrid --> RRF["RRF 融合排序"]
    RRF --> Rerank["重排"]
    Rerank --> Parent["映射回父文档"]
    Parent --> Reorder["长上下文重排"]
    Reorder --> Ans["返回上下文"]
```

几个关键类：

| 文件 | 类/功能 |
| --- | --- |
| `document_loader.py` | 加载 Markdown 目的地文档 |
| `text_splitter.py` | 父子文档切分 |
| `vectorstore.py` | DashScope Embedding + Chroma |
| `retriever.py` | BM25 + 向量混合检索 |
| `query_optimizer.py` | MultiQuery、HyDE、Query Rewriter |
| `reranker.py` | LLM 重排与长上下文排序 |
| `pipeline.py` | 串联完整 RAG 流程 |
| `tools/rag_tools.py` | 把 RAG 包装成 Agent 工具 |

为什么要父子文档切分？

- 子文档短，适合做向量召回，命中更精确。
- 父文档长，适合给模型作为上下文，信息更完整。
- 所以检索时先召回子文档，再映射回父文档。

面试时可以说：

> 这个项目的 RAG 不是简单向量检索，而是做了查询优化、BM25 和向量混合召回、RRF 融合、重排、父子文档映射和长上下文重排。这样能兼顾关键词匹配和语义匹配，也能减少碎片上下文带来的回答质量问题。

## 19. MCP 工具体系

文件：`app/mcp_core/client.py`

MCP 可以理解为“给 Agent 接外部工具的统一协议”。本项目里 MCP 工具有两类：

1. 自建 stdio MCP Server：
   - `weather`
   - `search`
2. 外部 HTTP/streamable HTTP MCP 服务：
   - 高德地图
   - 12306
   - VariFlight 航班
   - aigohotel 酒店

`MCPClientManager` 是单例，启动时创建：

```python
MultiServerMCPClient(configs)
```

然后调用：

```python
await self._client.get_tools()
```

把 MCP 服务暴露的能力转换成 LangChain 工具，加入 Agent 的工具列表。

`app/tools/mcp_tools.py` 会按工具名称筛选：

- 酒店工具
- 天气工具
- 搜索工具
- 日期工具
- 全部 MCP 工具

这让 `step_config.py` 可以按阶段只开放相关 MCP 工具。例如住宿阶段开放酒店工具，目的地阶段开放搜索和天气工具。

面试时可以说：

> MCP 解决的是工具接入标准化问题。Agent 不需要关心每个外部服务怎么鉴权、怎么请求，只要 MCP 客户端把它们转换成统一的 Tool，Agent 就能调用。

## 20. 目的地和交通子 Agent

### 20.1 目的地 Router

文件：`app/agents/routers/destination_router.py`

它不是简单调用一个工具，而是用 LangGraph StateGraph 做目的地查询路由：

- 先分析用户问题属于哪些类型。
- 再分发给不同节点，例如探索信息、天气信息。
- 最后综合生成目的地报告。

`app/tools/router_query.py` 把它包装成：

```python
query_destination_info(destination, query="")
```

主 Agent 在目的地推荐阶段可以调用它。

### 20.2 交通 Coordinator

文件：`app/agents/subagents/transport_coordinator.py`

交通规划不是单一能力，因为不同交通方式差异很大：

- 飞机：`flight_agent.py`
- 火车：`train_agent.py`
- 自驾：`driving_agent.py`

Coordinator 把这些子 Agent 包装成工具：

- `query_flights_tool`
- `query_trains_tool`
- `plan_driving_route_tool`

主 Agent 通过 `app/tools/transport_query.py` 里的 `query_transport_options` 间接调用它。

面试可以这样讲：

> 这个项目采用了主 Agent + 专家子 Agent 的设计。主 Agent 负责整体旅行规划流程，目的地和交通这些复杂领域交给子 Agent 或路由器处理，能降低单个 Agent 的职责复杂度。

## 21. 数据模型

### 21.1 User

文件：`app/models/user.py`

核心字段：

- `id`
- `username`
- `email`
- `password_hash`
- `preferences`
- `created_at`
- `updated_at`

### 21.2 Conversation

文件：`app/models/conversation.py`

核心字段：

- `id`
- `user_id`
- `title`
- `status`
- `extra_info`
- `created_at`
- `updated_at`

### 21.3 Message

文件：`app/models/message.py`

核心字段：

- `id`
- `conversation_id`
- `role`
- `content`
- `extra_info`
- `created_at`

这里有一个实际修复点：保存消息时应该写入 `extra_info`，而不是 `metadata`。因为数据库模型字段叫 `extra_info`。

## 22. 项目里一次真实修复的经验

之前遇到过一个重要逻辑问题：

原本业务主流程是生成 Markdown 报告，但如果把最终工具从 `generate_report_tool` 改成 `generate_order_tool`，就会把业务从“旅行规划报告”变成“订单生成”，语义完全改变。

正确修复方式是：

- 保留 `generate_order_tool` 作为额外能力。
- 恢复 `generate_report_tool`。
- `summarize_budget_tool` 后进入 `report_generation`。
- `step_config.py` 的报告阶段调用 `generate_report_tool`。
- `TravelState` 保留 `report_generation` 步骤。

这个点很适合面试讲，因为它体现你不是盲目改代码，而是在维护业务语义一致性。

你可以这样说：

> 我发现工具替换不能只看函数能不能跑，还要看业务流程是否被改变。订单生成和报告生成是两个不同的业务终点，所以我恢复了报告生成工具，并让预算汇总后进入 `report_generation`，避免破坏原项目的旅行规划闭环。

## 23. 项目中值得注意的问题和改进点

### 23.1 源码注释存在编码显示问题

部分文件中文注释在当前终端里显示为乱码，但 Python 代码可以运行。这通常是文件编码或终端编码不一致造成的。面试时不必重点讲，但后续维护建议统一为 UTF-8。

### 23.2 `scripts/init_rag.py` 可能有导入名不匹配

当前 RAG 切分器文件里主要类名是 `AdvancedParentDocumentSplitter`，但初始化脚本中可能还引用旧类名 `ParentDocumentSplitter`。如果要重新初始化 RAG，需要检查这个脚本。

### 23.3 `pgvector` 未安装

数据库初始化脚本会尝试创建 `vector` 扩展。本机 PostgreSQL 未安装 pgvector 时会失败。当前 Chroma RAG 不依赖这个扩展，但 LangGraph Store 的向量搜索示例能力可能受影响。

### 23.4 MCP 外部服务不稳定

外部 MCP 依赖网络、API key、第三方服务状态。项目里 MCP 加载失败时会缓存空工具列表，应用仍可启动，但某些实时能力不可用。这是合理的降级策略。

### 23.5 `langgraph.json` 可能是旧配置

项目主代码目录是 `app`，但 `langgraph.json` 中可能仍有旧的 `src` 依赖配置。如果要接 LangGraph Studio，需要重新核对。

### 23.6 依赖版本应更严格固定

Agent 和 LangGraph 生态变化快。生产项目最好固定关键依赖版本，例如 LangGraph、LangChain、langgraph-prebuilt、langchain-mcp-adapters 等，避免安装到不兼容版本。

## 24. 面试讲项目的 1 分钟版本

你可以这样介绍：

> 这个项目是一个旅行规划 Agent 后端，基于 FastAPI 提供用户、会话和 SSE 流式聊天接口，基于 LangGraph/LangChain 构建多步骤旅行规划 Agent。Agent 的状态由 `TravelState` 管理，通过 Middleware 根据当前步骤动态切换 Prompt 和工具，从需求收集逐步推进到目的地、交通、住宿、餐饮、行程、预算和 Markdown 报告生成。项目还接入了 PostgreSQL Checkpointer 保存会话级短期状态，用 PostgreSQL Store 保存用户长期偏好，用 RAG 检索本地目的地知识库，并通过 MCP 接入天气、搜索、地图、火车、航班和酒店等外部工具。整体重点是把大模型能力和确定性的业务流程结合起来，让 Agent 既能自然对话，又能稳定完成多步骤任务。

## 25. 面试高频问答

### Q1：为什么要用 LangGraph，而不是普通 LLM 调用？

因为旅行规划是多步骤、有状态、可回退、会调用工具的任务。普通 LLM 调用更像一次问答，而 LangGraph 能保存状态、恢复会话、控制工具调用，并通过 Checkpointer 持久化工作流状态。

### Q2：这个项目的 Agent 状态保存在哪里？

两处：

- 业务聊天消息存在 `message` 表。
- Agent 内部状态通过 LangGraph Checkpointer 存在 PostgreSQL checkpoint 表。

### Q3：`thread_id` 有什么用？

`thread_id` 用来区分不同 LangGraph 会话线程。本项目用 `conversation_id` 作为 `thread_id`，这样每个会话都有独立的 Agent 状态。

### Q4：为什么要用 SSE？

因为 Agent 回复可能很慢，中间还会调用工具。SSE 可以把模型 token 和工具调用事件实时推给前端，用户不需要等到全部完成才看到结果。

### Q5：工具如何修改 Agent 状态？

工具返回 `Command(update={...})`。LangGraph 会把 update 合并进当前状态，例如设置 `current_step`、保存目的地、保存预算、保存报告。

### Q6：Middleware 在这里解决什么问题？

它根据 `current_step` 动态注入当前阶段的 Prompt 和工具集合，限制 Agent 只做当前阶段该做的事，降低乱调用工具和跳步骤的概率。

### Q7：RAG 在项目里做什么？

RAG 给 Agent 提供目的地知识支持。项目把目的地 Markdown 文档切分、向量化、存入 Chroma，查询时经过查询优化、混合检索、融合排序、重排和父文档映射，最后给模型作为上下文。

### Q8：MCP 在项目里做什么？

MCP 用统一协议接外部工具，例如天气、搜索、地图、酒店、火车、航班。项目通过 `MultiServerMCPClient` 把这些服务转换成 LangChain 工具，再交给 Agent 调用。

### Q9：短期记忆和长期记忆有什么区别？

短期记忆是当前会话状态，例如聊到哪一步、选了哪个目的地。长期记忆是跨会话用户偏好，例如喜欢慢节奏、海鲜过敏、住民宿、去过成都。

### Q10：如果让你优化这个项目，你会做什么？

可以从这些方向回答：

- 增加端到端测试，覆盖完整规划流程。
- 修复 RAG 初始化脚本的类名不一致问题。
- 统一源码编码为 UTF-8。
- 为 MCP 外部服务增加更细粒度超时、重试和熔断。
- 增加工具调用审计日志，方便排查 Agent 决策。
- 对 Prompt 和阶段配置做版本化管理。
- 更严格固定依赖版本，提升可复现性。
- 补充前端页面，让 SSE、工具调用、规划状态可视化。

## 26. 面试强化问答：按当前代码校准版

这一节参考了教学者给的面试文档，但我按当前代码做了校准。面试时最重要的是：能讲亮点，但不要把“设计方向”说成“已经完全落地”。下面这些回答可以直接背大意。

### Q1：请简单介绍一下你的项目？

可以这样答：

> 这是一个基于 FastAPI 和 LangGraph 的智能旅行规划 Agent 后端。业务上，它通过多轮对话引导用户完成需求收集、目的地推荐、交通规划、住宿餐饮规划、行程生成、预算汇总，最后生成 Markdown 旅行报告。
>
> 技术上，它不是简单调用一次大模型，而是把 Agent 做成一个有状态的多步骤工作流。主流程使用 Handoffs 思路，通过 `current_step` 和中间件动态切换 Prompt 与工具；目的地推荐使用 Router 模式，把攻略检索和天气信息拆开处理；交通规划使用 Subagents，把航班、高铁、自驾封装成独立专家能力。系统还集成了 RAG 知识库、MCP 外部工具、PostgreSQL Checkpointer 短期状态、PostgreSQL Store 长期记忆，以及 FastAPI SSE 流式输出。

更短版本：

> 这个项目的核心价值是：用确定性的状态机约束大模型，用工具系统连接外部能力，用记忆和 RAG 提升个性化与知识准确性。

### Q2：为什么用了 Handoffs、Router、Subagents 三种 Agent 模式？

可以这样答：

> 因为旅行规划不是单一问答，而是多个不同性质的子任务组合。
>
> Handoffs 适合主流程。旅行规划天然有顺序：先收需求，再选目的地，再规划交通住宿餐饮，最后生成行程和报告。每一步需要不同 Prompt 和工具，所以项目用 `current_step` 驱动阶段切换。
>
> Router 适合目的地查询。用户问“成都适合亲子吗，天气怎么样”，里面既有攻略知识，又有天气信息。Router 可以先分类，再把任务分发给 explore 和 weather 节点，最后综合。
>
> Subagents 适合交通规划。航班、高铁、自驾的查询链路不同，分别封装成子 Agent，主 Agent 通过交通协调器调用它们，避免主 Agent 背负所有细节。
>
> 简单总结就是：Handoffs 管流程，Router 管分发，Subagents 管复杂专家能力。

### Q3：模块是怎么划分的？为什么这么划分？

可以按这几个层次讲：

| 模块 | 面试表达 |
| --- | --- |
| `api` | HTTP 接口层，处理注册、登录、会话、SSE 聊天 |
| `models/schemas` | 数据模型层，分别负责 ORM 表结构和 Pydantic 入参出参 |
| `core` | Agent 基础设施层，包括 State、Middleware、Checkpointer、Store |
| `agents` | Agent 编排层，分 handoffs、routers、subagents |
| `tools` | 工具层，把状态转换、RAG、MCP、记忆写入能力暴露给 Agent |
| `rag` | 检索增强层，包含加载、切分、向量库、混合检索、重排 |
| `mcp_core` | 外部工具接入层，统一管理 MCP 客户端和自建 MCP Server |
| `utils` | 日志、安全等通用工具 |

回答重点：

> 这样拆分的好处是高内聚、低耦合。比如 RAG 检索策略可以单独优化，不影响 API；MCP 服务可以增删，不需要改主流程；Agent 阶段 Prompt 可以在 `step_config.py` 里维护，不需要改 FastAPI 接口。

### Q4：LangGraph State 是怎么设计的？

当前主状态在 `app/core/state.py`，叫 `TravelState`。

可以这样答：

> `TravelState` 继承自 `AgentState`，所以天然包含 `messages`。在此基础上，我用 `TypedDict` 和 `NotRequired` 定义旅行规划需要的字段，比如 `current_step`、`user_requirement`、`selected_destination`、`selected_transport`、`itinerary`、`budget`、`report` 等。
>
> 用 `TypedDict` 的原因是 LangGraph 的状态更新本质是字典的部分更新。工具或节点通常只返回一小部分字段，例如只更新 `selected_destination` 和 `current_step`。`TypedDict + NotRequired` 很适合这种“字段逐步补齐”的状态模型。

需要特别注意：

> 当前主 `TravelState` 虽然导入了 `Annotated` 和 `add`，但主列表字段没有真正标成 `Annotated[list, add]`。真正使用 `Annotated[list, add]` 的地方是 `DestinationRouterState.agent_results`，用于 Router 并行节点结果合并。面试时不要说错。

### Q5：`Annotated[list, add]` 在 Router 里有什么作用？

可以这样答：

> 在目的地 Router 中，explore 节点和 weather 节点可能并行执行，它们都会返回 `agent_results`。如果这个字段只是普通列表，后返回的节点可能覆盖先返回的结果。使用 `Annotated[list[AgentOutput], add]` 后，LangGraph 会用列表拼接的方式合并结果。
>
> 所以 explore 返回攻略结果，weather 返回天气结果，最终 synthesizer 节点能同时拿到两份信息，再合并成目的地报告。

对应代码在 `app/agents/routers/destination_router.py`：

```python
class DestinationRouterState(TypedDict):
    agent_results: Annotated[list[AgentOutput], add]
```

### Q6：Checkpointer 和 Store 有什么区别？

可以这样答：

> Checkpointer 是短期记忆，解决“当前会话聊到哪一步”的问题。它按 `thread_id` 保存 LangGraph 状态快照。本项目用 `conversation_id` 作为 `thread_id`，所以同一个会话可以连续多轮规划，不会忘记已经收集的需求和选择。
>
> Store 是长期记忆，解决“跨会话记住用户偏好”的问题。它按 namespace 和 key 保存用户画像、出行历史、饮食禁忌、住宿偏好等。比如用户这次说“我海鲜过敏”，下次新建会话时系统仍然可以记住。

一句话区分：

> Checkpointer 记住这次对话，Store 记住这个用户。

实现上：

- Checkpointer：`AsyncPostgresSaver`
- Store：`AsyncPostgresStore`
- 两者都基于 PostgreSQL，但表结构和使用目的不同。

### Q7：中间件是怎么实现步骤级动态配置的？

可以这样答：

> 项目实现了 `StepConfigMiddleware`，继承 `AgentMiddleware`，在每次模型调用前拦截请求。它会读取 `request.state` 里的 `current_step`，然后从 `step_config.py` 找到当前步骤对应的 Prompt、工具列表和前置依赖。
>
> 接着它会校验依赖字段，比如交通规划必须已经有 `user_requirement` 和 `selected_destination`。如果有 `user_id`，还会从 Store 加载长期记忆，追加到 Prompt 中。最后用 Jinja2 模板把状态变量渲染进 Prompt，再通过 `request.override(system_prompt=..., tools=...)` 注入给模型。

这个设计的亮点：

> 一个主 Agent 就能驱动多个业务阶段；每个阶段的行为差异由配置控制，新增或调整阶段主要改 `step_config.py`，不用重写 API 和 Agent 主体。

### Q8：RAG 系统比基础 RAG 多做了什么？

可以这样答：

> 基础 RAG 通常是“用户问题 -> 向量检索 -> 把文档塞给模型”。这个项目做得更完整：先做查询优化，再做 BM25 和 Dense 混合检索，用 RRF 融合排序，然后做重排，最后把命中的子文档映射回父文档，给模型更完整的上下文。

当前代码里的关键点：

- 查询优化：`AdvancedQueryOptimizer`
- 混合检索：`AdvancedHybridRetriever`
- BM25 权重：`0.4`
- Dense 权重：`0.6`
- 融合算法：RRF
- 父文档大小：`1000`
- 父文档 overlap：`200`
- 子文档大小：`200`
- 子文档 overlap：`50`
- 向量库：Chroma
- Embedding：DashScope `text-embedding-v2`
- 缓存：`RAGCache` 使用 Redis，另有 retriever 内存缓存

面试表达：

> 父子文档切分解决的是“检索粒度”和“上下文完整性”的矛盾。子文档短，召回更精准；父文档长，给模型的信息更完整。

### Q9：什么是 RRF？为什么不用简单加权？

可以这样答：

> RRF 是 Reciprocal Rank Fusion，核心思想是按排名融合多个检索器的结果，而不是直接融合原始分数。公式可以简化理解为：排名越靠前，贡献越大。
>
> 选择 RRF 的原因是 BM25 和向量检索的分数尺度不同。BM25 可能是几十，向量相似度可能是 0 到 1，直接加权要先归一化，调参复杂。RRF 只看排名，天然规避了分数尺度不一致的问题，也更抗异常值。

当前项目还在 RRF 贡献上乘了权重：

- BM25：`0.4`
- Dense：`0.6`

可以解释为：

> 旅游攻略查询很多是语义型问题，比如“适合亲子的轻松路线”，Dense 更擅长；但 BM25 对“兵马俑”“西湖”等明确关键词很有价值，所以保留 0.4 作为精确匹配补充。

### Q10：RAG 缓存是怎么做的？

可以这样答：

> 项目在 `app/rag/cache.py` 里实现了 Redis 缓存。缓存 key 由查询文本和 `top_k` 拼接后做 MD5，value 是检索到的 Document 列表序列化后的 JSON，TTL 默认 3600 秒。

流程：

1. 检索前先查 Redis。
2. 命中缓存就直接反序列化返回文档。
3. 未命中就走完整 RAG Pipeline。
4. 检索完成后把结果写回 Redis。

不要硬说线上命中率。如果被追问量化数据，可以稳一点说：

> 当前代码已经具备缓存能力，命中率需要上线后根据 Redis hit/miss 埋点统计。旅游场景热门目的地查询集中，理论上适合做缓存，但真实数字应该基于流量验证。

### Q11：为什么开发阶段选 Chroma？生产会怎么选？

可以这样答：

> 开发阶段选 Chroma 是因为它本地文件存储、零配置、和 LangChain 集成简单，适合快速验证 RAG 效果。当前项目的向量库就在 `data/vectorstore`。
>
> 如果生产规模不大，我更倾向迁移到 pgvector，因为项目本身已经使用 PostgreSQL 做业务表、Checkpointer 和 Store，用 pgvector 可以减少组件数量和运维成本。
>
> 如果向量规模达到亿级、需要分布式扩展和更强的多租户隔离，可以考虑 Milvus。但它的部署和运维成本更高。

结合本机现状可以补一句：

> 当前本机 PostgreSQL 还缺 pgvector 扩展，所以初始化脚本在 `CREATE EXTENSION vector` 会报错，这是一个需要补齐的部署依赖。

### Q12：MCP 是什么？项目里怎么用？

可以这样答：

> MCP 是 Model Context Protocol，用来标准化大模型应用接入外部工具和服务。以前每接一个外部 API 都要写一套适配逻辑，MCP 把这些服务统一暴露成工具，Agent 可以用统一方式调用。

本项目有两类 MCP：

- 自建 stdio 服务：天气、搜索。
- 外部 HTTP/streamable HTTP 服务：高德、12306、航班、酒店等。

代码中 `MCPClientManager` 用 `MultiServerMCPClient` 加载多服务工具，并缓存成 LangChain 工具列表。`mcp_tools.py` 再按名称筛选酒店、天气、搜索、日期等工具，供不同步骤使用。

### Q13：MCP 的 stdio 和 HTTP 有什么区别？

可以这样答：

> stdio 适合本地自建工具，进程由客户端拉起，通过标准输入输出通信，部署简单，适合天气、搜索这类项目内服务。
>
> HTTP 或 streamable HTTP 适合远程第三方服务，服务独立部署，通过 URL 访问，更适合高德、12306、航班、酒店这类外部能力。

本项目选择：

- 本地自建服务用 stdio。
- 第三方服务用 HTTP/streamable HTTP。

### Q14：长期记忆为什么“读取靠中间件，写入靠工具”？

可以这样答：

> 读取长期记忆是每轮模型调用前的上下文增强，应该自动发生，所以放在 Middleware 里。只要有 `user_id`，中间件就尝试从 Store 加载用户偏好并追加到 Prompt。
>
> 写入长期记忆是一个业务决策，必须由 Agent 判断用户是否真的表达了新偏好，比如“我不吃海鲜”“我喜欢慢节奏旅行”。所以写入封装成工具，由模型在合适时机主动调用。

这样设计的好处：

- 读取自动化，保证个性化上下文持续可用。
- 写入显式化，避免把普通聊天误存成用户偏好。

### Q15：为什么用单例管理 Checkpointer、Store、MCP？

可以这样答：

> 这些对象都很重：Checkpointer 和 Store 背后有数据库连接池，MCPClient 需要连接多个外部服务并加载工具。如果每次请求都创建，会造成连接浪费、启动慢、并发下资源不可控。
>
> 所以项目使用单例模式加异步锁，确保全局只初始化一次。FastAPI lifespan 启动时初始化，关闭时释放资源。

相关类：

- `CheckpointerManager`
- `StoreManager`
- `MCPClientManager`

### Q16：为什么选 PostgreSQL？

可以这样答：

> PostgreSQL 在这个项目里同时承担三类角色：业务关系型数据存储、LangGraph Checkpointer/Store 持久化、未来 pgvector 向量检索扩展。相比 MySQL，它对 JSONB、扩展生态和 LangGraph 官方集成更友好；相比 MongoDB，它在事务、一致性和关系查询上更适合用户、会话、消息这些业务数据。

不要夸过头。可以补一句：

> 如果只是简单聊天系统，MySQL 也能做；这里选 PostgreSQL 更多是因为它和 LangGraph、pgvector、JSONB 的组合更适合 Agent 应用。

### Q17：SSE 是怎么实现的？为什么不用 WebSocket？

可以这样答：

> 项目用 FastAPI 的 `StreamingResponse` 返回 `text/event-stream`。内部通过异步生成器调用 `agent.astream_events()`，每收到模型 token 就 yield 一个 SSE 帧，每收到工具开始事件就推送一个 tool_call 事件，最后发送 done。

为什么选 SSE：

- AI 对话流式输出主要是服务端向客户端单向推送，SSE 正好匹配。
- SSE 基于 HTTP，实现比 WebSocket 简单。
- 代理和网关支持更直接。
- 当前没有强双向实时通信需求。

代码里还设置了：

```text
X-Accel-Buffering: no
```

这是为了禁用 Nginx 缓冲，避免 token 被攒到一起才发给前端。

### Q18：为什么工具要返回 `Command`，而不是普通字符串？

可以这样答：

> 普通工具返回字符串，只能作为工具消息进入对话历史。但在这个项目中，工具调用还要改变工作流状态，比如保存用户需求、记录目的地、跳到下一步骤。
>
> `Command(update={...})` 可以同时更新 `messages`、业务字段和 `current_step`。例如 `record_requirement_tool` 会写入 `user_requirement`，并把 `current_step` 改成 `destination_recommendation`。

当前代码还有一个细节：

> 工具返回的 `ToolMessage` 需要带 `tool_call_id=runtime.tool_call_id`，这样 LangGraph/LangChain 能把工具调用和工具结果对应起来。

### Q19：回退机制怎么设计？

可以这样答：

> 多步骤 Agent 必须支持用户反悔。项目提供了通用回退工具 `go_back_to_step`，也提供了回到需求、目的地、交通、住宿、餐饮、行程、预算等快捷工具。
>
> 当用户说“我想换个目的地”，Agent 会调用 `go_back_to_destination`，把 `current_step` 改回 `destination_recommendation`，并清理目的地之后依赖它的状态，比如交通、住宿、餐饮、行程和预算。下一轮中间件读到新的 `current_step`，就会注入目的地推荐阶段的 Prompt 和工具。

关键表达：

> 回退不是让模型重新编一段话，而是让状态机真的回到对应阶段，并清除无效状态。

### Q20：Router 分类器怎么实现？

可以这样答：

> 目的地 Router 里有一个 classifier 节点，用 LLM 结构化输出 `ClassificationResult`。分类结果包含要调用哪个 Agent，以及对应子查询。当前分类类别主要是 `explore` 和 `weather`。
>
> 分类后，`route_to_agents` 会生成多个 `Send` 对象，LangGraph 根据这些 Send 并行或条件执行对应节点。最后 synthesizer 节点合并结果。

注意准确表达：

> 当前 weather 节点代码里还是示例天气文本，并标了 TODO 集成高德天气 MCP。面试可以讲设计思路，但不要说实时天气已经完全打通，除非你现场确认过 MCP 工具可用。

### Q21：Subagents 是怎么工具化的？

可以这样答：

> 交通规划里把 flight、train、driving 分别封装成子 Agent，再由 `transport_coordinator.py` 包装成工具。主 Agent 不直接处理航班、高铁、自驾的所有细节，而是调用 `query_transport_options`，再由交通协调器决定查哪类交通。

这样做的好处：

- 主 Agent 保持流程编排职责。
- 子 Agent 负责专业工具链。
- 上下文隔离，避免主对话历史膨胀。
- 后续新增轮船、租车等交通方式，可以新增子 Agent，而不是改主流程大 Prompt。

### Q22：项目中遇到过什么技术难点？怎么解决？

可以选三个真实点讲：

**第一，Windows 异步事件循环兼容问题。**

`app/run.py` 明确设置 `WindowsSelectorEventLoopPolicy`，并让 uvicorn 使用 `loop="none"`，避免 Windows 默认事件循环和异步数据库/MCP 等组件不兼容。

**第二，工具和业务语义不一致问题。**

曾经把最终报告生成误改成订单生成，后来确认原业务主线是 Markdown 旅行报告，因此恢复 `generate_report_tool`，让预算汇总后进入 `report_generation`。这个体现了对业务闭环的校准。

**第三，MCP 外部服务稳定性问题。**

外部 MCP 可能因网络、key、第三方服务不可用而加载失败。当前 `MCPClientManager` 会在预加载失败时缓存空工具列表，让主应用仍可启动，这是降级策略。后续可以继续做更细的服务级重试和熔断。

### Q23：如果优化性能，你会从哪里入手？

可以这样答：

> 我会从 LLM、RAG、并发和基础设施四层优化。

- LLM 层：分类、重排等轻任务用更轻模型，核心规划用强模型；减少重复 Prompt；接入 LangSmith 分析 token 消耗。
- RAG 层：保留 Redis 检索结果缓存，增加 Embedding 缓存；热门目的地可以预热缓存。
- 并发层：Router 已经支持并行节点；多个外部查询可用 `asyncio.gather` 并行。
- 基础设施层：调优 PostgreSQL 连接池；定期清理旧 checkpoint；MCP 服务增加超时、重试、熔断。

### Q24：系统如何保证数据安全？

可以这样答：

> 认证上使用 JWT，密码用 bcrypt 哈希存储。数据隔离上，所有用户相关接口都会通过 `get_current_user` 获取当前用户，并在查询会话时带上 `Conversation.user_id == user.id` 条件。Agent 状态通过 `thread_id=conversation_id` 隔离，长期记忆通过 `("user_profiles", user_id)` 和 `("travel_history", user_id)` 这样的 namespace 隔离。

还可以补充：

- API key、数据库密码放在 `.env`。
- 生产环境 CORS 不应使用 `allow_origins=["*"]`。
- 日志应做敏感信息脱敏。
- 应增加限流，避免恶意消耗 LLM token。

### Q25：如果迁移到医疗、法律等其他领域，需要改什么？

可以这样答：

> 基础设施层基本不用改，比如 FastAPI、SSE、Checkpointer、Store、Middleware、MCP 接入方式都能复用。主要改三层：
>
> 第一，State 和流程步骤。把 `TravelState` 改成 `MedicalState` 或 `LegalState`，重新定义字段和流程。
>
> 第二，步骤配置和工具。重写 `step_config.py` 的 Prompt、requires 和 tools，把旅游工具换成领域工具。
>
> 第三，RAG 文档和外部服务。把旅游攻略换成医学指南、法律条文或企业知识库，把 MCP 服务换成对应领域 API。

注意补一句：

> 医疗、法律是高风险领域，需要加入更强的免责声明、人工审核、来源引用和安全 guardrails。

### Q26：项目有什么不足？继续迭代会做什么？

可以这样答：

> 第一，评估体系还不够完整。后续会用 RAGAS 评估 RAG 的 Faithfulness、Answer Relevancy、Context Precision、Context Recall，用 LangSmith 或自建测试集评估 Agent 任务完成率。
>
> 第二，外部工具稳定性还可以加强。MCP 服务应该加入服务级超时、重试、熔断和备用数据源。
>
> 第三，可观测性可以增强。当前有日志和 LangSmith 配置，但生产环境还需要 Prometheus/Grafana 这类指标看板，统计各步骤耗时、工具成功率、token 成本、会话完成率。
>
> 第四，前端体验可以加强。比如展示当前规划步骤、工具调用状态、报告预览、路线地图等。

### Q27：项目里有哪些量化数据可以讲？

能讲“代码真实参数”的数据：

- 父文档 chunk：`1000`
- 父文档 overlap：`200`
- 子文档 chunk：`200`
- 子文档 overlap：`50`
- BM25 权重：`0.4`
- Dense 权重：`0.6`
- Redis RAG 缓存 TTL：`3600` 秒
- Checkpointer 连接池当前代码：`min_size=5`，`max_size=30`
- Store 连接池当前代码：`min_size=4`，`max_size=20`

不要硬编“线上提升 70%”。更稳的说法：

> 这些参数是当前项目里的工程默认值。真正的命中率、延迟下降和任务完成率需要上线后通过埋点统计，或者用固定测试集做离线评估。面试里我更愿意区分“代码已实现的事实”和“后续需要实验验证的指标”。

## 27. 初学者读代码路线

建议按这个顺序读，不要跳：

1. 先读 `app/main.py`，理解应用启动和路由注册。
2. 再读 `app/config.py`，理解环境变量如何进入项目。
3. 读 `app/models/*` 和 `app/schemas/*`，理解数据库表和接口数据结构。
4. 读 `app/api/v1/users.py` 和 `app/api/dependencies.py`，理解登录鉴权。
5. 读 `app/api/v1/conversations.py`，理解会话和用户的关系。
6. 重点读 `app/api/v1/chat.py`，理解 SSE 和 Agent 调用。
7. 读 `app/agents/handoffs/travel_agent.py`，理解 Agent 怎么被组装。
8. 读 `app/core/state.py`，理解状态字段。
9. 读 `app/agents/handoffs/step_config.py`，理解每个阶段做什么。
10. 读 `app/tools/state_transition.py`，理解工具如何推进流程。
11. 读 `app/core/checkpointer.py` 和 `app/core/store.py`，理解记忆。
12. 最后读 `app/rag/*` 和 `app/mcp_core/*`，理解增强能力。

## 28. 你可以如何演示项目

面试前准备一个最短演示路径：

1. 启动后端。
2. 打开 Swagger。
3. 注册用户，拿到 token。
4. 创建 conversation。
5. 调用 `/chat/stream/{conversation_id}`。
6. 输入类似：

```text
我从上海出发，想下个月带一个孩子玩 4 天，人均预算 3000，偏轻松和美食，帮我规划一下。
```

7. 观察 SSE 输出中的 token 和 tool_call。
8. 解释 `conversation_id` 如何对应 LangGraph 的 `thread_id`。
9. 打开数据库说明 message 表保存聊天文本，checkpoint 表保存 Agent 状态。

## 29. 项目核心亮点

这个项目的亮点不是“调用了一个大模型”，而是这些工程化设计：

- FastAPI 提供清晰的 HTTP API 和鉴权。
- SSE 提供流式 Agent 体验。
- LangGraph Checkpointer 让多轮会话状态可恢复。
- `TravelState` 让 Agent 输出结构化、可控。
- Middleware + StepConfig 实现阶段化 Agent。
- 工具返回 `Command`，让工具能确定性更新状态。
- RAG 提供本地知识库增强。
- MCP 接入外部实时能力。
- Store 保存跨会话长期用户偏好。
- 主 Agent + 子 Agent/Router 拆分复杂领域能力。

## 30. 一句话总结

你读懂这个项目的关键，是把它看成“FastAPI 外壳 + LangGraph 状态机 Agent + 工具系统 + 记忆系统 + RAG/MCP 增强能力”的组合，而不是只看成一堆接口或一段 Prompt。
