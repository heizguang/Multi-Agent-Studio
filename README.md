# Multi-Agent-Studio

`Multi-Agent-Studio` 是一个基于 `Mastra + Next.js` 的多智能体工作区。

## 项目概览

- 多智能体开发与实验环境
- 包含聊天、工作流、工具、RAG 与管理后台
- 前后端一体化，便于本地调试
- 支持本地模型网关配置

## 技术栈

- `Next.js 16`
- `React 19`
- `TypeScript`
- `Mastra`
- `Better Auth`
- `TanStack Query`

## 本地启动

```bash
npm install
npm run dev
```

轻量 Mastra 入口：

```bash
npm run dev:mastra
```

完整 Mastra 入口：

```bash
npm run dev:mastra:full
```

## 环境变量

项目使用根目录 `.env` 文件，常用变量如下：

- `OPENAI_API_KEY`
- `OPENAI_BASE_URL`
- `GOOGLE_API_KEY`
- `GROQ_API_KEY`
- `PINECONE_API_KEY`

未接入的服务可以先留空。

## 目录说明

- `app/`：前端页面与展示层
- `src/mastra/`：Mastra 主配置与 Agents
- `src/mastra-local/`：轻量本地入口
- `lib/`：通用逻辑与 hooks
- `ui/`：界面组件
- `RUN_MULTI_AGENT_STUDIO.md`：本地运行补充说明

## 仓库信息

- 仓库地址：`https://github.com/heizguang/Multi-Agent-Studio`
- 站点占位：`https://heizguang.github.io/Multi-Agent-Studio`

## 推送前说明

以下目录是本地辅助目录，不需要上传：

- `.agent`
- `.agents`
- `.github`
- `.kilocode`
- `.mastra`
- `.next`
- `.sisyphus`
- `.storybook`
- `.trunk`
- `.windsurf`

这些目录已经在 `.gitignore` 中配置；如果它们之前被提交过，需要执行一次取消跟踪后再提交。
