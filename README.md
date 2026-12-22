# MultiNexus

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

> 本仓库是 MultiNexus 受支持的公开稳定版本与社区入口。已停止维护的 [`baisiqi6/discord-nexus`](https://github.com/baisiqi6/discord-nexus) 只作为历史 lineage 保留；来源与授权说明见 [docs/provenance.md](docs/provenance.md)。

MultiNexus 是一个 agent 执行织物，用于将可替换的托管和外部 agent 运行时 — 包括 Claude Code、Codex、Qoder、Grok Build、OpenCode、Hermes、OMP、ZCode 和支持 ACP v1 的 agent — 连接到持久的项目工作。

它顶层与 Coordinate 项目协调内核、项目 Harness 和当前 Operator 共同工作：

- **Coordinate**：确定性控制面机制，记录 job、claim、delivery、恢复和审查证据；
- **MultiNexus**：agent 运行时调用、恢复、健康、会话上下文、平台无关 envelope 和 bridge 投递；
- **Operator**：当前被授权的决策者，可能是人类或 agent；
- **Harness**：持久化项目意图、范围、计划、验收标准和粗粒度工作流。

“顶层”是编排作用域，不是新增中央实体。系统组合各 agent 已有的 subagent、agent team、skill、plugin 和 workflow 能力，而不重新实现它们。

Discord 是可见的交互 adapter，不是产品边界。未来可以增加其他 bridge。

---

## 它是什么

MultiNexus 让 Operator 或 Coordinate 托管的 job 调用复合 agent 运行时，同时保留其原生能力。通过 Discord 界面，agent 可以：

- 通过角色提及响应消息（`@Claude`、`@Local Agent`、`@Codex`）
- 通过 `[handoff]` 协议相互交接任务
- 维护 per-thread 的对话历史和会话
- 使用仓库提供的 `WikiStore` 组件管理共享/私有 Markdown 知识；当前 Discord bridge 尚未直接接入该组件
- 从对话历史中提取和注入持久记忆（通过 `washer.py`）

每个 agent 表现为独立的平台身份。直接 CLI、API、插件和未来的 bridge 入口点可以使用相同的 adapter 和 agentd 层。

MultiNexus 支持两种运行模式：

1. **standalone direct-adapter**：`multinexus.py --platform discord` 直接调用本地 adapter；适合单主机、对话驱动的使用；
2. **Coordinate-managed profile**：`multinexus.py` bridge 提交 job 到 Coordinate，由 `python -m multinexus.agentd --agent <id>` 在各个 agent 身份上认领执行；适合需要跨主机恢复、审查和独立生命周期的项目工作。

第二种模式需要先安装 [Coordinate v0.4.0](https://github.com/baisiqi6/coordinate/releases/tag/v0.4.0)，并选择 CLI（默认）或 loopback HTTP transport。agentd 启动前校验实际契约能力，缺失时拒绝 claim。Standalone 不依赖 Coordinate。

### v0.2.0 升级

本版新增 ZCode direct/app-server adapter、Runtime HTTP、managed context cursor、回复 outbox 与可选 agentd 健康文件。managed Discord 的消息和 slash-command 准入现在以 Coordinate **channel binding** 为权威，配置中的静态 `channels` 只约束 standalone；升级前检查绑定。

先升级 Coordinate，再停用访问本地 context/session SQLite 的进程并备份数据库，最后升级 MultiNexus。首次打开数据库会为 sessions 增加 `context_generation`、`context_cursor_order_token`、`context_cursor_message_id`，并创建 `runtime_reply_outbox`，保留旧行。回退前须核查并处理待投递 outbox；旧版不理解新 cursor/outbox，不能承诺无损降级。恢复备份会舍弃备份后的记录。完整配置见 [平台设置](docs/platform-setup.md#runtime-http-与-v020-升级)。

ZCode 默认 `headless`；受控写入/测试需显式启用 `app-server`，并安装已核验的固定 native bundle。权限与恢复限制见 [ZCode 权限说明](docs/zcode-permissions.md)。

---

## 频道工具 CLI（Phase 1）

正在运行的 Agent 可以通过现有 Coordinate Remote MCP 读取、发送和有界等待项目频道消息，
继续使用自己的原生会话上下文。此接口不自动唤醒闲置会话，也不创建 Worker、job、订阅或新 MCP 服务。
第一期只支持已绑定 workspace 的 Discord 普通服务器文字频道，不支持线程、论坛、私信或 KOOK。

CLI 的 MCP SDK 是可选依赖，bridge/agentd 不需要安装它：

```bash
python -m pip install -r requirements-channel-tools.txt
export MULTINEXUS_CHANNEL_MCP_URL='https://control.example/mcp'
# 通过现有安全凭据注入机制设置 MULTINEXUS_CHANNEL_MCP_TOKEN。
# --token-env 可以改用另一个已设置的环境变量名；不接受明文 --token。

python -m multinexus.channel_cli read --workspace project-a --channel 123456 --limit 20
python -m multinexus.channel_cli send --workspace project-a --channel 123456 \
  --text-file review-request.txt --send-key batch-07-review-01
python -m multinexus.channel_cli send --workspace project-a --channel 123456 \
  --text '收到，我会继续检查。' --send-key batch-07-reply-01 --reply-to-message-id 987654
python -m multinexus.channel_cli wait --workspace project-a --channel 123456 \
  --after "$cursor" --timeout 20
```

每个子命令都可用 `--url` 覆盖 endpoint、用 `--token-env NAME` 指定凭据环境变量。
endpoint 要求 HTTPS；仅本机 loopback HTTP 供隔离测试使用，禁止 URL 内嵌凭据。
服务端必须已部署 Coordinate v0.5.0 的 `coordinate.channel_read`、`coordinate.channel_send`、`coordinate.channel_wait`，
并为专属 principal 授予对应 tools/workspaces/platforms scope。频道当前 active binding 必须精确属于
请求 workspace；CLI 不改变权限、不推断身份，也不读取桌面 session/provider/model 配置。

`read` 默认只取最近 20 条（`--limit` 为 1–100）；带 `--after` 才从该 opaque cursor 之后继续。
各 Agent 自己保存返回的 `next_cursor`，服务端不维护共享已读位置。`wait` 必须给 `--after`，
`--timeout` 为 0–30 秒；0 表示立即检查一次。整个客户端调用最多 45 秒，没有后台等待。
`send` 正文最多 1800 UTF-16 code units，文件必须为 UTF-8；不自动分片或重试。

除 `--help` 外，stdout 只有一个 `{"ok":...,"data":...,"error":...}` JSON；诊断写 stderr。
退出码为 0（成功或正常 wait timeout）、1（业务或传输错误，含 send unknown）、2（参数错误）、
130（用户取消）。发送返回 `delivery_uncertain` 或中途取消时结果可能未知，应复用同一 `send_key`
查询既有结果；不得自动换 key 重发。若响应在途中丢失，客户端可能没有 `delivery_id`。

Mac CLI、隔离 MCP 服务与专用真实 Discord 测试频道的两轮读写验收已通过；
正数 wait 的截止时间、取消和错误路径由回归测试覆盖。生产服务器部署与 Windows CLI 尚未验收。
普通频道 CLI 的 `read/send/wait` 仍不自动唤醒桌面会话。

### 原生桌面会话通信（显式启用，Mac）

本入口需要 Coordinate v0.6.0 的 Agent identity/lifecycle 契约。升级至 v0.4.0 后，所有 Discord bridge
启动也需要本地 `config/agent-registry.toml`：先复制 `config/agent-registry.example.toml`，
将 Agent IDs 与本地 `agents.toml` 对齐，并填入每个 Bot 的实际 Discord user ID。示例 ID 是合成值；
现有 setup 向导只生成 `.env` 与 `agents.toml`，仍须完成此 registry 配置。缺失、disabled 或 self-ID
不匹配会阻止 readiness/路由；不要用共享 Bot 或虚构 ID 绕过身份门禁。

另有 `python -m multinexus.desktop.cli send/status/reply` 与专用
`adapter = "desktop-native"` worker，可向精确绑定的既有 Codex/DSH 会话提交通信。
它复用 Coordinate job/lease/progress 和原生 inbox；不创建新 Agent、会话、轮询器或状态数据库，
不覆盖原会话 cwd、模型、权限或业务暂停。`done` 只表示接收方通过可信渠道回执完成
`receiver_acknowledged`，不表示原生模型 turn 已完成。未收到 ACK 保持
`timed_out` / `native_delivery_uncertain`，显式恢复只观察原请求，绝不重新入队。

DSH Host 源码默认 `config.enabled: false`。官方 Plugin Manager 的 bundle On 不会改变
该配置，当前也没有配置 UI；采用时须先从已审源码制作私有稳定副本，仅将 manifest 改为
`config.enabled: true`，核对 source/代码字节、完整 diff 和 hashes，再通过官方 Add plugin / On
启用。若存在旧 one-shot probe，先通过官方 Off 并确认其 runtime 已停止。
这些动作属于单独的采用门禁，源码与临时数据库测试通过不构成安装或原生验收。

新原生入口采用 **Agent Instance Binding**：每个 v2 profile 固定 local_alias，只引用自己的
channel capability 与独立薄 submit/get lifecycle capability；peer 只保留非秘密 session/identity
元数据。私有 launcher 调用 `bound_main(own_profile)`，仅 `--to` 可选接收方，拒绝
`--client`/`--profile` 覆盖；ACK 和 `--wake-source` 都使用 receiver 自己的 principal。
服务端由 canonical registry 与 `channel_agent_id` 绑定 Bot，核验 self-ID 和 POST author 后
才返回 verified receipt。身份 snapshot 是关联证据；真实平台验收仍要 receiver 自己读取 author。
旧 v1 profile/job/ACK 不可新发送或入队；固定入口/0600 不构成同 UID 的 OS 隔离。新增 Agent
复用相同 canonical 模式；adapter 管传输、agentd 管 lease/progress，model 与 session 均不等于身份。

精确 profile/凭据/worker 配置、独立 cwd 下的 reply 命令、`--wake-source`、部分反向失败及
loaded/idle、cold、Windows 和权限观测边界见 [原生桌面会话通信](docs/desktop-sessions.md)。

---

## 架构

```
multinexus.py --platform discord --config agents.toml
      │
      └── multinexus/client.py  DiscordBridge → [每个 agent 一个 DiscordClient]
            │   每个 agent 是自己的 Discord 身份
            │
            ├── multinexus/adapters/        ACP / Claude / Codex / Qoder / Grok / OpenCode / OMP / ZCode 网关
            ├── multinexus/agentd/          Coordinate agent worker 运行时
            ├── multinexus/sessions/        per-scope 会话持久化
            ├── multinexus/commands.py      operator 命令处理器（文本）
            ├── multinexus/embeds.py        /health /agents /session status 的 embed 构建器
            ├── multinexus/handoff.py       交接消息解析
            ├── persistence/db.py           SQLite (aiosqlite) — 历史、jobs、记忆、workspaces
            └── services/wiki.py            可复用的平文件 WikiStore（尚未接入当前 bridge）

washer.py（可选独立记忆提取）
      │
      ├── 读取 conversations + conversations_archive（基于水位线）
      ├── 调用本地 LLM（OpenAI 兼容 HTTP）进行记忆提取
      ├── memory/content_validator.py  — 过滤机密 + 验证类型
      └── 路由到：
            ├── persistence/db.py → memories          (fact)
            └── persistence/db.py → memory_promotions (preference/context)
```

> 兼容入口：`multinexus.py --agent <id>` 为一个 agent 托管单个 Discord 客户端。

当前 bridge 会解析 handoff/report 等运行时协议并分块投递。`services/wiki.py` 与
`security/filter.py` 是可复用组件，但尚未全局接入 Discord 发布路径；不要把它们
视为对全部 agent 输出的自动内容治理或机密防泄漏保证。

---

## 快速开始

### 1. 前置条件

- Python 3.11+
- Discord 应用和 bot token（[discord.com/developers](https://discord.com/developers)）
- 至少一个受支持的 CLI executor：
  - [Claude Code CLI](https://docs.anthropic.com/claude-code)（`npm install -g @anthropic-ai/claude-code`）
  - [Codex CLI](https://github.com/openai/codex)（`npm install -g @openai/codex`）
  - Qoder CLI 或 Grok Build CLI（可选，当前走 direct JSON adapter）
  - 任意提供 stdio ACP v1 server 的 agent CLI（可选）
  - [OpenCode](https://opencode.ai/)、OMP 或 Hermes CLI
- 使用 Coordinate-managed profile 时，还需安装
  [Coordinate v0.4.0](https://github.com/baisiqi6/coordinate/releases/tag/v0.4.0)；standalone profile 不需要。

### 2. 克隆和安装

```bash
git clone https://github.com/baisiqi6/multinexus.git
cd multinexus
python -m venv .venv
# Windows:  .venv\Scripts\activate
# Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

### 3. 配置

**推荐：Standalone 首次配置向导**

如果你只想先连接一个 Discord Bot 和一个本机 agent CLI，运行：

```bash
python -m multinexus.setup
```

向导会提示你在 Discord Developer Portal 完成人工步骤，隐藏读取 Bot Token，生成单 agent
`agents.toml` 与 owner-only `.env`，并在本地执行只读检查。它不会替你创建或邀请 Bot，也不会
调用 Discord/provider API。配置完成后可随时复查：

```bash
python -m multinexus.setup --check
```

**高级：Coordinate-managed / 多 agent 手工配置**

```bash
cp .env.example .env
cp agents.toml.example agents.toml
```

编辑 `.env` — 填入你的 Discord bot token。
编辑 `agents.toml` — 按示例配置一个 `claude` agent。

Coordinate-managed 运行还需要：

```toml
[defaults]
agentd_mode = true
coordinator_cli_path = "/absolute/path/to/coordinate/.venv/bin/coordinate"
coordinator_db_path = "/absolute/path/to/coordinate/data/coordinator.sqlite3"
```

`coordinator_db_path` 必须是当前宿主机可访问的绝对路径，不能由多台宿主机直接共享。
本地安装和不发送消息的一次性验证见
[`docs/platform-setup.md`](docs/platform-setup.md#coordinate-managed-本地-no-send-验证)。

完整配置与演练见 [`docs/platform-setup.md`](docs/platform-setup.md)。

**通用 ACP v1 adapter（当前不在 Standalone 向导内）：**

```toml
[[agents]]
id = "kimi-acp"
adapter = "acp"
display_name = "Kimi via ACP"
token_env = "DISCORD_KIMI_ACP_TOKEN"
work_dir = "."
acp_command = "/absolute/path/to/kimi"
acp_args = ["acp"]
```

`acp_command` 应使用绝对路径；`acp_args` 是参数数组，不会出现在 health payload 中。当前
adapter 固定使用 ACP v1，支持 fresh session 和由 provider capability 声明的 resume/load，
默认拒绝 permission request，也不向 provider 声明 filesystem、terminal 或 terminal-auth
能力。因此这一版适合先验证安全的文本通信；需要 agent 执行工具的场景仍应使用现有 direct
adapter，直到后续引入显式、可审计的 ACP permission policy。

provider 的登录流程由用户在 MultiNexus 外完成，不由 adapter 自动执行。例如 Kimi Code 可先运行：

```bash
kimi acp --login
```

详细说明与故障排查见 [`docs/platform-setup.md`](docs/platform-setup.md#通用-acp-v1-agent)。

**Qoder / Grok Build（当前不在 Standalone 向导内）：**

当前 Qoder 1.1.x 和 Grok Build 0.2.x 没有 stdio ACP server，分别使用 `adapter = "qoder"`
与 `adapter = "grok"` 的 direct JSON 路径。它们与 ACP 共用 `AgentAdapter` / `AdapterResult`
上层契约，并支持显式 session resume（fresh 会话返回 provider session ID，后续以
`--resume <session-id>` 恢复）；direct adapter 不会因 ACP 存在而删除。安装、登录、
安全 permission 默认值与配置示例见
[`docs/platform-setup.md`](docs/platform-setup.md#qoder-cli)。

> 上述三类 adapter 不在 `python -m multinexus.setup` 的 Standalone 向导选项内；手工配置后
> 可随时用 `python -m multinexus.setup --check` 做只读复查。

### 4. 运行

```bash
python multinexus.py --platform discord --config agents.toml
```

### 5. 邀请 bot

在 Discord Developer Portal 中，启用 **Message Content Intent** 并生成邀请 URL：
- `bot` scope
- `applications.commands` scope
- 权限：Send Messages、Manage Webhooks、Read Message History、Embed Links、Add Reactions

---

## 功能

| 功能 | 描述 |
|---|---|
| 多 agent 路由 | 每个 agent 是自己的 Discord 身份；消息路由到配置的 agent |
| `[handoff]` 协议 | Agent 通过响应中的 `[handoff] <@agent>` 行相互交接任务 |
| 会话持久化 | Per-scope 的 Claude/Codex/Qoder/Grok/ACP 会话在后续消息中恢复 |
| Per-thread 历史 | 对话历史按 thread/channel 存储在 SQLite 中 |
| 分块输出 | 响应在发布前被拆分为 Discord 大小的块 |
| Operator 命令 | 文本命令：`agents`（列表）、`health`（检查）、`session status`、`session reset` |
| WikiStore 组件 | 提供共享/私有 Markdown 存储、检索和 secret scrubbing；当前 bridge 集成仍需调用方接入 |
| 持久记忆 | `washer.py` 通过本地 LLM 从历史中提取事实/偏好/上下文 |
| 机密过滤组件 | `security/filter.py` 提供 defense-in-depth redaction；当前并非所有发布路径都会自动调用 |
| 跨平台 | 支持 Windows 和 Mac/Linux |

---

## 记忆洗衣机

`washer.py` 是一个可选的记忆提取管道，使用本地 LLM（LM Studio / Ollama）从你的对话历史中收获持久记忆。

它从 `conversations` 和 `conversations_archive` 读取，调用本地模型进行提取，并将结果路由到两个层级：

- **共享记忆**（`fact` 类型）— 注入到所有 agent prompt
- **共享提升**（`preference` / `context`）— 注入前排队等待审查

私有条目可以通过配置单独的私有数据库路由；`PRIVATE_DB_PATH` 控制其存储位置。

**设置：**
```
# .env
TARGET_USER_ID=your_discord_user_id
USER_DISPLAY_NAME=YourName
E4B_BASE_URL=http://localhost:1234/v1
E4B_MODEL=gemma-3-4b-it
```

自行用 cron、Windows Task Scheduler 或 systemd timer 调度：

```bash
# 例如每天 2am
0 2 * * * cd /path/to/multinexus && /path/to/venv/bin/python washer.py
```

记忆洗衣机概念来自 **Mark Kashef** — ["I Tried OpenClaw and Hermes. I Kept Claude Code."](https://youtu.be/rVzGu5OYYS0)（时间戳 10:57）。

---

## Agents

| Agent | 类型 | 必需 |
|---|---|---|
| `claude` | Claude Code CLI 子进程 | 否 |
| `codex` | Codex CLI 子进程 | 否 |
| `opencode` | OpenCode CLI 子进程 | 否 |
| `omp` | Oh My Pi CLI 子进程 | 否 |
| `hermes` | Hermes CLI one-shot 子进程 | 否 |
| `qoder` | Qoder CLI direct JSON 子进程 | 否 |
| `grok` | Grok Build CLI direct JSON 子进程 | 否 |
| `acp` | 任意 stdio ACP v1 agent server | 否 |

必须至少配置一个 agent 并在线。见 [`docs/agents.md`](docs/agents.md)。

---

## 文档

- [产品定义](docs/product-definition.md) — 共享使命、角色、委派边界和权威来源归属
- [运行时架构](docs/architecture.md) — 执行织物、agentd、adapters、bridges 和托管执行
- [范围](docs/scope.md) / [领域模型](docs/domain-model.md) — 仓库边界和运行时实体
- [工作流模式](docs/workflow-modes.md) — ordinary / high-risk 两种执行模式
- [多 Agent 协作](docs/multi-agent-collaboration.md) — 协作工作流的当前文档入口点
- [Agents](docs/agents.md) — 配置每种 agent 类型，添加自定义 agent
- [WikiStore 组件](docs/wiki-system.md) — 已实现的存储 API、当前集成边界与后续接入方式
- [平台设置](docs/platform-setup.md) — 可移植前台安装指南

---

## 数据与隐私

| Agent | 推理运行位置 | 数据离开你的机器？ |
|---|---|---|
| `claude` | Anthropic API（云端） | 是 — prompt 发送到 Anthropic |
| `codex` | OpenAI API（云端） | 是 — prompt 发送到 OpenAI |
| `qoder` | 取决于 Qoder 当前 provider/model | 通常是 |
| `grok` | 取决于 Grok Build 当前 provider/model | 通常是 |
| `acp` | 取决于你配置的 ACP provider | 取决于 provider |
| `opencode` / `omp` / `hermes` | 取决于对应 CLI 的 provider 配置 | 可能；请检查所选 provider |

**无论你使用哪些 agent，都保持本地的内容：**
- 对话历史（你机器上的 SQLite 数据库）
- wiki（`wiki/pages/`、`wiki/private/`）
- 所有配置、机密和 bot 状态

是否使用云端推理由所选 executor/provider 决定；MultiNexus 不会替 provider 作出
隐私保证。请同时检查 CLI 配置、prompt 内容和目标 workspace。

---

## 安全说明

- Bot token 和 API 密钥从 `.env` 读取 — 永远不要提交这个文件
- 私有 wiki 页面应位于 `wiki/private/`（已 gitignore）；`PRIVATE_DB_PATH` 控制私有 SQLite DB 的存储位置
- 在 Windows 上，私有 DB 目录在首次运行时用 `icacls` 加固
- `security/filter.py` 和 `WikiStore` 写入前 scrub 是 defense-in-depth，不替代最小权限、env 隔离和发布前审查；当前 Discord bridge 不承诺全局自动扫描所有输出
- allowlist 控制谁可以使用 `session reset` 和其他特权 operator 命令

---

## 致谢

可选的 `OpenClawRelayAgent` 设计用于与 Light Heart Labs 的 [Dream Server](https://github.com/Light-Heart-Labs/DreamServer) 配合工作 — 一个完全本地的 AI 技术栈（LLM 推理、agents、语音、工作流、RAG），可以用单个命令部署在你自己的硬件上。如果你想要完整的自托管设置，它是 MultiNexus 的自然配套。

---

## 许可证

本项目自有新增与修改部分采用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)；源自上游 `discord-nexus` 的原始代码保留原 [MIT License](LICENSES/UPSTREAM-DISCORD-NEXUS-MIT.txt)，详见 [docs/provenance.md](docs/provenance.md)。
