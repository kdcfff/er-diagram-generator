---
name: er-diagram-generator
description: Generate professional ER (Entity-Relationship) diagrams following Chen Notation standard with automatic layout using ELK.js. Use when the user asks to create database ER diagrams, entity relationship diagrams, database schema visualizations, or data model diagrams. Automatically avoids node overlaps and optimizes layout.
license: MIT
metadata:
  version: "1.0.0"
  author: Claude Code
  tags: ["database", "er-diagram", "chen-notation", "data-modeling", "visualization"]
---

# ER Diagram Generator Skill

Generate professional Entity-Relationship diagrams following Chen Notation standard with automatic layout algorithm to avoid overlaps.

## When to Use

Use this skill when the user requests:
- Database ER diagrams
- Entity-Relationship diagrams
- Database schema visualizations
- Data model diagrams
- Chen Notation diagrams

## Chen Notation Standard

### Basic Elements

| Element | Shape | Description | Example |
|---------|-------|-------------|---------|
| **Entity** | Rectangle | Database tables | `users`, `orders` |
| **Relationship** | Diamond | Connections between entities | `belongs_to`, `has_many` |
| **Attribute** | Ellipse | Entity properties | `name`, `email` |
| **Primary Key** | Underlined Ellipse | Unique identifier | <u>id</u> |

### Cardinality Notation

- **1** - One (single instance)
- **N** - Many (multiple instances)
- **M:N** - Many-to-Many relationship

### Relationship Types

**1:1 (One-to-One)**
```
[User] ←(1)—— has_profile ——(1)→ [Profile]
```

**1:N (One-to-Many)**
```
[Category] ←(1)—— contains ——(N)→ [Product]
```

**M:N (Many-to-Many)**
```
[Student] ←(M)—— enrolls{grade, semester} ——(N)→ [Course]
```
*Note: M:N relationships can have attributes (shown in braces)*

## Implementation Steps

### Step 1: Gather Requirements

Ask the user for:
1. **Entities**: List of database tables
2. **Relationships**: How entities connect
3. **Cardinality**: 1:1, 1:N, or M:N for each relationship
4. **Key attributes**: Primary keys and important fields (optional)

### Step 2: Create HTML Structure

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>ER Diagram - [Project Name]</title>
    <style>
        /* Ant Design inspired styles */
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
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
            background: #fafafa;
        }
        
        /* Chen Notation Styles */
        .entity {
            fill: white;
            stroke: #1890ff;
            stroke-width: 2;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .entity:hover {
            stroke-width: 3;
            filter: drop-shadow(0 2px 4px rgba(0,0,0,0.15));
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
        
        .cardinality {
            font-size: 12px;
            font-weight: 600;
            fill: #f5222d;
        }
        
        .connection-line {
            stroke: #8c8c8c;
            stroke-width: 1.5;
            fill: none;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>[Project Name] ER Diagram</h1>
        <div class="controls">
            <button onclick="zoomIn()">放大 +</button>
            <button onclick="zoomOut()">缩小 -</button>
            <button onclick="resetZoom()">重置</button>
            <button onclick="fitToScreen()">适应屏幕</button>
            <button onclick="exportSVG()">导出SVG</button>
        </div>
        <div class="diagram-container" id="diagram">
            <div class="loading">正在生成布局...</div>
        </div>
    </div>
    
    <script src="https://unpkg.com/elkjs@0.9.3/lib/elk.bundled.js"></script>
    <script>
        // Implementation code here
    </script>
</body>
</html>
```

### Step 3: Define Graph Data

```javascript
const entities = [
    { id: 'users', width: 120, height: 60, label: 'users\\n用户表' },
    { id: 'orders', width: 120, height: 60, label: 'orders\\n订单表' }
];

const relationships = [
    { id: 'rel_places', width: 80, height: 80, label: 'places', type: 'normal' }
];

const edges = [
    { sources: ['users'], targets: ['rel_places'], card1: '1' },
    { sources: ['rel_places'], targets: ['orders'], card2: 'N' }
];
```

### Step 4: Configure ELK Layout

```javascript
const graphData = {
    id: "root",
    layoutOptions: {
        'elk.algorithm': 'layered',
        'elk.direction': 'RIGHT',              // RIGHT, DOWN, LEFT, UP
        'elk.spacing.nodeNode': '100',         // Node spacing: 80-120
        'elk.layered.spacing.nodeNodeBetweenLayers': '120', // Layer spacing: 100-150
        'elk.spacing.edgeNode': '50',          // Edge-node spacing: 40-60
        'elk.spacing.edgeEdge': '30',          // Edge-edge spacing: 20-40
        'elk.layered.nodePlacement.strategy': 'NETWORK_SIMPLEX',
        'elk.layered.crossingMinimization.strategy': 'LAYER_SWEEP',
        'elk.edgeRouting': 'ORTHOGONAL'        // ORTHOGONAL or POLYLINE
    },
    children: [...entities, ...relationships],
    edges: edges
};
```

### Step 5: Execute Layout and Render

```javascript
const elk = new ELK();

elk.layout(graphData)
    .then(layout => {
        renderDiagram(layout);
    })
    .catch(console.error);

function renderDiagram(layout) {
    const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
    const padding = 80;
    svg.setAttribute('width', layout.width + padding * 2);
    svg.setAttribute('height', layout.height + padding * 2);
    
    const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
    g.setAttribute('transform', `translate(${padding}, ${padding})`);
    
    // Draw edges first (so they appear behind nodes)
    layout.edges.forEach(edge => {
        // Draw connection lines with cardinality labels
    });
    
    // Draw nodes
    layout.children.forEach(node => {
        if (node.id.startsWith('rel_')) {
            // Draw diamond (relationship)
            drawDiamond(g, node);
        } else {
            // Draw rectangle (entity)
            drawRectangle(g, node);
        }
    });
    
    svg.appendChild(g);
    document.getElementById('diagram').innerHTML = '';
    document.getElementById('diagram').appendChild(svg);
}
```

### Step 6: Add Interactive Features

```javascript
let currentScale = 1;

function zoomIn() {
    currentScale *= 1.2;
    applyZoom();
}

function zoomOut() {
    currentScale /= 1.2;
    applyZoom();
}

function resetZoom() {
    currentScale = 1;
    applyZoom();
}

function applyZoom() {
    const g = document.getElementById('main-group');
    if (g) {
        const padding = 80;
        g.setAttribute('transform', `translate(${padding}, ${padding}) scale(${currentScale})`);
    }
}

function fitToScreen() {
    const container = document.getElementById('diagram');
    const svg = document.getElementById('main-svg');
    const svgWidth = parseFloat(svg.getAttribute('width'));
    const svgHeight = parseFloat(svg.getAttribute('height'));
    const containerWidth = container.clientWidth;
    const containerHeight = container.clientHeight;
    
    const scaleX = containerWidth / svgWidth;
    const scaleY = containerHeight / svgHeight;
    currentScale = Math.min(scaleX, scaleY) * 0.95;
    applyZoom();
}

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
```

## Best Practices

### 1. Layout Optimization

**For small diagrams (<10 entities):**
```javascript
'elk.spacing.nodeNode': '80',
'elk.layered.spacing.nodeNodeBetweenLayers': '100'
```

**For medium diagrams (10-30 entities):**
```javascript
'elk.spacing.nodeNode': '100',
'elk.layered.spacing.nodeNodeBetweenLayers': '120'
```

**For large diagrams (>30 entities):**
```javascript
'elk.spacing.nodeNode': '120',
'elk.layered.spacing.nodeNodeBetweenLayers': '150'
```

### 2. Color Coding by Module

Use different colors for different business modules:

```javascript
const moduleColors = {
    core: { entity: '#1890ff', relationship: '#52c41a' },
    video: { entity: '#722ed1', relationship: '#9254de' },
    content: { entity: '#fa8c16', relationship: '#ffa940' },
    security: { entity: '#f5222d', relationship: '#ff4d4f' }
};
```

### 3. Handling Self-Referencing Relationships

For tables with self-references (e.g., `parent_id`):

```javascript
{
    id: 'rel_parent',
    width: 80,
    height: 80,
    label: 'parent_of'
}

edges: [
    { sources: ['categories'], targets: ['rel_parent'], card1: '1' },
    { sources: ['rel_parent'], targets: ['categories'], card2: 'N' }
]
```

### 4. M:N Relationship Attributes

For many-to-many relationships with attributes:

```javascript
// Highlight M:N relationships
.relationship.m-n {
    fill: #fff7e6;
    stroke: #fa8c16;
    stroke-width: 3;
}

// Add attribute ellipses near the relationship diamond
const attrEllipse = document.createElementNS('http://www.w3.org/2000/svg', 'ellipse');
attrEllipse.setAttribute('cx', relationshipX);
attrEllipse.setAttribute('cy', relationshipY - 40);
attrEllipse.setAttribute('rx', 60);
attrEllipse.setAttribute('ry', 20);
attrEllipse.setAttribute('fill', '#fff7e6');
attrEllipse.setAttribute('stroke', '#fa8c16');
```

### 5. Performance Optimization

**For large diagrams:**
- Split into multiple modules
- Use lazy loading
- Consider Canvas rendering for >100 nodes
- Cache layout results

## Common Patterns

### Pattern 1: Core Business Module

```javascript
// User authentication and authorization
entities: ['users', 'roles', 'permissions']
relationships: [
    { from: 'users', to: 'roles', type: 'M:N' },
    { from: 'roles', to: 'permissions', type: 'M:N' }
]
```

### Pattern 2: E-commerce Module

```javascript
// Orders and products
entities: ['customers', 'orders', 'order_items', 'products']
relationships: [
    { from: 'customers', to: 'orders', type: '1:N' },
    { from: 'orders', to: 'order_items', type: '1:N' },
    { from: 'products', to: 'order_items', type: '1:N' }
]
```

### Pattern 3: Content Management

```javascript
// Hierarchical categories
entities: ['categories', 'posts', 'tags']
relationships: [
    { from: 'categories', to: 'categories', type: '1:N', label: 'parent_of' },
    { from: 'categories', to: 'posts', type: '1:N' },
    { from: 'posts', to: 'tags', type: 'M:N' }
]
```

## Workflow

1. **Understand Requirements**
   - Ask user for database schema or description
   - Identify entities, relationships, and cardinality
   - Clarify any ambiguous relationships

2. **Create Data Structure**
   - Define entities array with dimensions
   - Define relationships array
   - Define edges with cardinality

3. **Generate HTML File**
   - Use the template structure
   - Include ELK.js from CDN
   - Implement layout and rendering logic

4. **Test and Refine**
   - Open in browser
   - Test zoom and export functions
   - Adjust spacing if needed

5. **Save to docs/ Directory**
   - Use descriptive filename: `[project]-er-diagram.html`
   - Add to project documentation

## Troubleshooting

### Issue: Nodes Overlapping

**Solution:** Increase spacing parameters
```javascript
'elk.spacing.nodeNode': '120',  // Increase from 100
'elk.layered.spacing.nodeNodeBetweenLayers': '150'  // Increase from 120
```

### Issue: Too Many Edge Crossings

**Solution:** Try different layout direction
```javascript
'elk.direction': 'DOWN'  // Instead of 'RIGHT'
```

### Issue: Relationship Diamonds Too Small

**Solution:** Increase relationship node dimensions
```javascript
{ id: 'rel_name', width: 100, height: 100 }  // Instead of 80x80
```

### Issue: Layout Takes Too Long

**Solution:** Simplify the graph or split into modules
- Reduce number of nodes
- Remove less important relationships
- Create separate diagrams for different modules

## References

- [Chen Notation Guide](https://creately.com/guides/chen-notation-in-erd/)
- [ELK.js Documentation](https://eclipse.dev/elk/documentation.html)
- [ELK.js GitHub](https://github.com/kieler/elkjs)
- [ER Diagram Best Practices](https://www.lucidchart.com/pages/er-diagrams)

## Example Output

The skill generates a self-contained HTML file with:
- ✅ Professional Chen Notation ER diagram
- ✅ Automatic layout (no overlaps)
- ✅ Interactive zoom and pan
- ✅ Export to SVG functionality
- ✅ Responsive design
- ✅ Ant Design styling

## License

MIT License - Free to use and modify

---

**Version:** 1.0.0  
**Last Updated:** 2026-04-18  
**Maintained by:** Claude Code Community
