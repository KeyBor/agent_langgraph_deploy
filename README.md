# Agent LangGraph 部署

无需源码，一条命令启动。

## 快速开始

```bash
git clone https://github.com/KeyBor/agent-langgraph-deploy.git
cd agent-langgraph-deploy
cp .env.example .env
vim .env
mkdir -p workspace
docker compose up -d
```

## 前置条件

- Docker + Docker Compose
- LLM API key（OpenAI 兼容 / Anthropic 兼容）
- 飞书 Bot（可选）

## 镜像

`ghcr.io/keybor/agent-langgraph:latest`（公开，无需登录）

## 更新

```bash
docker compose pull && docker compose up -d
```
