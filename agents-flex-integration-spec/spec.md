# AI Log Analysis Platform - Agents-Flex Integration Spec

## Why
目前全场景AI日志分析平台仅实现了简单的模型管理和智能体管理。为了提升平台的智能化排查能力，需要引入 `agents-flex` 框架（Java 生态大语言模型应用开发框架）的强大能力，将传统的“被动日志检索”升级为“主动的智能排查助手”，将积累的历史运维经验转化为“数字资产”，显著缩短故障平均修复时间 (MTTR)。

## What Changes
- 引入 **多大语言模型 (LLM) 统一接入层**，支持国内外主流大模型及本地部署模型（替代原有的简单模型管理）。
- 新增 **工具/插件管理 (Tools / Function Calling)** 模块，允许智能体动态调用外部接口（如 Elasticsearch, Prometheus, Jira）。
- 新增 **知识库与 RAG (Vector Stores)** 模块，支持上传运维文档、历史故障报告并向量化，提供检索增强生成能力。
- 新增 **会话记忆 (Memory)** 功能，支持多轮交互式日志排查。
- 新增 **工作流编排 (Chains)** 模块，支持配置标准化的日志处理自动化流水线。
- **BREAKING**: 原有简单的模型管理和智能体管理底层逻辑将重构，以适配 `agents-flex` 的抽象架构。

## Impact
- Affected specs: 模型管理、智能体管理、日志分析对话界面
- Affected code: 后端 Spring Boot AI 核心模块，前端 Vue3 智能体配置与工作台页面

## ADDED Requirements
### Requirement: 知识库与 RAG 能力
系统 SHALL 提供运维文档、故障复盘报告的上传、向量化处理和基于向量检索的问答能力。
#### Scenario: 历史故障排查
- **WHEN** 用户在工作台输入一段未知异常日志
- **THEN** 智能体自动检索向量知识库中的历史相似故障，并结合 LLM 给出带引用来源的修复建议。

### Requirement: 工具调用 (Function Calling)
系统 SHALL 允许为智能体动态配置一组工具（如 ES 查询工具、监控指标获取工具）。
#### Scenario: 动态上下文补全
- **WHEN** 提供的单条日志信息不足以定位问题
- **THEN** 智能体自主调用 ES 查询工具获取同一 `trace_id` 的完整链路日志，或调用监控工具获取 CPU 负载情况进行综合分析。

## MODIFIED Requirements
### Requirement: 智能体管理
升级原有的智能体管理，支持配置人设 (Persona)、绑定向量知识库、勾选工具列表以及设置会话记忆策略 (短时/长时记忆)。

## REMOVED Requirements
### Requirement: 旧版简单模型直连
**Reason**: 缺乏统一的 Prompt 管理、工具调用和会话状态维护，难以满足复杂的日志分析场景。
**Migration**: 迁移至基于 `agents-flex` 的统一 LLM 接入层。
