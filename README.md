# GraftGuard

肾移植术后康复监测Web应用

## 项目简介

GraftGuard是一个专注于肾移植术后患者康复监测的Web应用，提供：

- 移植物功能监测（血肌酐、尿素氮、eGFR趋势追踪）
- 排斥反应早期预警
- 免疫抑制剂管理与服药提醒
- 感染风险监控
- 并发症管理（高血压）监测
- 复诊与随访管理

## 技术栈

### 前端
- React 18 + TypeScript
- Tailwind CSS
- Recharts（数据可视化）
- React Query（数据获取）
- Socket.io-client（实时推送）
- PWA（离线支持）

### 后端
- Node.js + Express / Python + FastAPI
- PostgreSQL（主数据库）
- Redis（缓存 + 会话）
- Socket.io（WebSocket服务）

## 快速开始

### 环境要求

- Node.js 18+
- PostgreSQL 14+
- Redis 6+

### 安装

```bash
# 安装依赖
npm install

# 复制环境变量配置
cp .env.example .env

# 启动开发服务器
npm run dev
```

## 团队协作

本项目使用 [GitHub Flow](docs/git-collaboration.md) 分支策略：

- `main` - 生产环境代码
- `dev` - 开发主分支
- `feature/xxx` - 功能开发分支
- `bugfix/xxx` - Bug修复分支

详细协作指南请参考 [团队协作文档](docs/git-collaboration.md)

## 贡献指南

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 架构设计

详细的SubAgent架构设计请参考 [架构文档](docs/subagent-architecture.md)

## 许可证

MIT License
