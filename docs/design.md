# Reboter 设计文档

> 详细设计文档。头脑风暴过程与思路推导见 [brainstorm.md](brainstorm.md)。

## 1. 项目概述

Reboter 是一个基于**有向图**的自动化执行框架。

**定位：胶水层。** 用户在每个环节已有现成的脚本和工具，Reboter 不负责脚本本身，只负责将它们串联起来，按条件编排执行顺序。

典型场景：编译 → 烧录 → 测试，三个环节各有独立脚本，Reboter 将它们组织为一条自动化流水线。

核心理念：节点 = 在某个环境里跑一条命令，边 = 根据执行结果决定下一步去哪。

## 2. 系统架构

```
+---------------------+       +---------------------+
|      Frontend       | <---> |       Backend        |
|   (流程可视化/编排)   |  API  |   (调度与执行引擎)    |
+---------------------+       +----------+----------+
                                         |
                              +----------+----------+
                              |     Core Engine      |
                              |  (图模型 + 执行器)    |
                              +---------------------+
```

初始版本本地部署，无数据库依赖。工作流定义以 YAML 文件存储，执行日志写入本地文件。三层架构（Frontend / Backend / Core）保持解耦，后续可平滑演进为服务模式。

## 3. 核心数据模型

### 3.1 环境（Environment）

描述"怎么连上执行目标"，与节点解耦，可被多个节点复用。

```
Environment:
  id:          str                    # 唯一标识
  name:        str                    # 显示名称，如 "编译服务器"、"测试板"
  type:        enum                   # local | ssh | serial
  config:      dict                   # 连接参数，按 type 区分
```

各 type 的 config 结构：

```yaml
# local — 本地执行
type: local
config: {}                          # 无需额外配置

# ssh — 远程 SSH
type: ssh
config:
  host: "192.168.1.100"
  port: 22
  user: "dev"
  key_file: "~/.ssh/id_rsa"         # 密钥认证
  # password: "xxx"                 # 密码认证（二选一）

# serial — 串口
type: serial
config:
  port: "/dev/ttyUSB0"
  baudrate: 115200
```

### 3.2 节点（Node）

一个节点 = 在一个环境里执行一条命令。

```
Node:
  id:          str                    # 唯一标识
  name:        str                    # 显示名称，如 "编译固件"
  env_id:      str                    # 引用 Environment.id
  command:     str                    # 要执行的命令
  workdir:     str | null             # 执行的工作目录（可选）
  env_vars:    dict | null            # 额外的环境变量（可选）
  timeout:     int | null             # 超时秒数（可选，默认无限制）
  retry:       int                    # 失败重试次数，默认 0
```

说明：
- `command` 以命令行操作为主，框架透传不解释
- `workdir` 覆盖环境默认路径，SSH 场景下为远端路径
- `env_vars` 以追加/覆盖方式注入，不污染全局环境

### 3.3 边（Edge）

边描述节点间的条件转移，条件基于命令的执行结果判定。

```
Edge:
  id:          str
  source:      str                    # 源节点 ID
  target:      str                    # 目标节点 ID
  condition:   Condition              # 转移条件
```

条件模型：

```
Condition:
  type:        enum                   # return_code | stdout_match | stderr_match | always
  value:       str | int              # 匹配值
```

条件类型说明：

| type | 含义 | value 示例 | 说明 |
|------|------|-----------|------|
| `return_code` | 按退出码判定 | `0` | 最常用，0 = 成功，非 0 = 失败 |
| `stdout_match` | 按标准输出正则匹配 | `"BUILD SUCCESS"` | 在 stdout 中搜索匹配 |
| `stderr_match` | 按标准错误正则匹配 | `"ERROR.*timeout"` | 在 stderr 中搜索匹配 |
| `always` | 无条件转移 | `null` | 忽略结果，始终执行下一节点 |

一个节点可以有多条出边，调度器按顺序匹配第一个满足条件的边。若所有边都不满足，流程终止并报错。

### 3.4 工作流（Workflow）

```
Workflow:
  id:          str
  name:        str                    # 如 "固件全量构建与测试"
  description: str
  environments: list[Environment]    # 环境定义
  nodes:       list[Node]
  edges:       list[Edge]
  variables:   dict                   # 全局变量，可在命令中通过 {{var}} 引用
  entry_node:  str                    # 入口节点 ID
```

YAML 示例：

```yaml
name: "固件全量构建与测试"
variables:
  BUILD_DIR: "/home/dev/project"
  FIRMWARE: "output/firmware.bin"

environments:
  - id: build_server
    name: "编译服务器"
    type: ssh
    config:
      host: "192.168.1.100"
      user: "dev"
      key_file: "~/.ssh/id_rsa"

  - id: test_board
    name: "测试板"
    type: serial
    config:
      port: "/dev/ttyUSB0"
      baudrate: 115200

  - id: test_server
    name: "测试服务器"
    type: ssh
    config:
      host: "192.168.1.200"
      user: "tester"
      key_file: "~/.ssh/id_rsa"

nodes:
  - id: compile
    name: "编译固件"
    env_id: build_server
    command: "make -j8 release"
    workdir: "{{BUILD_DIR}}"
    timeout: 600

  - id: flash
    name: "烧录固件"
    env_id: test_board
    command: "flash_tool write {{FIRMWARE}}"
    timeout: 120

  - id: test
    name: "运行测试"
    env_id: test_server
    command: "python run_tests.py --target 192.168.1.50"
    workdir: "/home/tester/tests"
    timeout: 300

edges:
  - { source: compile, target: flash, condition: { type: return_code, value: 0 } }
  - { source: flash,   target: test,  condition: { type: return_code, value: 0 } }
  - { source: compile, target: notify_fail, condition: { type: return_code, value: 1 } }
```

## 4. 模块拆分

### 4.1 Core — 核心引擎层

纯 Python 库，无外部服务依赖，可独立使用（CLI 驱动）。

| 模块 | 职责 |
|------|------|
| `models` | 数据结构定义（Node、Edge、Environment、Workflow、Condition），YAML 序列化/反序列化，校验 |
| `graph` | 图操作：构建、环检测、连通性检查、入口节点推导、出边匹配 |
| `executor` | 命令执行器，按环境类型分发：`LocalExecutor`、`SSHExecutor`、`SerialExecutor`，统一流式接口 `run(cmd, workdir, env_vars, timeout, log_queue) -> ExecResult`，执行过程逐行推送日志 |
| `scheduler` | 调度引擎：从 entry_node 出发，执行节点 → 收集结果 → 匹配出边 → 跳转下一节点，处理超时和重试 |
| `context` | 运行时上下文：全局变量 + 节点输出（stdout/stderr/return_code），支持 `{{var}}` 模板替换注入到后续节点的 command 和 workdir |

### 4.2 Backend — 后端服务层

轻量 HTTP 服务（FastAPI），无数据库，工作流定义和日志均为文件存储。

| 模块 | 职责 |
|------|------|
| `api` | REST + WebSocket API：加载/保存工作流 YAML、触发执行、查询状态、推送实时日志 |
| `runner` | 运行实例管理：启动/暂停/终止工作流，维护当前执行到哪个节点 |
| `log_channel` | 实时日志通道：`asyncio.Queue` 缓冲 + fanout 广播 + 历史缓存（供断线重连回放） |
| `log` | 执行日志持久化：每次运行生成一份 JSON Lines 日志文件（按时间戳），全量记录 |

### 4.3 Frontend — 前端展示层

| 模块 | 职责 |
|------|------|
| `graph-view` | 有向图可视化：节点 + 边 + 执行状态着色（pending/running/success/failed） |
| `editor` | 流程编辑器：创建/编辑节点和边，配置环境、命令、条件 |
| `monitor` | 执行监控：实时日志流、当前进度、节点输出查看 |

## 5. 执行流程

```
Scheduler.run(workflow):
  context = Context(workflow.variables)
  current = workflow.entry_node

  while current is not None:
    node = workflow.get_node(current)
    
    # 模板替换：将 {{var}} 替换为 context 中的值
    resolved_cmd  = context.render(node.command)
    resolved_dir  = context.render(node.workdir)
    resolved_env  = context.render(node.env_vars)

    # 选择执行器并执行
    executor = ExecutorFactory.get(node.environment)
    result = executor.run(resolved_cmd, resolved_dir, resolved_env, node.timeout)

    # 记录结果到 context
    context.set(f"{node.id}.return_code", result.return_code)
    context.set(f"{node.id}.stdout", result.stdout)
    context.set(f"{node.id}.stderr", result.stderr)

    # 匹配出边
    next_node = None
    for edge in workflow.get_out_edges(current):
      if edge.condition.match(result):
        next_node = edge.target
        break

    if next_node is None and not is_terminal(current):
      raise NoMatchingEdgeError(current, result)

    current = next_node
```

## 6. 实时日志推送

### 6.1 数据流

```
Executor(逐行读 stdout/stderr)
    ↓  asyncio.Queue.put()
LogQueue (per run_id)
    ↓  fanout broadcast
WebSocket connections (1:N)
    ↓  ws.send_json()
Browser
```

整条链路透传在 asyncio 体系内，无额外进程或中间件。

### 6.2 日志消息格式

```json
{
  "run_id": "20260602-143000",
  "node_id": "compile",
  "timestamp": "2026-06-02T14:30:01.123Z",
  "stream": "stdout",
  "content": "compiling main.c..."
}
```

| 字段 | 说明 |
|------|------|
| `run_id` | 本次运行实例 ID |
| `node_id` | 当前执行的节点 ID |
| `timestamp` | ISO 8601 时间戳 |
| `stream` | `stdout` / `stderr` / `system`（system 用于节点开始、结束、错误等框架消息） |
| `content` | 单行内容 |

### 6.3 Executor 侧 — 流式读取

所有执行器实现统一的流式接口，执行过程中逐行推送日志，而非等执行完毕才返回：

```python
class BaseExecutor:
    async def run(self, cmd, workdir, env_vars, timeout, log_queue) -> ExecResult:
        ...

class LocalExecutor(BaseExecutor):
    async def run(self, cmd, workdir, env_vars, timeout, log_queue):
        process = await asyncio.create_subprocess_shell(
            cmd, cwd=workdir, env=env_vars,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE
        )
        # stdout 和 stderr 并发读取，各自独立推送
        await asyncio.gather(
            self._stream_pipe(process.stdout, "stdout", log_queue),
            self._stream_pipe(process.stderr, "stderr", log_queue),
        )
        return_code = await process.wait()
        return ExecResult(return_code, ...)

    async def _stream_pipe(self, stream, stream_name, log_queue):
        async for line in stream:
            await log_queue.put(LogMessage(
                stream=stream_name,
                content=line.decode().rstrip()
            ))
```

各环境类型的流式读取方式：

| 环境 | 库 | 流式方式 |
|------|------|---------|
| local | `asyncio.create_subprocess_shell` | `async for line in process.stdout` |
| SSH | `asyncssh` | `async for line in process.stdout`（原生 async，比 paramiko 更适合流式） |
| serial | `pyserial-asyncio` | `async for line in reader` |

注意：SSH 执行器从 paramiko 改为 **asyncssh**，因为 paramiko 不原生支持 asyncio，流式读取需要额外封装；asyncssh 是纯 asyncio 实现，接口与 local 一致。

### 6.4 Runner 侧 — 日志通道管理

每个运行实例维护一个 LogChannel，负责日志的分发和缓存：

```
LogChannel:
  _queue:     asyncio.Queue         # 日志缓冲区
  _listeners: list[asyncio.Queue]   # 当前已连接的消费者
  _history:   list[LogMessage]      # 历史日志（供重连后回放）
```

工作流：

1. Runner 启动执行时创建 LogChannel，将 log_queue 传给 executor
2. 后台协程持续从 `_queue` 取出消息，写入 `_history`，并广播到所有 `_listeners`
3. 同时将日志追加写入本地 JSON Lines 文件（持久化）

### 6.5 WebSocket 端点

```python
@websocket("/ws/logs/{run_id}")
async def stream_logs(ws: WebSocket, run_id: str):
    await ws.accept()
    channel = runner.get_log_channel(run_id)

    # 1. 先回放历史日志（前端刷新重连场景）
    for msg in channel.history:
        await ws.send_json(msg.to_dict())

    # 2. 注册为实时消费者
    listener = asyncio.Queue()
    channel.add_listener(listener)
    try:
        while True:
            msg = await listener.get()
            await ws.send_json(msg.to_dict())
    except WebSocketDisconnect:
        channel.remove_listener(listener)
```

### 6.6 多连接与重连

| 场景 | 处理 |
|------|------|
| 多个浏览器同时观看同一个 run | LogChannel 的 fanout 广播，每个 WebSocket 对应一个独立 listener Queue |
| 前端页面刷新 / 网络断开重连 | 重连后先回放 `_history` 中缓存的历史消息，再接入实时流，保证日志不丢失 |
| 运行已结束，前端才连接 | `_history` 中包含完整日志，直接回放；同时返回状态标记 run 已完成 |
| 内存压力（长时间运行日志过多） | `_history` 设置上限（如 10000 条），超出后丢弃最早的消息，完整日志以文件形式持久化可从 REST 接口分页获取 |

### 6.7 额外 WebSocket 事件

除日志行外，还推送节点状态变更事件，用于前端图着色：

```json
{
  "run_id": "20260602-143000",
  "node_id": "compile",
  "timestamp": "2026-06-02T14:30:00.000Z",
  "stream": "system",
  "content": "{\"event\": \"node_start\", \"node_id\": \"compile\"}"
}
```

事件类型：

| event | 触发时机 |
|-------|---------|
| `node_start` | 节点开始执行 |
| `node_end` | 节点执行完毕（附带 return_code） |
| `node_retry` | 节点执行失败，即将重试 |
| `workflow_start` | 工作流开始执行 |
| `workflow_end` | 工作流执行完毕（附带最终状态） |

前端监听 `system` stream，解析 event 更新图的节点颜色状态。

## 7. 关键设计决策


| 决策点 | 方案 | 理由 |
|--------|------|------|
| 项目定位 | 胶水层，不管护用户脚本 | 用户已有自动化脚本，框架只做编排串联 |
| 持久化 | 文件系统（YAML + 日志文件），无数据库 | 本地部署，简单直接，YAML 可版本控制 |
| 环境建模 | 独立 Environment 对象，节点引用 | 多个节点可能共用同一个环境，避免重复配置 |
| 边条件 | return_code + stdout/stderr 正则 + always | 覆盖主要判定场景，保持简洁 |
| 变量传递 | Context + `{{var}}` 模板 | 节点输出自动入 context，下游可引用，简单够用 |
| 执行模型 | 异步（asyncio） | 编译/烧录等长时间任务不阻塞，支持实时日志推送 |
| 执行结果 | 统一 ExecResult(return_code, stdout, stderr) | 所有执行器返回统一结构，调度器只关心结果 |
| SSH 库 | asyncssh（替代 paramiko） | 纯 asyncio 实现，流式读取接口与本地执行器一致，无需额外封装 |
| 实时日志 | asyncio.Queue + WebSocket fanout | 全链路异步，executor 逐行推日志，多客户端广播，支持断线重连回放 |

## 8. 技术选型

| 层级 | 技术 |
|------|------|
| Core | Python 3.11+, asyncio, pyyaml, asyncssh(SSH), pyserial-asyncio(串口) |
| Backend | FastAPI, uvicorn, WebSocket |
| Frontend | React + React Flow |
| 工作流定义 | YAML 文件 |
| 执行日志 | 本地文件（JSON Lines 格式，便于流式读取） |

## 9. 目录结构

```
Reboter/
├── reboter/                  # Python 包
│   ├── core/                 # 核心引擎
│   │   ├── models.py         # 数据模型
│   │   ├── graph.py          # 图操作
│   │   ├── executor/         # 执行器
│   │   │   ├── base.py       # 基类 + ExecResult
│   │   │   ├── local.py      # 本地执行
│   │   │   ├── ssh.py        # SSH 远程执行
│   │   │   └── serial.py     # 串口执行
│   │   ├── scheduler.py      # 调度引擎
│   │   └── context.py        # 运行时上下文
│   ├── backend/              # 后端服务
│   │   ├── api.py            # FastAPI 路由
│   │   ├── runner.py         # 运行管理
│   │   ├── log_channel.py    # 实时日志通道
│   │   └── log.py            # 日志持久化
│   └── cli.py                # CLI 入口
├── frontend/                 # 前端工程
│   └── ...
├── workflows/                # 用户工作流 YAML 存放目录
├── logs/                     # 执行日志存放目录
├── pyproject.toml
└── docs/
    └── design.md             # 本文档
```

## 10. 开发阶段

1. **Phase 1 — Core MVP**：models + graph + LocalExecutor + scheduler + CLI，能跑通一个 YAML 工作流
2. **Phase 2 — 远程执行器**：加入 SSHExecutor 和 SerialExecutor
3. **Phase 3 — Backend**：FastAPI 服务，工作流管理 + 实时日志 WebSocket
4. **Phase 4 — Frontend**：图可视化 + 编辑器 + 监控面板
