# swm_dev 开发者控制台

> 本文档详细介绍 StudyWithMiku 的开发者控制台 `swm_dev`，包括使用方法、内部实现原理和完整的 API 参考。

---

## 概述

`swm_dev` 是 StudyWithMiku 的开发者调试工具，通过浏览器控制台暴露内部 API，方便开发者和高级用户进行调试、测试和数据管理。

### 设计目的

1. **调试便利** - 无需修改代码即可测试功能
2. **数据管理** - 直接操作歌单、记录等数据
3. **状态检查** - 查看应用内部状态
4. **功能验证** - 验证新功能的正确性

### 实现位置

```
src/dev/
├── index.js              # 主入口，创建 swm_dev 对象
└── help/
    ├── index.js          # 帮助系统核心
    ├── introspection.js  # 运行时反射工具
    └── formatter.js      # 控制台格式化输出
```

---

## 快速入门

### 访问方式

在浏览器开发者工具（DevTools）或 Eruda 控制台中直接访问全局对象 `swm_dev`：

```javascript
// 查看帮助
swm_dev.help()

// 查看特定模块
swm_dev.help('player')

// 或使用模块内置帮助
swm_dev.player.help()
```

### 基本示例

```javascript
// 播放控制
await swm_dev.player.play()
await swm_dev.player.pause()

// 查看番茄钟状态
swm_dev.focus.state.value      // 'idle' | 'running' | 'paused'
swm_dev.focus.remaining.value  // 剩余秒数

// 显示通知
swm_dev.toast.show('success', '操作成功', '这是一条测试通知')

// 查看歌单列表
swm_dev.playlist.playlists.value

// 修改运行时配置
swm_dev.config.set('UI_CONFIG', 'TOAST_DEFAULT_DURATION', 5000)
```

---

## 帮助系统实现

### 架构概述

帮助系统由三个核心模块组成：

```
┌─────────────────────────────────────────────────────────────┐
│                      help/index.js                          │
│                    (帮助系统核心)                             │
│  - createHelpSystem(): 创建帮助系统                          │
│  - preloadMetadata(): 预加载 JSDoc 元数据                    │
│  - injectModuleHelp(): 为每个模块注入 help() 方法            │
└─────────────┬─────────────────────────────────┬─────────────┘
              │                                 │
              ▼                                 ▼
┌─────────────────────────┐       ┌─────────────────────────┐
│   introspection.js      │       │     formatter.js        │
│   (运行时反射)           │       │   (格式化输出)           │
│                         │       │                         │
│ - introspect(obj)       │       │ - printOverview()       │
│ - extractSignature(fn)  │       │ - printModuleDetail()   │
│ - isVueRef(value)       │       │ - ConsoleBuilder        │
│ - summarizeValue(value) │       │ - STYLES (颜色定义)      │
└─────────────────────────┘       └─────────────────────────┘
```

### 反射机制 (introspection.js)

运行时分析对象结构，提取方法、属性和 Vue Ref 信息。

```javascript
// src/dev/help/introspection.js

/**
 * 检测值是否为 Vue Ref
 */
const isVueRef = (value) =>
  value && typeof value === 'object' && '__v_isRef' in value

/**
 * 从函数中提取参数签名
 */
const extractSignature = (fn) => {
  const fnStr = fn.toString()
  // 匹配函数参数列表
  const match = fnStr.match(/^(?:async\s+)?(?:function\s*)?\w*\s*\(([^)]*)\)/)
  if (match) {
    return match[1].trim() || ''
  }
  // 箭头函数简写形式
  const arrowMatch = fnStr.match(/^(?:async\s+)?(\w+)\s*=>/)
  if (arrowMatch) {
    return arrowMatch[1]
  }
  return '...'
}

/**
 * 反射分析对象结构
 * @returns {{ methods: [], properties: [], refs: [] }}
 */
export const introspect = (obj) => {
  const info = { methods: [], properties: [], refs: [] }

  for (const key of Object.keys(obj)) {
    if (key.startsWith('_') || key === 'help') continue

    const value = obj[key]

    if (typeof value === 'function') {
      info.methods.push({
        name: key,
        signature: extractSignature(value),
        isAsync: value.constructor.name === 'AsyncFunction'
      })
    } else if (isVueRef(value)) {
      info.refs.push({
        name: key,
        refType: typeof value.value,
        currentValue: summarizeValue(value.value)
      })
    } else {
      info.properties.push({
        name: key,
        type: typeof value,
        currentValue: summarizeValue(value)
      })
    }
  }

  return info
}
```

### 格式化输出 (formatter.js)

提供带颜色的控制台输出：

```javascript
// src/dev/help/formatter.js

const STYLES = {
  title: 'color: #39c5bb; font-weight: bold; font-size: 14px',
  module: 'color: #4fc3f7; font-weight: bold',
  method: 'color: #81c784',
  param: 'color: #90a4ae',
  type: 'color: #78909c; font-style: italic',
  ref: 'color: #ba68c8',
  // ...
}

// 颜色模式开关
let colorMode = false

export const setColorMode = (enabled) => {
  colorMode = !!enabled
}

// ConsoleBuilder 类用于构建带样式的输出
class ConsoleBuilder {
  constructor(useColor = colorMode) {
    this.useColor = useColor
    this.parts = []
    this.styles = []
  }

  add(text, style = '') {
    if (this.useColor && style) {
      this.parts.push(`%c${text}`)
      this.styles.push(style)
    } else {
      this.parts.push(text)
    }
    return this
  }

  print() {
    if (this.useColor) {
      console.log(this.parts.join(''), ...this.styles)
    } else {
      console.log(this.parts.join(''))
    }
  }
}
```

### JSDoc 元数据加载

构建时从源代码提取的 JSDoc 注释会生成 `/help-metadata.json`，帮助系统会预加载这些元数据：

```javascript
// src/dev/help/index.js

let helpMetadata = null
let metadataLoading = null

function preloadMetadata() {
  if (helpMetadata) return Promise.resolve(helpMetadata)
  if (metadataLoading) return metadataLoading

  metadataLoading = fetch('/help-metadata.json')
    .then(response => response.json())
    .then(data => {
      helpMetadata = data
      return data
    })
    .catch(e => {
      console.warn('[help] 无法加载帮助元数据:', e.message)
      helpMetadata = {}
      return {}
    })

  return metadataLoading
}
```

### 颜色模式切换

```javascript
// 启用彩色输出
swm_dev.setColorMode(true)

// 关闭彩色输出
swm_dev.setColorMode(false)

// 查看当前模式
swm_dev.getColorMode()
```

---

## 模块 API 参考

swm_dev 暴露了 9 个模块，每个模块提供特定功能的 API。

### 模块列表

| 模块 | 说明 |
|------|------|
| `playlist` | 歌单管理 (CRUD、歌曲操作) |
| `audio` | 本地音频存储 (OPFS/FileHandle) |
| `io` | 歌单导入导出 |
| `music` | 音乐源管理 (Meting/Spotify) |
| `player` | 播放器控制 |
| `focus` | 番茄钟系统 |
| `toast` | 通知系统 |
| `server` | 在线计数服务 |
| `config` | 运行时配置 |

---

### 1. playlist - 歌单管理

管理歌单的 CRUD 操作、歌曲管理和状态控制。

#### 响应式状态

```javascript
swm_dev.playlist.playlists.value        // Playlist[] - 所有歌单
swm_dev.playlist.currentPlaylistId.value // string|null - 当前选中歌单 ID
swm_dev.playlist.defaultPlaylistId.value // string|null - 默认歌单 ID
swm_dev.playlist.currentPlaylist.value   // Playlist|null - 当前歌单对象
swm_dev.playlist.sortedPlaylists.value   // Playlist[] - 按 order 排序的歌单
```

#### 方法

##### initialize()

初始化歌单管理器，从 localStorage 加载数据。

```javascript
swm_dev.playlist.initialize()
// => { success: true }
```

##### createPlaylist(data)

创建新歌单。

```javascript
// 创建 playlist 模式（引用在线歌单）
swm_dev.playlist.createPlaylist({
  name: '我的网易云歌单',
  mode: 'playlist',
  source: 'netease',
  sourceId: '17543418420'
})
// => { success: true, playlist: {...} }

// 创建 collection 模式（自定义歌曲集合）
swm_dev.playlist.createPlaylist({
  name: '我的收藏',
  mode: 'collection',
  songs: []
})
// => { success: true, playlist: {...} }
```

**参数说明**：
- `name` (string) - 歌单名称
- `mode` ('playlist' | 'collection') - 歌单模式
- `source` (string) - playlist 模式的音乐源 (netease/tencent/spotify)
- `sourceId` (string) - playlist 模式的源歌单 ID
- `songs` (Song[]) - collection 模式的歌曲列表

##### updatePlaylist(id, updates)

更新歌单信息。

```javascript
swm_dev.playlist.updatePlaylist('playlist_id', {
  name: '新名称',
  cover: 'https://example.com/cover.jpg'
})
// => { success: true, playlist: {...} }
```

##### deletePlaylist(id, options?)

删除歌单。

```javascript
// 仅删除歌单
await swm_dev.playlist.deletePlaylist('playlist_id')

// 同时删除关联的本地音频文件
await swm_dev.playlist.deletePlaylist('playlist_id', {
  deleteLocalFiles: true
})
```

##### getPlaylist(id)

获取指定歌单。

```javascript
swm_dev.playlist.getPlaylist('playlist_id')
// => Playlist | null
```

##### addSong(playlistId, song)

添加歌曲到 collection 模式歌单。

```javascript
swm_dev.playlist.addSong('playlist_id', {
  type: 'online',
  name: '歌曲名',
  artist: '艺术家',
  source: 'netease',
  sourceId: '12345'
})
// => { success: true }
```

##### addSongs(playlistId, songs)

批量添加歌曲。

```javascript
swm_dev.playlist.addSongs('playlist_id', [song1, song2, song3])
// => { success: true, added: 3 }
```

##### removeSong(playlistId, songId, options?)

移除歌曲。

```javascript
await swm_dev.playlist.removeSong('playlist_id', 'song_id', {
  deleteLocalFile: true  // 如果是本地歌曲，同时删除文件
})
```

##### setCurrentPlaylist(id)

设置当前歌单。

```javascript
swm_dev.playlist.setCurrentPlaylist('playlist_id')
// => { success: true }
```

##### setDefaultPlaylist(id)

设置默认歌单。

```javascript
swm_dev.playlist.setDefaultPlaylist('playlist_id')
// => { success: true }
```

---

### 2. audio - 本地音频存储

管理本地音频文件的存储，支持 OPFS（托管模式）和 FileHandle（引用模式）。

#### OPFS 操作

```javascript
// 检查是否支持 OPFS
swm_dev.audio.isOPFSSupported()
// => true/false

// 保存文件到 OPFS
await swm_dev.audio.saveToOPFS(file, 'filename.mp3')
// => { success: true }

// 从 OPFS 读取文件
await swm_dev.audio.readFromOPFS('filename.mp3')
// => { success: true, file: File }

// 删除 OPFS 文件
await swm_dev.audio.deleteFromOPFS('filename.mp3')
// => { success: true }

// 列出所有 OPFS 文件
await swm_dev.audio.listOPFSFiles()
// => { success: true, files: ['file1.mp3', 'file2.mp3'] }
```

#### FileHandle 操作

```javascript
// 检查是否支持 FileHandle
swm_dev.audio.isFileHandleSupported()
// => true/false

// 保存 FileHandle 到 IndexedDB
await swm_dev.audio.saveFileHandle('handle_key', fileHandle)
// => { success: true }

// 获取 FileHandle
await swm_dev.audio.getFileHandle('handle_key')
// => { success: true, handle: FileSystemFileHandle }

// 删除 FileHandle
await swm_dev.audio.deleteFileHandle('handle_key')
// => { success: true }

// 从 FileHandle 获取文件（含权限检查）
await swm_dev.audio.getFileFromHandle(fileHandle)
// => { success: true, file: File }
```

#### 工具函数

```javascript
// 生成 OPFS 文件名
swm_dev.audio.generateOPFSFileName('song.mp3')
// => '1704067200000_abc123.mp3'

// 生成 FileHandle 存储键
swm_dev.audio.generateHandleKey()
// => 'handle_1704067200000_abc12345'

// 获取本地音频播放 URL
await swm_dev.audio.getLocalAudioURL(localSong)
// => { success: true, url: 'blob:...' }

// 获取音频时长
await swm_dev.audio.getAudioDuration(file)
// => 180 (秒)

// 解析文件名为歌曲信息
swm_dev.audio.parseFileNameToSongInfo('艺术家 - 歌曲名.mp3')
// => { artist: '艺术家', name: '歌曲名' }
```

---

### 3. io - 歌单导入导出

处理歌单数据的导入和导出。

#### 导出

```javascript
// 导出歌单数据
const result = swm_dev.io.exportPlaylists(playlists, {
  includeLocalSongs: false  // 是否包含本地歌曲元数据
})
// => { success: true, data: { version: 1, exportedAt: ..., playlists: [...] } }

// 导出并下载为文件
swm_dev.io.downloadPlaylistsAsFile(playlists, 'my-playlists.json')
// => { success: true }
```

#### 导入

```javascript
// 解析 JSON 数据
swm_dev.io.parseImportJSON(jsonString)
// => { success: true, data: {...} }

// 从文件导入
await swm_dev.io.importFromFile(file)
// => { success: true, data: {...} }

// 打开文件选择器并导入
await swm_dev.io.selectAndImportFile()
// => { success: true, data: {...} }
```

#### 合并

```javascript
// 合并导入的歌单
swm_dev.io.mergePlaylists(existingPlaylists, importedPlaylists, {
  mode: 'merge',      // 'merge' | 'replace'
  skipDuplicates: true
})
// => { success: true, playlists: [...], stats: { added: 2, skipped: 1, replaced: 0 } }
```

---

### 4. music - 音乐源管理

管理音乐源配置、歌单加载和播放列表。

#### 响应式状态

```javascript
swm_dev.music.songs.value           // 当前歌曲列表
swm_dev.music.loading.value         // 是否正在加载
swm_dev.music.platform.value        // 当前平台 (netease/tencent/spotify)
swm_dev.music.playlistId.value      // Meting 歌单 ID
swm_dev.music.spotifyPlaylistId.value // Spotify 歌单 ID
swm_dev.music.isSpotify.value       // 是否使用 Spotify
```

#### 方法

```javascript
// 加载当前平台歌曲
await swm_dev.music.loadSongs()

// 强制刷新歌单
await swm_dev.music.updateMetingPlaylist('netease', '17543418420')

// 设置平台
swm_dev.music.setPlatform('tencent')

// 设置歌单 ID
swm_dev.music.setPlaylistId('123456')

// 应用自定义歌单
await swm_dev.music.applyCustomPlaylist('netease', '17543418420')

// 重置为默认
await swm_dev.music.resetToDefault()

// Spotify 相关
swm_dev.music.setSpotifyPlaylistId('37i9dQZF1DXcBWIGoYBM5M')
swm_dev.music.applySpotifyPlaylist('playlist_id')
swm_dev.music.resetSpotifyToDefault()

// 从 Playlist 对象加载
await swm_dev.music.loadFromPlaylist(playlist)

// 从当前选中歌单加载
await swm_dev.music.loadFromCurrentPlaylist()
```

#### 常量

```javascript
swm_dev.music.DEFAULT_PLAYLIST_ID        // '17543418420'
swm_dev.music.DEFAULT_SPOTIFY_PLAYLIST_ID // '37i9dQZF1DXcBWIGoYBM5M'
swm_dev.music.PLATFORMS                   // [{ value, label }, ...]
```

---

### 5. player - 播放器控制

统一的播放器控制接口，支持多种适配器。

#### 响应式状态

```javascript
swm_dev.player.playbackState.value  // 'idle'|'playing'|'paused'|'buffering'|'ended'|'error'
swm_dev.player.currentTrack.value   // 当前曲目信息
swm_dev.player.currentTime.value    // 当前播放时间（秒）
swm_dev.player.duration.value       // 总时长（秒）
swm_dev.player.volume.value         // 音量 (0-1)
swm_dev.player.trackIndex.value     // 当前曲目索引
swm_dev.player.trackList.value      // 播放列表
swm_dev.player.adapterType.value    // 适配器类型 (aplayer/spotify)

// Computed
swm_dev.player.isPlaying.value      // 是否正在播放
swm_dev.player.isPaused.value       // 是否暂停
swm_dev.player.isBuffering.value    // 是否缓冲中
swm_dev.player.progress.value       // 播放进度 (0-1)
```

#### 播放控制

```javascript
// 基本控制
await swm_dev.player.play()
await swm_dev.player.pause()
await swm_dev.player.stop()
await swm_dev.player.seek(30)  // 跳转到 30 秒

// 切歌
await swm_dev.player.skipNext()
await swm_dev.player.skipPrevious()
await swm_dev.player.switchTrack(5)  // 切换到第 6 首
```

#### 音量控制

```javascript
// 获取/设置音量
swm_dev.player.getVolume()     // => 0.7
swm_dev.player.setVolume(0.5)  // 设置为 50%

// 音量渐变
await swm_dev.player.fadeVolume(0.3, 500)  // 500ms 渐变到 30%

// 通知闪避（降低音量，一段时间后恢复）
await swm_dev.player.duckForNotification(3000)
```

#### 播放列表

```javascript
// 加载播放列表
await swm_dev.player.loadPlaylist([
  { name: '歌曲1', artist: '艺术家', url: '...' },
  { name: '歌曲2', artist: '艺术家', url: '...' }
])
```

#### 适配器管理

```javascript
// 设置适配器
await swm_dev.player.setAdapter(adapterInstance)

// 获取当前适配器
swm_dev.player.getAdapter()

// 初始化
await swm_dev.player.initialize(container, options)

// 销毁
await swm_dev.player.destroy()

// 能力查询
swm_dev.player.hasCapability('lyrics')         // => true/false
swm_dev.player.hasCapability('seek')           // => true/false
swm_dev.player.hasCapability('builtInUI')      // => true/false
swm_dev.player.hasCapability('internalPlaylist') // => true/false
```

---

### 6. focus - 番茄钟系统

完整的番茄钟功能，包括计时、状态管理、记录和统计。

#### 响应式状态

```javascript
// 会话状态
swm_dev.focus.state.value        // 'idle' | 'running' | 'paused'
swm_dev.focus.mode.value         // 'focus' | 'shortBreak' | 'longBreak'
swm_dev.focus.sessionCount.value // 已完成的专注次数

// 计时器状态
swm_dev.focus.elapsed.value      // 已过时间（秒）
swm_dev.focus.remaining.value    // 剩余时间（秒）
swm_dev.focus.progress.value     // 进度 (0-1)
swm_dev.focus.duration.value     // 总时长（秒）

// 状态判断
swm_dev.focus.isRunning.value    // 是否运行中
swm_dev.focus.isPaused.value     // 是否暂停
swm_dev.focus.isIdle.value       // 是否空闲

// 设置
swm_dev.focus.settings.value     // { focusDuration, shortBreakDuration, ... }

// 记录
swm_dev.focus.records.value      // 最近 100 条记录
```

#### 会话操作

```javascript
// 开始/暂停/恢复/取消
swm_dev.focus.start()   // => { success: true }
swm_dev.focus.pause()   // => { success: true }
swm_dev.focus.resume()  // => { success: true }
swm_dev.focus.cancel()  // => { success: true }
swm_dev.focus.skip()    // 跳过当前阶段

// 设置模式
swm_dev.focus.setMode('focus')       // 专注模式
swm_dev.focus.setMode('shortBreak')  // 短休息
swm_dev.focus.setMode('longBreak')   // 长休息
```

#### 设置管理

```javascript
// 更新设置
swm_dev.focus.updateSettings({
  focusDuration: 25 * 60,      // 25 分钟
  shortBreakDuration: 5 * 60,  // 5 分钟
  longBreakDuration: 15 * 60,  // 15 分钟
  longBreakInterval: 4,        // 每 4 次专注后长休息
  autoStartBreaks: false,
  autoStartFocus: false,
  notificationEnabled: true
})

// 重置会话计数
swm_dev.focus.resetSessionCount()
```

#### 中断恢复

```javascript
// 检查中断的会话
const { hasInterrupted, interruptedState } = swm_dev.focus.checkInterruptedSession()

// 恢复中断的会话
swm_dev.focus.resumeInterruptedSession(interruptedState)

// 放弃中断的会话
swm_dev.focus.discardInterruptedSession(interruptedState)
```

#### 记录查询

```javascript
// 查询记录
swm_dev.focus.queryRecords({ limit: 50, offset: 0 })

// 按日期查询
swm_dev.focus.getRecordsByDate('2026-01-31')

// 按日期范围查询
swm_dev.focus.getRecordsByDateRange('2026-01-01', '2026-01-31')

// 获取所有记录
swm_dev.focus.getAllRecords()

// 清空记录
swm_dev.focus.clearRecords()
```

#### 统计数据

```javascript
// 预设统计
swm_dev.focus.todayStats.value   // 今日统计
swm_dev.focus.weekStats.value    // 本周统计
swm_dev.focus.monthStats.value   // 本月统计
swm_dev.focus.allTimeStats.value // 全部统计

// 热力图数据
swm_dev.focus.getHeatmapData(365)  // 最近 365 天

// 每日趋势
swm_dev.focus.getDailyTrend(30)   // 最近 30 天

// 每小时分布
swm_dev.focus.getHourlyDistribution()

// 自定义日期范围统计
swm_dev.focus.getStatsByDateRange('2026-01-01', '2026-01-31')
```

#### 数据导入导出

```javascript
// 导出数据
swm_dev.focus.exportData('json', {
  download: true,
  includeStats: true,
  includeSettings: false
})
// => { success: true, filename: 'focus-records-2026-01-31.json' }

// 仅获取内容（不下载）
swm_dev.focus.exportData('csv', { download: false })
// => { success: true, content: '...' }

// 导入数据
swm_dev.focus.importData(jsonData, { merge: true })
// => { success: true, imported: 50, skipped: 5 }
```

---

### 7. toast - 通知系统

显示 KDE 风格的右上角堆叠通知。

#### 响应式状态

```javascript
swm_dev.toast.notifications.value  // 当前通知列表
```

#### 方法

```javascript
// 显示通知（添加了便捷别名 show）
swm_dev.toast.show('info', '标题', '消息内容')
swm_dev.toast.show('success', '成功', '操作已完成')
swm_dev.toast.show('error', '错误', '操作失败', 5000)  // 5 秒后消失
// 返回通知 ID

// 原始方法
swm_dev.toast.showToast('info', '标题', '消息')

// 显示确认对话框（添加了便捷别名 confirm）
swm_dev.toast.confirm('确认删除？', '此操作不可撤销', {
  onConfirm: () => console.log('确认'),
  onCancel: () => console.log('取消'),
  confirmText: '删除',
  cancelText: '取消'
})

// 移除通知
swm_dev.toast.removeNotification(notificationId)

// 清空所有
swm_dev.toast.clearAll()

// 隐藏最新通知
swm_dev.toast.hideToast()
```

---

### 8. server - 在线计数服务

管理 WebSocket 连接和在线人数统计。

#### 响应式状态

```javascript
swm_dev.server.serverUrl.value        // 服务器地址
swm_dev.server.onlineCount.value      // 在线人数
swm_dev.server.connectionStatus.value // 'disconnected'|'connecting'|'connected'|'error'
swm_dev.server.lastError.value        // 最后一次错误信息
```

#### 方法

```javascript
// 连接到服务器
await swm_dev.server.connect()                    // 使用当前配置
await swm_dev.server.connect('wss://example.com') // 指定地址

// 断开连接
swm_dev.server.disconnect()

// 设置服务器地址
swm_dev.server.setServer('wss://example.com')

// 获取完整状态
swm_dev.server.getStatus()
// => { serverUrl, onlineCount, connectionStatus, lastError, reconnectAttempts }

// 获取默认服务器地址
swm_dev.server.getDefaultServer()
// => 'wss://current-host'
```

---

### 9. config - 运行时配置

允许在运行时修改配置常量，用于调试和实验。

#### 配置组

```javascript
swm_dev.config.UI_CONFIG        // UI 相关配置
swm_dev.config.AUDIO_CONFIG     // 音频相关配置
swm_dev.config.CACHE_CONFIG     // 缓存相关配置
swm_dev.config.WS_CONFIG        // WebSocket 配置
swm_dev.config.RECONNECT_CONFIG // 重连配置
swm_dev.config.API_CONFIG       // API 配置
```

#### 方法

```javascript
// 获取配置
swm_dev.config.get()              // 获取所有配置
swm_dev.config.get('UI_CONFIG')   // 获取特定配置组

// 设置配置
swm_dev.config.set('UI_CONFIG', 'TOAST_DEFAULT_DURATION', 5000)
// => true (成功)

// 重置配置
swm_dev.config.reset()             // 重置所有
swm_dev.config.reset('UI_CONFIG')  // 重置特定组

// 列出所有配置（修改过的高亮显示）
swm_dev.config.list()
```

#### 常用配置项

**UI_CONFIG**:
```javascript
TOAST_DEFAULT_DURATION: 3000,    // Toast 默认时长
TOAST_ERROR_DURATION: 5000,      // 错误 Toast 时长
TOAST_MAX_COUNT: 5,              // 最大同时显示数量
INACTIVITY_HIDE_DELAY: 3000,     // 控件隐藏延迟
MEDIA_SEEK_OFFSET: 10,           // Media Session 快进/后退偏移
```

**AUDIO_CONFIG**:
```javascript
DEFAULT_VOLUME: 0.7,             // 默认音量
VOLUME_FADE_STEPS: 20,           // 音量渐变步数
VOLUME_DUCK_RATIO: 0.2,          // 通知时音量降低比例
VOLUME_FADE_DURATION: 300,       // 音量渐变时长
```

**CACHE_CONFIG**:
```javascript
PLAYLIST_DURATION: 43200000,     // 歌单缓存时长 (12小时)
MAX_PREFETCH_SONGS: 12,          // 最大预加载歌曲数
```

---

## 实用示例

### 批量导入歌曲到 collection

```javascript
// 创建新的 collection 歌单
const { playlist } = swm_dev.playlist.createPlaylist({
  name: '我的歌曲集',
  mode: 'collection',
  songs: []
})

// 批量添加在线歌曲
const songs = [
  { type: 'online', name: '歌曲1', artist: '艺术家1', source: 'netease', sourceId: '111' },
  { type: 'online', name: '歌曲2', artist: '艺术家2', source: 'netease', sourceId: '222' }
]
swm_dev.playlist.addSongs(playlist.id, songs)
```

### 导出番茄钟数据为 CSV

```javascript
const result = swm_dev.focus.exportData('csv', { download: false })
if (result.success) {
  console.log(result.content)
}
```

### 调试播放器状态变化

```javascript
// 监视播放状态
setInterval(() => {
  console.log({
    state: swm_dev.player.playbackState.value,
    track: swm_dev.player.currentTrack.value?.name,
    time: `${swm_dev.player.currentTime.value}/${swm_dev.player.duration.value}`
  })
}, 1000)
```

### 测试通知系统

```javascript
// 显示各种类型的通知
swm_dev.toast.show('info', '信息', '这是一条信息通知')
swm_dev.toast.show('success', '成功', '操作已完成')
swm_dev.toast.show('error', '错误', '发生了错误')

// 显示确认对话框
swm_dev.toast.confirm('确认', '是否继续？', {
  onConfirm: () => swm_dev.toast.show('info', '已确认'),
  onCancel: () => swm_dev.toast.show('info', '已取消')
})
```

---

## 相关文档

- [[Architecture]] - 架构概览
- [[Focus-System]] - 番茄钟系统内部实现
- [[Player-System]] - 播放器系统内部实现
- [[Music-And-Playlist]] - 音乐和歌单管理
