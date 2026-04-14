# Tasks
- [x] Task 1: 梳理项目核心功能实现原理
  - [x] SubTask 1.1: 检索和分析 `agents-flex` 的核心模块（core, chat, tool, mcp, store 等）源码。
  - [x] SubTask 1.2: 总结各个核心模块的设计模式和实现逻辑。
- [x] Task 2: 设计 RuoYi-Vue 集成架构与最佳方案
  - [x] SubTask 2.1: 评估若依（RuoYi-Vue）的技术栈和基础设施（Spring Boot, MyBatis, Redis, Security 等）。
  - [x] SubTask 2.2: 制定低侵入、模块化的集成架构策略。
- [x] Task 3: 编写详细的迁移分析报告
  - [x] SubTask 3.1: 将 Task 1 和 Task 2 的结果整合。
  - [x] SubTask 3.2: 针对每个核心功能（模型、记忆、工具、知识库、Text2SQL、Skills）撰写现状差异与具体迁移方案。
  - [x] SubTask 3.3: 最终生成并输出 `/workspace/agents-flex-ruoyi-migration-analysis.md` 报告文件。

# Task Dependencies
- Task 2 depends on Task 1
- Task 3 depends on Task 1 and Task 2