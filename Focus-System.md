# 番茄钟系统 (Focus System)

> 本文档详细介绍 StudyWithMiku 番茄钟系统的内部实现，包括状态机设计、计时器原理、记录管理和统计算法。

---

## 架构概述

番茄钟系统采用**外观模式 (Facade Pattern)**，通过 `useFocus.js` 统一入口整合 4 个内部模块：

```
┌─────────────────────────────────────────────────────────────┐
│                    useFocus.js (Facade)                     │
│                       统一对外 API                           │
└───────┬─────────────┬─────────────┬─────────────┬───────────┘
        │             │             │             │
        ▼             ▼             ▼             ▼
┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐
│useSession │ │ useTimer  │ │useRecords │ │ useStats  │
│  状态机   │ │  计时器   │ │ 记录管理   │ │ 统计计算  │
└───────────┘ └───────────┘ └───────────┘ └───────────┘
      │
      └─► 使用 useTimer 进行计时
```

### 模块职责

| 模块 | 文件 | 职责 |
|------|------|------|
| **useFocus** | `src/composables/useFocus.js` | 外观入口，整合所有子模块 |
| **useSession** | `src/composables/focus/useSession.js` | 状态机管理、中断恢复 |
| **useTimer** | `src/composables/focus/useTimer.js` | 纯计时器逻辑 |
| **useRecords** | `src/composables/focus/useRecords.js` | 记录 CRUD、查询 |
| **useStats** | `src/composables/focus/useStats.js` | 统计计算、热力图 |
| **constants** | `src/composables/focus/constants.js` | 常量定义 |

---

## 常量定义

```javascript
// src/composables/focus/constants.js

// 番茄钟状态
export const FocusState = {
  IDLE: 'idle',       // 空闲
  RUNNING: 'running', // 运行中
  PAUSED: 'paused'    // 已暂停
}

// 番茄钟模式
export const FocusMode = {
  FOCUS: 'focus',           // 专注
  SHORT_BREAK: 'shortBreak', // 短休息
  LONG_BREAK: 'longBreak'   // 长休息
}

// 完成类型
export const CompletionType = {
  COMPLETED: 'completed',     // 正常完成
  CANCELLED: 'cancelled',     // 用户取消
  SKIPPED: 'skipped',        // 用户跳过
  INTERRUPTED: 'interrupted' // 中断（页面关闭等）
}

// 默认设置
export const DEFAULT_SETTINGS = {
  focusDuration: 25 * 60,      // 25 分钟
  shortBreakDuration: 5 * 60,  // 5 分钟
  longBreakDuration: 15 * 60,  // 15 分钟
  longBreakInterval: 4,        // 每 4 次专注后长休息
  autoStartBreaks: false,      // 自动开始休息
  autoStartFocus: false,       // 自动开始专注
  notificationEnabled: true,   // 启用通知
  notificationSound: true      // 通知声音
}

// localStorage 键名
export const FOCUS_STORAGE_KEYS = {
  RECORDS: 'swm_focus_records',
  SETTINGS: 'swm_focus_settings',
  CURRENT: 'swm_focus_current'
}
```

---

## useTimer.js - 计时器实现

### 设计目标

解决浏览器后台标签页时 `setInterval` 被节流的问题。

### 核心原理：时间戳差值计算

传统方式（有问题）：
```javascript
// ❌ 每秒累加，后台时会被节流
let elapsed = 0
setInterval(() => {
  elapsed++  // 后台时可能不会执行
}, 1000)
```

时间戳差值方式（本项目采用）：
```javascript
// ✅ 使用时间戳差值，即使后台也能正确计算
const tick = () => {
  const now = Date.now()
  // 实际经过时间 = 当前时间戳 - 开始时间戳 + 暂停期间已过时间
  elapsed.value = pausedElapsed + Math.floor((now - startTimestamp) / 1000)
}
```

### 完整实现

```javascript
// src/composables/focus/useTimer.js

export const createTimer = (options = {}) => {
  const { onTick = null, onComplete = null, tickInterval = 1000 } = options

  // 内部状态
  let intervalId = null
  let startTimestamp = null  // 开始/恢复时的时间戳
  let pausedElapsed = 0      // 暂停前已过的时间
  let totalDuration = 0      // 总时长

  // 响应式状态
  const isRunning = ref(false)
  const isPaused = ref(false)
  const elapsed = ref(0)
  const duration = ref(0)

  // 计算属性
  const remaining = computed(() => Math.max(0, duration.value - elapsed.value))
  const progress = computed(() => duration.value > 0 ? elapsed.value / duration.value : 0)

  /**
   * tick 处理 - 核心时间计算逻辑
   */
  const tick = () => {
    if (!isRunning.value || isPaused.value || startTimestamp === null) {
      return
    }

    // 关键：使用时间戳差值计算
    const now = Date.now()
    elapsed.value = pausedElapsed + Math.floor((now - startTimestamp) / 1000)

    // 触发回调
    if (onTick) {
      onTick({ elapsed: elapsed.value, remaining: remaining.value, progress: progress.value })
    }

    // 检查是否完成
    if (elapsed.value >= totalDuration) {
      elapsed.value = totalDuration
      stop()
      if (onComplete) {
        onComplete()
      }
    }
  }

  /**
   * 启动计时器
   */
  const start = (durationSeconds, initialElapsed = 0) => {
    if (isRunning.value) return

    totalDuration = durationSeconds
    duration.value = durationSeconds
    pausedElapsed = initialElapsed
    elapsed.value = initialElapsed
    startTimestamp = Date.now()  // 记录开始时间戳
    isRunning.value = true
    isPaused.value = false

    intervalId = setInterval(tick, tickInterval)
    tick()  // 立即执行一次
  }

  /**
   * 暂停计时器
   */
  const pause = () => {
    if (!isRunning.value || isPaused.value) return

    // 保存已过时间
    const now = Date.now()
    pausedElapsed = pausedElapsed + Math.floor((now - startTimestamp) / 1000)
    elapsed.value = pausedElapsed
    isPaused.value = true

    if (intervalId) {
      clearInterval(intervalId)
      intervalId = null
    }
  }

  /**
   * 恢复计时器
   */
  const resume = () => {
    if (!isRunning.value || !isPaused.value) return

    startTimestamp = Date.now()  // 重新记录开始时间戳
    isPaused.value = false

    intervalId = setInterval(tick, tickInterval)
    tick()
  }

  // ... stop, reset, getSnapshot, restoreFromSnapshot
}
```

### 暂停/恢复机制图解

```
                    start()
时间线:  ──────────────┬────────────────────────────────────────
                      │
                      │ startTimestamp = T0
                      │ pausedElapsed = 0
                      ▼
         ┌────────────────────────┐
         │       运行中            │
         │  elapsed = now - T0    │
         └───────────┬────────────┘
                     │ pause() at T1
                     │
                     │ pausedElapsed = T1 - T0 = 10秒
                     ▼
         ┌────────────────────────┐
         │       已暂停            │
         │  elapsed 保持不变       │
         └───────────┬────────────┘
                     │ resume() at T2
                     │
                     │ startTimestamp = T2 (重置)
                     ▼
         ┌────────────────────────┐
         │       继续运行          │
         │ elapsed = pausedElapsed + (now - T2)
         │       = 10 + (now - T2)
         └────────────────────────┘
```

### 快照与恢复

用于页面刷新时恢复计时状态：

```javascript
/**
 * 获取状态快照（用于持久化到 localStorage）
 */
const getSnapshot = () => ({
  isRunning: isRunning.value,
  isPaused: isPaused.value,
  elapsed: elapsed.value,
  duration: duration.value,
  startTimestamp,   // 关键：保存时间戳
  pausedElapsed
})

/**
 * 从快照恢复
 */
const restoreFromSnapshot = (snapshot) => {
  const { isRunning: wasRunning, isPaused: wasPaused, ... } = snapshot

  if (!wasRunning) return false

  if (wasPaused) {
    // 暂停状态，直接恢复
    pausedElapsed = snapshot.pausedElapsed
    elapsed.value = snapshot.elapsed
    isRunning.value = true
    isPaused.value = true
  } else {
    // 运行状态，计算中断期间的时间
    const now = Date.now()
    const elapsedSinceStart = Math.floor((now - snapshot.startTimestamp) / 1000)
    const totalElapsed = snapshot.pausedElapsed + elapsedSinceStart

    if (totalElapsed >= totalDuration) {
      // 已超时，返回 'overtime'
      return 'overtime'
    }

    // 继续运行
    elapsed.value = totalElapsed
    startTimestamp = snapshot.startTimestamp
    isRunning.value = true
    intervalId = setInterval(tick, tickInterval)
  }

  return true
}
```

---

## useSession.js - 状态机管理

### 状态转换图

```
                         start()
        ┌─────────────────────────────────────┐
        │                                     │
        │                                     ▼
     ┌──┴───┐                            ┌─────────┐
     │ IDLE │                            │ RUNNING │
     └──────┘                            └────┬────┘
        ▲                                     │
        │           cancel()                  │ pause()
        │◄────────────────────────────────────┤
        │                                     │
        │                                     ▼
        │        resume()                ┌─────────┐
        │◄───────────────────────────────│ PAUSED  │
        │          cancel()              └─────────┘
        │◄───────────────────────────────────┘

完成时自动回到 IDLE 并切换模式
```

### 模式转换规则

```
    ┌──────────┐
    │  FOCUS   │
    └────┬─────┘
         │ 完成
         ▼
    ┌──────────────────────────────────────────┐
    │ sessionCount % longBreakInterval == 0 ? │
    └────────────────┬─────────────────────────┘
                     │
         ┌───────────┴───────────┐
         │ 是                    │ 否
         ▼                       ▼
    ┌──────────┐           ┌─────────────┐
    │LONG_BREAK│           │SHORT_BREAK  │
    └────┬─────┘           └──────┬──────┘
         │ 完成                   │ 完成
         └───────────┬────────────┘
                     ▼
               ┌──────────┐
               │  FOCUS   │
               └──────────┘
```

### 核心实现

```javascript
// src/composables/focus/useSession.js

// 模块级单例状态
const state = ref(FocusState.IDLE)
const mode = ref(FocusMode.FOCUS)
const settings = ref({ ...DEFAULT_SETTINGS })
const sessionCount = ref(0)  // 完成的专注次数
const currentSessionStart = ref(null)

let timer = null

/**
 * 获取当前模式的时长
 */
const getCurrentDuration = () => {
  switch (mode.value) {
    case FocusMode.FOCUS:
      return settings.value.focusDuration
    case FocusMode.SHORT_BREAK:
      return settings.value.shortBreakDuration
    case FocusMode.LONG_BREAK:
      return settings.value.longBreakDuration
    default:
      return settings.value.focusDuration
  }
}

/**
 * 计算下一个模式
 */
const getNextMode = () => {
  if (mode.value === FocusMode.FOCUS) {
    // 检查是否需要长休息
    if (sessionCount.value > 0 &&
        sessionCount.value % settings.value.longBreakInterval === 0) {
      return FocusMode.LONG_BREAK
    }
    return FocusMode.SHORT_BREAK
  }
  // 休息结束后回到专注
  return FocusMode.FOCUS
}

/**
 * 处理计时完成
 */
const handleComplete = () => {
  // 记录完成的会话
  const { addRecord } = useRecords()
  addRecord({
    mode: mode.value,
    startTime: currentSessionStart.value,
    endTime: Date.now(),
    duration: getCurrentDuration(),
    elapsed: getCurrentDuration(),
    completionType: CompletionType.COMPLETED
  })

  // 如果是专注模式，增加计数
  if (mode.value === FocusMode.FOCUS) {
    sessionCount.value++
  }

  // 重置状态
  state.value = FocusState.IDLE
  currentSessionStart.value = null
  clearCurrentState()

  // 切换模式
  mode.value = getNextMode()

  // 发送通知
  sendNotification()

  // 自动开始下一阶段（如果启用）
  if (mode.value === FocusMode.FOCUS && settings.value.autoStartFocus) {
    startSession()
  } else if (mode.value !== FocusMode.FOCUS && settings.value.autoStartBreaks) {
    startSession()
  }
}
```

### 中断恢复流程

当页面关闭或刷新时，会话状态会保存到 localStorage。重新打开时检测并恢复：

```javascript
/**
 * 保存当前运行状态
 */
const persistCurrentState = () => {
  if (state.value === FocusState.IDLE) {
    safeLocalStorageRemove(FOCUS_STORAGE_KEYS.CURRENT)
    return
  }

  const snapshot = timer?.getSnapshot() || {}
  const currentState = {
    mode: mode.value,
    state: state.value,
    duration: snapshot.duration || 0,
    elapsed: snapshot.elapsed || 0,
    startTime: currentSessionStart.value,
    startTimestamp: snapshot.startTimestamp,
    pausedElapsed: snapshot.pausedElapsed || 0,
    sessionCount: sessionCount.value,
    savedAt: Date.now()
  }

  safeLocalStorageSetJSON(FOCUS_STORAGE_KEYS.CURRENT, currentState)
}

/**
 * 检测中断的会话
 */
const checkInterruptedSession = () => {
  const savedState = safeLocalStorageGetJSON(FOCUS_STORAGE_KEYS.CURRENT, null)

  if (!savedState || savedState.state === FocusState.IDLE) {
    return { hasInterrupted: false }
  }

  return { hasInterrupted: true, interruptedState: savedState }
}

/**
 * 恢复中断的会话
 */
const resumeInterruptedSession = (interruptedState) => {
  mode.value = interruptedState.mode
  sessionCount.value = interruptedState.sessionCount || 0
  currentSessionStart.value = interruptedState.startTime

  const snapshot = {
    isRunning: true,
    isPaused: interruptedState.state === FocusState.PAUSED,
    elapsed: interruptedState.elapsed,
    duration: interruptedState.duration,
    startTimestamp: interruptedState.startTimestamp,
    pausedElapsed: interruptedState.pausedElapsed
  }

  const result = timer.restoreFromSnapshot(snapshot)

  if (result === 'overtime') {
    // 会话已超时，记录为中断
    recordInterruptedSession(interruptedState)
    return { success: false, error: 'Session has expired' }
  }

  if (result) {
    state.value = snapshot.isPaused ? FocusState.PAUSED : FocusState.RUNNING
    return { success: true }
  }

  return { success: false, error: 'Failed to restore session' }
}
```

### 中断恢复流程图

```
┌─────────────────────────────────────────────────────────────┐
│                      页面加载                               │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│              checkInterruptedSession()                       │
│              检查 localStorage 中的保存状态                  │
└─────────────────────────────────────────────────────────────┘
                          │
            ┌─────────────┴─────────────┐
            │                           │
            ▼                           ▼
     有中断会话                    无中断会话
            │                           │
            ▼                           ▼
┌─────────────────────┐         ┌─────────────────────┐
│  显示恢复对话框      │         │   正常启动           │
│  用户选择:          │         └─────────────────────┘
│  - 继续             │
│  - 放弃             │
└─────────┬───────────┘
          │
     ┌────┴────┐
     │         │
     ▼         ▼
  继续       放弃
     │         │
     ▼         ▼
resumeInterrupted   discardInterrupted
Session()           Session()
     │                   │
     ▼                   ▼
恢复计时器状态      记录为 INTERRUPTED
     │              清除保存状态
     ▼
继续运行/暂停
```

---

## useRecords.js - 记录管理

### 数据模型

```javascript
// 记录结构
{
  id: string,           // 唯一 ID
  mode: FocusMode,      // 'focus' | 'shortBreak' | 'longBreak'
  startTime: number,    // 开始时间戳
  endTime: number,      // 结束时间戳
  duration: number,     // 计划时长（秒）
  elapsed: number,      // 实际用时（秒）
  completionType: CompletionType  // 完成类型
}
```

### CRUD 操作

```javascript
// src/composables/focus/useRecords.js

// 模块级单例状态
const records = ref([])
let initialized = false

/**
 * 添加记录
 */
const addRecord = (record) => {
  initialize()

  const newRecord = {
    id: record.id || generateId(),
    mode: record.mode || FocusMode.FOCUS,
    startTime: record.startTime || Date.now(),
    endTime: record.endTime || Date.now(),
    duration: record.duration || 0,
    elapsed: record.elapsed || 0,
    completionType: record.completionType || CompletionType.COMPLETED
  }

  records.value.push(newRecord)
  persistRecords()

  return { success: true, data: newRecord }
}

/**
 * 查询记录
 */
const queryRecords = (options = {}) => {
  const {
    limit = 100,
    offset = 0,
    mode = null,
    completionType = null,
    startDate = null,
    endDate = null,
    sortBy = 'startTime',
    sortOrder = 'desc'
  } = options

  let filtered = [...records.value]

  // 按模式过滤
  if (mode) {
    filtered = filtered.filter(r => r.mode === mode)
  }

  // 按完成类型过滤
  if (completionType) {
    filtered = filtered.filter(r => r.completionType === completionType)
  }

  // 按日期范围过滤
  if (startDate) {
    filtered = filtered.filter(r => r.startTime >= startDate)
  }
  if (endDate) {
    filtered = filtered.filter(r => r.startTime <= endDate)
  }

  // 排序
  filtered.sort((a, b) => {
    const aVal = a[sortBy] || 0
    const bVal = b[sortBy] || 0
    return sortOrder === 'asc' ? aVal - bVal : bVal - aVal
  })

  const total = filtered.length

  // 分页
  const paged = filtered.slice(offset, offset + limit)

  return { success: true, data: paged, total }
}
```

### 日期范围查询

```javascript
/**
 * 获取指定日期的记录
 */
const getRecordsByDate = (date) => {
  const targetDate = date instanceof Date ? date : new Date(date)

  // 计算当天的开始和结束时间
  const startOfDay = new Date(targetDate)
  startOfDay.setHours(0, 0, 0, 0)

  const endOfDay = new Date(targetDate)
  endOfDay.setHours(23, 59, 59, 999)

  return queryRecords({
    startDate: startOfDay.getTime(),
    endDate: endOfDay.getTime(),
    limit: 1000
  })
}

/**
 * 获取日期范围内的记录
 */
const getRecordsByDateRange = (start, end) => {
  const startTime = start instanceof Date ? start.getTime() : start
  const endTime = end instanceof Date ? end.getTime() : end

  return queryRecords({
    startDate: startTime,
    endDate: endTime,
    limit: 10000
  })
}
```

### 导入导出

```javascript
/**
 * 导入记录
 */
const importRecords = (importedRecords, options = {}) => {
  const { merge = true } = options

  let imported = 0
  let skipped = 0

  if (!merge) {
    records.value = []  // 替换模式
  }

  const existingIds = new Set(records.value.map(r => r.id))

  for (const record of importedRecords) {
    // 如果是合并模式且 ID 已存在，跳过
    if (merge && record.id && existingIds.has(record.id)) {
      skipped++
      continue
    }

    const newRecord = {
      id: record.id || generateId(),
      mode: record.mode || FocusMode.FOCUS,
      startTime: record.startTime || Date.now(),
      endTime: record.endTime || Date.now(),
      duration: record.duration || 0,
      elapsed: record.elapsed || 0,
      completionType: record.completionType || CompletionType.COMPLETED
    }

    records.value.push(newRecord)
    existingIds.add(newRecord.id)
    imported++
  }

  persistRecords()

  return { success: true, imported, skipped }
}
```

---

## useStats.js - 统计计算

### 基础统计算法

```javascript
// src/composables/focus/useStats.js

/**
 * 计算基础统计数据
 */
const calculateStats = (recordList) => {
  if (!recordList || recordList.length === 0) {
    return {
      totalSessions: 0,
      completedSessions: 0,
      cancelledSessions: 0,
      skippedSessions: 0,
      interruptedSessions: 0,
      totalFocusTime: 0,
      totalBreakTime: 0,
      averageFocusTime: 0,
      completionRate: 0,
      longestStreak: 0
    }
  }

  // 分离专注记录和休息记录
  const focusRecords = recordList.filter(r => r.mode === FocusMode.FOCUS)
  const breakRecords = recordList.filter(r => r.mode !== FocusMode.FOCUS)

  // 按完成类型分类
  const completed = focusRecords.filter(r => r.completionType === CompletionType.COMPLETED)
  const cancelled = focusRecords.filter(r => r.completionType === CompletionType.CANCELLED)
  const skipped = focusRecords.filter(r => r.completionType === CompletionType.SKIPPED)
  const interrupted = focusRecords.filter(r => r.completionType === CompletionType.INTERRUPTED)

  // 计算时间
  const totalFocusTime = focusRecords.reduce((sum, r) => sum + (r.elapsed || 0), 0)
  const totalBreakTime = breakRecords.reduce((sum, r) => sum + (r.elapsed || 0), 0)

  // 平均专注时间（仅计算完成的）
  const completedFocusTime = completed.reduce((sum, r) => sum + (r.elapsed || 0), 0)
  const averageFocusTime = completed.length > 0
    ? Math.round(completedFocusTime / completed.length)
    : 0

  // 完成率
  const completionRate = focusRecords.length > 0
    ? (completed.length / focusRecords.length) * 100
    : 0

  return {
    totalSessions: focusRecords.length,
    completedSessions: completed.length,
    cancelledSessions: cancelled.length,
    skippedSessions: skipped.length,
    interruptedSessions: interrupted.length,
    totalFocusTime,
    totalBreakTime,
    averageFocusTime,
    completionRate: Math.round(completionRate * 10) / 10,
    longestStreak: calculateLongestStreak(completed)
  }
}
```

### 最长连续活跃天数算法

```javascript
/**
 * 计算最长连续活跃天数（GitHub 风格）
 */
const calculateLongestStreak = (completedRecords) => {
  if (completedRecords.length === 0) return 0

  // 提取完成记录的日期（去重）
  const activeDates = new Set()
  for (const record of completedRecords) {
    const date = formatDate(new Date(record.startTime))  // YYYY-MM-DD
    activeDates.add(date)
  }

  // 转换为数组并排序
  const sortedDates = [...activeDates].sort()

  // 计算最长连续天数
  let currentStreak = 1
  let longestStreak = 1

  for (let i = 1; i < sortedDates.length; i++) {
    const prevDate = new Date(sortedDates[i - 1])
    const currDate = new Date(sortedDates[i])
    const diffDays = Math.round((currDate - prevDate) / (1000 * 60 * 60 * 24))

    if (diffDays === 1) {
      // 连续
      currentStreak++
      longestStreak = Math.max(longestStreak, currentStreak)
    } else {
      // 中断
      currentStreak = 1
    }
  }

  return longestStreak
}
```

### 热力图数据生成

```javascript
/**
 * 获取热力图数据（GitHub 贡献图风格）
 */
const getHeatmapData = (options = {}) => {
  const { days = 365 } = options

  const endDate = endOfDay(new Date())
  const startDate = new Date(endDate)
  startDate.setDate(startDate.getDate() - days + 1)
  startDate.setHours(0, 0, 0, 0)

  const result = getRecordsByDateRange(startDate, endDate)
  const recordList = result.data || []

  // 按日期分组，只统计完成的专注记录
  const dailyData = new Map()

  for (const record of recordList) {
    if (record.mode !== FocusMode.FOCUS) continue
    if (record.completionType !== CompletionType.COMPLETED) continue

    const date = formatDate(startOfDay(new Date(record.startTime)))

    if (!dailyData.has(date)) {
      dailyData.set(date, { count: 0, totalTime: 0 })
    }

    const data = dailyData.get(date)
    data.count++
    data.totalTime += record.elapsed || 0
  }

  // 生成完整的日期序列
  const heatmapData = []
  const current = new Date(startDate)

  while (current <= endDate) {
    const dateStr = formatDate(current)
    const data = dailyData.get(dateStr) || { count: 0, totalTime: 0 }

    heatmapData.push({
      date: dateStr,
      count: data.count,
      totalTime: data.totalTime,
      level: getHeatmapLevel(data.count)  // 0-4 等级
    })

    current.setDate(current.getDate() + 1)
  }

  return heatmapData
}

/**
 * 计算热力图等级
 */
const getHeatmapLevel = (count) => {
  if (count === 0) return 0
  if (count <= 2) return 1
  if (count <= 4) return 2
  if (count <= 6) return 3
  return 4
}
```

### 每小时分布计算

```javascript
/**
 * 获取按小时分布（用于分析最佳学习时段）
 */
const getHourlyDistribution = (options = {}) => {
  const { days = 30 } = options

  const endDate = endOfDay(new Date())
  const startDate = new Date(endDate)
  startDate.setDate(startDate.getDate() - days + 1)

  const result = getRecordsByDateRange(startDate, endDate)
  const recordList = result.data || []

  // 初始化 24 小时数据
  const hourlyData = Array.from({ length: 24 }, () => ({
    sessions: 0,
    completedSessions: 0,
    totalTime: 0
  }))

  for (const record of recordList) {
    if (record.mode !== FocusMode.FOCUS) continue

    const hour = new Date(record.startTime).getHours()
    hourlyData[hour].sessions++
    hourlyData[hour].totalTime += record.elapsed || 0

    if (record.completionType === CompletionType.COMPLETED) {
      hourlyData[hour].completedSessions++
    }
  }

  return hourlyData.map((data, hour) => ({
    hour,
    ...data
  }))
}
```

---

## 完整使用示例

```javascript
// 使用番茄钟系统
const {
  // 状态
  state, mode, elapsed, remaining, progress,
  isRunning, isPaused, isIdle,

  // 操作
  start, pause, resume, cancel, skip,

  // 设置
  settings, updateSettings,

  // 中断恢复
  checkInterruptedSession, resumeInterruptedSession,

  // 统计
  todayStats, weekStats, getHeatmapData,

  // 记录
  records, queryRecords, exportData, importData
} = useFocus()

// 检查是否有中断的会话
const { hasInterrupted, interruptedState } = checkInterruptedSession()
if (hasInterrupted) {
  // 显示恢复对话框
  if (confirm('检测到未完成的会话，是否恢复？')) {
    resumeInterruptedSession(interruptedState)
  } else {
    discardInterruptedSession(interruptedState)
  }
}

// 开始专注
start()

// 查看今日统计
console.log(todayStats.value)
// => { completedSessions: 5, totalFocusTime: 7500, completionRate: 83.3, ... }

// 获取热力图数据
const heatmap = getHeatmapData({ days: 90 })
// => [{ date: '2026-01-01', count: 3, level: 2 }, ...]

// 导出数据
exportData('json', { download: true, includeStats: true })
```

---

## 相关文档

- [[Architecture]] - 架构概览
- [[Developer-Console#focus]] - swm_dev.focus API
- [[Data-Flow-And-State]] - 数据流与状态管理
