# StudyWithMiku 开发文档

> 本文档面向开发者，重点介绍 StudyWithMiku 项目的**内部实现细节**和**开发者工具**的使用。

## 文档版本

| 项目 | 值 |
|------|-----|
| 基于 commit | `b6915a2` (2026-01-31) |
| 完整 hash | `b6915a2fc47fa0f2798654fa7bf8c2ba6eec1c39` |
| 提交信息 | test(player): 添加播放器单元测试 |
| 文档生成日期 | 2026-01-31 |

---

## 项目简介

**StudyWithMiku** 是一个「Study with Miku」企划主题的**番茄钟学习陪伴 Web 应用**，让 Miku 陪你一起学习。

### 核心特性

- **番茄钟计时系统** - 基于状态机实现，支持中断恢复、统计分析
- **多音乐源支持** - 网易云音乐、QQ音乐、Spotify 等平台
- **播放器适配器架构** - 可扩展的适配器模式，统一接口
- **本地音频存储** - OPFS + FileHandle 双模式支持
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

### 后端

| 技术 | 用途 |
|------|------|
| Cloudflare Workers | Serverless 运行时 |
| Hono.js | Web 框架 |
| Durable Objects | 有状态服务（在线计数） |

### 开发工具

| 工具 | 用途 |
|------|------|
| Vitest | 单元测试 |
| Playwright | E2E 测试 |
| ESLint + Prettier | 代码规范 |
| Husky | Git Hooks |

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
bun run dev
```

### 构建

```bash
bun run build
```

### 运行测试

```bash
# 单元测试
bun run test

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
swm_dev.help.('player')
```