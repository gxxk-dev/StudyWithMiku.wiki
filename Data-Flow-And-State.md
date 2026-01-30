# 数据流与状态管理

> 本文档详细介绍 StudyWithMiku 项目的数据流架构、状态管理策略和持久化机制。

---

## 目录

- [整体数据流](#整体数据流)
- [状态分层架构](#状态分层架构)
- [模块级单例模式](#模块级单例模式)
- [持久化策略](#持久化策略)
- [常量配置系统](#常量配置系统)
- [工具函数](#工具函数)
- [最佳实践](#最佳实践)

---

## 整体数据流

### 数据流向图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              用户交互层                                       │
│   点击按钮、输入设置、拖拽进度条、媒体控制键...                                   │
└───────────────────────────────────┬─────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Vue 组件层                                       │
│                                                                              │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│   │  Settings    │  │  StatusPill  │  │  PlayerUI    │  │  FocusTimer  │   │
│   │  Panels      │  │  Display     │  │  Controls    │  │  Display     │   │
│   └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘   │
│          │ v-model          │ :prop           │ @events         │           │
│          │ @update          │ computed        │                 │           │
└──────────┼──────────────────┼─────────────────┼─────────────────┼───────────┘
           │                  │                 │                 │
           ▼                  ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Composables 层                                     │
│                                                                              │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐            │
│   │   useFocus      │  │   usePlayer     │  │   useMusic      │            │
│   │   (Facade)      │  │   (Adapter)     │  │   (Cache)       │            │
│   └────────┬────────┘  └────────┬────────┘  └────────┬────────┘            │
│            │                    │                    │                      │
│   ┌────────┴────────┐          │                    │                      │
│   │  useSession     │          │                    │                      │
│   │  useTimer       │          │                    │                      │
│   │  useRecords     │          │                    │                      │
│   │  useStats       │          │                    │                      │
│   └─────────────────┘          │                    │                      │
│                                │                    │                      │
│   ┌─────────────────┐  ┌──────┴────────┐  ┌───────┴───────┐               │
│   │usePlaylistMgr   │  │PlayerAdapter  │  │   Meting      │               │
│   │(CRUD)           │  │(Abstract)     │  │   Service     │               │
│   └────────┬────────┘  └───────────────┘  └───────────────┘               │
└────────────┼────────────────────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            Services 层                                       │
│                                                                              │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐            │
│   │localAudioStorage│  │playlistImport   │  │  onlineServer   │            │
│   │(OPFS/FileHandle)│  │Export           │  │  (WebSocket)    │            │
│   └────────┬────────┘  └────────┬────────┘  └────────┬────────┘            │
└────────────┼────────────────────┼────────────────────┼──────────────────────┘
             │                    │                    │
             ▼                    ▼                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            存储层                                            │
│                                                                              │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐       │
│   │localStorage │  │  IndexedDB  │  │    OPFS     │  │  Cache API  │       │
│   │ (Settings)  │  │ (Handles)   │  │  (Audio)    │  │ (SW Cache)  │       │
│   └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           外部 API 层                                        │
│                                                                              │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐            │
│   │   Meting API    │  │  Spotify Embed  │  │  CF Workers     │            │
│   │ (网易云/QQ音乐)  │  │   Controller    │  │ (在线计数)       │            │
│   └─────────────────┘  └─────────────────┘  └─────────────────┘            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 数据流类型

#### 1. 单向数据流（Props → Events）

Vue 组件遵循单向数据流原则：

```javascript
// 父组件
<SettingsTab
  :settings="focusSettings"      // Props 向下传递
  @update:settings="saveSettings" // Events 向上传递
/>

// 子组件
const props = defineProps(['settings'])
const emit = defineEmits(['update:settings'])

const handleChange = (key, value) => {
  emit('update:settings', { ...props.settings, [key]: value })
}
```

#### 2. 响应式数据流（Composables）

Composables 暴露响应式引用，组件自动响应变化：

```javascript
// composable
const state = ref('idle')
const elapsed = ref(0)

export const useFocus = () => ({
  state: readonly(state),
  elapsed: readonly(elapsed)
})

// 组件
const { state, elapsed } = useFocus()
// state/elapsed 变化时，模板自动更新
```

#### 3. 事件驱动数据流（Player Events）

播放器使用观察者模式进行事件通信：

```javascript
// 播放器适配器
this.emit('play', { track: this.currentTrack })
this.emit('timeupdate', { currentTime: this.audio.currentTime })

// 上层监听
player.on('play', (data) => {
  isPlaying.value = true
  currentTrack.value = data.track
})
```

---

## 状态分层架构

项目采用三层状态架构，每层有明确的职责：

```
┌─────────────────────────────────────────────────────────────────┐
│                    UI 状态（组件级）                             │
│    - 模态框开关                                                  │
│    - 表单输入值                                                  │
│    - 动画状态                                                    │
│    生命周期：组件挂载 ↔ 组件卸载                                  │
├─────────────────────────────────────────────────────────────────┤
│                  应用状态（模块级单例）                           │
│    - 番茄钟状态 (state, mode, elapsed)                          │
│    - 播放器状态 (isPlaying, currentTrack)                       │
│    - 通知队列                                                    │
│    生命周期：页面加载 ↔ 页面关闭                                  │
├─────────────────────────────────────────────────────────────────┤
│                  持久化状态（Storage）                           │
│    - 用户设置                                                    │
│    - 番茄钟记录                                                  │
│    - 歌单数据                                                    │
│    - 本地音频文件                                                │
│    生命周期：永久（跨会话）                                       │
└─────────────────────────────────────────────────────────────────┘
```

### UI 状态（组件级）

使用 `ref()` 或 `reactive()` 在组件内部定义，不共享：

```javascript
// SettingsPanel.vue
const isOpen = ref(false)        // 面板开关
const activeTab = ref('general') // 当前选项卡
const formData = reactive({})    // 表单临时数据
```

**特点**：
- 组件销毁后自动清理
- 不影响其他组件
- 无需持久化

### 应用状态（模块级单例）

使用模块顶层 `ref()` 实现跨组件共享：

```javascript
// useSession.js 模块顶层
const state = ref(FocusState.IDLE)
const mode = ref(FocusMode.FOCUS)

export const useSession = () => {
  return {
    state: readonly(state),
    mode: readonly(mode)
  }
}
```

**特点**：
- 所有导入该模块的代码共享同一份状态
- 页面刷新后重置
- 需要手动同步到持久化层

### 持久化状态（Storage）

根据数据特性选择合适的存储方案：

| 存储类型 | 适用场景 | 大小限制 | 访问方式 |
|---------|---------|---------|---------|
| localStorage | 设置、小型配置 | ~5MB | 同步 |
| IndexedDB | FileHandle 引用 | 无明确限制 | 异步 |
| OPFS | 大文件（音频） | 设备存储空间 | 异步 |
| Cache API | 网络资源缓存 | 配额管理 | 异步 |

---

## 模块级单例模式

### 实现原理

利用 ES Module 的特性：模块只会被执行一次，顶层变量在所有导入者之间共享。

```javascript
// src/composables/focus/useSession.js

import { ref, readonly, computed } from 'vue'

// ===== 模块顶层定义（单例状态）=====
const state = ref('idle')
const mode = ref('focus')
const elapsed = ref(0)
const settings = ref({
  focusDuration: 25 * 60,
  shortBreak: 5 * 60,
  longBreak: 15 * 60
})

let initialized = false

// ===== Composable 函数 =====
export const useSession = () => {
  // 首次调用时初始化
  if (!initialized) {
    loadSettingsFromStorage()
    initialized = true
  }

  // 返回共享状态的只读引用
  return {
    state: readonly(state),
    mode: readonly(mode),
    elapsed: readonly(elapsed),
    settings: readonly(settings),

    // 修改状态的方法
    start,
    pause,
    resume,
    updateSettings
  }
}
```

### 单例验证

```javascript
// ComponentA.vue
const { state } = useSession()
console.log(state.value) // 'idle'

// ComponentB.vue
const { state, start } = useSession()
start() // 修改状态

// 回到 ComponentA
console.log(state.value) // 'running' - 状态已同步
```

### readonly 保护

使用 `readonly()` 防止外部直接修改状态：

```javascript
// 正确：通过方法修改
const { start } = useSession()
start() // ✅

// 错误：直接赋值会警告
const { state } = useSession()
state.value = 'running' // ⚠️ Vue 会发出警告
```

### 初始化模式

```javascript
let initialized = false

export const useXxx = () => {
  if (!initialized) {
    // 从 localStorage 加载
    // 设置事件监听
    // 启动定时器等
    initialized = true
  }

  return { /* ... */ }
}
```

### 与 Pinia 的对比

| 特性 | 模块级单例 | Pinia |
|-----|-----------|-------|
| 依赖 | 无 | 需安装 pinia |
| 学习成本 | 低 | 中 |
| DevTools | 无 | 有 |
| 时间旅行调试 | 无 | 有 |
| SSR 支持 | 需手动处理 | 内置 |
| 适用规模 | 小到中型 | 任意规模 |

**本项目选择模块级单例的原因**：
1. 项目规模适中，状态管理需求简单
2. 减少依赖，降低复杂度
3. Composable 方式更贴近 Vue 3 的设计理念

---

## 持久化策略

### localStorage 键名规范

所有 localStorage 键名使用 `swm_` 前缀，定义在 `src/config/constants.js`：

```javascript
export const STORAGE_KEYS = {
  // 用户设置
  USER_SETTINGS: 'swm_settings',

  // 服务器配置
  COUNT_SERVER: 'swm_count_server',

  // 音乐平台
  MUSIC_PLATFORM: 'swm_music_platform',
  MUSIC_ID: 'swm_music_id',
  PLAYLIST_ID: 'swm_playlist_id',

  // Spotify
  SPOTIFY_PLAYLIST_ID: 'swm_spotify_playlist_id',

  // 缓存前缀
  PLAYLIST_CACHE_PREFIX: 'swm_playlist_cache',
  PREFETCH_TIMESTAMP_PREFIX: 'swm_playlist_prefetch',

  // 歌单管理
  PLAYLISTS: 'swm_playlists',
  CURRENT_PLAYLIST: 'swm_current_playlist',
  DEFAULT_PLAYLIST: 'swm_default_playlist',

  // Focus 番茄钟
  FOCUS_RECORDS: 'swm_focus_records',
  FOCUS_SETTINGS: 'swm_focus_settings',
  FOCUS_CURRENT: 'swm_focus_current'
}
```

### 使用规范

```javascript
import { STORAGE_KEYS } from '@/config/constants'
import { safeLocalStorageGetJSON, safeLocalStorageSetJSON } from '@/utils/storage'

// ✅ 正确：使用常量和安全函数
const records = safeLocalStorageGetJSON(STORAGE_KEYS.FOCUS_RECORDS, [])
safeLocalStorageSetJSON(STORAGE_KEYS.FOCUS_RECORDS, records)

// ❌ 错误：硬编码键名
const records = JSON.parse(localStorage.getItem('swm_focus_records'))
```

### IndexedDB 使用场景

仅用于存储 FileHandle（文件引用模式）：

```javascript
export const PLAYLIST_CONFIG = {
  IDB_DATABASE: 'swm-local-audio',
  IDB_VERSION: 1,
  IDB_STORE_HANDLES: 'file-handles'
}
```

**存储结构**：

```javascript
// IndexedDB: swm-local-audio / file-handles
{
  id: 'local-audio-abc123',  // 主键
  handle: FileSystemFileHandle,
  fileName: 'song.mp3',
  savedAt: 1706659200000
}
```

### OPFS（Origin Private File System）

用于存储完整的音频文件（托管模式）：

```javascript
export const PLAYLIST_CONFIG = {
  OPFS_AUDIO_DIR: 'audio'  // 目录名
}

// 文件路径结构
// OPFS:/audio/local-audio-abc123
```

### Cache API 缓存名

```javascript
export const CACHE_NAMES = {
  VIDEO: 'video-cache',           // 视频资源
  R2_VIDEO: 'r2-video-cache',     // R2 视频
  IMAGE_FONT: 'image-font-cache', // 图片和字体
  AUDIO: 'audio-cache',           // 音频文件
  API: 'api-cache',               // API 响应
  STREAMING_MUSIC: 'streaming-music-cache', // 流媒体
  PLAYLIST_API: 'playlist-api-cache',       // 歌单 API
  PLAYLIST: 'meting-playlist-cache'         // Meting 歌单
}
```

### 持久化同步模式

#### 写入策略

```javascript
// 1. 即时写入（设置变更）
const updateSettings = (newSettings) => {
  settings.value = { ...settings.value, ...newSettings }
  safeLocalStorageSetJSON(STORAGE_KEYS.FOCUS_SETTINGS, settings.value)
}

// 2. 批量写入（记录添加）
const saveRecord = (record) => {
  records.value.push(record)
  // 合并写入
  safeLocalStorageSetJSON(STORAGE_KEYS.FOCUS_RECORDS, records.value)
}

// 3. 快照写入（中断恢复）
const saveSnapshot = () => {
  const snapshot = {
    state: state.value,
    mode: mode.value,
    startedAt: startedAt.value,
    elapsed: elapsed.value
  }
  safeLocalStorageSetJSON(STORAGE_KEYS.FOCUS_CURRENT, snapshot)
}
```

#### 读取策略

```javascript
// 应用启动时从 localStorage 恢复
const initializeFromStorage = () => {
  // 恢复设置
  const savedSettings = safeLocalStorageGetJSON(
    STORAGE_KEYS.FOCUS_SETTINGS,
    DEFAULT_SETTINGS
  )
  settings.value = { ...DEFAULT_SETTINGS, ...savedSettings }

  // 恢复记录
  records.value = safeLocalStorageGetJSON(STORAGE_KEYS.FOCUS_RECORDS, [])

  // 检查中断恢复
  const snapshot = safeLocalStorageGetJSON(STORAGE_KEYS.FOCUS_CURRENT, null)
  if (snapshot && snapshot.state === 'running') {
    // 触发恢复流程
    recoverFromSnapshot(snapshot)
  }
}
```

---

## 常量配置系统

### 文件位置

`src/config/constants.js` 集中管理所有配置常量。

### 常量分类

#### 1. 缓存配置

```javascript
export const CACHE_CONFIG = {
  PLAYLIST_DURATION: 1000 * 60 * 60 * 12, // 12小时
  PREFETCH_DURATION: 1000 * 60 * 60 * 12, // 12小时
  PREFETCH_TIMEOUT: 60000,                 // 60秒
  MAX_PREFETCH_SONGS: 12
}
```

#### 2. API 配置

```javascript
export const API_CONFIG = {
  METING_API: 'https://api.injahow.cn/meting/',
  FETCH_TIMEOUT: 10000, // 10秒
  DEFAULT_PLAYLIST_ID: '17543418420',
  DEFAULT_SPOTIFY_PLAYLIST_ID: '37i9dQZF1DXcBWIGoYBM5M'
}
```

#### 3. WebSocket 配置

```javascript
export const WS_CONFIG = {
  PING_INTERVAL: 30000,    // 30秒
  CONNECTION_TIMEOUT: 5000 // 5秒
}

export const RECONNECT_CONFIG = {
  MAX_ATTEMPTS: 10,
  BASE_DELAY: 1000,
  MAX_DELAY: 30000
}
```

#### 4. 歌单系统配置

```javascript
export const PLAYLIST_CONFIG = {
  EXPORT_VERSION: 1,
  OPFS_AUDIO_DIR: 'audio',
  IDB_DATABASE: 'swm-local-audio',
  IDB_VERSION: 1,
  IDB_STORE_HANDLES: 'file-handles',
  MAX_LOCAL_FILE_SIZE: 50 * 1024 * 1024, // 50MB
  MAX_PLAYLISTS: 50,
  MAX_SONGS_PER_COLLECTION: 500
}
```

#### 5. UI 配置

```javascript
export const UI_CONFIG = {
  TOAST_DEFAULT_DURATION: 3000,
  TOAST_ERROR_DURATION: 5000,
  TOAST_ANIMATION_DURATION: 300,
  TOAST_MAX_COUNT: 5,
  INACTIVITY_HIDE_DELAY: 3000,
  APLAYER_LOAD_DELAY: 500,
  PLAYLIST_APPLY_DELAY: 1000,
  TIME_DISPLAY_UPDATE_INTERVAL: 1000,
  MEDIA_SEEK_OFFSET: 10,
  AUDIO_DURATION_TIMEOUT: 10000,
  CACHE_STATS_THROTTLE: 1000,
  MEDIA_POSITION_UPDATE_INTERVAL: 1000
}
```

#### 6. 音频配置

```javascript
export const AUDIO_CONFIG = {
  DEFAULT_VOLUME: 0.7,
  VOLUME_FADE_STEPS: 20,
  VOLUME_DUCK_RATIO: 0.2,
  VOLUME_FADE_DURATION: 300,
  DEFAULT_FADE_DURATION: 500,
  NOTIFICATION_DURATION: 3000
}
```

#### 7. 播放器配置

```javascript
export const PLAYER_CONFIG = {
  ADAPTER_TYPES: ['aplayer', 'spotify'],
  APLAYER_DEFAULTS: {
    fixed: true,
    autoplay: false,
    lrcType: 0,
    theme: '#2980b9',
    loop: 'all',
    order: 'list',
    preload: 'auto',
    mutex: true,
    listFolded: false,
    listMaxHeight: '200px',
    width: '300px'
  }
}
```

### 命名规范

1. **常量组**：使用 `XXX_CONFIG`、`XXX_KEYS`、`XXX_NAMES` 后缀
2. **常量名**：全大写，下划线分隔
3. **时间值**：使用毫秒，添加注释说明
4. **大小限制**：使用字节，乘法表达式提高可读性

```javascript
// ✅ 好的命名
export const CACHE_CONFIG = {
  PLAYLIST_DURATION: 1000 * 60 * 60 * 12, // 12小时
  MAX_FILE_SIZE: 50 * 1024 * 1024 // 50MB
}

// ❌ 不好的命名
export const config = {
  duration: 43200000,
  maxSize: 52428800
}
```

---

## 工具函数

### 安全的 localStorage 操作

`src/utils/storage.js` 提供错误处理封装：

```javascript
/**
 * 安全获取 localStorage 值
 * @param {string} key - 存储键名
 * @param {*} defaultValue - 默认值
 * @returns {string|null|*} 存储的值或默认值
 */
export const safeLocalStorageGet = (key, defaultValue = null) => {
  try {
    const value = localStorage.getItem(key)
    return value !== null ? value : defaultValue
  } catch (err) {
    console.warn(`localStorage.getItem 失败 (${key}):`, err)
    return defaultValue
  }
}

/**
 * 安全设置 localStorage 值
 * @param {string} key - 存储键名
 * @param {string} value - 要存储的值
 * @returns {boolean} 是否成功
 */
export const safeLocalStorageSet = (key, value) => {
  try {
    localStorage.setItem(key, value)
    return true
  } catch (err) {
    console.warn(`localStorage.setItem 失败 (${key}):`, err)
    return false
  }
}

/**
 * 安全获取并解析 JSON
 * @template T
 * @param {string} key - 存储键名
 * @param {T} defaultValue - 默认值
 * @returns {T} 解析后的对象或默认值
 */
export const safeLocalStorageGetJSON = (key, defaultValue) => {
  try {
    const value = localStorage.getItem(key)
    if (value === null) {
      return defaultValue
    }
    return JSON.parse(value)
  } catch (err) {
    console.warn(`localStorage.getItem/JSON.parse 失败 (${key}):`, err)
    return defaultValue
  }
}

/**
 * 安全地将值序列化为 JSON 并存储
 * @param {string} key - 存储键名
 * @param {*} value - 要存储的值
 * @returns {boolean} 是否成功
 */
export const safeLocalStorageSetJSON = (key, value) => {
  try {
    localStorage.setItem(key, JSON.stringify(value))
    return true
  } catch (err) {
    console.warn(`JSON.stringify/localStorage.setItem 失败 (${key}):`, err)
    return false
  }
}

/**
 * 安全删除 localStorage 值
 * @param {string} key - 存储键名
 * @returns {boolean} 是否成功
 */
export const safeLocalStorageRemove = (key) => {
  try {
    localStorage.removeItem(key)
    return true
  } catch (err) {
    console.warn(`localStorage.removeItem 失败 (${key}):`, err)
    return false
  }
}
```

### 内存缓存

`src/utils/cache.js` 提供媒体资源的内存缓存：

```javascript
const cache = {
  videos: new Map(),
  audios: new Map()
}

/**
 * 获取/加载视频
 * @param {string} src - 视频 URL
 * @returns {Promise<HTMLVideoElement>}
 */
export const getVideo = (src) => {
  return new Promise((resolve, reject) => {
    // 检查缓存
    if (cache.videos.has(src)) {
      resolve(cache.videos.get(src))
      return
    }

    // 创建并加载
    const video = document.createElement('video')
    video.src = src
    video.preload = 'auto'
    video.onloadeddata = () => {
      cache.videos.set(src, video)
      resolve(video)
    }
    video.onerror = () => {
      reject(new Error(`Failed to load video: ${src}`))
    }
  })
}

/**
 * 批量预加载视频
 * @param {string[]} urls - 视频 URL 数组
 * @returns {Promise<HTMLVideoElement[]>}
 */
export const preloadVideos = (urls) => {
  return Promise.allSettled(urls.map(url => getVideo(url)))
    .then(results => {
      const failed = results.filter(r => r.status === 'rejected')
      if (failed.length > 0) {
        console.warn(`${failed.length}/${urls.length} videos failed to load`)
      }
      return results
        .filter(r => r.status === 'fulfilled')
        .map(r => r.value)
    })
}

/**
 * 清除指定类型的缓存
 * @param {'videos'|'audios'} type
 */
export const clearCache = (type) => {
  if (cache[type]) {
    cache[type].forEach(media => {
      if (media && typeof media.remove === 'function') {
        media.remove()
      }
    })
    cache[type].clear()
  }
}

/**
 * 清除所有缓存
 */
export const clearAllCache = () => {
  Object.keys(cache).forEach(type => clearCache(type))
}

export { cache }
```

---

## 最佳实践

### 1. 状态定义

```javascript
// ✅ 使用模块顶层定义共享状态
const sharedState = ref(initialValue)

export const useXxx = () => {
  return {
    state: readonly(sharedState), // 对外只读
    // 通过方法修改
    updateState: (value) => { sharedState.value = value }
  }
}

// ❌ 不要在 Composable 内部定义共享状态
export const useXxx = () => {
  const state = ref(initialValue) // 每次调用都会创建新实例
  return { state }
}
```

### 2. 持久化同步

```javascript
// ✅ 修改状态后立即同步到 Storage
const updateSettings = (newSettings) => {
  settings.value = { ...settings.value, ...newSettings }
  safeLocalStorageSetJSON(STORAGE_KEYS.SETTINGS, settings.value)
}

// ✅ 使用 watch 自动同步
watch(
  () => settings.value,
  (newSettings) => {
    safeLocalStorageSetJSON(STORAGE_KEYS.SETTINGS, newSettings)
  },
  { deep: true }
)
```

### 3. 常量使用

```javascript
// ✅ 从 constants.js 导入
import { STORAGE_KEYS, CACHE_CONFIG } from '@/config/constants'

const records = safeLocalStorageGetJSON(STORAGE_KEYS.FOCUS_RECORDS, [])

if (Date.now() - cachedAt > CACHE_CONFIG.PLAYLIST_DURATION) {
  // 缓存过期
}

// ❌ 硬编码魔法数字
if (Date.now() - cachedAt > 43200000) { }
```

### 4. 错误处理

```javascript
// ✅ 使用安全函数
const data = safeLocalStorageGetJSON(key, defaultValue)

// ❌ 直接操作可能抛出异常
const data = JSON.parse(localStorage.getItem(key))
```

### 5. 初始化保护

```javascript
let initialized = false

export const useXxx = () => {
  if (!initialized) {
    // 初始化逻辑只执行一次
    loadFromStorage()
    setupEventListeners()
    initialized = true
  }

  return { /* ... */ }
}
```

---

## 相关文档

- [[Architecture]] - 架构概览
- [[Focus-System]] - 番茄钟系统实现
- [[Player-System]] - 播放器系统实现
- [[Music-And-Playlist]] - 音乐和歌单管理
- [[Developer-Console]] - 开发者控制台

