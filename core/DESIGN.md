# Core 核心引擎层设计文档

> 上层架构见 [../docs/design.md](../docs/design.md)

## 1. 模块职责

纯 Python 库，无外部服务依赖，可独立通过 CLI 驱动。

| 模块 | 文件 | 职责 |
|------|------|------|
| models | `models.py` | 数据结构定义、YAML 序列化/反序列化、校验 |
| graph | `graph.py` | 图操作：构建、环检测、连通性检查、入口节点推导 |
| executor | `executor/` | 命令执行器，按环境类型分发，统一流式接口 |
| scheduler | `scheduler.py` | 调度引擎：节点执行 → 结果收集 → 出边匹配 → 跳转 |
| context | `context.py` | 运行时上下文：全局变量 + 节点输出，`{{var}}` 模板替换 |

## 2. 数据模型（models.py）

### 2.1 Environment

```python
class EnvironmentType(str, Enum):
    LOCAL = "local"
    SSH = "ssh"
    SERIAL = "serial"

class Environment(BaseModel):
    id: str
    name: str
    type: EnvironmentType
    config: dict  # 按 type 区分结构
```

config 结构：

```yaml
# local
config: {}

# ssh
config:
  host: str
  port: int = 22
  user: str
  key_file: str | null
  password: str | null  # 与 key_file 二选一

# serial
config:
  port: str        # 如 /dev/ttyUSB0
  baudrate: int = 115200
```

### 2.2 Node

```python
class Node(BaseModel):
    id: str
    name: str
    env_id: str               # 引用 Environment.id
    command: str
    workdir: str | None = None
    env_vars: dict | None = None
    timeout: int | None = None  # 秒，默认无限制
    retry: int = 0
```

### 2.3 Condition & Edge

```python
class ConditionType(str, Enum):
    RETURN_CODE = "return_code"
    STDOUT_MATCH = "stdout_match"
    STDERR_MATCH = "stderr_match"
    ALWAYS = "always"

class Condition(BaseModel):
    type: ConditionType
    value: str | int | None = None

    def match(self, result: ExecResult) -> bool:
        ...

class Edge(BaseModel):
    id: str
    source: str
    target: str
    condition: Condition
```

### 2.4 Workflow

```python
class Workflow(BaseModel):
    id: str
    name: str
    description: str = ""
    environments: list[Environment]
    nodes: list[Node]
    edges: list[Edge]
    variables: dict = {}
    entry_node: str

    def get_node(self, node_id: str) -> Node: ...
    def get_environment(self, env_id: str) -> Environment: ...
    def get_out_edges(self, node_id: str) -> list[Edge]: ...
```

### 2.5 YAML 加载/保存

```python
def load_workflow(path: str) -> Workflow: ...
def save_workflow(workflow: Workflow, path: str) -> None: ...
```

## 3. 图操作（graph.py）

```python
class WorkflowGraph:
    def __init__(self, workflow: Workflow): ...

    def validate(self) -> list[str]:
        """返回错误列表，空列表表示合法"""
        # 检查：环检测、连通性、entry_node 存在、env_id 引用有效

    def has_cycle(self) -> bool: ...

    def is_connected(self) -> bool: ...

    def topological_order(self) -> list[str]: ...
```

## 4. 执行器（executor/）

### 4.1 接口定义（base.py）

```python
@dataclass
class ExecResult:
    return_code: int
    stdout: str
    stderr: str

@dataclass
class LogMessage:
    run_id: str
    node_id: str
    timestamp: datetime
    stream: str   # stdout | stderr | system
    content: str

class BaseExecutor(ABC):
    @abstractmethod
    async def run(
        self,
        cmd: str,
        workdir: str | None,
        env_vars: dict | None,
        timeout: int | None,
        log_queue: asyncio.Queue
    ) -> ExecResult: ...
```

### 4.2 LocalExecutor（local.py）

```python
class LocalExecutor(BaseExecutor):
    async def run(self, cmd, workdir, env_vars, timeout, log_queue):
        process = await asyncio.create_subprocess_shell(
            cmd, cwd=workdir, env=env_vars,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE
        )
        await asyncio.gather(
            self._stream_pipe(process.stdout, "stdout", log_queue),
            self._stream_pipe(process.stderr, "stderr", log_queue),
        )
        return_code = await process.wait()
        return ExecResult(return_code, ...)
```

### 4.3 SSHExecutor（ssh.py）

依赖 `asyncssh`，纯 asyncio 实现，流式读取接口与 LocalExecutor 一致。

```python
class SSHExecutor(BaseExecutor):
    def __init__(self, config: dict): ...  # host, port, user, key_file/password

    async def run(self, cmd, workdir, env_vars, timeout, log_queue):
        async with asyncssh.connect(...) as conn:
            process = await conn.create_process(cmd, cwd=workdir, env=env_vars)
            # 流式读取 stdout/stderr
            ...
```

### 4.4 SerialExecutor（serial.py）

依赖 `pyserial-asyncio`。

```python
class SerialExecutor(BaseExecutor):
    def __init__(self, config: dict): ...  # port, baudrate

    async def run(self, cmd, workdir, env_vars, timeout, log_queue):
        reader, writer = await serial_asyncio.open_serial_connection(...)
        writer.write((cmd + "\n").encode())
        # 逐行读取响应
        ...
```

### 4.5 ExecutorFactory

```python
class ExecutorFactory:
    @staticmethod
    def get(environment: Environment) -> BaseExecutor:
        match environment.type:
            case EnvironmentType.LOCAL:
                return LocalExecutor()
            case EnvironmentType.SSH:
                return SSHExecutor(environment.config)
            case EnvironmentType.SERIAL:
                return SerialExecutor(environment.config)
```

## 5. 运行时上下文（context.py）

```python
class Context:
    def __init__(self, variables: dict): ...

    def set(self, key: str, value: str | int): ...

    def render(self, template: str | None) -> str | None:
        """将 {{var}} 替换为 context 中的值"""
        ...

    def render_dict(self, d: dict | None) -> dict | None:
        """对 dict 中所有 string value 做模板替换"""
        ...
```

变量来源：
- `workflow.variables` — 全局变量
- `{node_id}.return_code` — 节点退出码
- `{node_id}.stdout` — 节点标准输出
- `{node_id}.stderr` — 节点标准错误

## 6. 调度引擎（scheduler.py）

```python
class Scheduler:
    def __init__(self, log_queue: asyncio.Queue): ...

    async def run(self, workflow: Workflow) -> WorkflowResult:
        context = Context(workflow.variables)
        current = workflow.entry_node

        while current is not None:
            node = workflow.get_node(current)

            # 模板替换
            resolved_cmd = context.render(node.command)
            resolved_dir = context.render(node.workdir)
            resolved_env = context.render_dict(node.env_vars)

            # 选择执行器
            env = workflow.get_environment(node.env_id)
            executor = ExecutorFactory.get(env)

            # 执行（含重试逻辑）
            result = await self._execute_with_retry(
                executor, node, resolved_cmd, resolved_dir, resolved_env
            )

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

            if next_node is None and workflow.has_out_edges(current):
                raise NoMatchingEdgeError(current, result)

            current = next_node

        return WorkflowResult(...)
```

### 6.1 重试逻辑

```python
async def _execute_with_retry(self, executor, node, cmd, workdir, env_vars):
    for attempt in range(node.retry + 1):
        result = await executor.run(cmd, workdir, env_vars, node.timeout, self.log_queue)
        if result.return_code == 0 or attempt == node.retry:
            return result
        # 发送 node_retry 事件
        await self.log_queue.put(LogMessage(..., stream="system", content="retry..."))
    return result
```

## 7. 异常定义

```python
class ReboterError(Exception): ...
class NoMatchingEdgeError(ReboterError): ...
class ExecutionTimeoutError(ReboterError): ...
class EnvironmentConnectionError(ReboterError): ...
class WorkflowValidationError(ReboterError): ...
```
