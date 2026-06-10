# BuddyX

> Buddy × Experts — 通用 2C 多智能体平台架构

一个面向 C 端用户的多智能体服务平台。每个用户拥有专属 Buddy Agent，平台支持多个业务领域的专家 Agent（全部 AI），由程序统一编排调度。

## 架构概览

- **User Agent (Buddy)** — 用户专属，交互时留存，理解需求、维护画像
- **Expert Agents** — 按业务领域组织，后台可动态配置，全部 AI
- **System Agent** — 内部调度：审核路由、Session 管理
- **程序编排层** — Agent 禁止互调，所有调用由程序代码统一编排
- **NSQ 消息队列** — Go 原生，所有通信统一通道

详见 [ARCHITECTURE.md](docs/ARCHITECTURE.md)

## 项目结构

```
BuddyX/
├── docs/                    # 设计文档
│   ├── ARCHITECTURE.md      # 架构设计
│   └── diagrams/            # 架构图 (SVG + PNG)
├── .agent/                  # Agent 技能和规格
│   ├── skills/              # 可复用 Skill 定义
│   └── specs/               # 项目规格文档
├── .workbuddy/              # 工作记忆
│   └── memory/              # 项目级记忆存储
└── .github/                 # GitHub 配置
    └── workflows/           # CI/CD
```

## 技术栈

| 维度 | 选择 |
|------|------|
| 后端语言 | Go |
| HTTP 框架 | Gin |
| 数据库 | MongoDB |
| 消息队列 | NSQ (Go 原生) |
| 前端框架 | React/Vue + TypeScript |
| 部署 | Docker Compose |
