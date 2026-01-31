# 架构概览

> 本文档介绍 StudyWithMiku 项目的整体架构设计、目录结构和核心设计模式。

---

## 目录结构

```
StudyWithMiku/
├── src/                        # 前端源码
│   ├── components/             # Vue 组件
│   │   ├── settings/           # 设置相关组件
│   │   │   └── tabs/           # 设置面板选项卡
│   │   │       └── stats/      # 统计相关组件
│   │   ├── Toast.vue           # 通知组件
│   │   ├── StatusPill.vue      # 状态胶囊
│   │   └── ...
│   │
│   ├── composables/            # Vue Composables（组合式函数）
│   │   ├── focus/              # 番茄钟子模块
│   │   │   ├── constants.js    # 常量定义
│   │   │   ├── useTimer.js     # 计时器实现
│   │   │   ├── useSession.js   # 状态机管理
│   │   │   ├── useRecords.js   # 记录管理
│   │   │   └── useStats.js     # 统计计算
│   │   │
│   │   ├── useFocus.js         # 番茄钟统一入口（外观模式）
│   │   ├── usePlayer.js        # 播放器状态管理
│   │   ├── useMusic.js         # 音乐源管理
│   │   ├── usePlaylistManager.js # 歌单管理
│   │   ├── useToast.js         # 通知系统
│   │   └── ...
│   │
│   ├── player/                 # 播放器抽象层
│   │   ├── PlayerAdapter.js    # 抽象基类
│   │   ├── adapters/           # 具体适配器
│   │   │   ├── APlayerAdapter.js
│   │   │   └── SpotifyAdapter.js
│   │   ├── mediaSessionBridge.js # Media Session 桥接
│   │   └── constants.js        # 播放器常量
│   │
│   ├── services/               # 服务层
│   │   ├── meting.js           # Meting API 集成
│   │   ├── spotify.js          # Spotify API
│   │   ├── localAudioStorage.js # 本地音频存储
│   │   ├── playlistImportExport.js # 导入导出
│   │   ├── onlineServer.js     # 在线计数服务
│   │   └── runtimeConfig.js    # 运行时配置
│   │
│   ├── config/                 # 配置
│   │   └── constants.js        # 全局常量
│   │
│   ├── dev/                    # 开发者控制台
│   │   ├── index.js            # swm_dev 入口
│   │   └── help/               # 帮助系统
│   │       ├── index.js
│   │       ├── introspection.js
│   │       └── formatter.js
│   │
│   ├── utils/                  # 工具函数
│   │   ├── storage.js          # localStorage 封装
│   │   ├── cache.js            # 缓存工具
│   │   └── exportUtils.js      # 导出工具
│   │
│   ├── types/                  # 类型定义（JSDoc）
│   │   ├── playlist.js
│   │   └── music.js
│   │
│   ├── styles/                 # 全局样式
│   └── main.js                 # 应用入口
│
├── workers/                    # Cloudflare Workers 后端
│   ├── index.js                # Worker 入口
│   ├── online-counter.js       # Durable Object
│   ├── middleware/             # 中间件
│   └── services/               # 后端服务
│
├── tests/                      # 测试
│   ├── unit/                   # 单元测试
│   ├── integration/            # 集成测试
│   ├── e2e/                    # E2E 测试
│   └── setup/                  # 测试配置
│
├── public/                     # 静态资源
└── scripts/                    # 构建脚本
```

---

## 整体架构图

### 前端架构

```mermaid
flowchart TB
    subgraph VueComponents["Vue Components"]
        Settings["Settings"]
        StatusPill["StatusPill"]
        Toast["Toast"]
        Player["Player"]
        Others["..."]
    end

    subgraph ComposablesLayer["Composables Layer"]
        useFocus["useFocus (Facade)"]
        usePlayer["usePlayer (State Mgmt)"]
        useMusic["useMusic (Cache Layer)"]

        subgraph FocusSub["Focus 子模块"]
            useSession["useSession"]
            useTimer["useTimer"]
            useRecords["useRecords"]
            useStats["useStats"]
        end

        PlayerAdapter["PlayerAdapter (Adapter)"]
        MetingService["Meting Service"]
    end

    subgraph ServicesLayer["Services Layer"]
        localStorage["localStorage (Settings)"]
        IndexedDB["IndexedDB (Handles)"]
        OPFS["OPFS (Audio)"]
        CacheAPI["Cache API (SW Cache)"]
    end

    VueComponents --> ComposablesLayer
    useFocus --> FocusSub
    usePlayer --> PlayerAdapter
    useMusic --> MetingService
    ComposablesLayer --> ServicesLayer
```

### 前后端数据流

```mermaid
flowchart LR
    subgraph Browser["Browser"]
        VueApp["Vue App"]
        SwmDev["swm_dev"]
    end

    subgraph CFWorkers["Cloudflare Workers"]
        HonoRouter["Hono.js Router"]
        DurableObjects["Durable Objects (Online Counter)"]
        HonoRouter --> DurableObjects
    end

    subgraph ThirdParty["Third Party API"]
        MetingAPI["网易云/QQ音乐"]
    end

    Browser <-->|"WebSocket"| CFWorkers
    Browser <-->|"REST API"| CFWorkers
    Browser -->|"Meting API"| ThirdParty
```

---

## 核心设计模式

### 1. 适配器模式（Adapter Pattern）

**应用场景**：播放器系统

**问题**：不同的音乐播放器（APlayer、Spotify Embed）有完全不同的 API 接口，如何让上层代码使用统一的方式控制它们？

**解决方案**：定义统一的 `PlayerAdapter` 抽象基类，所有具体播放器实现同一套接口。

```javascript
// src/player/PlayerAdapter.js
export class PlayerAdapter {
  // 统一接口定义
  async play() { throw new Error('子类必须实现') }
  async pause() { throw new Error('子类必须实现') }
  async seek(time) { throw new Error('子类必须实现') }
  async loadPlaylist(tracks) { throw new Error('子类必须实现') }

  // 内置事件系统
  on(event, callback) { /* ... */ }
  emit(event, data) { /* ... */ }

  // 能力查询
  supportsSeek() { return true }
  hasBuiltInUI() { return false }
}

// src/player/adapters/APlayerAdapter.js
export class APlayerAdapter extends PlayerAdapter {
  async play() {
    this.aplayer.play()
  }
  // ... 其他方法实现
}

// src/player/adapters/SpotifyAdapter.js
export class SpotifyAdapter extends PlayerAdapter {
  async play() {
    this.embedController.play()
  }
  // ... 其他方法实现
}
```

**优势**：
- 上层代码无需关心底层播放器的差异
- 新增播放器只需实现 `PlayerAdapter` 接口
- 便于测试和 mock

---

### 2. 外观模式（Facade Pattern）

**应用场景**：番茄钟系统

**问题**：番茄钟系统由多个子模块组成（计时器、状态机、记录、统计），直接暴露所有模块会增加使用复杂度。

**解决方案**：`useFocus.js` 作为外观，整合所有子模块，提供统一的简洁 API。

```javascript
// src/composables/useFocus.js
export const useFocus = () => {
  // 内部整合多个子模块
  const session = useSession()   // 状态机管理
  const records = useRecords()   // 记录管理
  const stats = useStats()       // 统计计算

  // 对外暴露统一 API
  return {
    // 状态
    state: session.state,
    mode: session.mode,
    elapsed: session.elapsed,
    remaining: session.remaining,

    // 操作
    start: session.start,
    pause: session.pause,
    resume: session.resume,

    // 统计
    todayStats: stats.todayStats,
    weekStats: stats.weekStats,

    // 记录
    records: records.records,
    queryRecords: records.queryRecords,

    // 导入导出
    exportData,
    importData
  }
}
```

**优势**：
- 使用者只需调用 `useFocus()` 即可获取所有功能
- 隐藏内部实现复杂性
- 便于后续重构内部模块

---

### 3. 状态机模式（State Machine Pattern）

**应用场景**：番茄钟会话管理

**问题**：番茄钟有多种状态（空闲、运行、暂停）和模式（专注、短休息、长休息），状态转换规则复杂。

**解决方案**：使用状态机管理状态转换，确保状态变更的合法性。

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> RUNNING : start()
    RUNNING --> PAUSED : pause()
    RUNNING --> IDLE : cancel()
    PAUSED --> RUNNING : resume()
    PAUSED --> IDLE : cancel()
    RUNNING --> IDLE : 完成时自动回到 IDLE 并切换模式
```

```mermaid
flowchart LR
    FOCUS1["FOCUS"] -->|"完成"| SHORT_BREAK
    SHORT_BREAK -->|"完成"| FOCUS2["FOCUS"]
    FOCUS1 -->|"每4次专注后"| LONG_BREAK
    LONG_BREAK -->|"完成"| FOCUS2
```

```javascript
// src/composables/focus/useSession.js

// 状态定义
const FocusState = {
  IDLE: 'idle',
  RUNNING: 'running',
  PAUSED: 'paused'
}

// 状态转换
const start = () => {
  if (state.value !== FocusState.IDLE) {
    return { success: false, error: 'Session already in progress' }
  }
  state.value = FocusState.RUNNING
  timer.start(duration)
  return { success: true }
}

const pause = () => {
  if (state.value !== FocusState.RUNNING) {
    return { success: false, error: 'Session not running' }
  }
  timer.pause()
  state.value = FocusState.PAUSED
  return { success: true }
}
```

**优势**：
- 状态转换规则清晰明确
- 防止非法状态转换
- 便于添加新状态或修改转换规则

---

### 4. 单例模式（Singleton Pattern）

**应用场景**：模块级状态管理

**问题**：多个组件需要共享同一份状态（如番茄钟状态、播放器状态），如何确保状态一致性？

**解决方案**：利用 ES Module 的特性，在模块顶层定义 `ref()`，所有导入该模块的代码共享同一份状态。

```javascript
// src/composables/focus/useSession.js

// 模块级单例状态（在模块顶层定义）
const state = ref(FocusState.IDLE)
const mode = ref(FocusMode.FOCUS)
const settings = ref({ ...DEFAULT_SETTINGS })
const sessionCount = ref(0)

let initialized = false

export const useSession = () => {
  // 首次调用时初始化
  if (!initialized) {
    initializeSettings()
    initialized = true
  }

  // 返回共享状态的引用
  return {
    state: readonly(state),
    mode: readonly(mode),
    settings: readonly(settings),
    // ...
  }
}
```

**为什么不用 Pinia/Vuex？**
- 项目规模适中，模块级单例足够
- 减少依赖，降低复杂度
- Composable 方式更贴近 Vue 3 的设计理念

**优势**：
- 零依赖，无需额外状态管理库
- 代码简洁，易于理解
- 与 Vue 响应式系统无缝集成

---

### 5. 观察者模式（Observer Pattern）

**应用场景**：Media Session 桥接、播放器事件系统

**问题**：播放器状态变化时，需要同步更新 Media Session（系统媒体控制）；系统媒体控制操作时，需要反向控制播放器。

**解决方案**：
1. **播放器事件系统**：`PlayerAdapter` 内置 `on/emit/off` 事件机制
2. **Media Session 桥接**：使用 Vue `watch` 监听响应式状态变化

```javascript
// src/player/PlayerAdapter.js
export class PlayerAdapter {
  constructor() {
    this._listeners = new Map()
  }

  on(event, callback) {
    if (!this._listeners.has(event)) {
      this._listeners.set(event, new Set())
    }
    this._listeners.get(event).add(callback)
    return () => this.off(event, callback)
  }

  emit(event, data) {
    const listeners = this._listeners.get(event)
    if (listeners) {
      listeners.forEach(callback => callback(data))
    }
  }
}

// src/player/mediaSessionBridge.js
export function setupMediaSession(player) {
  const unwatchers = []

  // 播放器状态 → Media Session
  unwatchers.push(
    watch(
      () => player.currentTrack.value,
      (track) => {
        navigator.mediaSession.metadata = new MediaMetadata({
          title: track.name,
          artist: track.artist,
          artwork: [{ src: track.cover }]
        })
      }
    )
  )

  // Media Session 操作 → 播放器
  navigator.mediaSession.setActionHandler('play', () => player.play())
  navigator.mediaSession.setActionHandler('pause', () => player.pause())
  navigator.mediaSession.setActionHandler('nexttrack', () => player.skipNext())

  return () => {
    unwatchers.forEach(unwatch => unwatch())
  }
}
```

**双向绑定流程**：

```mermaid
flowchart LR
    usePlayer["usePlayer (Vue Refs)"]
    MediaSession["Media Session (System API)"]

    usePlayer -->|"watch()"| MediaSession
    MediaSession -->|"setActionHandler()"| usePlayer
```

**优势**：
- 松耦合，播放器不依赖 Media Session
- 基于 Vue 响应式，自动追踪依赖
- 便于清理和资源释放