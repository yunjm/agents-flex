# Agents-Flex 与 RuoYi-Vue 整合与迁移分析报告

## 1. `agents-flex` 核心功能深度分析

在对 `/workspace/agents-flex` 源码进行深入分析后，总结其六大核心功能如下：

### 1.1 Chat (对话模型)
- **实现机制**: `ChatModel` 接口（如 `OpenAICompatibleChatModel` 等）提供了同步 `chat()` 和流式 `chatStream()` 两种调用方式。内部通过 `HttpClient` 发起 HTTP 请求，结合 `Prompt` 机制将用户输入转换为模型所需的格式。
- **生态支持**: 原生支持了 OpenAI, DeepSeek, Qwen, Ollama 等多家大模型，扩展性强。

### 1.2 Memory (记忆机制)
- **实现机制**: 核心接口 `ChatMemory`，默认实现为 `DefaultChatMemory`。在 `MemoryPrompt` 中通过 `addMessage()` 动态将历史对话 `Message` (包括 `UserMessage`, `AiMessage`, `ToolMessage` 等) 拼接到当前的上下文中，解决大模型无状态的问题。
- **扩展性**: 接口设计非常简洁，只包含 `getMessages`, `addMessage`, `clear` 等方法，非常适合接入 Redis 或关系型数据库进行持久化。

### 1.3 Function Calling & ReAct Agent (工具调用)
- **实现机制**: `agents-flex` 支持原生的 Function Calling，同时也提供了 `ReActAgent` (基于 Prompt 模拟 Function Calling，适合不支持 FC 的模型)。
- **核心类**: `Tool`、`ToolExecutor` 和 `@ToolDef`、`@ToolParam` 注解。在 `ReActAgent` 中，通过解析大模型返回的 `Thought`, `Action`, `Action Input`，反射调用本地注册的工具方法，并将结果封装为 `ObservationMessage` (或 `ToolMessage`) 再次喂给大模型。

### 1.4 RAG (检索增强生成)
- **实现机制**: 包含文档加载、文本拆分、向量化和存储检索四大步骤。
  - **加载**: `File2TextService` 支持从本地或网络加载 PDF、Word 等格式并提取纯文本。
  - **拆分**: 提供 `DocumentSplitter` (如 `SimpleTokenizeSplitter`, `MarkdownHeaderSplitter`) 按 Token 或段落切割文档。
  - **存储**: `VectorStore` (支持 ElasticSearch, Chroma, Redis, Milvus 等) 结合 `EmbeddingModel` 存储向量并提供 `search` 能力。

### 1.5 Text2SQL (自然语言转 SQL)
- **实现机制**: `Text2SqlTools` 将数据库 Schema (库名、表名、字段等 `DataSourceInfo`) 以 `Tool` 的形式暴露给大模型（如 `listTables`, `listTableColumns`, `queryDataList`）。大模型根据用户意图，通过调用工具来获取表结构，最终生成并执行安全受限的 SQL。
- **安全保障**: 源码中 `validateSqlReadOnly` 方法强制只允许 `SELECT` / `WITH` 查询，并提供了 `SqlValidator` 和 `SqlRewriter` 链进行业务规则校验和 SQL 重写（如租户隔离）。

### 1.6 AI Skills (AI 技能)
- **实现机制**: 通过读取特定目录下的 `SKILL.md` (支持 FrontMatter 格式) 来加载特定领域的指令。
- **核心类**: `SkillsTool` 将这些技能包装成一个 Tool。当大模型遇到特定任务时，可以调用该工具加载详细的背景知识或处理步骤，从而动态扩展 Prompt。

---

## 2. RuoYi-Vue 最佳整合架构设计

RuoYi-Vue 是基于 Spring Boot 和 Vue3 的经典前后端分离架构。将 `agents-flex` 接入 RuoYi 的最佳实践应遵循**“无侵入、高内聚”**原则，形成专门的 AI 模块 (`ruoyi-ai`)。

### 2.1 架构图设计思想

```text
┌─────────────────────────────────────────────────────────────┐
│                       Vue3 客户端 (前端)                     │
│  - AI 对话窗口 (ChatUI)       - 知识库管理界面 (RAG Config)  │
│  - SQL 智能查询面板            - AI 技能/工具管理             │
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTP / WebSocket (SSE 流式)
┌──────────────────────────────▼──────────────────────────────┐
│                    RuoYi Spring Boot (后端)                 │
│                                                             │
│  ┌─────────────────────── ruoyi-ai 模块 ─────────────────┐  │
│  │ 1. AiChatController (对话入口, 鉴权)                   │  │
│  │ 2. RedisChatMemory (历史记录持久化, 基于 userId)       │  │
│  │ 3. RuoyiToolRegistry (扫描 @Service 中的 @ToolDef)    │  │
│  │ 4. RagService (对接 ruoyi-system 的 OSS 文件上传)      │  │
│  │ 5. Text2SqlService (注入 RuoYi 业务库: agi)            │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌─────────────── agents-flex-spring-boot ───────────────┐  │
│  │  ChatModel | EmbeddingModel | VectorStore | Tool | ...│  │
│  └───────────────────────────────────────────────────────┘  │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                 数据层：PostgreSQL + Redis                   │
│  - PostgreSQL(agi): 业务数据/技能配置/审计日志等             │
│  - PostgreSQL(vector + pgvector): 知识库向量与检索           │
│  - Redis: 会话记忆/短期缓存/限流与队列(可选)                 │
└─────────────────────────────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                      大模型 API (云端/本地)                   │
│         OpenAI / DeepSeek / Qwen / Ollama (本地部署)        │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 核心集成策略

1. **引入依赖**: 在 `ruoyi-ai` (新建模块) 的 `pom.xml` 中引入 `agents-flex-spring-boot-starter`。
2. **安全与权限**: 复用 RuoYi 的 `@PreAuthorize` 和 `SecurityUtils.getUserId()` 确保 AI 接口的调用安全。
3. **会话状态机制**: 使用 RuoYi 已有的 Redis 组件实现 `ChatMemory`，以 `ai:chat:memory:{userId}:{sessionId}` 为 Key 缓存上下文。
4. **SSE 流式响应**: 在 Controller 中使用 `SseEmitter` 或 `ResponseBodyEmitter` 配合 `chatStream()`，实现类似 ChatGPT 的打字机效果响应。
5. **数据库选型落地**: 采用 `PostgreSQL(agi)` 存放业务/技能/审计数据，采用 `PostgreSQL(vector + pgvector)` 承载向量检索；Redis 仅用于短期状态与缓存，避免将向量检索压在 Redis 上。

---

## 3. 逐项功能迁移与整合分析

### 3.1 Chat (对话模型)
- **差异对比**: RuoYi 原生无大模型对话能力；`agents-flex` 提供了底层 API，但无 Web 层和用户隔离机制。
- **整合步骤**:
  1. 在 `application.yml` 配置 `agents-flex.model.openai.api-key` 等参数。
  2. 开发 `AiChatController`，暴露 `/ai/chat` 接口，接收用户的 `prompt`。
  3. 结合 Spring 的 `SseEmitter` 包装 `StreamResponseListener` 返回数据流。

### 3.2 Memory (记忆机制)
- **差异对比**: `agents-flex` 默认的 `DefaultChatMemory` 是基于内存的 `ArrayList`，在 RuoYi 这种分布式/多线程 Web 应用中会导致数据丢失或内存泄漏。
- **整合步骤**:
  1. 实现 `RedisChatMemory implements ChatMemory`。
  2. 在 `addMessage` 中，调用 RuoYi 的 `RedisCache.setCacheList` 写入数据，设置合理的 TTL（如 24 小时）。
  3. 每次请求到来时，根据 `SecurityUtils.getUserId()` 获取对应的 `ChatMemory` 实例注入 `MemoryPrompt`。

### 3.3 Function Calling (工具调用)
- **差异对比**: RuoYi 有大量的 `Service` 方法（如 `SysUserService.selectUserList`），但大模型无法直接调用。
- **整合步骤**:
  1. 在需要暴露给 AI 的 Spring Bean 方法上添加 `agents-flex` 的 `@ToolDef` 和 `@ToolParam`。
  2. 开发一个 `SpringToolScanner`，在 Spring Boot 启动时扫描带有这些注解的 Bean，封装成 `agents-flex` 的 `Tool` 对象集合。
  3. 将这些 `Tool` 注册到全局的 `ChatOptions` 或 `ReActAgent` 中，实现“一句话查询系统日志”或“帮我禁用某个用户”的智能运维能力。

### 3.4 RAG (检索增强生成)
- **差异对比**: RuoYi 自带了上传和 OSS 支持，但没有向量切分和存储功能。
- **整合步骤**:
  1. 拦截 RuoYi 的文件上传逻辑（或者在后台加一个“入库知识库”的按钮）。
  2. 当文件上传完毕后，异步调用 `File2TextService` 解析文本，使用 `SimpleDocumentSplitter` 切片。
  3. 调用 `EmbeddingModel` 向量化，并存入 PostgreSQL(vector)（启用 pgvector 扩展）作为向量库（推荐将向量检索与业务库分离，减少资源互相影响）。
  4. 对话时，先去 VectorStore 执行 `search()`（底层执行 pgvector 相似度检索），将检索结果拼接进 `SimplePrompt` 供模型推理。
  5. 数据建模建议（PostgreSQL vector 库）:
     - `kb_document(id, tenant_id, dept_id, name, source_url, created_by, created_at, ...)`
     - `kb_chunk(id, doc_id, tenant_id, dept_id, chunk_index, content, content_hash, embedding vector(<dim>), metadata jsonb, created_at, ...)`
     - 向量索引：按 pgvector 版本选择 `hnsw` 或 `ivfflat`；过滤字段（tenant_id/dept_id/doc_id）建普通 btree 索引，确保“先过滤再向量”可用。

### 3.5 Text2SQL (自然语言转 SQL)
- **差异对比**: RuoYi 使用 MyBatis 框架，底层有一个主数据源 (`DataSource`)；`agents-flex` 提供了独立的 `Text2SqlTools`。
- **整合步骤**:
  1. 从 Spring 容器中获取 RuoYi 的业务库数据源（PostgreSQL agi），包装为 `JdbcDataSourceInfo`。
  2. 实例化 `Text2SqlTools` 并生成相应的 `Tool` 列表。
  3. **关键点**: 配置 `SqlRewriter`，根据当前登录用户的 `dataScope` (数据权限范围，如只看本部门数据)，动态重写 SQL 追加 `WHERE dept_id = xxx`，防止 AI 越权查询敏感数据。
  4. 将生成的 SQL 工具分配给专属的 "Data Analyst Agent" 进行交互。

### 3.6 AI Skills (AI 技能)
- **差异对比**: `agents-flex` 的 Skills 默认从本地文件系统加载。RuoYi 适合基于数据库进行管理。
- **整合步骤**:
  1. 在 RuoYi 中新建一张表 `sys_ai_skill`（字段: `skill_name`, `description`, `content`）。
  2. 重写 `SkillsTool` 的加载逻辑，将原先扫描本地 `SKILL.md` 的代码改为调用 `SysAiSkillMapper.selectList()`。
  3. 提供一个前端 Vue 页面，允许管理员在后台 CRUD 这些技能 Prompt，实现动态扩展大模型的领域能力，无需重启服务。

---

## 结论

通过将 `agents-flex` 以 **Spring Boot Starter** 形式无缝嵌入 RuoYi 架构，配合 RuoYi 优秀的权限体系 (Spring Security)、缓存 (Redis) 和前端生态 (Vue3)，可以极低成本地将传统的 RuoYi 管理后台升级为具备**自然语言交互、智能数据分析 (Text2SQL)、私有知识问答 (RAG) 以及智能运维操作 (Function Calling)** 的下一代智能企业管理系统。
