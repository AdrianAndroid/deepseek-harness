# 项目远程操作手册（环境 / 配置 / 坑）

> 目的：让下一次（人或 AI）接手时能快速恢复上下文，直接在 macmini 上继续操作本项目，无需重新摸索。
> 最后更新：2026-12-10 · 分支 `learn` · dsh 0.2.3-alpha.4

## 1. 这台机器与项目位置

| 项 | 值 |
|---|---|
| 主机 | macmini（macOS 15.8.3, x86_64） |
| SSH | `ssh -p 50222 8.152.204.58` |
| 项目路径 | `/Users/zhaojian/code/deepseek-harness` |
| 仓库 remote | `git@github.com:AdrianAndroid/deepseek-harness.git`（GitHub fork，SSH 已认证为 AdrianAndroid） |
| 开发分支 | `learn`（GitHub 上默认分支也是 learn） |
| Pages | https://adrianandroid.github.io/deepseek-harness/ （源分支 `gh-pages`） |

**硬规则**：所有操作都在远程 macmini 的这个目录里做，不在本地另建副本。

## 2. Shell 与 Node 环境（容易踩的坑）

- 非交互 SSH 的 PATH 很精简：执行 `node`/`pnpm`/`npm`/`corepack`/`orca` 前先
  `export PATH=/usr/local/bin:$PATH`，或用 `zsh -lic "..."`
- nvm 默认版本 `24.18.0`（**claude / codex / kilocode / ark-cli 等全局 npm CLI 都装在这个版本的 bin 下**，切版本会导致它们消失）
- 项目要求 `engines.node: ^24.22.3 || >=26.13.1`；已额外安装 **24.24.0** 仅供本项目
- 项目目录内有 `.envrc`（direnv），`PATH` 前置 24.24.0，旧 bin 兜底 → `claude`/`codex` 仍可用
  - `.envrc` 在 `.git/info/exclude` 中，不要提交
  - direnv 二进制在 `~/.local/bin/direnv`（brew 因 `/usr/local/libexec` 权限装不了），已软链 `/usr/local/bin/direnv`
- **坑**：`nvm install` 会刷新 LTS 映射，曾把 `default -> lts/*` 指向未安装的 v26 导致 node/claude 失效。`nvm alias default 24.18.0` 已固定，勿改回 `lts/*`
- pnpm：仓库 `packageManager: pnpm@11.28.5`（corepack shim），`/usr/local/bin/pnpm` 只是入口

## 3. 常用命令

```bash
cd /Users/zhaojian/code/deepseek-harness

pnpm install                 # 依赖（约 30s~1.5min）
pnpm run build               # lib/ + native + web 产物，约 5~6 分钟（源码运行前必跑一次）
pnpm run typecheck
./node_modules/.bin/vitest --version
pnpm dsh --profile headless "任务"    # 需 DEEPSEEK_API_KEY
make help                    # Web/Desktop 目标
```

- 源码直跑需要 `lib/` 与 `native/system/packages/darwin-x64/bin/system.node`，否则报 typert-loader / Cannot find module system.node → 先 `pnpm run build`
- 覆盖率门禁是 `pnpm run test:coverage`（非 `test`）

## 4. dsh 本机运行（已接 new-api）

启动：

```bash
cd /Users/zhaojian/code/deepseek-harness
pnpm dsh web --no-open > /tmp/dsh-web.log 2>&1 &
grep "dsh web:" /tmp/dsh-web.log      # 得到 http://127.0.0.1:3080/?token=<launch-token>
```

- token 每次启动都不同；不带 token 访问会停在 “Connect to this Host” 401 页
- 重启：`pkill -f "pnpm dsh web"` 后重新启动
- 配置：
  - `~/.dsh/.env`：`DEEPSEEK_API_KEY`（token 名 `dsh-web`）+ `DEEPSEEK_BASE_URL=https://newapi.zhaojian.xin`
  - `~/.dsh/profiles/web/cordis.patch.yml`：覆盖 `llm-deepseek` 的 `baseURL` 与 `models` 目录（当前声明 `ark-code-latest`，GUI 可选），**支持热重载**
  - profile 模板由首次启动自动生成；`headless` 也已存在
- 已验证：Web UI 选 `ark-code-latest High` → 发消息 → 正常回复（~2s / 52 tok/s）
- dsh 走的是 DeepSeek **Messages（Anthropic 线）**：请求打到 `<baseURL>/v1/messages`；new-api 侧 `ark-code-latest` 支持 `anthropic` 端点

## 5. new-api 与凭证存放（不含明文）

- new-api：https://newapi.zhaojian.xin ，后台 `/keys` 管理 token
- 已创建的 token（全部“无限制额度”）：
  | 名称 | 用途 | 存放位置 |
  |---|---|---|
  | `kilo-macmini` | Kilo Code CLI | `~/.local/share/kilo/auth.json` |
  | `vscode-chat` | VS Code 内置 Chat（BYOK） | VS Code secret storage（配置里是 `${input:chat.lm.secret...}` 引用） |
  | `dsh-web` | DeepSeek Harness | `~/.dsh/.env` |
- 明文永远不写进仓库；需要回看时去上述位置，或后台重新生成

## 6. VS Code（macmini 上）

- 版本 1.150.0；扩展：`oxc.oxc-vscode`、`vitest.explorer`、`editorconfig.editorconfig`、`bierner.markdown-mermaid`、`mkhl.direnv`、`kilocode.kilo-code`
- 为自动化读取界面，用户设置里开启了 `editor.accessibilitySupport: on`（不需要时可关）
- Chat（内置 Copilot Chat）BYOK 接 new-api：
  - `~/Library/Application Support/Code/User/chatLanguageModels.json`
    → vendor `customendpoint`，URL `https://newapi.zhaojian.xin/v1/chat/completions`，模型 `ark-code-latest`
  - 模型选择器默认列表**不显示 BYOK 模型**，需在搜索框输入如 `ark` 过滤后才出现
  - `chat.agentHost.byokModels.enabled` / `chat.agentHost.byokModels.directEndpoints.enabled` 已置 true

## 7. Kilo Code CLI

- `kilo` 7.8.40（nvm 24.18.0 全局包）
- 配置 `~/.config/kilo/kilo.jsonc`（provider `newapi` → `https://newapi.zhaojian.xin/v1`，模型 `ark-code-latest`）
- 凭据 `~/.local/share/kilo/auth.json`；`kilo models newapi`、`kilo run -m newapi/ark-code-latest "..."` 验证

## 8. 用 Chrome 做自动化（orca computer）

```bash
export PATH=/usr/local/bin:$PATH
orca computer list-apps --json
orca computer get-app-state --app com.google.Chrome --query 地址和搜索栏 --json
orca computer set-value --app com.google.Chrome --element-index 8 --value "https://..." --json
orca computer click --app com.google.Chrome --element-index 8 --json
orca computer press-key --app com.google.Chrome --key Return --json
```

- 元素索引是短命的，每次操作后重新 `get-app-state`
- 光有 `click/press-key` 不够：**键盘事件只在窗口前台时有效**，需要时先 `--restore-window`（会短暂占用 macmini 屏幕，按约定先征得同意）
- 菜单/下拉/`<select>`/掩码密钥弹层等前台操作默认被拒（`background_unavailable`）
- 读取剪贴板：`pbpaste`（key 复制按钮有时无效，展开掩码弹层反而能直接读到完整值）

## 9. 学习文档与发布

- `learning/` 为本人的学习/分析笔记（不参与官方 i18n/doc-sync 门禁）
- `README.md` 是索引，按 `NN-<topic>.md` 递增
- 发布站点：把 `learning/*.md` + `index.html` 同步到独立 `gh-pages` 仓库（现成的 /tmp/dsh-pages 或重新生成），`git push origin gh-pages`
- 站点：https://adrianandroid.github.io/deepseek-harness/

## 10. 血泪教训

1. **别让其它 agent 会话随意清理 `~/code`**：曾有一个 Orca bot 会话把本项目判成“旧半成品”执行 `rm -rf /Users/zhaojian/code/deepseek-harness`，随后 clone 未完成、接着重启，导致目录为空（代码靠 GitHub 恢复）。
2. `nvm install` 会刷新 LTS 解析，可能让默认 node 失效（见第 2 节）。
3. 源码运行前必须 `pnpm run build`，否则 typert / native addon 全报错。
4. GitHub Pages 用的是 `gh-pages` 分支，与 `learn` 无关；更新文档要单独推。
5. Chromium 系应用的后台点击很多会 noop，遇到“看起来点了没反应”，改用前台或坐标点击，并即时截图确认。

## 11. 5 分钟健康检查

```bash
ssh -p 50222 8.152.204.58 'cd /Users/zhaojian/code/deepseek-harness && git status -sb'

# 项目内 node 版本（应 24.24.0）
ssh -p 50222 8.152.204.58 'zsh -lic "cd ~/code/deepseek-harness && node -v"'

# vitest 可用
ssh -p 50222 8.152.204.58 'zsh -lic "cd ~/code/deepseek-harness && ./node_modules/.bin/vitest --version"'

# new-api 端点直连
curl -s https://newapi.zhaojian.xin/v1/models -H "Authorization: Bearer <token>"

# dsh web 是否在跑
ssh -p 50222 8.152.204.58 'curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3080/'
```
