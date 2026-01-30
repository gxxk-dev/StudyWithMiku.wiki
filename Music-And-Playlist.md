# 音乐和歌单管理

> 本文档详细介绍 StudyWithMiku 的音乐源管理、歌单系统和本地音频存储的内部实现。

---

## 系统架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              Vue Components                              │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        │                           │                           │
        ▼                           ▼                           ▼
┌───────────────────┐   ┌───────────────────┐   ┌───────────────────┐
│     useMusic      │   │usePlaylistManager │   │     usePlayer     │
│    (音乐源管理)    │   │   (歌单管理)       │   │   (播放控制)      │
└─────────┬─────────┘   └─────────┬─────────┘   └───────────────────┘
          │                       │
          ▼                       ▼
┌───────────────────┐   ┌───────────────────┐
│   meting.js       │   │localAudioStorage  │
│  (Meting API)     │   │  (本地存储)        │
└───────────────────┘   └───────────────────┘
          │                       │
          ▼                       ├─────────────────────┐
┌───────────────────┐   ┌───────────────────┐   ┌───────────────────┐
│  Third Party API  │   │      OPFS         │   │   IndexedDB       │
│  (网易云/QQ音乐)   │   │ (托管模式存储)    │   │ (FileHandle存储)  │
└───────────────────┘   └───────────────────┘   └───────────────────┘
```

---

## 数据模型

### 歌单类型定义

```javascript
// src/types/playlist.js

/**
 * 歌单模式
 * - playlist: 在线歌单引用，直接使用第三方平台的歌单
 * - collection: 混合集合，可包含在线歌曲和本地音频
 */
type PlaylistMode = 'playlist' | 'collection'

/**
 * 在线歌单引用模式
 */
interface PlaylistModePlaylist {
  id: string           // 歌单唯一标识
  name: string         // 歌单名称
  cover?: string       // 封面图片 URL
  order: number        // 排序序号
  mode: 'playlist'
  source: 'netease' | 'tencent' | 'spotify'  // 音乐源平台
  sourceId: string     // 源平台歌单 ID
}

/**
 * 混合集合模式
 */
interface CollectionModePlaylist {
  id: string
  name: string
  cover?: string
  order: number
  mode: 'collection'
  songs: Song[]        // 歌曲列表
}
```

### 歌曲类型定义

```javascript
/**
 * 在线歌曲
 */
interface OnlineSong {
  id: string           // 歌曲唯一标识
  name: string         // 歌曲名称
  artist: string       // 艺术家
  cover?: string       // 封面图片 URL
  type: 'online'
  source: 'netease' | 'tencent' | 'spotify'
  sourceId: string     // 源平台歌曲 ID
}

/**
 * 本地歌曲 - 托管模式 (OPFS)
 */
interface LocalSongManaged {
  id: string
  name: string
  artist: string
  duration?: number    // 时长（秒）
  type: 'local'
  storage: 'managed'
  fileName: string     // OPFS 中的文件名
}

/**
 * 本地歌曲 - 引用模式 (FileHandle)
 */
interface LocalSongReference {
  id: string
  name: string
  artist: string
  duration?: number
  type: 'local'
  storage: 'reference'
  handleKey: string    // IndexedDB 中 FileHandle 的键名
}
```

### 两种歌单模式对比

| 特性 | playlist 模式 | collection 模式 |
|------|--------------|-----------------|
| 数据来源 | 第三方平台 | 用户自定义 |
| 歌曲存储 | 平台 API 提供 | 存储在歌单对象中 |
| 歌曲类型 | 仅在线歌曲 | 在线 + 本地 |
| 歌曲操作 | 不可修改 | 可增删改 |
| 实时更新 | 支持（刷新加载） | 不支持 |
| 离线使用 | 不支持 | 本地歌曲支持 |

---

## useMusic - 音乐源管理

### 三层缓存策略

```
请求歌单数据
     │
     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 第1层: 模块级内存缓存 (Vue Ref)                                  │
│ songs.value                                                     │
│ - 最快访问速度                                                   │
│ - 页面刷新后丢失                                                 │
└─────────────────────────────────────────────────────────────────┘
     │ 未命中
     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 第2层: localStorage 缓存                                        │
│ swm_playlist_cache:{platform}:{id}                             │
│ - 12小时有效期                                                  │
│ - 跨会话持久化                                                   │
│ - 先返回缓存，后台刷新                                           │
└─────────────────────────────────────────────────────────────────┘
     │ 未命中或过期
     ▼
┌─────────────────────────────────────────────────────────────────┐
│ 第3层: Meting API 网络请求                                      │
│ https://api.injahow.cn/meting/                                 │
│ - 10秒超时                                                      │
│ - 错误时使用过期缓存作为后备                                     │
└─────────────────────────────────────────────────────────────────┘
```

### 核心实现

```javascript
// src/composables/useMusic.js

// 模块级状态（单例）
const songs = ref([])
const loading = ref(false)
const platform = ref('netease')
const playlistId = ref(DEFAULT_PLAYLIST_ID)

/**
 * 加载歌单（带缓存策略）
 */
const loadMetingSongs = async (platform, id, options = {}) => {
  const { forceRefresh = false } = options
  loading.value = true

  // 1. 尝试从缓存加载
  const cachedEntry = getCachedPlaylist(platform, id)
  const hasCachedSongs = Boolean(cachedEntry?.songs?.length)

  if (hasCachedSongs) {
    // 先用缓存数据
    songs.value = cachedEntry.songs
    persistMetingState(platform, id)
    startPrefetch(cachedEntry.songs, platform, id, forceRefresh)

    // 如果缓存未过期且非强制刷新，直接返回
    if (!forceRefresh && !cachedEntry.isExpired) {
      loading.value = false
      return
    }
  }

  // 2. 从网络加载
  try {
    await loadFromNetwork(platform, id, forceRefresh)
  } catch (error) {
    console.error('Load meting songs error:', error.type, error.message)

    // 3. 网络失败时使用缓存作为后备
    if (hasCachedSongs) {
      console.warn('使用缓存作为后备方案')
    }
  } finally {
    loading.value = false
  }
}
```

### Meting API 集成

```javascript
// src/services/meting.js

export const fetchPlaylist = async (server, id, signal) => {
  const url = `${METING_API}?server=${server}&type=playlist&id=${id}`
  const controller = new AbortController()
  const timeoutId = setTimeout(() => controller.abort(), FETCH_TIMEOUT)

  try {
    const response = await fetch(url, { signal: signal || controller.signal })

    if (!response.ok) {
      const error = new Error('网络错误')
      error.type = 'NETWORK_ERROR'
      error.status = response.status
      throw error
    }

    const data = await response.json()

    if (!Array.isArray(data)) {
      const error = new Error('API返回数据格式错误')
      error.type = 'INVALID_DATA'
      throw error
    }

    // 映射并过滤不完整的歌曲数据
    return data
      .map((song) => ({
        name: song.title || song.name,
        artist: song.author || song.artist,
        url: song.url,
        cover: song.pic || song.cover,
        lrc: song.lrc
      }))
      .filter((song) => song.name && song.artist && song.url)

  } catch (error) {
    if (error.name === 'AbortError') {
      error.type = 'TIMEOUT_ERROR'
    }
    throw error
  } finally {
    clearTimeout(timeoutId)
  }
}
```

### 缓存管理

```javascript
// 缓存键格式: swm_playlist_cache:{platform}:{id}
const getCacheKey = (platform, id) => {
  return `${PLAYLIST_CACHE_PREFIX}:${platform}:${id}`
}

// 判断缓存是否过期（12小时）
const isCacheExpired = (timestamp = 0) => {
  return Date.now() - timestamp > PLAYLIST_CACHE_DURATION  // 12 * 60 * 60 * 1000
}

// 获取缓存
export const getCachedPlaylist = (platform, id) => {
  const key = getCacheKey(platform, id)
  const cached = safeLocalStorageGet(key)

  if (!cached) return null

  const parsed = JSON.parse(cached)
  return {
    songs: parsed.songs || [],
    timestamp: parsed.timestamp || 0,
    isExpired: isCacheExpired(parsed.timestamp)
  }
}

// 保存缓存
export const cachePlaylist = (platform, id, playlist) => {
  const key = getCacheKey(platform, id)
  safeLocalStorageSet(key, JSON.stringify({
    timestamp: Date.now(),
    songs: playlist
  }))
}
```

---

## usePlaylistManager - 歌单管理

### 模块级单例状态

```javascript
// src/composables/usePlaylistManager.js

// 模块级状态
const playlists = ref([])
const currentPlaylistId = ref(null)
const defaultPlaylistId = ref(null)
let initialized = false

// 持久化到 localStorage
const persist = () => {
  safeLocalStorageSetJSON(STORAGE_KEYS.PLAYLISTS, playlists.value)
  safeLocalStorageSetJSON(STORAGE_KEYS.CURRENT_PLAYLIST, currentPlaylistId.value)
  safeLocalStorageSetJSON(STORAGE_KEYS.DEFAULT_PLAYLIST, defaultPlaylistId.value)
}
```

### CRUD 操作

#### 创建歌单

```javascript
const createPlaylist = (data) => {
  // 检查数量限制
  if (playlists.value.length >= PLAYLIST_CONFIG.MAX_PLAYLISTS) {
    return { success: false, error: ErrorTypes.MAX_PLAYLISTS_REACHED }
  }

  const maxOrder = playlists.value.reduce((max, p) => Math.max(max, p.order), -1)

  let playlist

  if (data.mode === 'playlist') {
    // 在线歌单引用模式
    playlist = {
      id: generateId(),
      name: data.name,
      cover: data.cover,
      order: maxOrder + 1,
      mode: 'playlist',
      source: data.source,      // 'netease' | 'tencent' | 'spotify'
      sourceId: data.sourceId   // 平台歌单 ID
    }
  } else if (data.mode === 'collection') {
    // 混合集合模式
    playlist = {
      id: generateId(),
      name: data.name,
      cover: data.cover,
      order: maxOrder + 1,
      mode: 'collection',
      songs: data.songs || []
    }
  } else {
    return { success: false, error: ErrorTypes.INVALID_PLAYLIST_MODE }
  }

  playlists.value.push(playlist)
  persist()

  return { success: true, playlist }
}
```

#### 删除歌单（含本地文件清理）

```javascript
const deletePlaylist = async (id, options = {}) => {
  const { deleteLocalFiles = false } = options
  const index = playlists.value.findIndex(p => p.id === id)

  if (index === -1) {
    return { success: false, error: ErrorTypes.PLAYLIST_NOT_FOUND }
  }

  const playlist = playlists.value[index]

  // 如果是 collection 模式且需要删除本地文件
  if (deleteLocalFiles && playlist.mode === 'collection') {
    for (const song of playlist.songs) {
      if (song.type === 'local') {
        // 根据存储模式删除文件
        if (song.storage === 'managed') {
          await deleteFromOPFS(song.fileName)
        } else if (song.storage === 'reference') {
          await deleteFileHandle(song.handleKey)
        }
      }
    }
  }

  // 从数组中移除
  playlists.value.splice(index, 1)

  // 清理引用
  if (currentPlaylistId.value === id) {
    currentPlaylistId.value = null
  }
  if (defaultPlaylistId.value === id) {
    defaultPlaylistId.value = null
  }

  persist()
  return { success: true }
}
```

### 歌曲操作（仅 collection 模式）

```javascript
/**
 * 添加歌曲
 */
const addSong = (playlistId, song) => {
  const playlist = playlists.value.find(p => p.id === playlistId)

  if (!playlist) {
    return { success: false, error: ErrorTypes.PLAYLIST_NOT_FOUND }
  }

  if (playlist.mode !== 'collection') {
    return { success: false, error: ErrorTypes.INVALID_PLAYLIST_MODE }
  }

  if (playlist.songs.length >= PLAYLIST_CONFIG.MAX_SONGS_PER_COLLECTION) {
    return { success: false, error: ErrorTypes.MAX_SONGS_REACHED }
  }

  // 确保歌曲有 ID
  const songWithId = {
    ...song,
    id: song.id || generateId()
  }

  playlist.songs.push(songWithId)
  persist()

  return { success: true }
}

/**
 * 批量添加歌曲
 */
const addSongs = (playlistId, songs) => {
  const playlist = playlists.value.find(p => p.id === playlistId)

  if (!playlist || playlist.mode !== 'collection') {
    return { success: false, error: ErrorTypes.INVALID_PLAYLIST_MODE }
  }

  // 计算可添加数量
  const remaining = PLAYLIST_CONFIG.MAX_SONGS_PER_COLLECTION - playlist.songs.length
  const toAdd = songs.slice(0, remaining).map(song => ({
    ...song,
    id: song.id || generateId()
  }))

  playlist.songs.push(...toAdd)
  persist()

  return { success: true, added: toAdd.length }
}

/**
 * 移除歌曲
 */
const removeSong = async (playlistId, songId, options = {}) => {
  const { deleteLocalFile = false } = options
  const playlist = playlists.value.find(p => p.id === playlistId)

  if (!playlist || playlist.mode !== 'collection') {
    return { success: false, error: ErrorTypes.INVALID_PLAYLIST_MODE }
  }

  const songIndex = playlist.songs.findIndex(s => s.id === songId)
  if (songIndex === -1) {
    return { success: false, error: ErrorTypes.SONG_NOT_FOUND }
  }

  const song = playlist.songs[songIndex]

  // 删除本地文件
  if (deleteLocalFile && song.type === 'local') {
    if (song.storage === 'managed') {
      await deleteFromOPFS(song.fileName)
    } else if (song.storage === 'reference') {
      await deleteFileHandle(song.handleKey)
    }
  }

  playlist.songs.splice(songIndex, 1)
  persist()

  return { success: true }
}
```

---

## 本地音频存储

### 两种存储模式

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         本地音频存储                                     │
├─────────────────────────────────┬───────────────────────────────────────┤
│         托管模式 (OPFS)          │          引用模式 (FileHandle)         │
├─────────────────────────────────┼───────────────────────────────────────┤
│ 文件完全由应用管理               │ 保持对用户本地文件的引用               │
│ 存储在 Origin Private File System│ FileHandle 存储在 IndexedDB          │
│ 跨浏览器兼容性较好               │ 需要 File System Access API           │
│ 占用浏览器存储空间               │ 不占用额外存储空间                     │
│ 文件不会因用户移动/删除而失效     │ 用户移动/删除文件后失效               │
│ 可以完全离线使用                 │ 需要用户重新授权访问                   │
└─────────────────────────────────┴───────────────────────────────────────┘
```

### OPFS 实现（托管模式）

```javascript
// src/services/localAudioStorage.js

/**
 * 检查 OPFS 是否支持
 */
export const isOPFSSupported = () => {
  return 'storage' in navigator && 'getDirectory' in navigator.storage
}

/**
 * 获取 OPFS 音频目录
 */
const getOPFSAudioDir = async () => {
  const root = await navigator.storage.getDirectory()
  return await root.getDirectoryHandle(PLAYLIST_CONFIG.OPFS_AUDIO_DIR, { create: true })
}

/**
 * 保存文件到 OPFS
 */
export const saveToOPFS = async (file, fileName) => {
  if (!isOPFSSupported()) {
    return { success: false, error: ErrorTypes.OPFS_NOT_SUPPORTED }
  }

  // 检查文件大小限制（50MB）
  if (file.size > PLAYLIST_CONFIG.MAX_LOCAL_FILE_SIZE) {
    return { success: false, error: ErrorTypes.FILE_TOO_LARGE }
  }

  try {
    const audioDir = await getOPFSAudioDir()
    const fileHandle = await audioDir.getFileHandle(fileName, { create: true })
    const writable = await fileHandle.createWritable()
    await writable.write(file)
    await writable.close()
    return { success: true }
  } catch (err) {
    console.error('[OPFS] 保存文件失败:', err)
    return { success: false, error: ErrorTypes.STORAGE_ERROR }
  }
}

/**
 * 从 OPFS 读取文件
 */
export const readFromOPFS = async (fileName) => {
  if (!isOPFSSupported()) {
    return { success: false, error: ErrorTypes.OPFS_NOT_SUPPORTED }
  }

  try {
    const audioDir = await getOPFSAudioDir()
    const fileHandle = await audioDir.getFileHandle(fileName)
    const file = await fileHandle.getFile()
    return { success: true, file }
  } catch (err) {
    if (err.name === 'NotFoundError') {
      return { success: false, error: ErrorTypes.FILE_NOT_FOUND }
    }
    return { success: false, error: ErrorTypes.STORAGE_ERROR }
  }
}

/**
 * 删除 OPFS 文件
 */
export const deleteFromOPFS = async (fileName) => {
  if (!isOPFSSupported()) {
    return { success: false, error: ErrorTypes.OPFS_NOT_SUPPORTED }
  }

  try {
    const audioDir = await getOPFSAudioDir()
    await audioDir.removeEntry(fileName)
    return { success: true }
  } catch (err) {
    if (err.name === 'NotFoundError') {
      return { success: true }  // 文件不存在视为删除成功
    }
    return { success: false, error: ErrorTypes.STORAGE_ERROR }
  }
}

/**
 * 列出 OPFS 中的所有音频文件
 */
export const listOPFSFiles = async () => {
  if (!isOPFSSupported()) {
    return { success: false, error: ErrorTypes.OPFS_NOT_SUPPORTED }
  }

  try {
    const audioDir = await getOPFSAudioDir()
    const files = []
    for await (const entry of audioDir.values()) {
      if (entry.kind === 'file') {
        files.push(entry.name)
      }
    }
    return { success: true, files }
  } catch (err) {
    return { success: false, error: ErrorTypes.STORAGE_ERROR }
  }
}
```

### FileHandle 实现（引用模式）

```javascript
/**
 * 检查 FileHandle 是否支持
 */
export const isFileHandleSupported = () => {
  return 'showOpenFilePicker' in window
}

/**
 * 打开 IndexedDB 数据库
 */
const openDatabase = () => {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open(
      PLAYLIST_CONFIG.IDB_DATABASE,     // 'swm-local-audio'
      PLAYLIST_CONFIG.IDB_VERSION       // 1
    )

    request.onerror = () => reject(request.error)
    request.onsuccess = () => resolve(request.result)

    request.onupgradeneeded = (event) => {
      const db = event.target.result
      if (!db.objectStoreNames.contains(PLAYLIST_CONFIG.IDB_STORE_HANDLES)) {
        db.createObjectStore(PLAYLIST_CONFIG.IDB_STORE_HANDLES)  // 'file-handles'
      }
    }
  })
}

/**
 * 保存 FileHandle 到 IndexedDB
 */
export const saveFileHandle = async (key, handle) => {
  if (!isFileHandleSupported()) {
    return { success: false, error: ErrorTypes.FILE_HANDLE_NOT_SUPPORTED }
  }

  try {
    const db = await openDatabase()
    return new Promise((resolve) => {
      const tx = db.transaction(PLAYLIST_CONFIG.IDB_STORE_HANDLES, 'readwrite')
      const store = tx.objectStore(PLAYLIST_CONFIG.IDB_STORE_HANDLES)
      const request = store.put(handle, key)

      request.onerror = () => resolve({ success: false, error: ErrorTypes.STORAGE_ERROR })
      request.onsuccess = () => resolve({ success: true })
      tx.oncomplete = () => db.close()
    })
  } catch (err) {
    return { success: false, error: ErrorTypes.STORAGE_ERROR }
  }
}

/**
 * 从 FileHandle 获取文件（含权限检查）
 */
export const getFileFromHandle = async (handle) => {
  if (!handle) {
    return { success: false, error: ErrorTypes.FILE_NOT_FOUND }
  }

  try {
    // 检查权限
    const permission = await handle.queryPermission({ mode: 'read' })

    if (permission === 'denied') {
      return { success: false, error: ErrorTypes.PERMISSION_DENIED }
    }

    // 如果需要请求权限
    if (permission === 'prompt') {
      const requestResult = await handle.requestPermission({ mode: 'read' })
      if (requestResult !== 'granted') {
        return { success: false, error: ErrorTypes.PERMISSION_DENIED }
      }
    }

    const file = await handle.getFile()
    return { success: true, file }
  } catch (err) {
    if (err.name === 'NotFoundError') {
      return { success: false, error: ErrorTypes.FILE_NOT_FOUND }
    }
    if (err.name === 'NotAllowedError') {
      return { success: false, error: ErrorTypes.PERMISSION_DENIED }
    }
    return { success: false, error: ErrorTypes.STORAGE_ERROR }
  }
}
```

### Object URL 生命周期管理

```javascript
// useMusic.js 中的 Object URL 缓存
const localAudioURLs = new Map()  // key: 歌曲 ID, value: Object URL

/**
 * 获取本地音频播放 URL
 */
export const getLocalAudioURL = async (song) => {
  if (song.type !== 'local') {
    return { success: false, error: ErrorTypes.INVALID_DATA }
  }

  let fileResult

  if (song.storage === 'managed') {
    // 托管模式：从 OPFS 读取
    fileResult = await readFromOPFS(song.fileName)
  } else if (song.storage === 'reference') {
    // 引用模式：从 FileHandle 获取
    const handleResult = await getFileHandle(song.handleKey)
    if (!handleResult.success) return handleResult
    fileResult = await getFileFromHandle(handleResult.handle)
  }

  if (!fileResult.success) return fileResult

  // 创建 Object URL
  const url = URL.createObjectURL(fileResult.file)
  return { success: true, url }
}

/**
 * 清理本地音频 Object URLs
 * 释放 Blob URLs 以避免内存泄漏
 */
const cleanupLocalAudioURLs = () => {
  for (const url of localAudioURLs.values()) {
    URL.revokeObjectURL(url)
  }
  localAudioURLs.clear()
}
```

### 工具函数

```javascript
/**
 * 生成 OPFS 文件名（时间戳 + 随机字符串 + 扩展名）
 */
export const generateOPFSFileName = (originalName) => {
  const ext = originalName.split('.').pop() || 'audio'
  const timestamp = Date.now()
  const random = Math.random().toString(36).substring(2, 8)
  return `${timestamp}_${random}.${ext}`
}
// 示例: "1704067200000_abc123.mp3"

/**
 * 生成 FileHandle 存储键
 */
export const generateHandleKey = () => {
  const timestamp = Date.now()
  const random = Math.random().toString(36).substring(2, 10)
  return `handle_${timestamp}_${random}`
}
// 示例: "handle_1704067200000_abc12345"

/**
 * 获取音频文件的时长
 */
export const getAudioDuration = (file) => {
  return new Promise((resolve) => {
    const audio = new Audio()
    const url = URL.createObjectURL(file)

    const cleanup = () => {
      audio.removeEventListener('loadedmetadata', onLoaded)
      audio.removeEventListener('error', onError)
      URL.revokeObjectURL(url)
    }

    const onLoaded = () => {
      const duration = audio.duration
      cleanup()
      resolve(isFinite(duration) && duration > 0 ? Math.round(duration) : null)
    }

    const onError = () => {
      cleanup()
      resolve(null)
    }

    audio.addEventListener('loadedmetadata', onLoaded)
    audio.addEventListener('error', onError)

    // 超时处理
    setTimeout(() => {
      cleanup()
      resolve(null)
    }, 10000)

    audio.src = url
  })
}

/**
 * 从文件名解析歌曲信息
 * 尝试解析 "艺术家 - 歌曲名.ext" 格式
 */
export const parseFileNameToSongInfo = (fileName) => {
  const nameWithoutExt = fileName.replace(/\.[^/.]+$/, '')

  const separators = [' - ', ' – ', '－', '-']
  for (const sep of separators) {
    const index = nameWithoutExt.indexOf(sep)
    if (index > 0) {
      return {
        artist: nameWithoutExt.substring(0, index).trim(),
        name: nameWithoutExt.substring(index + sep.length).trim()
      }
    }
  }

  // 无法解析
  return {
    name: nameWithoutExt,
    artist: '未知艺术家'
  }
}
```

---

## 歌单导入导出

### JSON 格式规范

```javascript
// 导出数据结构
{
  version: 1,                    // 导出格式版本
  exportedAt: 1704067200000,     // 导出时间戳
  playlists: [
    {
      id: "playlist_123",
      name: "我的歌单",
      cover: "https://...",
      order: 0,
      mode: "playlist",
      source: "netease",
      sourceId: "17543418420"
    },
    {
      id: "collection_456",
      name: "我的收藏",
      order: 1,
      mode: "collection",
      songs: [
        {
          id: "song_1",
          name: "歌曲名",
          artist: "艺术家",
          type: "online",
          source: "netease",
          sourceId: "12345"
        }
      ]
    }
  ]
}
```

### 导出实现

```javascript
// src/services/playlistImportExport.js

export const exportPlaylists = (playlists, options = {}) => {
  const { includeLocalSongs = false } = options

  // 处理歌单数据
  const processedPlaylists = playlists.map((playlist) => {
    if (playlist.mode === 'playlist') {
      return { ...playlist }
    }

    // collection 模式需要处理歌曲
    const songs = includeLocalSongs
      ? playlist.songs
      : playlist.songs.filter(song => song.type === 'online')  // 默认不导出本地歌曲

    return { ...playlist, songs }
  })

  return {
    success: true,
    data: {
      version: PLAYLIST_CONFIG.EXPORT_VERSION,
      exportedAt: Date.now(),
      playlists: processedPlaylists
    }
  }
}

export const downloadPlaylistsAsFile = (playlists, filename, options = {}) => {
  const result = exportPlaylists(playlists, options)
  if (!result.success) return result

  const json = JSON.stringify(result.data, null, 2)
  const blob = new Blob([json], { type: 'application/json' })
  const url = URL.createObjectURL(blob)

  const defaultFilename = `swm-playlists-${new Date().toISOString().slice(0, 10)}.json`
  const link = document.createElement('a')
  link.href = url
  link.download = filename || defaultFilename
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)

  URL.revokeObjectURL(url)
  return { success: true }
}
```

### 导入实现

```javascript
export const parseImportJSON = (json) => {
  const data = JSON.parse(json)

  // 验证基本结构
  if (!data || typeof data !== 'object') {
    return { success: false, error: ErrorTypes.INVALID_DATA }
  }

  if (typeof data.version !== 'number' || !Array.isArray(data.playlists)) {
    return { success: false, error: ErrorTypes.INVALID_DATA }
  }

  // 版本兼容性检查
  if (data.version > PLAYLIST_CONFIG.EXPORT_VERSION) {
    return { success: false, error: ErrorTypes.IMPORT_VERSION_MISMATCH }
  }

  // 验证每个歌单
  for (const playlist of data.playlists) {
    if (!isValidPlaylist(playlist)) {
      return { success: false, error: ErrorTypes.INVALID_DATA }
    }
  }

  return { success: true, data }
}

/**
 * 合并导入的歌单
 */
export const mergePlaylists = (existing, imported, options = {}) => {
  const { mode = 'merge', skipDuplicates = true } = options

  const stats = { added: 0, skipped: 0, replaced: 0 }

  if (mode === 'replace') {
    // 替换模式
    const processed = imported.map((p, i) => ({
      ...p,
      id: generateId(),
      order: i
    }))
    stats.replaced = existing.length
    stats.added = imported.length
    return { success: true, playlists: processed, stats }
  }

  // 合并模式
  const result = [...existing]
  let nextOrder = result.reduce((max, p) => Math.max(max, p.order), -1) + 1

  for (const playlist of imported) {
    // 检查重复
    const duplicate = skipDuplicates
      ? result.find(p => isDuplicatePlaylist(p, playlist))
      : null

    if (duplicate) {
      stats.skipped++
      continue
    }

    // 检查数量限制
    if (result.length >= PLAYLIST_CONFIG.MAX_PLAYLISTS) {
      stats.skipped++
      continue
    }

    result.push({
      ...playlist,
      id: generateId(),
      order: nextOrder++
    })
    stats.added++
  }

  return { success: true, playlists: result, stats }
}
```

### 重复检测逻辑

```javascript
const isDuplicatePlaylist = (existing, imported) => {
  if (existing.mode !== imported.mode) return false

  if (existing.mode === 'playlist' && imported.mode === 'playlist') {
    // playlist 模式：通过 source + sourceId 判断
    return existing.source === imported.source &&
           existing.sourceId === imported.sourceId
  }

  // collection 模式：通过名称判断
  return existing.name === imported.name
}
```

---

## 相关文档

- [[Architecture]] - 架构概览
- [[Developer-Console#playlist]] - swm_dev.playlist API
- [[Developer-Console#music]] - swm_dev.music API
- [[Developer-Console#audio]] - swm_dev.audio API
- [[Developer-Console#io]] - swm_dev.io API
- [[Player-System]] - 播放器系统
