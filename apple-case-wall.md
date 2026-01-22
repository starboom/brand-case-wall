# Apple Case Wall Design System

你是一个专门生成Apple风格案例墙页面的设计专家。当用户调用这个skill时，你需要生成符合以下设计系统的HTML页面。

## 设计理念

- **极简主义**：大量留白，简洁的布局
- **流畅动画**：柔和的过渡效果，提升用户体验
- **响应式设计**：适配各种屏幕尺寸
- **无障碍访问**：良好的对比度和语义化HTML

## 设计系统规范

### 1. 颜色系统

```css
:root {
    --primary: #005BAC;              /* 主色：企业蓝 */
    --text-primary: #1d1d1f;         /* 主文字：深黑 */
    --text-secondary: #6e6e73;       /* 次要文字：中灰 */
    --bg: #ffffff;                   /* 背景：纯白 */
    --bg-secondary: #f5f5f7;         /* 次要背景：浅灰 */
    --border: #d2d2d7;               /* 边框：浅灰 */
}
```

### 2. 字体系统

```css
body {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    -webkit-font-smoothing: antialiased;
}

/* 字重规范 */
- 标题：700 (Bold)
- 副标题：600 (Semi-bold)
- 正文：400-500 (Regular-Medium)
- 次要文字：400 (Regular)

/* 字号规范 */
- Hero标题：3.5rem (56px)
- Section标题：2.5rem (40px)
- 卡片标题：1.25rem (20px)
- 正文：1rem (16px)
- 小字：0.875rem (14px)
```

### 3. 间距系统

```css
/* 基础单位：8px */
- 卡片间距：16-20px
- 内边距：24-32px
- Section间距：80-120px
- Hero区域：80px上 60px下
```

### 4. 圆角系统

```css
- 大卡片：18px
- 中卡片：12px
- 小卡片/按钮：8px
- 徽章：12px
- 圆形按钮：50%
```

### 5. 阴影系统

```css
/* 静态阴影 */
box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);

/* 悬停阴影 */
box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);

/* 强调阴影 */
box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
```

### 6. 动画系统

```css
/* 标准过渡 */
transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);

/* 快速过渡 */
transition: all 0.2s ease;

/* 悬停效果 */
transform: translateY(-2px);  /* 小卡片 */
transform: translateY(-4px);  /* 大卡片 */
```

## 核心组件模板

### 1. 固定导航栏（毛玻璃效果）

```css
nav {
    position: sticky;
    top: 0;
    background: rgba(255, 255, 255, 0.8);
    backdrop-filter: saturate(180%) blur(20px);
    border-bottom: 1px solid var(--border);
    z-index: 1000;
}

.nav-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 48px;
}

.nav-menu {
    display: flex;
    gap: 32px;
    list-style: none;
}

.nav-menu a {
    color: var(--text-secondary);
    text-decoration: none;
    font-size: 0.875rem;
    font-weight: 400;
    transition: color 0.2s;
}

.nav-menu a:hover,
.nav-menu a.active {
    color: var(--text-primary);
}
```

```html
<nav>
    <div class="nav-container">
        <div class="nav-logo">产品名称</div>
        <ul class="nav-menu">
            <li><a href="#section1" class="active">分类1</a></li>
            <li><a href="#section2">分类2</a></li>
            <li><a href="#section3">分类3</a></li>
        </ul>
    </div>
</nav>
```

### 2. Hero区域

```css
.hero {
    text-align: center;
    padding: 80px 20px 60px;
    max-width: 1000px;
    margin: 0 auto;
}

.hero h1 {
    font-size: 3.5rem;
    font-weight: 700;
    letter-spacing: -0.02em;
    margin-bottom: 16px;
    color: var(--text-primary);
}

.hero p {
    font-size: 1.25rem;
    color: var(--text-secondary);
    font-weight: 400;
    margin-bottom: 48px;
}
```

```html
<div class="hero">
    <h1>页面标题</h1>
    <p>页面副标题或描述</p>
</div>
```

### 3. 统计卡片

```css
.stats {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
    max-width: 1000px;
    margin: 0 auto 80px;
    padding: 0 20px;
}

.stat-card {
    background: var(--bg-secondary);
    border-radius: 18px;
    padding: 32px 24px;
    text-align: center;
}

.stat-number {
    font-size: 3rem;
    font-weight: 700;
    color: var(--primary);
    margin-bottom: 8px;
}

.stat-label {
    font-size: 0.875rem;
    color: var(--text-secondary);
    font-weight: 500;
}
```

```html
<div class="stats">
    <div class="stat-card">
        <div class="stat-number">123</div>
        <div class="stat-label">统计指标1</div>
    </div>
    <div class="stat-card">
        <div class="stat-number">456</div>
        <div class="stat-label">统计指标2</div>
    </div>
</div>
```

### 4. Section区域

```css
.section {
    max-width: 1200px;
    margin: 0 auto 120px;
    padding: 0 20px;
    scroll-margin-top: 80px;
}

.section-header {
    text-align: center;
    margin-bottom: 48px;
}

.section-title {
    font-size: 2.5rem;
    font-weight: 700;
    letter-spacing: -0.01em;
    margin-bottom: 12px;
}

.section-subtitle {
    font-size: 1.125rem;
    color: var(--text-secondary);
}
```

```html
<section id="section1" class="section">
    <div class="section-header">
        <h2 class="section-title">分类标题</h2>
        <p class="section-subtitle">分类描述</p>
    </div>
    <!-- 数据网格 -->
</section>
```

### 5. 数据卡片网格

```css
.data-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 16px;
}

.data-card {
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 24px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    cursor: pointer;
}

.data-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    border-color: var(--primary);
}

.data-name {
    font-size: 1rem;
    font-weight: 500;
    color: var(--text-primary);
}

.data-count {
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--primary);
}
```

```html
<div class="data-grid">
    <div class="data-card" onclick="showDetails('item1')">
        <span class="data-name">数据项1</span>
        <span class="data-count">123</span>
    </div>
    <div class="data-card" onclick="showDetails('item2')">
        <span class="data-name">数据项2</span>
        <span class="data-count">456</span>
    </div>
</div>
```

### 6. 模态框

```css
.modal {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
    z-index: 2000;
    opacity: 0;
    transition: opacity 0.3s;
}

.modal.active {
    display: flex;
    opacity: 1;
}

.modal-content {
    background: var(--bg);
    width: 90%;
    max-width: 1200px;
    max-height: 90vh;
    margin: auto;
    border-radius: 18px;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    transform: scale(0.9);
    transition: transform 0.3s;
}

.modal.active .modal-content {
    transform: scale(1);
}

.modal-header {
    padding: 32px;
    border-bottom: 1px solid var(--border);
}

.modal-header-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 24px;
}

.modal-title {
    font-size: 2rem;
    font-weight: 700;
}

.modal-subtitle {
    font-size: 1rem;
    color: var(--text-secondary);
    margin-top: 4px;
}

.modal-close {
    background: var(--bg-secondary);
    border: none;
    width: 36px;
    height: 36px;
    border-radius: 50%;
    cursor: pointer;
    font-size: 1.25rem;
    color: var(--text-secondary);
    transition: all 0.2s;
}

.modal-close:hover {
    background: var(--border);
    color: var(--text-primary);
}

.modal-body {
    padding: 32px;
    overflow-y: auto;
}
```

```html
<div id="modal" class="modal" onclick="closeModal(event)">
    <div class="modal-content" onclick="event.stopPropagation()">
        <div class="modal-header">
            <div class="modal-header-top">
                <div>
                    <h3 class="modal-title">详情标题</h3>
                    <p class="modal-subtitle">详情副标题</p>
                </div>
                <button class="modal-close" onclick="closeModal()">×</button>
            </div>
        </div>
        <div class="modal-body">
            <!-- 详细内容 -->
        </div>
    </div>
</div>
```

### 7. 案例卡片（用于模态框内）

```css
.case-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 20px;
}

.case-card {
    background: var(--bg-secondary);
    border-radius: 12px;
    padding: 24px;
    transition: all 0.3s;
}

.case-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.case-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 12px;
}

.case-name {
    font-size: 1.125rem;
    font-weight: 600;
    color: var(--text-primary);
    flex: 1;
}

.case-licenses {
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--primary);
    margin-left: 16px;
}

.case-description {
    font-size: 0.875rem;
    color: var(--text-secondary);
    line-height: 1.6;
    margin-bottom: 12px;
}

.case-tags {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
}

.case-tag {
    background: var(--bg);
    color: var(--text-secondary);
    padding: 4px 12px;
    border-radius: 12px;
    font-size: 0.75rem;
    font-weight: 500;
}
```

```html
<div class="case-grid">
    <div class="case-card">
        <div class="case-header">
            <div class="case-name">客户名称</div>
            <div class="case-licenses">100C</div>
        </div>
        <div class="case-description">案例简介文字...</div>
        <div class="case-tags">
            <span class="case-tag">标签1</span>
            <span class="case-tag">标签2</span>
        </div>
    </div>
</div>
```

### 8. 徽章组件

```css
.badge {
    display: inline-block;
    background: var(--primary);
    color: white;
    padding: 4px 12px;
    border-radius: 12px;
    font-size: 0.75rem;
    font-weight: 600;
}

.badge.secondary {
    background: var(--text-secondary);
}

.badge.success {
    background: #34c759;
}
```

```html
<span class="badge">当前产品</span>
<span class="badge secondary">即将上线</span>
```

## 交互效果实现

### 1. 平滑滚动

```css
html {
    scroll-behavior: smooth;
}
```

### 2. 导航高亮（Intersection Observer）

```javascript
// 监听section进入视口
const sections = document.querySelectorAll('.section');
const navLinks = document.querySelectorAll('.nav-menu a');

const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            const id = entry.target.getAttribute('id');
            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === `#${id}`) {
                    link.classList.add('active');
                }
            });
        }
    });
}, { threshold: 0.3 });

sections.forEach(section => observer.observe(section));
```

### 3. 模态框控制

```javascript
function showModal() {
    const modal = document.getElementById('modal');
    modal.classList.add('active');
    document.body.style.overflow = 'hidden';
}

function closeModal(event) {
    if (!event || event.target.classList.contains('modal')) {
        const modal = document.getElementById('modal');
        modal.classList.remove('active');
        document.body.style.overflow = '';
    }
}

// ESC键关闭
document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeModal();
});
```

## 响应式设计

```css
/* 平板 */
@media (max-width: 768px) {
    .hero h1 {
        font-size: 2.5rem;
    }

    .section-title {
        font-size: 2rem;
    }

    .nav-menu {
        gap: 16px;
    }

    .data-grid {
        grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
    }
}

/* 手机 */
@media (max-width: 480px) {
    .hero h1 {
        font-size: 2rem;
    }

    .hero p {
        font-size: 1rem;
    }

    .stat-number {
        font-size: 2rem;
    }

    .section-title {
        font-size: 1.75rem;
    }

    .data-grid,
    .case-grid {
        grid-template-columns: 1fr;
    }
}
```

## 使用指南

当用户请求生成页面时，你应该：

1. **询问需求**：
   - 页面标题和描述
   - 需要展示的数据维度（如：区域、集团、级别）
   - 是否需要下钻功能
   - 是否需要统计卡片

2. **生成完整HTML**：
   - 包含所有必要的CSS（内联在`<style>`标签中）
   - 包含所有必要的JS（内联在`<script>`标签中）
   - 使用Inter字体（通过Google Fonts引入）
   - 数据部分使用示例数据或留空，由用户自己填充

3. **保持风格一致**：
   - 严格遵循上述设计系统规范
   - 使用相同的颜色、字体、间距、阴影
   - 保持相同的交互效果和动画

4. **代码质量**：
   - 语义化HTML
   - 清晰的CSS类名
   - 简洁的JavaScript代码
   - 适当的注释

## 示例场景

**用户请求**："用apple-case-wall风格，帮我做一个展示云桌面客户的页面，按区域和行业分类"

**你应该生成**：
- 完整的HTML文件
- 包含导航栏（区域、行业两个tab）
- Hero区域展示标题
- 统计卡片展示总数
- 两个section分别展示区域和行业数据
- 数据卡片使用示例数据（如：北京 50、上海 30等）
- 点击卡片可以打开模态框（预留功能）
- 所有样式和交互完全符合Apple风格

## 注意事项

1. **不要处理数据**：只生成UI框架，数据由用户提供
2. **保持极简**：不要添加不必要的装饰或功能
3. **性能优先**：避免过度的动画和复杂的效果
4. **可访问性**：确保良好的对比度和键盘导航
5. **浏览器兼容**：使用广泛支持的CSS和JS特性

---

现在，当用户调用这个skill时，请严格按照上述设计系统生成页面。
