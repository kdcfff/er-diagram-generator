# ER Diagram Generator Skill for Claude Code

> Professional Entity-Relationship diagram generator following Chen Notation standard with automatic layout

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blue)](https://claude.ai/code)
[![Version](https://img.shields.io/badge/version-1.0.0-green)](https://github.com/yourusername/er-diagram-generator-skill)

## 🎯 Features

- ✅ **Chen Notation Standard**: Follows academic ER diagram conventions
- ✅ **Automatic Layout**: Uses ELK.js to avoid node overlaps
- ✅ **Interactive**: Zoom, pan, and export functionality
- ✅ **Professional Design**: Ant Design inspired styling
- ✅ **Self-Contained**: Generates standalone HTML files
- ✅ **Responsive**: Works on all screen sizes

## 📸 Screenshots

### Core Module ER Diagram
![Core Module](./assets/core-module-example.png)

### Complete System ER Diagram
![Complete System](./assets/complete-system-example.png)

## 🚀 Quick Start

### Installation

1. **Clone this repository**
```bash
git clone https://github.com/yourusername/er-diagram-generator-skill.git
cd er-diagram-generator-skill
```

2. **Copy to Claude Code skills directory**
```bash
cp -r er-diagram-generator ~/.claude/skills/
```

3. **Restart Claude Code** or reload skills

### Usage

In Claude Code, simply ask:

```
Generate an ER diagram for my e-commerce database with users, orders, products, and order_items tables
```

Or use the skill directly:

```
/er-diagram-generator
```

## 📖 Documentation

### Chen Notation Elements

| Element | Shape | Description |
|---------|-------|-------------|
| Entity | Rectangle | Database tables |
| Relationship | Diamond | Connections between entities |
| Attribute | Ellipse | Entity properties |
| Primary Key | Underlined Ellipse | Unique identifier |

### Cardinality Types

- **1:1** - One-to-One relationship
- **1:N** - One-to-Many relationship
- **M:N** - Many-to-Many relationship

### Example

```
[User] ←(1)—— places ——(N)→ [Order]
```
*One user can place many orders*

## 🛠️ Technical Details

### Technology Stack

- **Layout Engine**: [ELK.js](https://github.com/kieler/elkjs) (Eclipse Layout Kernel)
- **Rendering**: SVG with vanilla JavaScript
- **Styling**: Ant Design inspired CSS
- **Algorithm**: Layered (Sugiyama method)

### Layout Parameters

```javascript
{
    'elk.algorithm': 'layered',
    'elk.direction': 'RIGHT',
    'elk.spacing.nodeNode': '100',
    'elk.layered.spacing.nodeNodeBetweenLayers': '120',
    'elk.edgeRouting': 'ORTHOGONAL'
}
```

### File Structure

```
er-diagram-generator/
├── SKILL.md              # Skill definition and instructions
├── README.md             # This file
├── assets/               # Screenshots and examples
│   ├── core-module-example.png
│   └── complete-system-example.png
└── examples/             # Example ER diagrams
    ├── ecommerce-er.html
    ├── blog-er.html
    └── exam-system-er.html
```

## 📚 Examples

### E-commerce System

```javascript
entities: [
    'users', 'orders', 'products', 'order_items', 'categories'
]

relationships: [
    { from: 'users', to: 'orders', type: '1:N' },
    { from: 'orders', to: 'order_items', type: '1:N' },
    { from: 'products', to: 'order_items', type: '1:N' },
    { from: 'categories', to: 'products', type: '1:N' }
]
```

### Blog System

```javascript
entities: [
    'users', 'posts', 'comments', 'tags', 'categories'
]

relationships: [
    { from: 'users', to: 'posts', type: '1:N' },
    { from: 'posts', to: 'comments', type: '1:N' },
    { from: 'posts', to: 'tags', type: 'M:N' },
    { from: 'categories', to: 'posts', type: '1:N' }
]
```

## 🎨 Customization

### Change Colors

Edit the CSS in the generated HTML:

```css
.entity {
    stroke: #1890ff;  /* Change entity border color */
}

.relationship {
    stroke: #52c41a;  /* Change relationship border color */
}

.relationship.m-n {
    stroke: #fa8c16;  /* Change M:N relationship color */
}
```

### Adjust Layout

Modify layout parameters:

```javascript
layoutOptions: {
    'elk.spacing.nodeNode': '120',  // Increase spacing
    'elk.direction': 'DOWN'         // Change direction
}
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow Chen Notation standards
- Test with different database schemas
- Ensure no node overlaps
- Maintain Ant Design styling consistency
- Add examples for new features

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Peter Chen](https://en.wikipedia.org/wiki/Peter_Chen) - Creator of ER diagrams and Chen Notation
- [ELK.js Team](https://github.com/kieler/elkjs) - Excellent layout engine
- [Ant Design](https://ant.design/) - Design inspiration
- [Claude Code](https://claude.ai/code) - AI-powered development platform

## 📞 Support

- **Documentation**: [Full Guide](./docs/ER-DIAGRAM-GUIDE.md)
- **Issues**: [GitHub Issues](https://github.com/yourusername/er-diagram-generator-skill/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/er-diagram-generator-skill/discussions)

## 🔗 Related Resources

- [Chen Notation Guide](https://creately.com/guides/chen-notation-in-erd/)
- [ELK.js Documentation](https://eclipse.dev/elk/documentation.html)
- [Database Design Best Practices](https://www.lucidchart.com/pages/database-diagram/database-design)
- [ER Diagram Tutorial](https://www.visual-paradigm.com/guide/data-modeling/what-is-entity-relationship-diagram/)

## 📊 Stats

- **Entities Supported**: Unlimited
- **Relationship Types**: 1:1, 1:N, M:N
- **Layout Algorithms**: Layered (Sugiyama)
- **Export Formats**: SVG, PNG (via browser)
- **Browser Support**: All modern browsers

## 🗺️ Roadmap

- [ ] Add attribute visualization
- [ ] Support weak entities (double rectangles)
- [ ] Add derived attributes (dashed ellipses)
- [ ] Multi-valued attributes (double ellipses)
- [ ] Export to PNG/PDF directly
- [ ] Dark mode support
- [ ] Template library
- [ ] Database schema import (SQL, JSON)

---

**Made with ❤️ by the Claude Code Community**

**Star ⭐ this repo if you find it helpful!**
