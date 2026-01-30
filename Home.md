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

### 代码规模

- **8348** 行代码
- **46** 个 JavaScript 文件
- **PWA** 支持，可离线使用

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

- Node.js 18+ 或 Bun
- pnpm / npm / yarn / bun

### 安装依赖

```bash
bun install
# 或
pnpm install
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
// 查看帮助
swm_dev.help()

// 查看所有可用模块
swm_dev.help.modules()

// 查看特定模块的 API
swm_dev.help.module('player')
```

---

## 文档导航

### 核心文档

| 文档 | 说明 |
|------|------|
| [[Architecture]] | 架构概览、目录结构、设计模式 |
| [[Developer-Console]] | **swm_dev 开发者控制台** - 9个模块的详细 API |
| [[Focus-System]] | 番茄钟系统 - 状态机、计时器、统计算法 |
| [[Player-System]] | 播放器系统 - 适配器模式、Media Session |
| [[Music-And-Playlist]] | 音乐和歌单 - 缓存策略、本地存储 |
| [[Data-Flow-And-State]] | 数据流与状态管理 |

### 设计模式速览

本项目使用的主要设计模式：

| 模式 | 应用场景 | 详细说明 |
|------|----------|----------|
| 适配器模式 | 播放器系统 | [[Player-System#适配器模式架构]] |
| 外观模式 | 番茄钟系统 | [[Focus-System#架构概述]] |
| 状态机 | 番茄钟状态 | [[Focus-System#状态机管理]] |
| 单例模式 | 模块级状态 | [[Data-Flow-And-State#模块级单例模式]] |
| 观察者模式 | Media Session | [[Player-System#media-session-桥接]] |

---

## 相关链接

- [GitHub 仓库](https://github.com/gxxk-dev/StudyWithMiku)
- [上游仓库](https://github.com/shshouse/StudyWithMiku)
- [在线体验](https://swm.frez79.io)
- [Cloudflare 一键部署](https://deploy.workers.cloudflare.com/?url=https://github.com/gxxk-dev/StudyWithMiku.git)
