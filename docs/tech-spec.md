# 技术规范

## 技术栈
- **前端**：纯 HTML5 + CSS3 + ES6 JavaScript
- **存储**：localStorage
- **部署**：GitHub Pages
- **依赖**：零依赖

## 浏览器兼容
- Chrome 90+
- Safari 14+
- Edge 90+
- 移动端浏览器（iOS Safari, Android Chrome）

## 代码规范

### HTML
- 语义化标签
- 单文件包含所有页面结构

### CSS
- 使用 CSS 自定义属性（变量）管理主题色
- Flexbox + Grid 布局
- Media queries 实现响应式
- 类名使用 kebab-case

### JavaScript
- 严格模式 `'use strict'`
- 函数命名 camelCase
- 所有 DOM 操作集中在 `DOMContentLoaded` 后
- 数据读写通过统一的数据管理模块
- 事件委托减少事件监听器

## 数据存储

### 存储键名
`dailyCheckinApp`

### 数据结构
```json
{
  "version": 1,
  "checkins": {
    "YYYY-MM-DD": {
      "items": { "打卡项名": true/false },
      "reasons": { "打卡项名": "原因" },
      "reflection": "复盘文字",
      "reading": { "books": [{"title": "", "thought": ""}] }
    }
  },
  "checkinItems": [
    {"id": "", "label": "", "icon": "", "hasReason": false, "isReading": false}
  ],
  "goals": {
    "weekly": { "YYYY-WNN": {"goals": [{"text":"","reward":"","done":false}]} },
    "monthly": { "YYYY-MM": {"goals": [{"text":"","reward":"","done":false}]} }
  },
  "quotes": ["金句数组"]
}
```

## 文件结构
```
/
├── index.html      ← 主应用
├── CLAUDE.md       ← AI 指引
├── docs/           ← 文档
├── devlog/         ← 开发日志
└── README.md       ← 说明
```
