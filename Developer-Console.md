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

```mermaid
flowchart TB
    subgraph HelpIndexJS["help/index.js<br/>(帮助系统核心)"]
        createHelpSystem["createHelpSystem(): 创建帮助系统"]
        preloadMetadata["preloadMetadata(): 预加载 JSDoc 元数据"]
        injectModuleHelp["injectModuleHelp(): 为每个模块注入 help() 方法"]
    end

    subgraph IntrospectionJS["introspection.js<br/>(运行时反射)"]
        introspect["introspect(obj)"]
        extractSignature["extractSignature(fn)"]
        isVueRef["isVueRef(value)"]
        summarizeValue["summarizeValue(value)"]
    end

    subgraph FormatterJS["formatter.js<br/>(格式化输出)"]
        printOverview["printOverview()"]
        printModuleDetail["printModuleDetail()"]
        ConsoleBuilder["ConsoleBuilder"]
        STYLES["STYLES (颜色定义)"]
    end

    HelpIndexJS --> IntrospectionJS
    HelpIndexJS --> FormatterJS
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
