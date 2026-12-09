# DeepSeek Harness 学习路线图

> 基线：分支 `learn`，commit `da0d984253`，dsh 0.2.3-alpha.4
> 前提：已阅读 [01-architecture.md](01-architecture.md) 建立整体架构认知

## 路线总览

```
阶段 0: 搭建环境 + 运行 (0.5h)
    ↓
阶段 1: Cordis 插件模型 (2-3h)     ← 心智模型地基
    ↓
阶段 2: 核心主干代码阅读 (4-6h)    ← 理解一次 turn 的全流程
    ↓
阶段 3: 能力接缝 (Capability Seam) (3-4h)
    ↓
阶段 4: 动手实践 (3-5h)            ← 写一个工具 / 加一个 provider
    ↓
阶段 5: 客户端与多端 (2-3h)
    ↓
阶段 6: 深入子系统 (按需)
```

## 阶段 0：环境搭建与运行

### 目标

能在本地跑起 Web UI，能在源码层面调试。

### 步骤

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

### 关键命令

| 命令 | 用途 |
|---|---|
| `pnpm run typecheck` | TypeScript 类型检查 |
| `pnpm run test` | 运行单元测试 |
| `pnpm run test:coverage` | 覆盖率（逐文件 100%） |
| `pnpm run lint` | Lint 检查 |
| `pnpm run dev:web` | 开发模式启动 Web（自动重建 client bundle） |
| `pnpm dsh --profile web --dump-config` | 查看实际的插件配置树 |

### 阅读材料

- [development.zh.md](../docs/development.zh.md) —— 开发环境搭建、TypeScript 项目布局、工作流

## 阶段 1：Cordis 插件模型

### 为什么先学 Cordis

DeepSeek Harness 的**一切**都是 Cordis 插件：模型适配器、工具注册表、会话日志、Agent 主循环本身。不理解 Cordis，看不懂任何一行源码。

### 核心概念（5 个）

1. **Plugin**：带 `inject` + `apply(ctx)` 的函数或 `Service` 子类，有挂载/卸载生命周期
2. **Context**：服务仓库，服务通过稳定的 `ctx.<key>` 访问（如 `ctx.tools`、`ctx.llm`）
3. **inject**：声明依赖，插件等待依赖就绪才激活，加载顺序由依赖关系决定
4. **Typed Events**：5 种分发模式（emit / waterfall / parallel / serial / bail）
5. **Effects**：`ctx.effect()` / `ctx.on()` 安装的可逆副作用，热重载/卸载时自动回滚

### 分发模式速查

| 模式 | await | 顺序 | 有返回值 | 关键语义 |
|---|---|---|---|---|
| emit | 否 | 注册顺序 | 否 | 观察 |
| waterfall | 否 | 注册顺序 | 是 | 中间件：`next()` 委托，不调用即短路 |
| parallel | 是 | 并行 | 否 | 扇出 |
| serial | 是 | 注册顺序 | 是 | 按序执行 |
| bail | 否 | 注册顺序 | 是 | 首个 bail 值即停止 |

**waterfall 是 dsh 最关键的拦截手段**：`agent/pre-step`、`agent/request`、`llm/stream`、`tools/*` 全是 waterfall，监听器必须调 `next()` 委托。

### 阅读材料

- [cordis-primer.zh.md](../docs/cordis-primer.zh.md) —— 入门（必读）
- [cordis-tutorial/index.zh.md](../docs/cordis-tutorial/index.zh.md) —— 逐步教程
- `vendor/README.md` —— Cordis vendored 源码同步流程

### 检验题

1. waterfall 和 serial 的区别是什么？
2. 写出一个最小插件：注入 `ctx.logger`，在 `apply` 中打印一条日志，返回 disposer。

## 阶段 2：核心主干代码阅读

### 目标

理解一次 turn（从用户输入到模型输出再到工具执行）的完整代码流程。

### 核心 6 包（每个组合都会启动）

| 包 | ctx key | 职责 | 源码入口 |
|---|---|---|---|
| `core/session` | `ctx.sessions` | SessionEvent 定义，追加式日志 | `session/src/event-map.ts` |
| `core/system-prompt` | `ctx.systemPrompt` | 提示词片段 + 工具 schema 组装 | `system-prompt/src/` |
| `core/tools` | `ctx.tools` | 带作用域的工具注册表 + 执行流水线 | `tools/src/` |
| `core/agent` | `ctx.agents` | Agent 接口、实时注册表、agent/* 事件 | `agent/src/index.ts` |
| `core/agent-loop` | `ctx.agentLoop` | 默认驱动，实现 Agent 约定的唯一具体实现 | `agent-loop/src/` |
| `core/scope` | (库) | 按 agent 作用域的注册原语 | `scope/src/` |

### 阅读顺序

```
agent/src/index.ts     → 理解 Agent 接口、Handle、事件
    ↓
agent-loop/src/        → 理解 drive() 的完整流程
    ↓
session/src/           → 理解 SessionEvent、追加式持久化
    ↓
system-prompt/src/     → 理解 prompt 片段如何组装
    ↓
tools/src/             → 理解工具注册、作用域、执行流水线
```

### 一次 turn 的执行流程（关键不变量）

```
turn/start
  claim 下一步输入
  snapshot 模型选择；捕获 ToolStep
  装配 prompt 片段 + 工具 schema
  → agent/pre-step (waterfall) → 可拒绝或改写
  提交 system/message、user/message
  从日志派生并冻结模型历史
  流式请求 → llm/stream → assistant/message
  tool/call → tools/pre-execute → execute → post-execute → tool/result
  工具还欠一次请求 → 下一个 step
  → agent/turn-stopping (serial)
turn/end
```

**关键不变量**：
- Model-visible ⟺ logged：任何进入模型请求的内容都必须能从会话日志重建
- 每个 `assistant/message` 内嵌紧凑计时流

### 阅读材料

- [architecture.zh.md](../docs/architecture.zh.md#核心包) —— 核心包表
- [agent-lifecycle.zh.md](../docs/agent-lifecycle.zh.md) —— turn/step 时序图
- [subsystems/core.zh.md](../docs/subsystems/core.zh.md) —— 核心子系统详解
- [subsystems/tools.zh.md](../docs/subsystems/tools.zh.md) —— 工具注册与执行
- [subsystems/session.zh.md](../docs/subsystems/session.zh.md) —— 会话持久化
- [tool-execution-pipeline.zh.md](../docs/tool-execution-pipeline.zh.md) —— 工具执行流水线图

### 检验题

1. 在 `agent-loop/src/` 中找到 `agent/pre-step` waterfall 的调用点。如果监听器不调 `next()` 会怎样？
2. `deriveMessages()` 从日志投影模型历史的逻辑在哪里？
3. 工具被 approval 拒绝后的执行路径是怎样的？

## 阶段 3：能力接缝（Capability Seam）

### 目标

理解"三角色模式"如何在具体能力族（llm、shell、filesystem、web、subagent）中落地。

### Capability Seam 三角色

每个可替换能力必须同时具备三种角色：

1. **Service Definition** —— 声明接口（`ctx.<key>`）
2. **Service Provider** —— 实现
3. **Consumer** —— 使用方（通常是模型可见工具）

### 规范范例：`packages/shell/`

| 角色 | 包 | 说明 |
|---|---|---|
| Service Definition | `dsh-shell` | `ctx.shell` 的服务接口 |
| Provider (本地) | `dsh-bash-local` | 本地 Bash 执行 |
| Provider (沙箱) | `dsh-bash-sandbox` | 沙箱化 Bash 执行 |
| Consumer | `dsh-tool-bash` | 模型可见的 `bash` 工具 |

### 重点能力族

| 能力族 | 路径 | 核心概念 |
|---|---|---|
| LLM | `packages/llm/` | 模型适配器 seam，流式词汇表 |
| Shell | `packages/shell/` | 规范范例，三角色最清晰 |
| FS | `packages/fs/` | 文件系统 seam + 模型可见工具 |
| Subprocess | `packages/subprocess/` | 子进程管理 |
| Web | `packages/web/` | 搜索/抓取 seam |
| Subagent | `packages/subagent/` | 委托子 agent |

### 接缝的核心价值

「换一个 provider 就换掉整个产品行为」：把 filesystem 与 subprocess provider 指向远程沙箱，Bash、PTY、LSP 一起搬过去，无需 fork 任何 provider。

### 阅读材料

- [capability-seams.zh.md](../docs/capability-seams.zh.md) —— 能力接缝图
- [packages/README.md](../packages/README.md) —— 包组分类表
- 各能力族的 README：`packages/shell/README.md`、`packages/fs/README.md`、`packages/llm/README.md`
- [module-graph.md](../docs/module-graph.md) —— 生成式依赖图

### 设计纪律

扩展插件**只依赖 Service Definition，绝不依赖具体 Provider**。组合 bundle 可以依赖主干插件。

### 检验题

1. 画出 `packages/shell/` 的三角色对应关系（含 ctx key）。
2. 如果要加一个新的 shell 执行后端（如 Docker 容器），需要改哪些包？不需要改哪些？

## 阶段 4：动手实践

### 目标

写一个可运行的模型可见工具，理解从注册到执行的完整链路。

### 练习 1：最小工具

在 `packages/experimental/` 创建一个包，注册一个返回当前时间的工具：

```
packages/experimental/<your-tool>/
  src/
    index.ts          → 默认导出 Service 类
    tool.ts           → 工具定义
  tests/
    tool.spec.ts      → 单元测试
  tsconfig.json
  package.json
```

关键步骤：

1. **声明工具**：实现 `ToolDefinition`，包括 name、description、parameter schema、`execute(rawArgs, context)`
2. **注册到 ctx.tools**：在 Service 的 `apply(ctx)` 中调用 `ctx.tools.register(toolDefinition)`
3. **返回 disposer**：`register()` 返回 disposer，通过 `ctx.effect()` 绑定生命周期
4. **写测试**：用测试 kit 构造 harness，验证工具能被发现和执行

### 练习 2：加一个 LLM 适配器

参考 `packages/llm/` 下的现有适配器，为新模型写一个 provider。

### 参考模板

- [cookbook/adding-a-tool.zh.md](../docs/cookbook/adding-a-tool.zh.md) —— 加工具分步指南
- [cookbook/adding-a-package.zh.md](../docs/cookbook/adding-a-package.zh.md) —— 加包分步指南
- [cookbook/adding-an-llm-adapter.zh.md](../docs/cookbook/adding-an-llm-adapter.zh.md) —— 加 LLM 适配器
- [cookbook/extension-cookbook.zh.md](../docs/cookbook/extension-cookbook.zh.md) —— 扩展开发现状总结
- 现有实验性工具的源码：`packages/experimental/` 下的各包

### 检验题

1. 工具注册后，如何验证它的 schema 已进入 system prompt 组装？
2. 如何让工具只对特定 agent 可见（scope）？

## 阶段 5：客户端与多端

### 目标

理解 Host（服务器端）/ Client（浏览器端）的分离架构，以及桌面端与 Web 端的差异。

### 架构分层

| 层 | 路径 | 职责 |
|---|---|---|
| Host | `packages/host/` | Web GUI 宿主服务、目录挑选、应用启动 |
| Client | `packages/client/` | 浏览器端 shell、wire、对象服务、slots、ui-* 插件 |
| Web App | `apps/web/` | 浏览器应用，RPC 与流由 Web 侧拥有 |
| Desktop | `apps/desktop/` | Electron 壳，独占 `$DSH_HOME/profiles/desktop` |
| CLI | `apps/cli/` | dsh 命令入口 |

### 多端形态

| 终端 | 启动方式 | 说明 |
|---|---|---|
| Web | `pnpm dsh web` | 在 `http://127.0.0.1:3080` 启动 Web UI |
| Headless | `pnpm dsh --profile headless "task"` | 无 UI 一次性执行 |
| Desktop | `pnpm run dev:desktop` | Electron 桌面应用 |
| SDK | `--profile sdk` | JSON-RPC SDK 服务器 |

### TypeScript 项目布局

Host 和 Client 是**两个独立 program**（`tsconfig.host.json` / `tsconfig.client.json`），通过 Project References 隔离。`packages/host/webserver`、`packages/compaction/compaction`、`packages/typert/registry` 被两个 aggregate 同时引用。

### 阅读材料

- [development.zh.md#typescript-project-layout](../docs/development.zh.md#typescript-project-layout) —— TS 项目布局
- `packages/host/README.md`、`packages/client/README.md`
- `apps/web/README.md`、`apps/desktop/README.md`
- [subsystems/web-server.zh.md](../docs/subsystems/web-server.zh.md)
- [subsystems/web-client.zh.md](../docs/subsystems/web-client.zh.md)

## 阶段 6：深入子系统（按需）

### 会话数据面

核心：会话日志是模型所见上下文的**唯一来源**。存储格式为 JSONL，v0 为 `session.jsonl[.zstd]`，v1 起为 `session.vN.jsonl[.zstd]`。已提交的代号永不重命名/覆盖/删除。

- [subsystems/session.zh.md](../docs/subsystems/session.zh.md)
- [subsystems/session-projection.zh.md](../docs/subsystems/session-projection.zh.md)
- [subsystems/persistence.zh.md](../docs/subsystems/persistence.zh.md)
- [session-format-status.zh.md](../docs/session-format-status.zh.md)

### Subagent 与 Team

- [subsystems/subagent.zh.md](../docs/subsystems/subagent.zh.md)
- [subsystems/agent-team.zh.md](../docs/subsystems/agent-team.zh.md)
- `packages/subagent/README.md`、`packages/team/README.md`

### 沙箱与安全

- [subsystems/sandbox.zh.md](../docs/subsystems/sandbox.zh.md)
- [subsystems/approval.zh.md](../docs/subsystems/approval.zh.md)
- [defensive-patterns/README.md](../docs/defensive-patterns/README.md)

### MCP（Model Context Protocol）

- [subsystems/mcp.zh.md](../docs/subsystems/mcp.zh.md)
- `packages/mcp/README.md`

### Compaction（上下文压缩）

- [subsystems/compaction.zh.md](../docs/subsystems/compaction.zh.md)
- `packages/compaction/README.md`

### 测试策略深入

- [testing.zh.md](../docs/testing.zh.md) —— 完整测试分层策略
- 覆盖率：`packages/*/*/src` 逐文件 100%

## 关键约束速查

在阅读和写代码时始终记住这些规则：

| 约束 | 说明 |
|---|---|
| **Model-visible ⟺ logged** | 任何进入模型的内容必须能从会话日志重建 |
| **Registration is effect** | 每个注册必须通过 `ctx.effect()` / `ctx.on()`，teardown 自动回滚 |
| **waterfall 必须 next()** | 不调用 `next()` 直接返回 = 短路 |
| **Switch on discriminant** | 封闭联合尾用 `assertNever`，可扩展联合 fall through 加文档默认值 |
| **No hardcoded tunables** | 可调参数必须是 cordis.yml 可改的 Config 字段 |
| **Capability seam = 三角色** | Service Definition + Provider + Consumer 缺一不可 |
| **扩展只依赖 Service Definition** | 绝不 import 具体 Provider |
| **ESM everywhere** | `"type": "module"`，跨包用包名，包内带 `.ts` |
| **Scope key = agent 对象** | 带作用域的注册不会向下继承 |

## 术语速查

| 术语 | 含义 | 来源 |
|---|---|---|
| profile | 具名组合，声明 bundle 顺序与补丁 | `docs/architecture.zh.md` |
| bundle | 可安装的 Cordis 配置行 + 代码分发单元 | 同上 |
| patch | 按行 id 的 config 替换/插入覆盖层 | 同上 |
| turn / step | 一个完整回合 / 一次模型请求及其工具调用 | `docs/agent-lifecycle.zh.md` |
| seam | 三角色的可替换能力接缝 | `docs/glossary.zh.md` |
| projection | 从已提交事件折叠出客户端视图的单元 | `docs/subsystems/session-projection.zh.md` |
| preset | 按会话组装 agent 的 cordis.yml 预设 | `packages/preset/README.md` |
| scope | 按 agent 划分的注册单位，全局或 agent-local | `docs/glossary.zh.md#agent-scope` |
| setup window | 创建者组装 agent 环境的创建时隙 | 同上 |
| shadowing | 带作用域工具替换同名的全局对应项 | 同上 |
| goal | 附着在会话上的持久完成目标 | `docs/glossary.zh.md#目标` |

## 推荐阅读路径（文档版）

按优先级排列的完整阅读列表：

```
必读（地基）：
  docs/cordis-primer.zh.md
  docs/architecture.zh.md
  docs/agent-lifecycle.zh.md
  docs/capability-seams.zh.md

必读（主干）：
  docs/subsystems/core.zh.md
  docs/subsystems/tools.zh.md
  docs/subsystems/session.zh.md
  docs/tool-execution-pipeline.zh.md
  packages/core/agent-loop/README.md

扩展阅读：
  docs/glossary.zh.md
  docs/testing.zh.md
  docs/development.zh.md
  docs/module-graph.md

动手时查阅：
  docs/cookbook/adding-a-tool.zh.md
  docs/cookbook/adding-a-package.zh.md
  docs/cookbook/adding-an-llm-adapter.zh.md
  packages/README.md
```

## 关键源码入口速查

| 想找什么 | 从哪里开始 |
|---|---|
| Agent 接口定义 | `packages/core/agent/src/index.ts` |
| 主循环实现 | `packages/core/agent-loop/src/` |
| SessionEvent 定义 | `packages/core/session/src/event-map.ts` |
| 工具执行流水线 | `packages/core/tools/src/` |
| LLM 适配器接口 | `packages/llm/llm/src/` |
| Bash 工具实现 | `packages/shell/shell-tool-bash/src/` |
| Web Fetch 工具 | `packages/web/web-fetch-http/src/` |
| Subagent 工具 | `packages/subagent/subagent-tool/src/` |
| Skill 加载 | `packages/skill/skill-local/src/` |
| Boot/启动 | `packages/boot/app-boot/src/` |
| CLI 入口 | `apps/cli/src/bin.ts` |
| Web App 入口 | `apps/web/src/` |