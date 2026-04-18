# Quick Start Guide

## Installation

### Method 1: Direct Copy (Recommended)

```bash
# Clone or download this repository
git clone https://github.com/yourusername/er-diagram-generator-skill.git

# Copy to Claude Code skills directory
cp -r er-diagram-generator-skill ~/.claude/skills/er-diagram-generator

# Restart Claude Code or reload skills
```

### Method 2: Manual Installation

1. Create directory:
```bash
mkdir -p ~/.claude/skills/er-diagram-generator
```

2. Download files:
- `SKILL.md` - Main skill definition
- `README.md` - Documentation
- `LICENSE` - MIT License

3. Place files in `~/.claude/skills/er-diagram-generator/`

## Usage

### Basic Usage

In Claude Code, simply describe your database:

```
Generate an ER diagram for my blog system with:
- users table
- posts table (belongs to users)
- comments table (belongs to posts and users)
- tags table (many-to-many with posts)
```

### Using the Skill Command

```
/er-diagram-generator
```

Then describe your database schema when prompted.

## Example Outputs

### E-commerce System

**Input:**
```
Create an ER diagram for an e-commerce system with users, orders, products, and order_items
```

**Output:**
- Standalone HTML file with interactive ER diagram
- Entities: users, orders, products, order_items
- Relationships: 
  - users → orders (1:N)
  - orders → order_items (1:N)
  - products → order_items (1:N)

### Blog System

**Input:**
```
Generate ER diagram for a blog with users, posts, comments, tags, and categories
```

**Output:**
- Professional Chen Notation diagram
- Automatic layout (no overlaps)
- Interactive zoom and export

## Features

✅ **Automatic Layout** - No manual positioning needed  
✅ **Chen Notation** - Academic standard  
✅ **Interactive** - Zoom, pan, export  
✅ **Self-Contained** - Single HTML file  
✅ **Professional** - Ant Design styling  

## Customization

### Change Layout Direction

Edit the generated HTML:
```javascript
'elk.direction': 'DOWN'  // Instead of 'RIGHT'
```

### Adjust Spacing

```javascript
'elk.spacing.nodeNode': '120',  // Increase from 100
```

### Change Colors

```css
.entity {
    stroke: #your-color;
}
```

## Troubleshooting

### Nodes Overlapping?

Increase spacing:
```javascript
'elk.spacing.nodeNode': '120',
'elk.layered.spacing.nodeNodeBetweenLayers': '150'
```

### Too Many Crossings?

Try different direction:
```javascript
'elk.direction': 'DOWN'
```

### Layout Too Slow?

Split into modules or reduce entities.

## Next Steps

- Read the [Full Documentation](./SKILL.md)
- Check [Examples](./examples/)
- Read [ER Diagram Guide](../../docs/ER-DIAGRAM-GUIDE.md)

## Support

- Issues: [GitHub Issues](https://github.com/yourusername/er-diagram-generator-skill/issues)
- Docs: [Full Guide](./SKILL.md)

---

**Happy Diagramming! 🎨**
