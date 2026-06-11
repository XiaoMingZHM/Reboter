# Backend 后端服务层设计文档

> 上层架构见 [../docs/design.md](../docs/design.md)  
> Core 层接口见 [../core/DESIGN.md](../core/DESIGN.md)

## 1. 模块职责

轻量 HTTP 服务（FastAPI），无数据库，工作流定义和日志均为文件存储。

| 模块 | 文件 | 职责 |
|------|------|------|
| api | `api.py` | REST + WebSocket API |
| runner | `runner.py` | 运行实例管理：启动/暂停/终止 |
| log_channel | `log_channel.py` | 实时日志通道：缓冲 + fanout + 历史缓存 |
| log | `log.py` | 执行日志持久化（JSON Lines） |

## 2. API 设计（api.py）

### 2.1 REST 端点

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/api/workflows` | 列出所有工作流（扫描 workflows/ 目录） |
| `GET` | `/api/workflows/{id}` | 获取单个工作流详情 |
| `POST` | `/api/workflows` | 创建工作流（保存为 YAML） |
| `PUT` | `/api/workflows/{id}` | 更新工作流 |
| `DELETE` | `/api/workflows/{id}` | 删除工作流 |
| `POST` | `/api/workflows/{id}/run` | 触发执行，返回 run_id |
| `GET` | `/api/runs` | 列出所有运行实例 |
| `GET` | `/api/runs/{run_id}` | 获取运行实例状态 |
| `POST` | `/api/runs/{run_id}/stop` | 终止运行 |
| `GET` | `/api/runs/{run_id}/logs` | 分页获取历史日志（从文件读取） |

### 2.2 WebSocket 端点

```
WS /ws/logs/{run_id}
```

连接后先回放历史日志，再接入实时流。详见 [6. 实时日志推送](#6-实时日志推送)。

### 2.3 响应模型

```python
class WorkflowSummary(BaseModel):
    id: str
    name: str
    description: str

class RunStatus(BaseModel):
    run_id: str
    workflow_id: str
    status: str        # pending | running | completed | failed | stopped
    current_node: str | None
    started_at: datetime | None
    finished_at: datetime | None

class LogEntry(BaseModel):
    run_id: str
    node_id: str
    timestamp: datetime
    stream: str
    content: str
```

## 3. Runner（runner.py）

### 3.1 职责

管理运行实例的生命周期，维护当前执行到哪个节点。

### 3.2 数据结构

```python
class RunInstance:
    run_id: str
    workflow: Workflow
    status: RunStatus
    log_channel: LogChannel
    task: asyncio.Task | None     # 调度任务的 asyncio.Task
    cancel_event: asyncio.Event   # 用于外部取消
```

### 3.3 接口

```python
class Runner:
    def __init__(self, workflows_dir: str, logs_dir: str): ...

    def list_runs(self) -> list[RunStatus]: ...

    def get_run(self, run_id: str) -> RunInstance | None: ...

    async def start_run(self, workflow_id: str) -> str:
        """启动工作流执行，返回 run_id"""
        # 1. 加载 workflow
        # 2. 创建 LogChannel
        # 3. 启动 asyncio.Task 执行 Scheduler.run()
        # 4. 返回 run_id
        ...

    async def stop_run(self, run_id: str) -> None:
        """终止运行"""
        # 设置 cancel_event，取消 asyncio.Task
        ...

    def get_log_channel(self, run_id: str) -> LogChannel | None: ...
```

### 3.4 run_id 生成规则

格式：`{workflow_id}-{timestamp}`，如 `firmware_build-20260612-143000`

## 4. LogChannel（log_channel.py）

### 4.1 数据结构

```python
class LogChannel:
    _queue: asyncio.Queue         # 日志缓冲区
    _listeners: list[asyncio.Queue]  # 当前已连接的消费者
    _history: list[LogMessage]    # 历史日志（供重连回放）
    _max_history: int = 10000     # 历史缓存上限
```

### 4.2 工作流程

```
Executor(逐行 stdout/stderr)
    ↓  asyncio.Queue.put()
LogChannel._queue
    ↓  后台协程 fanout broadcast
    ├── _history（历史缓存）
    ├── _listeners[0]（WebSocket 客户端 1）
    ├── _listeners[1]（WebSocket 客户端 2）
    └── 文件持久化（JSON Lines）
```

### 4.3 接口

```python
class LogChannel:
    def __init__(self, run_id: str, log_file_path: str): ...

    async def put(self, msg: LogMessage): ...

    def add_listener(self, listener: asyncio.Queue): ...

    def remove_listener(self, listener: asyncio.Queue): ...

    @property
    def history(self) -> list[LogMessage]: ...

    async def start(self):
        """启动后台协程，从 _queue 消费并广播"""
        ...

    async def stop(self):
        """停止后台协程"""
        ...
```

## 5. 日志持久化（log.py）

### 5.1 存储格式

JSON Lines，每次运行生成一个文件：

```
logs/{run_id}.jsonl
```

每行一条日志：

```json
{"run_id":"...","node_id":"compile","timestamp":"2026-06-12T14:30:01.123Z","stream":"stdout","content":"compiling main.c..."}
```

### 5.2 接口

```python
class LogPersistence:
    def __init__(self, logs_dir: str): ...

    async def append(self, run_id: str, msg: LogMessage): ...

    def read_logs(
        self, run_id: str, offset: int = 0, limit: int = 100
    ) -> tuple[list[LogMessage], int]:
        """分页读取日志，返回 (日志列表, 总数)"""
        ...

    def list_runs(self) -> list[str]:
        """列出所有有日志的 run_id"""
        ...
```

## 6. 实时日志推送

### 6.1 WebSocket 处理逻辑

```python
@websocket("/ws/logs/{run_id}")
async def stream_logs(ws: WebSocket, run_id: str):
    await ws.accept()
    channel = runner.get_log_channel(run_id)

    if channel is None:
        await ws.close(code=4004, reason="Run not found")
        return

    # 1. 回放历史日志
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

### 6.2 多连接与重连

| 场景 | 处理 |
|------|------|
| 多客户端同时观看 | fanout 广播，每个 WebSocket 对应独立 listener Queue |
| 断线重连 | 重连后先回放 `_history`，再接入实时流 |
| 运行已结束才连接 | `_history` 中完整日志直接回放，返回完成状态 |
| 内存压力 | `_history` 上限 10000 条，超出丢弃最早消息，完整日志从 REST 分页获取 |

### 6.3 系统事件

除日志行外，还推送节点状态变更事件（`stream: "system"`）：

| event | 触发时机 |
|-------|---------|
| `node_start` | 节点开始执行 |
| `node_end` | 节点执行完毕（附带 return_code） |
| `node_retry` | 节点执行失败，即将重试 |
| `workflow_start` | 工作流开始执行 |
| `workflow_end` | 工作流执行完毕（附带最终状态） |

## 7. 启动配置

```python
app = FastAPI(title="Reboter", version="0.1.0")

# 静态文件目录
WORKFLOWS_DIR = os.getenv("REBOTER_WORKFLOWS_DIR", "workflows")
LOGS_DIR = os.getenv("REBOTER_LOGS_DIR", "logs")

# 全局 Runner 实例
runner = Runner(WORKFLOWS_DIR, LOGS_DIR)
```

启动命令：

```bash
uvicorn backend.api:app --host 0.0.0.0 --port 8000 --reload
```
