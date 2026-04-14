# 全场景AI日志分析平台 - Agents-Flex 集成 Spec

## Why
当前平台基于若依前后端分离架构（前端 RuoYi Vue3 + 后端 RuoYi Spring Boot 4）已实现基础的模型管理、智能体管理，但缺少若依默认不提供的“AI 应用框架能力”（多模型统一接入、工具调用、知识库 RAG、会话记忆、工作流编排）。

本 Spec 目标是复用 `/workspace/agents-flex`（Java 生态大语言模型应用开发框架）的能力，快速重构/扩展为“全场景 AI 日志分析平台”，将传统“被动检索日志”升级为“主动式智能排查 Copilot”，沉淀企业运维经验并缩短 MTTR。

## Scope & Assumptions
- 本 Spec 聚焦：AI 能力底座 + 与日志域的集成（不限定日志存储实现，可对接 Elasticsearch/Loki/ClickHouse 等）。
- 平台鉴权/用户/组织/权限沿用若依现有体系（token 登录、菜单权限、数据权限）。
- 业务库默认使用 MySQL（若依默认）；向量库可选 Milvus/Qdrant/Chroma，也允许落地到 Elasticsearch Vector/pgvector 等（按部署现状选型）。
- 敏感信息（API Key、Access Token、第三方账号）不得明文落库、不得明文下发前端。

## What Changes
- 引入多大模型统一接入层（LLM Gateway）：将“模型厂商差异”收敛到统一接口，支持云端模型与本地模型，并统一限流、重试、审计、日志与费用统计口径。
- 引入工具/插件管理（Tools / Function Calling）：智能体可在推理过程中按需调用外部接口（ES/Loki 查询、Prometheus 指标查询、工单/IM 通知等）。
- 引入知识库与 RAG（Vector Store）：将 Runbook、SOP、故障复盘、架构说明、历史工单等转为向量检索资产，为模型输出提供“可引用依据”。
- 引入会话与记忆（Session & Memory）：支持多轮对话与上下文管理（短期窗口 + 可选长期摘要），提升排查连续性。
- 引入工作流编排（Chains/Workflow）：把常见排查流程（告警 -> 取证 -> 归因 -> 报告 -> 通知/工单）标准化、可配置、可复用。
- **BREAKING**：现有“模型管理、智能体管理”的数据模型、接口会按 `agents-flex` 抽象进行重构（保留迁移路径）。

## Impact
- Affected specs：模型管理、智能体管理、对话工作台、权限菜单、审计与运营统计
- Affected code：后端 AI 核心模块/控制层/数据层，前端 AI 管理端页面与对话工作台
- Affected data：新增多张 AI 相关业务表；新增若依菜单/权限标识

## Architecture
### Logical Modules (Backend)
- ai-llm：模型厂商/模型实例/调用策略（超时、重试、限流、回退）
- ai-agent：智能体定义（persona、系统提示词、工具集、知识库集、记忆策略）
- ai-tool：工具注册与执行（第一期建议优先做 HTTP 工具与 ES/Loki/Prometheus 适配器）
- ai-kb：知识库管理、文档入库、切分、Embedding、向量检索
- ai-chat：会话、消息、流式输出（SSE）、工具调用轨迹与引用
- ai-workflow：工作流定义、节点执行、运行记录
- ai-audit：AI 审计（谁在什么时候对什么日志做了什么分析，调用了哪些模型/工具）

### Key Data Flows
#### Flow: Copilot 日志排查（交互式）
1) 用户在前端输入日志片段/traceId/告警信息  
2) 后端根据 Agent 配置加载：知识库集合 + 工具集合 + 模型策略  
3) 执行 RAG：检索相似知识片段（可返回引用）  
4) LLM 推理过程中触发工具调用（拉取更多日志/指标）  
5) 合并上下文后继续推理并生成 RCA/修复建议  
6) 按 SSE 流式返回前端，同时落库会话、消息、工具轨迹、引用与审计  

#### Flow: 文档入库（知识库）
1) 上传文档 -> 解析（PDF/Markdown/Word） -> 清洗  
2) 切分（chunk） -> 生成 embedding -> 写入向量库  
3) 记录文档、chunk、索引状态与失败原因，支持重试与增量更新  

## Backend Design
### Layering Conventions
- Controller：`/api/ai/**`（若依常规风格），入参校验、权限注解、返回 DTO
- Service：业务编排（RAG、工具执行、模型调用策略、会话持久化）
- Repository/Mapper：MyBatis/MP（按项目现状）
- Client：对接 agents-flex、向量库、第三方系统（ES/Prometheus/IM/工单）
- Domain：Entity/DTO/VO/Enum

### Security & Permissions
- 权限字符串（建议）  
  - `ai:model:list|add|edit|remove|test`  
  - `ai:kb:list|add|edit|remove|upload|reindex`  
  - `ai:tool:list|add|edit|remove|run|test`  
  - `ai:agent:list|add|edit|remove|publish`  
  - `ai:chat:use|export|view`  
  - `ai:workflow:list|add|edit|remove|run|view`  
- 敏感字段：API Key/Token 后端加密存储（建议 AES-GCM；主密钥来自环境变量/配置中心），前端仅展示“已配置/脱敏”状态
- 审计：记录模型调用、工具调用、输入输出摘要（脱敏后）、耗时、token、费用（如有）
- 日志脱敏：建议在入库与展示两侧都提供脱敏能力（策略可配置）

### API (REST) Draft
#### Model & Provider
- `GET /api/ai/model/providers`
- `POST /api/ai/model/providers`
- `PUT /api/ai/model/providers/{id}`
- `DELETE /api/ai/model/providers/{id}`
- `GET /api/ai/model/models`（分页）
- `POST /api/ai/model/models`
- `PUT /api/ai/model/models/{id}`
- `DELETE /api/ai/model/models/{id}`
- `POST /api/ai/model/models/{id}/test`（连通性测试）

#### Knowledge Base
- `GET /api/ai/kb`（分页）
- `POST /api/ai/kb`
- `PUT /api/ai/kb/{id}`
- `DELETE /api/ai/kb/{id}`
- `POST /api/ai/kb/{id}/documents/upload`（multipart）
- `GET /api/ai/kb/{id}/documents`（分页）
- `GET /api/ai/kb/{id}/documents/{docId}`（详情）
- `POST /api/ai/kb/{id}/documents/{docId}/reindex`（重试/重建）
- `POST /api/ai/kb/{id}/search`（调试：向量检索测试）

#### Tools
- `GET /api/ai/tools`（分页）
- `POST /api/ai/tools`
- `PUT /api/ai/tools/{id}`
- `DELETE /api/ai/tools/{id}`
- `POST /api/ai/tools/{id}/test`（模拟执行/连通性）
- `POST /api/ai/tools/{id}/enable`
- `POST /api/ai/tools/{id}/disable`

#### Agents
- `GET /api/ai/agents`（分页）
- `POST /api/ai/agents`
- `PUT /api/ai/agents/{id}`
- `DELETE /api/ai/agents/{id}`
- `POST /api/ai/agents/{id}/publish`（发布/启用）
- `POST /api/ai/agents/{id}/unpublish`
- `GET /api/ai/agents/{id}/config`（供工作台加载）

#### Chat/Copilot
- `POST /api/ai/chat/sessions`（创建会话）
- `GET /api/ai/chat/sessions`（分页）
- `GET /api/ai/chat/sessions/{id}`（详情）
- `POST /api/ai/chat/sessions/{id}/messages`（发送消息；返回 messageId）
- `GET /api/ai/chat/sessions/{id}/messages`（分页/列表）
- `GET /api/ai/chat/sessions/{id}/stream?messageId=...`（SSE）
- `POST /api/ai/chat/sessions/{id}/stop`（终止生成）
- `GET /api/ai/chat/sessions/{id}/export`（导出）

#### Workflow
- `GET /api/ai/workflows`（分页）
- `POST /api/ai/workflows`
- `PUT /api/ai/workflows/{id}`
- `DELETE /api/ai/workflows/{id}`
- `POST /api/ai/workflows/{id}/run`
- `GET /api/ai/workflows/{id}/runs`
- `GET /api/ai/workflows/{id}/runs/{runId}`

### Configuration (application.yml)
- `ai.llm.defaultProvider`
- `ai.llm.timeoutMs`
- `ai.llm.retry.maxAttempts`
- `ai.llm.fallback.enabled`
- `ai.kb.vectorStore.type`（milvus/qdrant/chroma/...）
- `ai.kb.embedding.modelId`
- `ai.storage.type`（local/minio/oss）
- `ai.security.masterKey`（仅后端配置，不能下发前端）

## Database Design (MySQL Draft)
### Table Naming
- 统一使用 `ai_` 前缀，避免与若依原表冲突

### Core Tables (Draft Schema)
#### ai_secret（密钥/凭据）
- id (bigint, pk)
- name（显示名）
- secret_ciphertext（密文）
- secret_mask（脱敏展示，如 `sk-****abcd`）
- secret_type（api_key/bearer/basic）
- enabled
- create_by/create_time/update_by/update_time

#### ai_model_provider（模型厂商）
- id (bigint, pk)
- name（厂商名）
- type（openai/azure/qwen/zhipu/local...）
- base_url
- auth_ref_id（指向 ai_secret）
- enabled
- remark
- create_by/create_time/update_by/update_time

#### ai_model（模型实例）
- id (bigint, pk)
- provider_id
- model_name（如 gpt-4.1-mini）
- model_type（chat/embedding）
- context_window
- max_output_tokens
- temperature_default
- enabled
- pricing_json（可选：计费配置）
- create_by/create_time/update_by/update_time

#### ai_tool（工具定义）
- id
- name
- code（唯一标识，供 function calling 绑定）
- tool_type（http/es_query/loki_query/prom_query/jira/feishu...）
- schema_json（参数 JSON Schema）
- config_json（endpoint、headers 模板、超时等）
- auth_ref_id（指向 ai_secret，可空）
- enabled
- create_by/create_time/update_by/update_time

#### ai_kb（知识库）
- id
- name
- description
- embedding_model_id（指向 ai_model）
- vector_store_type
- vector_store_config_json
- enabled
- create_by/create_time/update_by/update_time

#### ai_kb_document（知识库文档）
- id
- kb_id
- file_name
- file_type（pdf/md/docx/txt）
- file_url（local/minio）
- parse_status（pending/running/success/failed）
- parse_error
- chunk_count
- create_by/create_time/update_by/update_time

#### ai_kb_chunk（文档切片）
- id
- kb_id
- document_id
- chunk_index
- content
- content_hash
- token_count
- vector_id（向量库主键/引用）
- create_time

#### ai_agent（智能体）
- id
- name
- persona
- system_prompt
- model_id（chat 模型）
- memory_policy（none/short/summary）
- memory_max_messages
- enabled
- create_by/create_time/update_by/update_time

#### ai_agent_kb（智能体绑定知识库）
- id
- agent_id
- kb_id

#### ai_agent_tool（智能体绑定工具）
- id
- agent_id
- tool_id

#### ai_chat_session（会话）
- id
- agent_id
- user_id（若依用户）
- title
- status（active/closed）
- last_message_time
- create_time

#### ai_chat_message（会话消息）
- id
- session_id
- role（user/assistant/system/tool）
- content
- token_usage_json
- tool_calls_json（工具调用请求）
- tool_results_json（工具返回摘要）
- citations_json（RAG 引用）
- create_time

#### ai_workflow（工作流）
- id
- name
- description
- definition_json（节点/边/参数）
- enabled
- create_by/create_time/update_by/update_time

#### ai_workflow_run（工作流运行记录）
- id
- workflow_id
- trigger_type（manual/webhook/schedule）
- input_json
- status（running/success/failed）
- output_json
- error
- start_time/end_time
- create_by

## Frontend Design (RuoYi Vue3)
### Menus & Routes (建议)
- AI 能力
  - 模型管理：`/ai/model`
  - 工具/插件管理：`/ai/tool`
  - 知识库管理：`/ai/kb`
  - 智能体管理：`/ai/agent`
  - 日志分析工作台：`/ai/copilot`
  - 工作流编排：`/ai/workflow`

### Page Responsibilities
- 模型管理：厂商/模型实例 CRUD、密钥配置（仅设置/更新）、连通性测试、启停
- 工具管理：工具 CRUD、Schema（JSON Schema）编辑、endpoint/headers 配置、测试执行、启停
- 知识库：KB CRUD、文档上传、入库进度、失败重试、检索测试、引用预览
- 智能体：persona/system prompt、选择 chat 模型、勾选工具、绑定 KB、记忆策略、发布/启用
- Copilot
  - 会话列表 + 对话区
  - SSE 流式输出
  - 展示工具调用轨迹（参数/耗时/状态/摘要）、RAG 引用（文档名/片段/链接）
- 工作流：第一期可用 JSON 编辑 + 预览；后续升级为图形化编排；支持运行与 run 记录查看

### Frontend API Layer
- `src/api/ai/model.ts`
- `src/api/ai/tool.ts`
- `src/api/ai/kb.ts`
- `src/api/ai/agent.ts`
- `src/api/ai/chat.ts`
- `src/api/ai/workflow.ts`
- SSE：基于 `EventSource` 或 fetch + readable stream（按当前项目封装方式选）

## ADDED Requirements
### Requirement: 知识库与 RAG 能力
系统 SHALL 提供运维文档、故障复盘报告的上传、向量化处理和基于向量检索的问答能力，并在最终回答中返回引用来源（文档 + chunk）。

#### Scenario: 历史故障排查（RAG）
- **WHEN** 用户在工作台输入一段未知异常日志
- **THEN** 系统检索相似历史故障/Runbook
- **AND THEN** 模型输出中包含引用（文档名、片段或链接）

### Requirement: 工具调用 (Function Calling)
系统 SHALL 允许为智能体动态配置工具，并在对话/工作流执行中按需触发。

#### Scenario: 动态上下文补全（工具调用）
- **WHEN** 单条日志不足以定位问题
- **THEN** 智能体调用“日志查询工具”拉取同 `trace_id` 的上下文
- **AND THEN** 可调用“指标查询工具”补充 CPU/内存/延迟等指标
- **AND THEN** 将工具结果融合进最终 RCA

### Requirement: 会话记忆 (Memory)
系统 SHALL 支持会话级上下文记忆策略配置（无/短期窗口/摘要长期记忆），并可在智能体配置中控制窗口大小。

#### Scenario: 多轮排查连续性
- **WHEN** 用户连续追问同一故障
- **THEN** 智能体无需重复输入关键信息（如服务名、traceId、时间范围）即可继续推理

### Requirement: 审计与合规
系统 SHALL 对模型调用、工具调用进行审计记录，并对输入输出进行脱敏与权限控制。

#### Scenario: 敏感信息保护
- **WHEN** 日志包含手机号/身份证/Token 等敏感字段
- **THEN** 存储与展示时应脱敏（策略可配置）
- **AND THEN** 原始日志仅对具备特定权限用户可见

## MODIFIED Requirements
### Requirement: 模型管理
模型管理 SHALL 从“简单模型直连配置”升级为“厂商/密钥/模型实例/策略”四层模型，并提供连通性测试与启停能力。

### Requirement: 智能体管理
智能体管理 SHALL 支持 persona/system prompt、绑定 chat 模型、绑定知识库集合、勾选工具集合、会话记忆策略配置、发布/启用控制。

## REMOVED Requirements
### Requirement: 旧版简单模型直连
**Reason**：缺乏统一的模型抽象、工具调用与会话状态维护，无法支撑复杂日志排查场景。  
**Migration**：迁移至统一 LLM Gateway，并提供数据迁移脚本/手工迁移指引。
