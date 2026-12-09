# DeepSeek Harness 架构分析

> 基线：分支 `learn`（源自 `master`，commit `da0d984253`，dsh 0.2.3-alpha.4）
> 主要来源：`docs/architecture.md`、`packages/README.md`、`AGENTS.md`、`docs/cordis-primer.md`

## 0. 一句话概括

DeepSeek Harness（`dsh`）是一个基于 Cordis 插件框架的 Agent 运行时：**没有特权核心**，模型适配器、工具注册表、会话日志、甚至 Agent 主循环本身都是插件，任何部分都能被配置替换。运行时的形态由 profile + bundle + patch 分层组合决定，扩展方式是「在旁边挂载插件」，而不是改核心代码。

规模参考：仓库约 2.5 万个受版本管理文件；`packages/` 下 56 个能力分组、约 6000+ 个 TypeScript 源文件；`apps/` 下 6 个应用。

## 1. 底座：Cordis 插件模型

Cordis 以 vendored 形式放在 `vendor/`（`vendor/README.md` 维护上游同步流程）。五个核心概念：

| 概念 | 含义 |
|---|---|
| Plugin | 实现 Service 的函数（可带 `inject` + `apply(ctx)`）或 `Service` 子类，自带挂载/卸载生命周期 |
| Context | 服务仓库：服务以稳定 `ctx.<key>` 占位（`ctx.tools`、`ctx.llm`、`ctx.sessions`…），其他插件按 key 查找而不是 import 具体实现 |
| inject | 声明服务依赖，插件等到依赖就绪才激活 → 加载顺序由依赖表达，而非手写启动序列 |
| Typed Events | 用 TypeScript 声明合并定义事件；按 `emit` / `waterfall` / `parallel` / `serial` / `bail` 五种派发模式，模式属于事件公开契约 |
| Effects | 所有注册（prompt 片段、工具 schema、适配器、provider、监听器）都通过 `ctx.effect()` / `ctx.on()` 安装，热重载与卸载时自动回滚 |

`waterfall` 是「环绕式中间件」：监听器收到 `next()`，调用即委托，不调用即短路。这是 dsh 拦截请求、工具调用、轮次的核心手段。

## 2. 运行时组合：profile → bundle → patch

一次 `dsh` 启动得到的插件树由「按序叠加的层」在 boot 时组装：

```mermaid
flowchart TD
    A[空 entry 列表] --> B["profile 声明的有序 bundles"]
    B --> C["profile 的 cordis.patch.yml"]
    C --> D["Harness home 中的用户 patch"]
    D --> E["--patch 覆盖层"]
    E --> F[最终插件树]
```

- **profile**：存放于 Harness home 的具名组合，声明堆叠哪些 bundle、装了哪些树外插件，并保有自己的 `cordis.patch.yml`。内置模板：`web`、`headless`、`sdk`、`sdk-minimal`、`acp`（桌面端独占用 `$DSH_HOME/profiles/desktop`）。
- **bundle**：Cordis 配置行 + 其所挂载代码的分发格式，插入后仍可被上层 patch。在各自 `package.json` 的 `dsh.profile` / `dsh.bundle` 字段声明。
- **patch**：按行 id 定位，整段替换该行 config 或插入新行；`preset` patch 在声明项的 `config.plugins` 内应用同样的层优先级。

内置 bundle：

| Bundle | 作用 |
|---|---|
| `dsh-base` | 共享首层：模型适配器、工具、持久化、sandbox/审批策略、settings、credentials、telemetry |
| `dsh-web-app` | 叠加浏览器应用 |
| `dsh-headless` | 无服务器的一次性运行器 |
| `dsh-sdk-app` | SDK JSON-RPC 服务器 |
| `dsh-acp-app` | 仅自动化场景的 ACP 服务器 |
| `dsh-sdk-minimal` | 例外：单 bundle 自成完整显式 SDK 树，不应用 `dsh-base` |

YAML 层控制 HMR：base 启用 config-only 的 `dsh-hmr`；headless / SDK / ACP 关闭；sdk-minimal 不引入。

查看本机实际启动树：`dsh --profile web --dump-config`，打印出的任意一行都能用自己的 patch 替换。

### 应用启动约定

正式 Node 应用只能通过具名 `dsh` profile 启动（`dsh --profile <name>`）。包级 bin、demo、SDK argv 旁路都被 `verify-application-entrypoints` 拒绝。Python SDK 遵循同一架构：运行时 wheel 把 CLI 打包成 `deepseek-harness-sdk-runtime-<platform>-<arch>`，默认以显式 Harness home 启动 `dsh --profile sdk`。

## 3. 包分层（packages/ 56 组）

`packages/README.md` 是顶层地图，每组 README 是该族的权威清单。按职责可归为几层：

1. **产品主干 `core/`**：`session`、`session-store`、`session-data`、`system-prompt`、`tools`、`agent`、`agent-loop`、`scope`——`SessionEvent` 定义、追加式日志、prompt/工具 schema 装配、工具注册与执行管线、`Agent` 接口与默认驱动。
2. **能力接缝（capability seam）族**：`llm/`、`fs/`、`shell/`、`subprocess/`、`terminal/`、`sandbox/`、`ssh/`、`web/`、`lsp/`、`skill/`、`workflow/`、`ptc-runtime/`、`compaction/`、`subagent/`、`team/`、`jobs/`、`todo/`、`plan/`、`goal/` 等。每族一般是「Service Definition + 具体 Provider + 模型可见 Consumer（工具）」。
3. **会话数据面 `session/` + `session-query/`**：持久化接缝与后端、projection 接缝、日志驱动的标题、检索/全文搜索。
4. **宿主/客户端 `host/`、`client/`**：Web GUI 宿主服务与浏览器半边（shell、wire、object services、slots、`ui-*` 插件）。
5. **组合与分发 `bundle/`、`boot/`、`preset/`、`sdk/`、`acp/`**：安装层、启动胶水、按会话组装 agent、对外协议。
6. **周边**：`account/`、`credentials/`、`settings/`、`storage/`、`telemetry/`、`identity/`、`interaction/`（审批/权限）、`guard/`（循环卫生）、`attachment/`、`spill/`（大输出溢出）、`deliverables/`、`document/`、`experimental/`、`test-support/`、`util/`。

依赖纪律：**扩展插件只依赖 Service Definition，绝不依赖具体 Provider**；组合 bundle 可以依赖主干插件。

## 4. 三种事件域

| 域 | 例子 | 用途 |
|---|---|---|
| Session events | `turn/*`、`step/*`、`user/message`、`assistant/message`、`assistant/attempt`、`tool/*`、`system/message` | 持久事实，追加进日志，经 `session/event` 广播；重载后仍存活 |
| Agent events | `agent/created`、`agent/pre-step`、`agent/request`、`agent/turn-stopping`、`agent/assistant-stream` | 携带活的 `Agent`，观察或拦截飞行中的工作 |
| Capability events | `fs/*`、`tools/*`、`telemetry/*` | 把策略与适配器挂到接缝上，不必 import 主循环 |

## 5. 一次 turn 的执行流程

step = 一次模型请求加上它调用的工具；turn = 零或多个 step，从第一次 claim 输入开始、到不再有欠账时关闭。

```text
turn/start
  claim 下一步输入 + 一条排队消息
  snapshot 模型选择；捕获 ToolStep；装配 prompt 片段 + 工具 schema
  -> agent/pre-step (waterfall)；兜底时投影运行时上下文
       reject，或首次 enter 被改写为空 -> 以「无 step」关闭本轮
       step/start
       agent/request -> prepareCall（取消则 system/user 都不提交）
       提交 system/message 变更；压缩后重建 system 头部
       把 enter 的消息追加为 user/message；对齐保留的运行时上下文
       按需记录 request/header、request/context
       从日志派生并冻结模型历史
       流式请求 -> llm/stream -> agent/assistant-stream 开始
         agent/assistant-stream 分块*
         assistant/message | assistant/attempt -> agent/assistant-stream 结束
       tool/call* -> tools/pre-execute -> tools/execute -> tools/post-execute -> tool/result*
       step/end
       工具还欠一次请求，或下一步输入已到达 -> claim -> 下一个 step
  -> agent/turn-stopping (serial，无 next)
turn/end
```

关键不变量：

- **Model-visible ⟺ logged**：任何进入模型请求的内容都必须能从会话日志重建；新增模型可见输入必须新增 Session 事件。
- 每个 `assistant/message` 内嵌产生其内容的紧凑计时流；`assistant/attempt` 保留失败/重试/取消/流错误，但不进模型历史。
- `agent/pre-step`、`agent/request`、`llm/stream`、`tools/*` 是 waterfall，监听器必须 `next()` 委托；`agent/turn-stopping` 是 serial。

## 6. 会话日志与投影

会话日志是模型所见上下文的唯一来源，`deriveMessages()` 从日志投影模型历史。

- 存储：JSONL，v0 为 `session.jsonl[.zstd]`，v1 起为 `session.vN.jsonl[.zstd]`；按数字最高代选择，**已提交的代号永不重命名/覆盖/删除**。
- 迁移：每个相邻迁移包只负责一个 `vN -> vN+1`；读取时先解码并组合迁移链，再返回校验后的当前逻辑事件。
- 投影接缝：`ctx.sessionProjections` 注册「折叠已提交事件」的单元，载体通过 `snapshot()` 读取客户端视图；`AgentRegistry` 暴露 turn/step 状态，`AgentLoop` 拥有 `modelSelection` 与 inbox 状态。

## 7. Capability seam：三角色模式

接缝是可替换能力，必须同时具备三角色（`docs/glossary.md#capability-seam`）：

1. Service Definition —— 声明接口；
2. Service Provider —— 实现；
3. Consumer —— 使用方，通常是模型可见工具。

一个包可以合并多角色，但单角色不构成接缝；新增能力必须一次设计齐三者。接缝的价值在于「换一个 provider 就换掉整个产品行为」：filesystem 与 subprocess provider 共享同一个执行世界，把它们指向远程沙箱，Bash、PTY、LSP 一起搬过去，无需 fork 任何 provider；subagent provider 同理，从全新子 agent 到另一个产品里的委托 turn 都藏在一个接口后面。

## 8. 新行为该放哪里（扩展点速查）

| 目标 | 机制 |
|---|---|
| 加模型 provider | 在 `ctx.llm` 注册适配器 |
| 加模型可见能力 | 在 `ctx.tools` 注册；schema 自动进入 prompt 装配 |
| 给单个会话不同能力集 | 组装 agent preset；其中的 service 行需要 `isolate` realm |
| 加 shell 执行 | 注册 `ctx.shell` 后端，本地实现经 `ctx.subprocess` 派生 |
| 加持久终端 | 注册 `ctx.terminals` 后端 + `dsh-tool-terminal` |
| 人工命令（不发模型回合） | 注册 `ctx.commands` |
| 后台任务 | 注册 `ctx.jobs`；`job_*` 工具读写/停止 |
| 外部 webhook 起会话 | 在 `ctx.webhookRuntime` 注册受信规则 + 挂 provider 适配器 |
| 拦截请求/工具/回合 | 用对应 `agent/*` 或 `tools/*` 事件；`agent/turn-stopping` 可断轮 |
| 加模型可见上下文 | `agent.inject()`，落进下一次被接纳的请求 |
| 落在磁盘上的会话状态 | 扩展 `SessionEventMap`，从日志渲染与重放 |
| 换会话存储后端 | 实现 `SessionPersistence`（`create`/`open`/`stat`/`list`/`export`） |
| 把注册限定到单 agent | 用该 agent 的 `agent.ctx` |

## 9. 多端形态

- `apps/web`：浏览器应用，RPC 与流由 Web 侧拥有。
- `apps/desktop`（Electron）：签名资源里带精确版本的 dsh 生产运行时，独占 `$DSH_HOME/profiles/desktop`；Electron 以 Node 模式拉起私有 Desktop Host，Host 调用共享 CLI profile runner 与完整 Web 应用，窗口加载打包好的 Web 资产并等待 boot injections；Node IPC 承载 boot 注入、就绪、致命错误与关闭。
- `apps/cli`、`apps/desktop-host`、`apps/desktop-publisher`、`apps/plugin-market-generator`。
- `python/sdk`、`python/sdk-runtime`：同架构的 Python 客户端/运行时。
- `native/`：`@deepseek-ai/node-addon-system` 源码；`website/`：VitePress 文档投影。

## 10. 工程门槛（对学习者的信号）

- **ESM everywhere**（`"type": "module"`），跨包用包名、包内相对导入带 `.ts`。
- **类型优先**：`strict` + `noImplicitAny`；禁止新增 `as unknown`；跨边界不透明 id 用 `Branded<B>`；同进程类型边界不重复运行时校验。
- **覆盖率门槛**：`test:coverage` 对 `packages/*/*/src` 逐文件 100%。
- **快照回放**：无 key 的 recorded-session replay 跑通 shipped profile；非平凡的用户/模型可见改动必须更新快照。
- **静态门禁**：`lint`、`typecheck`、`duplication`、`hygiene`、`doc-sync`、`build:check`；文件必须以恰好一个换行结尾。
- **可配置性**：插件里不允许硬编码可调参数，部署差异必须是 cordis.yml 可改的经过校验的 `Config` 字段。
- 错误处理：结构化错误 + `HarnessError`；空 `catch` 必须点明错误与理由。

## 11. 推荐阅读路径

1. `docs/cordis-primer.md` —— 先建立 Cordis 心智模型。
2. `docs/architecture.md` —— 本文的来源，回查权威表述。
3. `docs/agent-lifecycle.md` —— turn/step 时序图。
4. `docs/subsystems/core.md`、`docs/subsystems/tools.md`、`docs/subsystems/session.md` —— 主干子系统。
5. `packages/core/agent-loop/README.md` —— 唯一的默认主循环实现。
6. `docs/cookbook/` —— 加包、加工具、加 LLM 适配器、加设置页的分步指南。
7. `docs/capability-seams.md`、`docs/module-graph.md` —— 接缝图与依赖图。

## 12. 术语速查

| 术语 | 含义 |
|---|---|
| profile | 具名组合，声明 bundle 顺序、树外插件与自有 patch |
| bundle | 可安装的 Cordis 配置行 + 代码分发单元 |
| patch | 按行 id 的 config 替换/插入覆盖层 |
| turn / step | 一个完整回合 / 一次模型请求及其工具调用 |
| seam | 三角色的可替换能力接缝 |
| projection | 从已提交事件折叠出客户端视图的单元 |
| preset | 按会话组装 agent 的 `cordis.yml` 预设 |
| session log | 追加式持久事件日志，模型上下文的唯一来源 |
