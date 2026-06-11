# Frontend 前端展示层设计文档

> 上层架构见 [../docs/design.md](../docs/design.md)  
> Backend API 见 [../backend/DESIGN.md](../backend/DESIGN.md)

## 1. 模块职责

| 模块 | 职责 |
|------|------|
| `graph-view` | 有向图可视化：节点 + 边 + 执行状态着色 |
| `editor` | 流程编辑器：创建/编辑节点和边，配置环境、命令、条件 |
| `monitor` | 执行监控：实时日志流、当前进度、节点输出查看 |

## 2. 技术栈

| 类别 | 选型 |
|------|------|
| 框架 | React 18+ |
| 图可视化 | React Flow |
| 状态管理 | Zustand（轻量，适合局部状态） |
| HTTP 请求 | ky 或 fetch |
| WebSocket | 原生 WebSocket API |
| 样式 | Tailwind CSS |
| 构建工具 | Vite |

## 3. 目录结构

```
frontend/
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── api/                  # 后端 API 封装
│   │   ├── client.ts         # REST 请求封装
│   │   └── websocket.ts      # WebSocket 连接管理
│   ├── components/
│   │   ├── graph-view/       # 图可视化
│   │   │   ├── WorkflowGraph.tsx
│   │   │   ├── CustomNode.tsx
│   │   │   └── CustomEdge.tsx
│   │   ├── editor/           # 流程编辑器
│   │   │   ├── NodeEditor.tsx
│   │   │   ├── EdgeEditor.tsx
│   │   │   └── EnvironmentEditor.tsx
│   │   ├── monitor/          # 执行监控
│   │   │   ├── LogViewer.tsx
│   │   │   └── RunStatus.tsx
│   │   └── common/           # 通用组件
│   ├── hooks/
│   │   ├── useWorkflow.ts
│   │   ├── useRun.ts
│   │   └── useWebSocket.ts
│   ├── stores/               # Zustand stores
│   │   ├── workflowStore.ts
│   │   └── runStore.ts
│   └── types/                # TypeScript 类型
│       └── index.ts
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── tailwind.config.js
```

## 4. graph-view 模块

### 4.1 WorkflowGraph.tsx

主图组件，基于 React Flow：

```typescript
interface WorkflowGraphProps {
  workflow: Workflow;
  runStatus?: RunStatus;  // 执行时传入，驱动状态着色
}

// 将 Workflow 的 nodes/edges 转换为 React Flow 格式
// 节点位置自动布局（dagre 算法）
```

### 4.2 CustomNode.tsx

自定义节点样式，根据执行状态着色：

| 状态 | 颜色 | 说明 |
|------|------|------|
| `pending` | 灰色 | 未执行 |
| `running` | 蓝色 + 动画 | 执行中 |
| `success` | 绿色 | 执行成功 |
| `failed` | 红色 | 执行失败 |

节点内容显示：
- 节点名称
- 命令（截断显示）
- 环境类型图标

### 4.3 CustomEdge.tsx

自定义边样式：
- 显示条件标签（如 `return_code == 0`）
- 执行过的边加粗高亮

## 5. editor 模块

### 5.1 NodeEditor.tsx

节点编辑表单：

```typescript
interface NodeEditorProps {
  node: Node | null;          // null 表示新建
  environments: Environment[];
  onSave: (node: Node) => void;
  onDelete: (nodeId: string) => void;
}
```

字段：
- id（新建时可编辑，编辑时只读）
- name
- env_id（下拉选择）
- command（代码编辑器，支持多行）
- workdir（可选）
- env_vars（key-value 编辑器）
- timeout（数字输入）
- retry（数字输入）

### 5.2 EdgeEditor.tsx

边编辑表单：

```typescript
interface EdgeEditorProps {
  edge: Edge | null;
  nodes: Node[];
  onSave: (edge: Edge) => void;
  onDelete: (edgeId: string) => void;
}
```

字段：
- source（下拉选择节点）
- target（下拉选择节点）
- condition.type（下拉选择）
- condition.value（根据 type 动态输入框）

### 5.3 EnvironmentEditor.tsx

环境编辑表单：

```typescript
interface EnvironmentEditorProps {
  environment: Environment | null;
  onSave: (env: Environment) => void;
  onDelete: (envId: string) => void;
}
```

根据 `type` 动态显示不同配置字段。

## 6. monitor 模块

### 6.1 LogViewer.tsx

实时日志查看器：

```typescript
interface LogViewerProps {
  runId: string;
}

// 功能：
// - WebSocket 连接接收实时日志
// - stdout/stderr/system 分色显示
// - 自动滚动到底部（可手动暂停）
// - 断线自动重连
// - 日志过滤（按 stream 类型、node_id）
```

### 6.2 RunStatus.tsx

运行状态面板：

```typescript
interface RunStatusProps {
  runId: string;
}

// 显示：
// - 当前执行进度（第 N 个节点 / 共 M 个节点）
// - 各节点执行耗时
// - 启动/停止按钮
// - 最终结果状态
```

## 7. 页面布局

```
+------------------------------------------+
| Header: 工作流名称 | [运行] [保存] [设置]  |
+------------------------------------------+
|           |                              |
| Sidebar   |    Main Area                 |
|           |                              |
| - 工作流   |    [图可视化] | [日志监控]     |
|   列表     |                              |
|           |                              |
| - 节点     |                              |
|   列表     |                              |
|           |                              |
+------------------------------------------+
```

### 7.1 路由设计

| 路径 | 页面 |
|------|------|
| `/` | 工作流列表 |
| `/workflow/:id` | 工作流编辑（图 + 侧边栏） |
| `/workflow/:id/run/:runId` | 执行监控（图 + 日志） |

## 8. WebSocket 连接管理

```typescript
function useWebSocket(runId: string) {
  // 连接 WS /ws/logs/{runId}
  // 自动重连（指数退避）
  // 解析消息分发到 runStore
  // 组件卸载时断开连接
}
```

消息处理：

```typescript
function handleMessage(msg: LogMessage) {
  if (msg.stream === "system") {
    // 解析事件，更新节点状态
    const event = JSON.parse(msg.content);
    runStore.updateNodeStatus(event.node_id, event.event);
  } else {
    // 追加日志
    runStore.appendLog(msg);
  }
}
```

## 9. 状态管理

### 9.1 workflowStore

```typescript
interface WorkflowStore {
  workflows: Workflow[];
  currentWorkflow: Workflow | null;
  loadWorkflows: () => Promise<void>;
  loadWorkflow: (id: string) => Promise<void>;
  saveWorkflow: (workflow: Workflow) => Promise<void>;
  deleteWorkflow: (id: string) => Promise<void>;
}
```

### 9.2 runStore

```typescript
interface RunStore {
  runs: RunStatus[];
  currentRun: RunStatus | null;
  logs: LogMessage[];
  nodeStatuses: Record<string, NodeStatus>;
  startRun: (workflowId: string) => Promise<string>;
  stopRun: (runId: string) => Promise<void>;
  updateNodeStatus: (nodeId: string, event: string) => void;
  appendLog: (msg: LogMessage) => void;
  clearLogs: () => void;
}
```
