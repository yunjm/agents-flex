# Tasks

- [ ] Task 1: 后端引入 Agents-Flex 与 AI 核心模块骨架
  - [ ] SubTask 1.1: 在 Spring Boot 4 后端引入 `agents-flex` 依赖并完成最小可运行 Demo（启动 + 单元/集成测试通过）。
  - [ ] SubTask 1.2: 规划并创建 AI 模块包结构（ai-llm/ai-agent/ai-tool/ai-kb/ai-chat/ai-workflow/ai-audit），统一异常码与返回 DTO 规范。
  - [ ] SubTask 1.3: 增加基础配置项（application.yml）与配置校验（必填项缺失时报错且不泄露密钥）。

- [ ] Task 2: 数据库建模与若依菜单/权限初始化
  - [ ] SubTask 2.1: 设计并创建 `ai_` 前缀核心业务表（secret/provider/model/tool/kb/agent/chat/workflow/audit）。
  - [ ] SubTask 2.2: 设计并创建若依菜单与权限标识（AI 能力菜单 + 细粒度按钮权限），并提供初始化 SQL。
  - [ ] SubTask 2.3: 敏感字段存储方案落地（密钥加密、脱敏 mask 规则、密钥轮换策略草案）。

- [ ] Task 3: 模型管理（后端 + 前端）
  - [ ] SubTask 3.1: 后端实现 Provider/Secret/Model 的 CRUD、启停、连通性测试（按 agents-flex 统一接口调用）。
  - [ ] SubTask 3.2: 后端实现调用策略字段（超时、重试、fallback、限流）并在模型调用链路生效。
  - [ ] SubTask 3.3: 前端实现模型管理页面（列表/新增/编辑/测试/启停），密钥仅支持“设置/更新”不回显明文。

- [ ] Task 4: 工具/插件管理（后端 + 前端）
  - [ ] SubTask 4.1: 后端定义工具元数据（JSON Schema 参数、配置、鉴权引用），并提供 CRUD、启停、测试执行接口。
  - [ ] SubTask 4.2: 后端实现至少 2 个内置工具适配器（例如：ES/Loki 日志检索工具、Prometheus 指标查询工具），并支持将结果回写到对话上下文。
  - [ ] SubTask 4.3: 前端实现工具管理页面（CRUD、Schema 编辑、测试执行、启停、参数模板示例）。

- [ ] Task 5: 知识库与 RAG（后端 + 前端 + 向量库）
  - [ ] SubTask 5.1: 后端实现 KB CRUD、文档上传与存储（local/minio 可配置）、解析（PDF/MD/DOCX/TXT）与清洗。
  - [ ] SubTask 5.2: 后端实现 chunk 切分、embedding 生成、向量库写入/更新/删除、索引状态记录与失败重试。
  - [ ] SubTask 5.3: 后端提供检索调试接口（topK、相似度阈值、返回引用信息），供前端验证效果。
  - [ ] SubTask 5.4: 前端实现知识库管理（KB CRUD、文档上传、索引进度、失败原因展示、重试/重建、检索测试）。

- [ ] Task 6: 智能体管理重构（后端 + 前端）
  - [ ] SubTask 6.1: 后端实现 Agent CRUD（persona/system prompt/chat 模型/记忆策略），并实现绑定 KB 集合与工具集合。
  - [ ] SubTask 6.2: 后端实现 Agent 发布/启用与配置快照（工作台加载时读取稳定配置）。
  - [ ] SubTask 6.3: 前端实现智能体管理页面（基础信息 + 模型选择 + KB 绑定 + 工具勾选 + 记忆策略 + 发布/启用）。

- [ ] Task 7: 交互式日志排查工作台（Copilot）
  - [ ] SubTask 7.1: 后端实现会话/消息持久化（session/message），支持分页查询与导出。
  - [ ] SubTask 7.2: 后端实现 SSE 流式输出协议（消息增量、工具调用轨迹、引用、最终答案），支持 stop 中断。
  - [ ] SubTask 7.3: 后端实现对话编排：RAG 检索融合 + 工具调用（function calling）融合 + 记忆策略生效。
  - [ ] SubTask 7.4: 前端实现 Copilot 页面（会话列表、对话区、SSE 流式渲染、工具调用轨迹面板、引用展示、导出）。

- [ ] Task 8: 工作流编排（Chains/Workflow）
  - [ ] SubTask 8.1: 后端实现工作流 CRUD（JSON 定义）与运行记录（run），支持手动触发执行。
  - [ ] SubTask 8.2: 后端提供典型模板（告警输入 -> 脱敏 -> RAG -> LLM -> 通知/工单）并可一键复制。
  - [ ] SubTask 8.3: 前端实现工作流管理页面（列表/编辑 JSON/运行/查看 run 记录）。

- [ ] Task 9: 审计、观测与回归验证
  - [ ] SubTask 9.1: 后端实现 AI 审计记录（模型调用、工具调用、输入输出摘要脱敏、耗时、token/费用）。
  - [ ] SubTask 9.2: 增加关键链路测试（模型连通、文档入库、检索、工具执行、SSE 对话）与权限回归测试。

# Task Dependencies
- [Task 2] depends on [Task 1]
- [Task 3] depends on [Task 2]
- [Task 4] depends on [Task 2]
- [Task 5] depends on [Task 3]
- [Task 6] depends on [Task 3], [Task 4], [Task 5]
- [Task 7] depends on [Task 6]
- [Task 8] depends on [Task 6]
- [Task 9] depends on [Task 7], [Task 8]
