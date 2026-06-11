# Reboter 头脑风暴记录

> 本文档记录了 Reboter 项目的构思过程、调研结论和核心思路推导。  
> 详细设计见 [design.md](design.md)。

## 1. 问题起源

**观察**：程序员日常工作中，很多任务天然形成一个有向图结构：
- 编译环境跑编译命令
- 编译成功后，连到远程设备烧录固件
- 烧录完成后，上服务器跑测试

这些步骤有明确的顺序和条件依赖，但现有工具要么太重（Airflow、Rundeck），要么模型不匹配（Node-RED 是消息流、Ansible 是线性）。

**抽象**：
- 节点 = 操作任务（在某环境执行某命令）
- 有向边 = 满足条件后的下一组操作

## 2. 核心定位

**Reboter 是胶水层，不是执行层。**

关键假设：用户已经完成了每个环节的初步自动化，有确定的脚本和输入输出。Reboter 不负责脚本本身，只负责：
1. 按条件串联它们
2. 跨异构环境（本地/SSH/串口）调度
3. 提供可视化展示

这意味着：
- 节点只需要知道"在哪里执行什么命令"，不需要关心脚本内部逻辑
- 边条件基于命令的执行结果（退出码、输出匹配）
- 用户可以用 YAML 描述流程，也可以用未来的可视化编辑器

## 3. 数据模型推导

### 3.1 环境（Environment）

最初考虑将执行环境信息直接放在节点里，但发现：
- 多个节点可能共用同一个 SSH 服务器或串口设备
- 环境配置（host、port、key_file）与任务逻辑无关，应该解耦

因此 Environment 独立建模，节点通过 `env_id` 引用。

### 3.2 节点（Node）

极简设计：
- `env_id` — 在哪执行
- `command` — 执行什么
- `workdir` — 工作目录（可选）
- `env_vars` — 环境变量（可选）
- `timeout` — 超时（可选）
- `retry` — 重试次数

用户已有的脚本通常通过命令行调用，所以 command 是核心。workdir 和 env_vars 应对脚本对环境有要求的场景。

### 3.3 边（Edge）与条件（Condition）

边描述"如果节点 X 的结果满足条件 Y，则执行节点 Z"。

条件类型：
- `return_code` — 最常用，退出码 0 = 成功
- `stdout_match` / `stderr_match` — 正则匹配输出内容，应对"返回 0 但需要判断特定输出"的场景
- `always` — 无条件执行下一步

一个节点可以有多条出边，调度器按顺序匹配第一个满足条件的边。

### 3.4 工作流（Workflow）

Workflow 是顶层容器，包含：
- 环境定义列表
- 节点列表
- 边列表
- 全局变量（可在 command、workdir 中通过 `{{var}}` 引用）
- 入口节点

## 4. 技术选型推导

### 4.1 后端框架

需求：轻量本地部署、原生 async（执行器是 asyncio）、内置 WebSocket（实时日志）、与 Pydantic 模型层无缝对接。

选项对比：
- **FastAPI** — 原生 async + WebSocket + Pydantic + 自动 OpenAPI 文档，完美契合
- Flask — 需要扩展，async 是一等公民之外
- Django — 太重，不适合本地部署
- Litestar — 类似 FastAPI 但社区小

**结论**：FastAPI。

### 4.2 SSH 库

需求：流式读取命令输出（逐行推日志）、原生 asyncio。

选项对比：
- **paramiko** — 成熟但不原生支持 asyncio，流式读取需要额外封装
- **asyncssh** — 纯 asyncio 实现，接口与本地执行器一致

**结论**：asyncssh。

### 4.3 前端框架

需求：DAG 可视化、节点编辑、状态着色、实时日志展示。

选项对比：
- **React Flow** — 生态最大、自定义节点灵活、API 简洁
- Vue Flow — React Flow 的 Vue 移植
- AntV X6 / LogicFlow — 框架无关，但与 React/Vue 集成需额外适配

**结论**：React + React Flow。

## 5. 实时日志推送方案

全链路 asyncio，无额外进程或中间件：

```
Executor(逐行读 stdout/stderr)
    ↓  asyncio.Queue.put()
LogQueue (per run_id)
    ↓  fanout broadcast
WebSocket connections (1:N)
    ↓  ws.send_json()
Browser
```

关键设计：
- 每个运行实例一个 LogChannel，包含 Queue（缓冲）+ Listeners（消费者列表）+ History（历史缓存）
- WebSocket 连接时先回放历史，再接入实时流（支持断线重连）
- system stream 推送节点状态事件（node_start / node_end / workflow_end），驱动前端图着色

## 6. 竞品调研

调研了现有类似项目，结论是：**有空间，没有完全命中 Reboter 场景的工具。**

| 项目 | 核心模型 | 环境支持 | 可视化 | 胶水层定位 | 与 Reboter 的差异 |
|------|----------|----------|--------|-----------|-------------------|
| **Node-RED** | 流式图（消息驱动） | 本地 + IoT 设备 + HTTP | 浏览器拖拽编辑流 | 是，拼接各种节点 | 消息驱动而非 DAG 调度；不擅长 SSH 远程命令编排；更适合事件触发而非批处理流水线 |
| **Rundeck** | Job + Workflow（线性步骤 + 条件分支） | SSH、WinRM、本地、脚本 | Web UI 查看执行 | **最接近**，编排已有脚本和 runbook | Java 重型；无原生串口支持；无 DAG 可视化编辑；偏运维场景，商业版收费 |
| **Apache Airflow** | DAG（Python 代码定义） | 各种云 Operator、BashOperator | Web UI 查看 DAG 状态和日志 | 偏数据管道（ETL/ML），不是胶水层 | 面向数据工程；部署重（Celery + DB + Scheduler）；不支持串口；学习成本高 |
| **Ansible** | Playbook（线性 YAML 任务列表） | SSH、WinRM、本地 | 无原生 UI（Tower 有） | 是，但偏配置管理 | 线性执行，无 DAG 条件分支图；无可视化编辑器；不适合硬件烧录场景 |
| **n8n** | 流式图（节点连接） | HTTP/API 为主 | 浏览器可视化编辑器 | 偏 API 集成 | 面向 SaaS API 对接（Webhook、HTTP），不支持 SSH/串口命令执行 |
| **Jenkins Pipeline** | Stage DAG（Jenkinsfile） | SSH、本地、Docker | Blue Ocean 可视化 | CI/CD 专用 | 绑定 CI/CD 场景；无串口支持；Jenkinsfile 语法复杂 |

### 6.1 关键发现

**Rundeck 是理念上最接近的**——核心定位就是"编排你已有的脚本和 runbook"，支持 SSH 远程执行，有 Web UI。但问题：
- Java 技术栈，部署重
- 没有原生串口支持（嵌入式场景缺失）
- Workflow 是线性步骤列表，不是真正的 DAG 可视化
- 没有条件分支的图编排能力

**Node-RED 在 IoT/硬件圈用得很多**，支持串口、MQTT、GPIO，可视化编辑体验最好。但执行模型是消息驱动（一个节点触发下一个），不是 DAG 调度，且 SSH 远程命令执行需要自己写节点。

### 6.2 Reboter 的差异化价值

1. **轻量本地部署**——不需要数据库、消息队列，YAML 定义工作流
2. **异构环境原生支持**——local / SSH / serial 三种执行目标一等公民
3. **DAG 可视化编排**——条件分支在图上直接可见，不是隐藏的逻辑
4. **极简胶水定位**——不管护用户脚本，只做串联和条件分支

## 7. 架构分层

保持三层解耦：

```
Frontend (React + React Flow)
    ↕ REST + WebSocket
Backend (FastAPI)
    ↕ Python 调用
Core (纯 Python 库，可 CLI 驱动)
```

**为什么 Core 独立？**
- Phase 1 可以只用 CLI 驱动 Core，验证图调度逻辑
- 后续加 Backend 和 Frontend 不需要改 Core
- Core 可以被其他项目复用

**为什么无数据库？**
- 初始版本本地部署，YAML + 日志文件足够
- 后续演进为服务模式时，可以平滑加入数据库

## 8. 开发阶段规划

1. **Phase 1 — Core MVP**
   - models + graph + LocalExecutor + scheduler + CLI
   - 目标：跑通一个 YAML 工作流（本地命令执行）

2. **Phase 2 — 远程执行器**
   - SSHExecutor（asyncssh）+ SerialExecutor（pyserial-asyncio）
   - 目标：跑通跨环境的编译→烧录→测试流程

3. **Phase 3 — Backend**
   - FastAPI 服务，工作流管理 + 实时日志 WebSocket
   - 目标：可以通过 API 触发执行，WebSocket 推送日志

4. **Phase 4 — Frontend**
   - React Flow 图可视化 + 编辑器 + 监控面板
   - 目标：可视化编排和执行监控

## 9. 核心思路总结

**一句话**：Reboter 是一个轻量级胶水层，用 DAG 模型将用户已有的自动化脚本（编译、烧录、测试等）按条件串联，支持跨本地/SSH/串口环境调度，提供可视化编排和实时日志。

**关键设计原则**：
1. **胶水层，不管护脚本**——用户已有脚本，框架只做编排
2. **环境解耦**——Environment 独立建模，节点引用
3. **极简节点**——环境 + 命令 + 可选配置，透传不解释
4. **条件可视化**——边条件在图上直接可见，不是隐藏逻辑
5. **全链路异步**——asyncio 贯穿执行器、调度器、日志推送
6. **轻量本地**——无数据库，YAML + 文件日志，后续可演进

**技术栈**：Python 3.11+ / asyncio / FastAPI / React Flow / asyncssh / pyserial-asyncio

---

*文档创建时间：2026-06-02*  
*状态：头脑风暴完成，准备进入 Phase 1 详细设计与编码*
