# Agent LangGraph 部署指南

## 快速开始

```bash
cp .env.example .env
vim .env    # 填写 LLM API key
mkdir -p workspace
docker compose up -d
curl http://localhost:8000/health
```

镜像从 `ghcr.io/keybor/agent-langgraph` 自动拉取，公开访问无需登录。

## 前置条件

- Docker + Docker Compose
- LLM API key（OpenAI 兼容 API 或 Anthropic API）
- 飞书开放平台应用（用于 Bot 交互，可选）

## .env 配置

```bash
# 方案 A: OpenAI 兼容 API（如 DeepSeek）
AGENT_MVP_PLANNER_BACKEND=openai_compat
AGENT_MVP_REVIEWER_BACKEND=openai_compat
AGENT_MVP_IMPLEMENT_BACKEND=claude_cli
LLM_API_KEY=sk-your-key
LLM_BASE_URL=https://api.deepseek.com/v1
LLM_MODEL=deepseek-chat

# Claude CLI 后端（implement 需要）
ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
ANTHROPIC_MODEL=deepseek-v4-pro
ANTHROPIC_AUTH_TOKEN=sk-your-auth-token

# 飞书 Bot（可选）
FEISHU_APP_ID=cli_xxxxxxxxxxxx
FEISHU_APP_SECRET=xxxxxxxxxxxxxxxxxxxxxx
NGROK_AUTHTOKEN=your-ngrok-token
```

## 三种工作流

| 工作流 | 入口命令 | 用途 | 流程 |
|-------|---------|------|------|
| **coding** | `/code ...` | 代码开发 | clarifying → spec → plan → implement → verify |
| **research** | `/research ...` | 研究/调研 | clarifying → spec → plan → research_exec → verify |
| **chat** | `/chat ...` | 轻量对话 | 直接 LLM 问答 |

## 斜杠命令

| 命令 | 说明 |
|-----|------|
| `/code <需求>` | 发起 coding 任务 |
| `/research <主题>` | 发起 research 任务 |
| `/chat <消息>` | 轻量对话 |
| `/project list` | 列出所有项目 |
| `/project use <name>` | 切换当前项目 |
| `/project new <name>` | 创建新项目 |
| `/project import <name>` | 导入已有项目 |
| `/research import <topic>` | 导入已有研究主题 |
| `/mode code [name]` | 切换到 code 模式 |
| `/approve continue` | 批准当前 phase 继续 |
| `/approve freeze` | 强制冻结并继续执行 |
| `/approve revise <note>` | 修订当前 phase 产出 |
| `/approve cancel` | 取消当前 run |
| `/status` | 查看当前上下文状态 |
| `/session current` | 查看当前会话 |

## 飞书 Bot 接入

1. 在[飞书开放平台](https://open.feishu.cn/)创建企业自建应用
2. 添加「机器人」能力
3. 配置事件订阅：
   - 请求地址：`https://<your-domain>/feishu/events`（ngrok 启动后自动分配）
   - 订阅事件：`im.message.receive_v1`
4. 将 `App ID` 和 `App Secret` 填入 `.env`
5. 发布应用版本并审核通过
6. 在飞书中找到 Bot，发送 `/chat 你好` 验证

## CLI 模式

```bash
# 直连容器执行（不走飞书）
docker compose exec app python run_graph.pyc "你的需求" --repo /workspace/your-project
```

## Dashboard

| 页面 | 说明 |
|-----|------|
| `/dashboard` | 全局概览 |
| `/runs` | Run 列表 |
| `/runs/{run_id}` | Run 详情 |
| `/projects/{project}` | 项目视图 |
| `/topics` | 研究主题 |
| `/costs` | Token 成本 |

## 运行时管理

```bash
# 查看日志
docker compose logs -f app

# 热更新 API key（无需重启）
docker compose exec app bash -c 'echo "LLM_API_KEY=new-key" >> /app/.runtime/runtime.env'

# 停止
docker compose down

# 更新镜像
docker compose pull && docker compose up -d
```

## 常见问题

**Q: 改了 API key 需要重启吗？**
不需要。写入 `/app/.runtime/runtime.env` 即可热更新。

**Q: 改了 .env 需要重新构建吗？**
`docker compose up -d` 重新读取 .env 即可。

**Q: 怎么跳过审批直接执行？**
`/approve freeze` 强制冻结当前阶段并继续。

**Q: run 卡住了怎么办？**
查看 `docker compose logs app` 排查，或 Dashboard 查看具体 run 状态。
