# Tasks

- [x] Task 1: 基础架构引入与模型管理重构
  - [x] SubTask 1.1: 在 Spring Boot 后端引入 `agents-flex` 核心依赖。
  - [x] SubTask 1.2: 重构现有的模型管理模块，对接 `agents-flex` 的多模型 API，支持主流大模型和本地模型。
  - [x] SubTask 1.3: 前端 Vue3 更新模型配置页面，支持模型厂商、API Key 等参数的动态配置。

- [x] Task 2: 知识库与 RAG 模块开发 (Vector Stores)
  - [x] SubTask 2.1: 后端集成向量数据库（如 Milvus/Chroma）支持，实现文档切分 (Text Splitter) 与 Embedding。
  - [x] SubTask 2.2: 编写文件上传、解析及向量化存储的 REST API。
  - [x] SubTask 2.3: 前端开发“知识库管理”菜单，包含文档上传和向量化状态查看功能。

- [x] Task 3: 工具/插件管理模块开发 (Tools/Function Calling)
  - [x] SubTask 3.1: 后端基于 `agents-flex` 定义通用工具接口（如 ES 日志检索、Prometheus 指标查询、Jira 提单）。
  - [x] SubTask 3.2: 数据库设计工具元数据表，实现工具的动态注册与授权。
  - [x] SubTask 3.3: 前端开发“工具/插件管理”页面，支持工具的增删改查与参数配置。

- [x] Task 4: 智能体 (Agent) 管理进阶重构
  - [x] SubTask 4.1: 后端重构 Agent 实体，增加关联知识库、工具列表和记忆策略 (Memory) 的配置字段。
  - [x] SubTask 4.2: 前端重构“智能体管理”页面，支持在表单中挂载知识库和勾选可用工具。

- [x] Task 5: 交互式日志排查工作台开发 (Copilot)
  - [x] SubTask 5.1: 后端实现基于 `agents-flex` 的多轮对话接口，支持流式输出 (SSE) 和上下文会话记忆。
  - [x] SubTask 5.2: 后端在对话过程中实现动态工具调用（例如 Agent 自主查日志、查指标）和 RAG 检索融合。
  - [x] SubTask 5.3: 前端开发/优化对话工作台页面，展示 Agent 的思考过程、工具调用过程及最终带有引用的分析报告。

- [x] Task 6: 日志处理工作流编排 (Chains) (进阶特性)
  - [x] SubTask 6.1: 后端基于 `agents-flex` 实现日志自动化处理流水线（例如：接收告警日志 -> 脱敏处理 -> RAG -> LLM -> 通知）。
  - [x] SubTask 6.2: 前端开发简易的工作流节点配置与展示页面。

# Task Dependencies
- [Task 2] depends on [Task 1]
- [Task 3] depends on [Task 1]
- [Task 4] depends on [Task 2], [Task 3]
- [Task 5] depends on [Task 4]
- [Task 6] depends on [Task 4]
