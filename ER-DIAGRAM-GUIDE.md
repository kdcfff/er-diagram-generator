# ER图标准绘制指南与自动布局实现

## 📋 目录

- [ER图标准规范](#er图标准规范)
- [Chen Notation详解](#chen-notation详解)
- [自动布局技术方案](#自动布局技术方案)
- [实现步骤](#实现步骤)
- [完整示例](#完整示例)
- [最佳实践](#最佳实践)

---

## ER图标准规范

### 什么是ER图？

实体关系图（Entity-Relationship Diagram，简称ER图）是数据库设计中用于描述实体、属性和关系的概念模型图。由Peter Chen于1976年提出。

### 为什么需要标准化？

1. **学术规范**：符合数据库设计的学术标准
2. **沟通效率**：团队成员理解一致
3. **文档质量**：专业的技术文档
4. **可维护性**：清晰的视觉表达

---

## Chen Notation详解

Chen notation是最经典的ER图表示法，使用不同的几何形状表示不同的概念。

### 基本元素

| 元素 | 形状 | 说明 | 示例 |
|------|------|------|------|
| **实体** | 矩形 | 表示数据库中的表 | `users`, `orders` |
| **关系** | 菱形 | 表示实体之间的联系 | `belongs_to`, `has_many` |
| **属性** | 椭圆 | 表示实体或关系的属性 | `name`, `email` |
| **主键** | 下划线椭圆 | 表示唯一标识符 | <u>id</u> |

### 关系基数标注

基数（Cardinality）表示实体之间的数量关系：

- **1** - 一（One）
- **N** - 多（Many）
- **M:N** - 多对多（Many-to-Many）

#### 关系类型示例

**1. 一对一（1:1）**
```
[User] ←(1)—— has_profile ——(1)→ [Profile]
一个用户有一个档案
```

**2. 一对多（1:N）**
```
[Category] ←(1)—— contains ——(N)→ [Product]
一个分类包含多个产品
```

**3. 多对多（M:N）**
```
[Student] ←(M)—— enrolls ——(N)→ [Course]
多个学生选修多门课程
关系属性：grade（成绩）, semester（学期）
```

### 关系属性

多对多关系可以有自己的属性，这些属性附加在关系菱形上：

```
[Paper] ←(M)—— contains{question_order, question_score} ——(N)→ [Question]
```

---

## 自动布局技术方案

### 为什么需要自动布局？

手动布局ER图存在的问题：
1. ❌ 节点容易重叠
2. ❌ 连线交叉混乱
3. ❌ 难以维护和更新
4. ❌ 不同屏幕尺寸适配困难

### 技术选型对比

| 库 | 算法 | 优点 | 缺点 | 推荐度 |
|----|------|------|------|--------|
| **ELK.js** | Layered (Sugiyama) | 专业、功能强大、避免重叠 | 体积较大 | ⭐⭐⭐⭐⭐ |
| **Dagre** | Layered | 轻量、简单 | 功能较少 | ⭐⭐⭐⭐ |
| **D3-force** | 力导向 | 动态效果好 | 不适合层次结构 | ⭐⭐⭐ |
| **Cytoscape.js** | 多种算法 | 功能全面 | 学习曲线陡 | ⭐⭐⭐⭐ |

### 推荐方案：ELK.js

**Eclipse Layout Kernel (ELK)** 是专业的图形布局引擎，特别适合ER图。

#### 核心特性

1. **Layered算法**：基于Sugiyama方法，适合有向图
2. **自动避免重叠**：智能计算节点位置
3. **正交路由**：连线采用直角转弯，清晰美观
4. **交叉最小化**：减少连线交叉
5. **可配置性强**：丰富的布局参数

#### 安装方式

```html
<!-- CDN引入 -->
<script src="https://unpkg.com/elkjs@0.9.3/lib/elk.bundled.js"></script>
```

```bash
# NPM安装
npm install elkjs
```

---

## 实现步骤

### Step 1: 定义数据结构

```javascript
const graphData = {
    id: "root",
    layoutOptions: {
        'elk.algorithm': 'layered',           // 使用分层算法
        'elk.direction': 'RIGHT',             // 布局方向：从左到右
        'elk.spacing.nodeNode': '100',        // 节点间距
        'elk.layered.spacing.nodeNodeBetweenLayers': '120', // 层间距
        'elk.spacing.edgeNode': '50',         // 边与节点间距
        'elk.edgeRouting': 'ORTHOGONAL'       // 正交路由
    },
    children: [
        // 实体节点
        { 
            id: 'users', 
            width: 120, 
            height: 60, 
            labels: [{text: 'users\n用户表'}] 
        },
        { 
            id: 'orders', 
            width: 120, 
            height: 60, 
            labels: [{text: 'orders\n订单表'}] 
        },
        
        // 关系节点（菱形）
        { 
            id: 'rel_places', 
            width: 80, 
            height: 80, 
            labels: [{text: 'places'}] 
        }
    ],
    edges: [
        // 连接关系
        { id: 'e1', sources: ['users'], targets: ['rel_places'] },
        { id: 'e2', sources: ['rel_places'], targets: ['orders'] }
    ]
};
```

### Step 2: 执行布局计算

```javascript
const elk = new ELK();

elk.layout(graphData)
    .then(layout => {
        // layout包含计算后的坐标
        renderDiagram(layout);
    })
    .catch(console.error);
```

### Step 3: 渲染SVG

```javascript
function renderDiagram(layout) {
    const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
    svg.setAttribute('width', layout.width + 100);
    svg.setAttribute('height', layout.height + 100);

    // 绘制边
    layout.edges.forEach(edge => {
        const path = document.createElementNS('http://www.w3.org/2000/svg', 'path');
        const section = edge.sections[0];
        
        let d = `M ${section.startPoint.x} ${section.startPoint.y}`;
        if (section.bendPoints) {
            section.bendPoints.forEach(bp => {
                d += ` L ${bp.x} ${bp.y}`;
            });
        }
        d += ` L ${section.endPoint.x} ${section.endPoint.y}`;
        
        path.setAttribute('d', d);
        path.setAttribute('stroke', '#8c8c8c');
        path.setAttribute('stroke-width', '1.5');
        path.setAttribute('fill', 'none');
        svg.appendChild(path);
    });

    // 绘制节点
    layout.children.forEach(node => {
        const isRelationship = node.id.startsWith('rel_');
        
        if (isRelationship) {
            // 绘制菱形
            const cx = node.x + node.width / 2;
            const cy = node.y + node.height / 2;
            const w = node.width / 2;
            const h = node.height / 2;
            
            const diamond = document.createElementNS('http://www.w3.org/2000/svg', 'polygon');
            diamond.setAttribute('points', 
                `${cx},${cy-h} ${cx+w},${cy} ${cx},${cy+h} ${cx-w},${cy}`);
            diamond.setAttribute('fill', 'white');
            diamond.setAttribute('stroke', '#52c41a');
            diamond.setAttribute('stroke-width', '2');
            svg.appendChild(diamond);
        } else {
            // 绘制矩形
            const rect = document.createElementNS('http://www.w3.org/2000/svg', 'rect');
            rect.setAttribute('x', node.x);
            rect.setAttribute('y', node.y);
            rect.setAttribute('width', node.width);
            rect.setAttribute('height', node.height);
            rect.setAttribute('rx', 2);
            rect.setAttribute('fill', 'white');
            rect.setAttribute('stroke', '#1890ff');
            rect.setAttribute('stroke-width', '2');
            svg.appendChild(rect);
        }
        
        // 添加文本标签
        const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
        text.setAttribute('x', node.x + node.width / 2);
        text.setAttribute('y', node.y + node.height / 2);
        text.setAttribute('text-anchor', 'middle');
        text.textContent = node.labels[0].text.split('\n')[0];
        svg.appendChild(text);
    });

    document.body.appendChild(svg);
}
```

### Step 4: 添加基数标注

```javascript
function addCardinality(svg, edge, cardinality, position) {
    const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
    const point = position === 'start' 
        ? edge.sections[0].startPoint 
        : edge.sections[0].endPoint;
    
    text.setAttribute('x', point.x + (position === 'start' ? -15 : 10));
    text.setAttribute('y', point.y - 5);
    text.setAttribute('fill', '#f5222d');
    text.setAttribute('font-weight', '600');
    text.textContent = cardinality;
    svg.appendChild(text);
}
```

---

## 完整示例

### HTML模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>ER图自动布局示例</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: #f0f2f5;
            padding: 24px;
        }
        
        .container {
            max-width: 100%;
            background: white;
            border-radius: 2px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.09);
            padding: 24px;
        }
        
        .diagram-container {
            border: 1px solid #d9d9d9;
            overflow: auto;
            max-height: 800px;
        }
        
        .entity {
            fill: white;
            stroke: #1890ff;
            stroke-width: 2;
            cursor: pointer;
        }
        
        .entity:hover {
            stroke-width: 3;
        }
        
        .relationship {
            fill: white;
            stroke: #52c41a;
            stroke-width: 2;
        }
        
        .relationship.m-n {
            fill: #fff7e6;
            stroke: #fa8c16;
            stroke-width: 3;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>ER图示例</h1>
        <div class="diagram-container" id="diagram"></div>
    </div>
    
    <script src="https://unpkg.com/elkjs@0.9.3/lib/elk.bundled.js"></script>
    <script src="er-diagram.js"></script>
</body>
</html>
```

---

## 最佳实践

### 1. 布局参数调优

```javascript
layoutOptions: {
    'elk.algorithm': 'layered',
    'elk.direction': 'RIGHT',              // RIGHT, DOWN, LEFT, UP
    'elk.spacing.nodeNode': '100',         // 节点间距：80-120
    'elk.layered.spacing.nodeNodeBetweenLayers': '120', // 层间距：100-150
    'elk.spacing.edgeNode': '50',          // 边距：40-60
    'elk.spacing.edgeEdge': '30',          // 边间距：20-40
    'elk.layered.nodePlacement.strategy': 'NETWORK_SIMPLEX', // 节点放置策略
    'elk.layered.crossingMinimization.strategy': 'LAYER_SWEEP', // 交叉最小化
    'elk.edgeRouting': 'ORTHOGONAL'        // 边路由：ORTHOGONAL, POLYLINE
}
```

### 2. 性能优化

- **大型图表**（>50个节点）：考虑分模块展示
- **懒加载**：按需加载不同模块
- **缓存布局结果**：避免重复计算

### 3. 交互增强

```javascript
// 缩放功能
let scale = 1;
function zoomIn() {
    scale *= 1.2;
    applyTransform();
}

function zoomOut() {
    scale /= 1.2;
    applyTransform();
}

function applyTransform() {
    const g = document.getElementById('main-group');
    g.setAttribute('transform', `scale(${scale})`);
}

// 拖拽功能
let isDragging = false;
let startX, startY, translateX = 0, translateY = 0;

svg.addEventListener('mousedown', (e) => {
    isDragging = true;
    startX = e.clientX - translateX;
    startY = e.clientY - translateY;
});

svg.addEventListener('mousemove', (e) => {
    if (isDragging) {
        translateX = e.clientX - startX;
        translateY = e.clientY - startY;
        applyTransform();
    }
});

svg.addEventListener('mouseup', () => {
    isDragging = false;
});
```

### 4. 导出功能

```javascript
function exportSVG() {
    const svg = document.getElementById('main-svg');
    const serializer = new XMLSerializer();
    const svgString = serializer.serializeToString(svg);
    
    const blob = new Blob([svgString], { type: 'image/svg+xml' });
    const url = URL.createObjectURL(blob);
    
    const a = document.createElement('a');
    a.href = url;
    a.download = 'er-diagram.svg';
    a.click();
    
    URL.revokeObjectURL(url);
}

function exportPNG() {
    const svg = document.getElementById('main-svg');
    const canvas = document.createElement('canvas');
    const ctx = canvas.getContext('2d');
    
    const img = new Image();
    const svgBlob = new Blob([new XMLSerializer().serializeToString(svg)], 
        { type: 'image/svg+xml' });
    const url = URL.createObjectURL(svgBlob);
    
    img.onload = () => {
        canvas.width = img.width;
        canvas.height = img.height;
        ctx.drawImage(img, 0, 0);
        
        canvas.toBlob((blob) => {
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = 'er-diagram.png';
            a.click();
        });
        
        URL.revokeObjectURL(url);
    };
    
    img.src = url;
}
```

### 5. 响应式设计

```javascript
function fitToScreen() {
    const container = document.getElementById('diagram');
    const svg = document.getElementById('main-svg');
    
    const svgWidth = parseFloat(svg.getAttribute('width'));
    const svgHeight = parseFloat(svg.getAttribute('height'));
    const containerWidth = container.clientWidth;
    const containerHeight = container.clientHeight;
    
    const scaleX = containerWidth / svgWidth;
    const scaleY = containerHeight / svgHeight;
    scale = Math.min(scaleX, scaleY) * 0.95;
    
    applyTransform();
}

// 窗口大小改变时自动适应
window.addEventListener('resize', fitToScreen);
```

---

## 常见问题

### Q1: 如何处理自关联关系？

```javascript
// 例如：categories表的parent_id字段
{
    id: 'rel_parent',
    width: 80,
    height: 80,
    labels: [{text: 'parent_of'}]
}

edges: [
    { sources: ['categories'], targets: ['rel_parent'] },
    { sources: ['rel_parent'], targets: ['categories'] }
]
```

### Q2: 如何标注M:N关系的属性？

```javascript
// 在关系菱形附近添加属性椭圆
const attrEllipse = document.createElementNS('http://www.w3.org/2000/svg', 'ellipse');
attrEllipse.setAttribute('cx', relationshipX);
attrEllipse.setAttribute('cy', relationshipY - 40);
attrEllipse.setAttribute('rx', 60);
attrEllipse.setAttribute('ry', 20);
attrEllipse.setAttribute('fill', '#fff7e6');
attrEllipse.setAttribute('stroke', '#fa8c16');

const attrText = document.createElementNS('http://www.w3.org/2000/svg', 'text');
attrText.textContent = 'question_order';
// ... 设置位置和样式
```

### Q3: 如何优化大型ER图的性能？

1. **分模块展示**：按业务模块拆分
2. **虚拟滚动**：只渲染可见区域
3. **Web Worker**：在后台线程计算布局
4. **Canvas渲染**：超过100个节点时使用Canvas代替SVG

---

## 参考资源

### 学术资源
- [Peter Chen's Original Paper (1976)](https://dl.acm.org/doi/10.1145/320434.320440)
- [Chen Notation Guide - Creately](https://creately.com/guides/chen-notation-in-erd/)

### 技术文档
- [ELK.js Documentation](https://eclipse.dev/elk/documentation.html)
- [ELK.js GitHub](https://github.com/kieler/elkjs)
- [Sugiyama Layout Algorithm](https://blog.disy.net/sugiyama-method/)

### 工具库
- [ELK.js](https://github.com/kieler/elkjs) - 推荐 ⭐⭐⭐⭐⭐
- [Dagre](https://github.com/dagrejs/dagre) - 轻量级选择
- [Cytoscape.js](https://js.cytoscape.org/) - 功能全面
- [D3.js](https://d3js.org/) - 数据可视化基础库

---

## 许可证

本文档采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可协议。

## 贡献

欢迎提交Issue和Pull Request改进本文档。

---

**作者**: Claude Code  
**最后更新**: 2026-04-18  
**版本**: 1.0.0
