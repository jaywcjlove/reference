LogBrew CLI 备忘清单
===

[LogBrew](https://logbrew.co/zh-Hans) 将错误追踪、日志管理、分布式链路追踪、应用指标与产品分析整合在同一工具中。本清单整理了 MIT 开源的 [LogBrew CLI](https://github.com/LogBrewCo/cli) 常用命令、本地收集器与托管 MCP 服务器（`https://logbrew.co/mcp`）配置。所有套餐均开放全部功能，新账号提供充裕免费额度且无需绑卡（每月 100,000 条错误、50 GB 日志与事件、50 GB 应用指标、5,000 万条链路跨度、30 天保留期，不限团队成员与项目）。
<!--rehype:style=padding-top: 12px;-->

安装与更新
---

### 包管理器安装

```bash
# npm（全局安装或免安装运行）
$ npm install -g logbrew-cli@latest
$ npx logbrew-cli@latest --version

# Homebrew（macOS / Linux）
$ brew tap LogBrewCo/tap
$ brew trust --formula LogBrewCo/tap/logbrew
$ brew install LogBrewCo/tap/logbrew

# Cargo（需要 Rust 1.87+）
$ cargo install logbrew-cli

# Mise / Snap / Nix
$ mise use -g github:LogBrewCo/cli
$ sudo snap install logbrew
$ nix profile install github:LogBrewCo/cli
```

Windows（Scoop / Chocolatey）：

```powershell
$ scoop bucket add logbrew https://github.com/LogBrewCo/scoop-bucket
$ scoop install logbrew
$ choco install logbrew-cli
```

### 原生脚本、Docker 与更新

```bash
# macOS / Linux 安装脚本
$ curl --proto '=https' --tlsv1.2 -LsSf \
    https://github.com/LogBrewCo/cli/releases/latest/download/logbrew-cli-installer.sh | sh

# Docker
$ docker run --rm logbrew/cli --version

# 检查当前版本
$ logbrew version --json
```

验证下载签名与校验和：

```bash
$ gh attestation verify logbrew-cli-x86_64-unknown-linux-gnu.tar.xz --repo LogBrewCo/cli
$ sha256sum --check logbrew-cli-x86_64-unknown-linux-gnu.tar.xz.sha256
```

登录与项目接入
---

### 登录与会话状态

```bash
# 浏览器交互登录（支持 github、gitlab、bitbucket、google）
$ logbrew login
$ logbrew login --provider gitlab

# 无浏览器环境（SSH、容器、CI）使用设备登录
$ logbrew login --device
$ logbrew login --json

# 查看当前会话、账号身份与月度用量
$ logbrew status --json
$ logbrew whoami --json
$ logbrew usage --json

# 退出并撤销本地保存的会话
$ logbrew logout
```

### 一键接入 SDK

```bash
# 交互式检测框架、安装 SDK、写入密钥并发送测试事件
$ npx logbrew-cli@latest setup

# 仅输出检测与安装计划，不修改任何文件
$ logbrew setup --json

# 面向脚本和 AI 编程助手的非交互接入，并写入托管 MCP 配置
$ logbrew setup --yes --json --mcp

# 绑定已有项目并加载示例数据（不计入配额）
$ logbrew setup --project <project_id> --sample-data
```

### 项目与密钥管理

```bash
# 列出项目与检查接入健康状态
$ logbrew projects --json
$ logbrew doctor --project <project_id> --json

# 创建项目并将一次性密钥写入仅所有者可读的文件
$ logbrew projects create "Checkout API" \
    --kind server --runtime python --environment development \
    --ingest-key-file "$HOME/.logbrew/checkout-api.key" --json

# 管理项目密钥
$ logbrew projects keys list <project_id> --json
$ logbrew projects keys create <project_id> --kind read \
    --ingest-key-file "$HOME/.logbrew/checkout-read.key" --json
$ logbrew projects keys revoke <project_id> <key_id> --yes --json

# 配置入站过滤规则（丢弃噪声事件，不计入用量）
$ logbrew projects filters <project_id> --json
$ logbrew projects filters <project_id> \
    --message "*ResizeObserver loop*" --environment staging --bots on
```

### 项目密钥类型

类型 | 权限说明
:- | :-
`sdk` | 默认 SDK 上报密钥
`server` | 服务端应用事件与日志上报
`browser` | 浏览器前端上报密钥
`cli` | CLI 默认创建的项目密钥
`artifact` | 仅写权限，用于上传 Source Maps、调试符号与记录部署
`read` | 单项目只读密钥，用于 CI 或 AI 编程助手读取数据
<!--rehype:className=left-align-->

排查错误、日志与链路
---

### 读取问题、日志与链路

```bash
# 快捷查看未解决的问题
$ logbrew issues open --json
$ logbrew issues open --severity critical --json

# 按项目、版本、状态和严重级别筛选问题
$ logbrew read issues --project <project_id> \
    --release api@1.2.3 --status unresolved --severity error --json

# 读取指定版本的日志与单条请求的分布式链路
$ logbrew read logs --project <project_id> --release api@1.2.3 --since 24h --json
$ logbrew read trace <trace_id> --project <project_id> --json
```

### 问题诊断与状态更新

```bash
# 读取单个问题详情与结构化诊断说明
$ logbrew read issue <issue_id> --json
$ logbrew explain issue <issue_id> --json
$ logbrew explain log <log_id> --json
$ logbrew explain action <action_id> --json

# 更新问题状态
$ logbrew set issue <issue_id> resolved --json
```

### 实时流与发布记录

```bash
# 实时流式查看日志或高严重级别事件（必须传入 --json）
$ logbrew watch --json
$ logbrew watch --severity error,critical --json
$ logbrew watch logs --json

# 记录部署并对比发布健康度
$ logbrew deploy ci-run-42 --project <project_id> \
    --release checkout@1 --environment production \
    --service checkout-api --status succeeded \
    --started-at "2026-12-31T10:00:00Z" --finished-at "2026-12-31T10:01:00Z" --json
$ logbrew explain release checkout@1 --project <project_id> \
    --environment production --service checkout-api
```

本地收集器与 MCP 配置
---

### 本地开发收集器

无需账号、登录或网络连接，在回环地址 `127.0.0.1:4318` 实时查看 SDK 与 OTLP/HTTP JSON 遥测数据：

```bash
# 启动本地收集器（--port 0 自动分配空闲端口）
$ logbrew local
$ logbrew local --port 0 --json

# 配合 OpenTelemetry OTLP/HTTP JSON 导出器使用
$ export OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318
$ export OTEL_EXPORTER_OTLP_PROTOCOL=http/json
```

支持的本地收集路由：

路由 | 接收的负载
:- | :-
`/v1/events` | LogBrew SDK 单个或批量事件
`/v1/errors` | 错误或问题负载
`/v1/logs` | LogBrew 日志或 OTLP/HTTP JSON `resourceLogs`
`/v1/traces` | LogBrew Span 或 OTLP/HTTP JSON `resourceSpans`
`/v1/metrics` | LogBrew 指标或 OTLP/HTTP JSON `resourceMetrics`
`/v1/telemetry` | LogBrew 遥测信封
<!--rehype:className=left-align-->

### 托管 MCP 与本地 stdio MCP

托管 MCP 服务器地址为 `https://logbrew.co/mcp`，兼容 Claude Code、Cursor、VS Code、Codex、OpenCode、Gemini CLI、Windsurf 等标准 MCP 客户端：

```bash
# 预览并写入托管 MCP 客户端配置
$ logbrew mcp install --dry-run
$ logbrew mcp install --client claude --yes
$ logbrew mcp install --client cursor --yes

# 复用本地 CLI 登录态启动只读 stdio MCP 服务器
$ logbrew mcp serve
$ logbrew mcp serve --project <project_id> --allow-write

# 查看与撤销已授权的 MCP 客户端
$ logbrew mcp grants --json
$ logbrew mcp revoke <grant_id> --yes
```

在 MCP 客户端配置中使用 `logbrew mcp serve`：

```json
{
  "mcpServers": {
    "logbrew": {
      "command": "logbrew",
      "args": ["mcp", "serve"]
    }
  }
}
```

### 环境变量与退出码

变量或退出码 | 说明
:- | :-
`LOGBREW_TOKEN` | 覆盖本地会话文件，接受账号令牌、项目 `read` 密钥或 `artifact` 密钥
`LOGBREW_PROJECT_ID` | 默认项目 UUID（优先级高于 `.env.local` 与 `.env`）
`LOGBREW_API_URL` | 覆盖默认 API 地址（默认 `https://api.logbrew.co`）
`LOGBREW_OUTPUT` | 设置为 `json` 或 `text` 切换输出格式（`--json` 优先级更高）
退出码 `0` | 命令执行成功，结果输出到 stdout
退出码 `1` | 运行时或 API 错误，错误信息输出到 stderr
退出码 `2` | 参数校验失败或缺少确认标志（如 `--yes`），未发起网络请求
<!--rehype:className=left-align-->

另见
---

- [LogBrew 官网](https://logbrew.co/zh-Hans) _(logbrew.co)_
- [LogBrew CLI 使用指南](https://docs.logbrew.co/guides/cli) _(docs.logbrew.co)_
- [LogBrew MCP 接入指南](https://docs.logbrew.co/guides/mcp) _(docs.logbrew.co)_
- [套餐与免费额度说明](https://logbrew.co/en/pricing) _(logbrew.co)_
- [LogBrew CLI 开源仓库](https://github.com/LogBrewCo/cli) _(github.com)_
