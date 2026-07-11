# WebNav Hub — 精选网址导航

> 一个纯静态、零依赖、即开即用的中文网址导航页面。

WebNav Hub 是一个单文件（`index.html`）网址导航站，收录了 AI 搜索、托管社交、实用工具、科技资讯、云存储、电子邮箱等六大分类共 **150+** 个精选网站。无需构建工具、无需后端服务，双击即可在浏览器中打开运行。

---

## 目录

- [特性](#特性)
- [技术栈](#技术栈)
- [项目结构](#项目结构)
- [快速开始](#快速开始)
- [使用指南](#使用指南)
- [自定义配置](#自定义配置)
  - [添加网站](#添加网站)
  - [添加分类](#添加分类)
  - [修改主题色](#修改主题色)
  - [修改字体](#修改字体)
- [功能详解](#功能详解)
- [响应式适配](#响应式适配)
- [无障碍支持](#无障碍支持)
- [浏览器兼容性](#浏览器兼容性)
- [部署方式](#部署方式)
- [许可证](#许可证)

---

## 特性

- **零依赖** — 单个 HTML 文件，不依赖任何框架或构建工具
- **深色主题** — 精心设计的暗色界面，琥珀 + 紫罗兰 + 青色三色调色板
- **动态背景** — 三个浮动光球营造氛围感
- **实时搜索** — 前端即时过滤，输入即筛选
- **分类导航** — 顶部胶囊式分类标签，点击平滑滚动 + 滚动联动高亮
- **卡片动画** — 入场交错动画、悬停浮起、光泽扫过、渐变边框光晕
- **响应式布局** — 自动适配桌面、平板、手机
- **无障碍** — 语义化 HTML、ARIA 标签、`prefers-reduced-motion` 支持
- **CDN 资源** — 仅通过 CDN 加载 Google Fonts 和 Font Awesome 图标库

## 技术栈

| 类别 | 技术 |
|------|------|
| 结构 | 原生 HTML5 |
| 样式 | 内联 CSS（CSS 自定义属性 / 设计令牌） |
| 交互 | 原生 JavaScript（无框架） |
| 字体 | [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk)（Google Fonts CDN） |
| 图标 | [Font Awesome 7.3.0](https://fontawesome.com/)（jsDelivr CDN） |
| 构建工具 | 无 — 纯静态文件 |

## 项目结构

```
net/
├── index.html      # 全部代码（HTML + CSS + JS + 数据）
└── README.md       # 本文档
```

## 快速开始

### 方式一：直接打开

双击 `index.html` 文件，在浏览器中即可打开。

### 方式二：本地服务器

```bash
# Python
python -m http.server 3000

# Node.js (npx)
npx serve -p 3000

# Bun
bunx serve -p 3000
```

然后访问 [http://localhost:3000](http://localhost:3000)。

> 推荐使用本地服务器方式打开，以确保 CDN 资源正常加载。

## 使用指南

### 搜索

在顶部搜索框中输入关键词，页面会实时过滤所有网站卡片。支持模糊匹配网站名称。点击右侧的 ✕ 按钮可清除搜索。

### 分类导航

点击顶部分类标签可平滑滚动到对应分类区域。滚动页面时，当前可见分类的标签会自动高亮，并在导航栏中自动居中。

### 返回顶部

向下滚动超过 500px 后，右下角会出现返回顶部按钮，点击平滑滚动回页面顶部。

## 自定义配置

所有配置都在 `index.html` 文件内完成。

### 添加网站

在 `<script>` 标签内的 `DATA` 数组中，找到对应分类，按以下格式添加一行：

```javascript
{ id: "ai-search", title: "Ai搜索", icon: "fa-solid fa-robot", links: [
  // 已有网站...
  ["https://example.com/", "fa-solid fa-globe", "网站名称"],  // ← 新增
]},
```

格式为 `[网址, Font Awesome 图标类名, 显示名称]`。

### 添加分类

在 `DATA` 数组末尾添加新的分类对象：

```javascript
{ id: "design", title: "设计灵感", icon: "fa-solid fa-palette", links: [
  ["https://dribbble.com/", "fa-brands fa-dribbble", "Dribbble"],
  ["https://behance.net/", "fa-brands fa-behance", "Behance"],
]},
```

| 字段 | 说明 |
|------|------|
| `id` | 唯一标识符，用于锚点跳转 |
| `title` | 分类显示名称 |
| `icon` | Font Awesome 图标类名 |
| `links` | 网站数组，每项为 `[url, icon, name]` |

### 修改主题色

在 `<style>` 标签顶部的 `:root` 选择器中修改 CSS 自定义属性：

```css
:root {
  --bg: #08080c;          /* 页面背景色 */
  --bg-2: #0e0e16;        /* 次级背景色（页脚） */
  --surface: rgba(20,20,30,0.6);   /* 卡片背景 */
  --surface-2: rgba(28,28,42,0.75); /* 卡片悬停背景 */
  --border: rgba(255,255,255,0.07); /* 边框色 */
  --text: #eaeaef;        /* 主文字色 */
  --text-2: #a0a0b0;      /* 次文字色 */
  --text-3: #60607a;      /* 弱文字色 */
  --amber: #ff9500;       /* 品牌主色（琥珀） */
  --amber-2: #ffb84d;     /* 品牌主色亮 */
  --violet: #7c5cff;      /* 强调色（紫罗兰） */
  --violet-2: #a78bfa;    /* 强调色亮 */
  --cyan: #22d3ee;        /* 辅助色（青） */
  --radius: 16px;         /* 圆角大小 */
  --maxw: 1320px;         /* 最大内容宽度 */
}
```

### 修改字体

替换 `<head>` 中的 Google Fonts 链接和 `body` 的 `font-family`：

```html
<!-- head 中 -->
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@400;500;600;700&display=swap" rel="stylesheet" />
```

```css
/* style 中 */
body {
  font-family: "YourFont", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}
```

## 功能详解

### 数据驱动渲染

页面内容完全由 `DATA` 数组驱动。JavaScript 在页面加载时遍历数据，动态生成分类导航、分类区域和网站卡片。添加或删除数据条目后刷新页面即可生效。

### 搜索过滤

- 输入即时触发 `input` 事件
- 对所有卡片的 `data-name` 属性进行小写模糊匹配
- 匹配的卡片保持显示，不匹配的卡片先播放淡出动画再 `display: none`
- 无匹配结果时显示"没有找到匹配的网站"提示
- 空分类区域自动隐藏

### 滚动联动

- 使用 `requestAnimationFrame` + `passive` 滚动监听，保证滚动性能
- 检测当前可视区域内的分类，自动高亮对应导航标签
- 高亮标签自动滚动到导航栏中心位置
- 滚动超过 500px 时显示返回顶部按钮

### 动画系统

| 动画 | 触发条件 | 说明 |
|------|----------|------|
| 光球浮动 | 自动 | 三个不同颜色的模糊光球，各自不同周期的浮动动画 |
| 卡片入场 | 页面加载 | 按索引交错延迟，`translateY` + `scale` 弹性入场 |
| 分类标题入场 | 页面加载 | 按索引交错延迟的淡入上滑 |
| 卡片悬停 | 鼠标悬停 | 上浮 + 缩放 + 渐变边框光晕 + 光泽扫过 |
| 图标悬停 | 鼠标悬停 | 缩放 + 旋转 + 发光阴影 |
| 品牌图标悬停 | 鼠标悬停 | 旋转 + 光泽扫过 |

## 响应式适配

| 断点 | 适配内容 |
|------|----------|
| `> 768px` | 桌面布局，完整显示品牌文字、分类图标、多列卡片网格 |
| `≤ 768px` | 隐藏品牌文字，分类标签左对齐横向滚动，隐藏分类图标，缩小卡片和图标尺寸 |
| `≤ 400px` | 进一步缩小卡片最小宽度和图标尺寸 |
| `prefers-reduced-motion` | 禁用所有动画和过渡，仅保留功能 |

卡片网格使用 `repeat(auto-fill, minmax(clamp(...), 1fr))` 实现自适应列数，无需媒体查询即可在不同宽度下自动排列。

## 无障碍支持

- 语义化 HTML 结构（`<nav>`、`<main>`、`<section>`、`<footer>`）
- 所有交互元素带 `aria-label` 属性
- 搜索框带 `autocomplete="off"` 防止干扰
- 卡片链接使用 `target="_blank" rel="noopener noreferrer"` 安全打开
- 尊重 `prefers-reduced-motion` 用户偏好
- 文本选区高亮色与品牌色一致

## 浏览器兼容性

| 浏览器 | 最低版本 |
|--------|----------|
| Chrome / Edge | 88+ |
| Firefox | 87+ |
| Safari | 14+ |

需要支持以下现代 CSS 特性：
- CSS 自定义属性（CSS Variables）
- `backdrop-filter`（毛玻璃效果）
- `clamp()` 函数
- CSS Grid with `auto-fill`
- `scroll-behavior: smooth`

## 部署方式

### 静态托管平台

将 `index.html` 上传到任意静态托管平台即可：

- **GitHub Pages** — 推送到仓库，启用 Pages 服务
- **Vercel** — `vercel deploy` 或连接 Git 仓库
- **Netlify** — 拖拽 `index.html` 到 Netlify Drop
- **Cloudflare Pages** — 连接 Git 仓库或直接上传

### 自有服务器

将 `index.html` 放入 Web 服务器的根目录或子目录即可。支持 Nginx、Apache、Caddy 等任何 Web 服务器。

### CDN 加速

由于仅依赖两个 CDN 资源（Google Fonts 和 Font Awesome），建议配合 CDN 使用以获得最佳加载速度。可使用 [Cloudflare](https://www.cloudflare.com/) 免费 CDN。

## 许可证

本项目为个人使用，未指定开源许可证。收录的网站链接版权归原作者所有。
