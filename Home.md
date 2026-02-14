# StudyWithMiku 开发文档

> 本文档面向开发者，重点介绍 StudyWithMiku 项目的**内部实现细节**和**开发者工具**的使用。

## 文档版本

| 项目 | 值 |
|------|-----|
| 基于 commit | `5dc3940` (2026-02-14) |
| 完整 hash | `5dc3940348a2225c605cdb11888d985c524385f2` |
| 提交信息 | chore(release): v1.2.0 |
| 文档生成日期 | 2026-02-14 |

---

## 项目简介

**StudyWithMiku** 是一个「Study with Miku」企划主题的**番茄钟学习陪伴 Web 应用**，让 Miku 陪你一起学习。

### 核心特性

- **番茄钟计时系统** - 基于状态机实现，支持中断恢复、统计分析
- **多音乐源支持** - 网易云音乐、QQ音乐、Spotify 等平台
- **播放器适配器架构** - 可扩展的适配器模式，统一接口
- **本地音频存储** - OPFS + FileHandle 双模式支持
- **用户认证系统** - WebAuthn/FIDO2 无密码登录 + 多平台 OAuth 集成
- **云端数据同步** - 基于 CBOR 编码的多设备数据同步，支持冲突解决
- **账号管理** - 多认证方式管理、跨账号合并、多源头像系统
- **开发者控制台 (swm_dev)** - 强大的调试和测试工具
- **在线计数服务** - 基于 Durable Objects 的实时在线人数

---

## 技术栈

### 前端

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 3.3.4 | 响应式 UI 框架 |
| Vite | 7.3.0 | 构建工具 |
| SCSS | - | 样式预处理 |
| VueUse | 10.1.2 | Vue 组合式工具库 |
| APlayer | 1.10.1 | 音乐播放器 |
| Chart.js | 4.5.1 | 统计图表 |
| @simplewebauthn/browser | - | WebAuthn 浏览器端 API |
| cbor-x | 1.6.0 | CBOR 二进制编解码 |

### 后端

| 技术 | 版本 | 用途 |
|------|------|------|
| Cloudflare Workers | - | Serverless 运行时 |
| Hono.js | 4.11.0 | Web 框架 |
| D1 (SQLite) | - | 关系型数据库 |
| Drizzle ORM | 0.45.1 | 数据库 ORM |
| @simplewebauthn/server | 13.2.2 | WebAuthn 服务端验证 |
| Durable Objects x3 | - | 有状态服务（在线计数、认证挑战、速率限制） |

### 开发工具

| 工具 | 用途 |
|------|------|
| Vitest | 单元测试 |
| Playwright | E2E 测试 |
| ESLint + Prettier | 代码规范 |
| Husky | Git Hooks |
| Wrangler | Workers 部署工具 |
| Drizzle Kit | 数据库迁移工具 |

---

## 快速开始

### 环境要求

- Bun

### 安装依赖

```bash
bun install
```

### 开发模式

```bash
# 前端开发
bun run dev

# 后端 Worker 本地开发
bun run dev:worker
```

### 构建

```bash
bun run build
```

### 部署

```bash
# 部署 Worker 到 Cloudflare
bun run deploy:worker
```

### 数据库管理

```bash
# 生成数据库迁移
bun run db:generate

# 推送迁移到 D1
bun run db:push
```

### 运行测试

```bash
# 单元测试
bun run test

# API 测试
bun run test:api

# E2E 测试
bun run test:e2e

# 全部测试
bun run test:all
```

### 使用开发者控制台

在浏览器 DevTools 或 Eruda 中访问全局对象 `swm_dev`：

```javascript
// 查看帮助(会列出模块)
swm_dev.help()

// 查看特定模块的 API
swm_dev.help('player')
```

---

## 文档导航

### 架构与设计

| 页面 | 说明 |
|------|------|
| [[Architecture]] | 整体架构概览、目录结构、核心设计模式 |
| [[Backend-Architecture]] | 后端架构：Workers、Hono.js、中间件、Durable Objects、D1 数据库 |
| [[Data-Flow-And-State]] | 数据流架构、状态管理策略、持久化机制 |

### 核心系统

| 页面 | 说明 |
|------|------|
| [[Focus-System]] | 番茄钟计时系统：状态机、计时器、记录管理、统计 |
| [[Authentication-System]] | 认证系统：WebAuthn、OAuth、Token 管理、账号合并 |
| [[Cloud-Sync]] | 云同步系统：数据同步、CBOR 编码、冲突解决、离线队列 |

### 播放器与音乐

| 页面 | 说明 |
|------|------|
| [[Player-System]] | 播放器适配器架构：APlayer、Spotify、Media Session |
| [[Music-And-Playlist]] | 音乐源管理、歌单系统、本地音频存储 |

### 开发者工具

| 页面 | 说明 |
|------|------|
| [[Developer-Console]] | swm_dev 开发者控制台：帮助系统、模块 API 参考 |
