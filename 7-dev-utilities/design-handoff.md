# Design Handoff Guide

Design handoff is the process of transferring design specifications from designers to developers. This guide covers tools, workflows, and best practices for effective design-to-code collaboration.

## 🚀 Getting Started

### Design Handoff Tools
```bash
# Figma CLI
npm install -g @figma/cli

# Zeplin CLI
npm install -g zeplin-cli

# Sketch CLI
npm install -g sketch-cli

# Adobe XD CLI
npm install -g adobe-xd-cli
```

### Essential Tools
- **Figma**: Collaborative design tool with developer handoff features
- **Zeplin**: Design handoff and collaboration platform
- **Sketch**: Vector design tool with developer handoff
- **Adobe XD**: UX/UI design tool with developer handoff
- **Avocode**: Design handoff and collaboration tool

## ⚙️ Figma Integration

### Figma API Setup
```javascript
// figma-api.js
const figma = require('figma-api');

const api = new figma.Api({
  personalAccessToken: process.env.FIGMA_ACCESS_TOKEN,
});

async function getFigmaFile(fileId) {
  try {
    const file = await api.getFile(fileId);
    return file;
  } catch (error) {
    console.error('Error fetching Figma file:', error);
  }
}

async function getFigmaImages(fileId, nodeIds) {
  try {
    const images = await api.getImage(fileId, {
      ids: nodeIds,
      format: 'svg',
      scale: 2,
    });
    return images;
  } catch (error) {
    console.error('Error fetching Figma images:', error);
  }
}
```

### Design Token Extraction
```javascript
// design-tokens.js
const figma = require('figma-api');

async function extractDesignTokens(fileId) {
  const file = await getFigmaFile(fileId);
  const tokens = {
    colors: {},
    typography: {},
    spacing: {},
    shadows: {},
  };

  // Extract colors
  file.document.children.forEach(page => {
    page.children.forEach(node => {
      if (node.type === 'RECTANGLE' && node.fills) {
        node.fills.forEach(fill => {
          if (fill.type === 'SOLID') {
            const colorName = node.name.toLowerCase().replace(/\s+/g, '-');
            tokens.colors[colorName] = rgbToHex(fill.color);
          }
        });
      }
    });
  });

  return tokens;
}

function rgbToHex(color) {
  const r = Math.round(color.r * 255);
  const g = Math.round(color.g * 255);
  const b = Math.round(color.b * 255);
  return `#${r.toString(16).padStart(2, '0')}${g.toString(16).padStart(2, '0')}${b.toString(16).padStart(2, '0')}`;
}
```

### Component Generation
```javascript
// component-generator.js
const figma = require('figma-api');

async function generateComponentFromFigma(nodeId, fileId) {
  const file = await getFigmaFile(fileId);
  const node = findNodeById(file.document, nodeId);
  
  if (!node) {
    throw new Error('Node not found');
  }

  const component = {
    name: node.name,
    type: node.type,
    props: extractProps(node),
    styles: extractStyles(node),
    children: extractChildren(node),
  };

  return component;
}

function extractProps(node) {
  const props = [];
  
  // Extract text content as props
  if (node.type === 'TEXT') {
    props.push({
      name: 'children',
      type: 'string',
      defaultValue: node.characters,
    });
  }
  
  // Extract fill colors as props
  if (node.fills) {
    node.fills.forEach((fill, index) => {
      if (fill.type === 'SOLID') {
        props.push({
          name: `backgroundColor${index}`,
          type: 'string',
          defaultValue: rgbToHex(fill.color),
        });
      }
    });
  }
  
  return props;
}

function extractStyles(node) {
  const styles = {};
  
  // Extract dimensions
  styles.width = node.absoluteBoundingBox.width;
  styles.height = node.absoluteBoundingBox.height;
  
  // Extract position
  styles.x = node.absoluteBoundingBox.x;
  styles.y = node.absoluteBoundingBox.y;
  
  // Extract border radius
  if (node.cornerRadius) {
    styles.borderRadius = node.cornerRadius;
  }
  
  return styles;
}
```

## 🎯 Zeplin Integration

### Zeplin API Setup
```javascript
// zeplin-api.js
const axios = require('axios');

class ZeplinAPI {
  constructor(accessToken) {
    this.accessToken = accessToken;
    this.baseURL = 'https://api.zeplin.io/v1';
  }

  async getProject(projectId) {
    try {
      const response = await axios.get(`${this.baseURL}/projects/${projectId}`, {
        headers: {
          'Authorization': `Bearer ${this.accessToken}`,
        },
      });
      return response.data;
    } catch (error) {
      console.error('Error fetching Zeplin project:', error);
    }
  }

  async getScreen(screenId) {
    try {
      const response = await axios.get(`${this.baseURL}/screens/${screenId}`, {
        headers: {
          'Authorization': `Bearer ${this.accessToken}`,
        },
      });
      return response.data;
    } catch (error) {
      console.error('Error fetching Zeplin screen:', error);
    }
  }

  async getAssets(projectId) {
    try {
      const response = await axios.get(`${this.baseURL}/projects/${projectId}/assets`, {
        headers: {
          'Authorization': `Bearer ${this.accessToken}`,
        },
      });
      return response.data;
    } catch (error) {
      console.error('Error fetching Zeplin assets:', error);
    }
  }
}
```

### Asset Export
```javascript
// asset-exporter.js
const axios = require('axios');
const fs = require('fs');
const path = require('path');

class AssetExporter {
  constructor(zeplinAPI) {
    this.zeplinAPI = zeplinAPI;
  }

  async exportAssets(projectId, outputDir) {
    const assets = await this.zeplinAPI.getAssets(projectId);
    
    for (const asset of assets) {
      await this.downloadAsset(asset, outputDir);
    }
  }

  async downloadAsset(asset, outputDir) {
    try {
      const response = await axios.get(asset.url, {
        responseType: 'stream',
      });

      const filename = `${asset.name}.${asset.format}`;
      const filepath = path.join(outputDir, filename);
      
      const writer = fs.createWriteStream(filepath);
      response.data.pipe(writer);

      return new Promise((resolve, reject) => {
        writer.on('finish', resolve);
        writer.on('error', reject);
      });
    } catch (error) {
      console.error(`Error downloading asset ${asset.name}:`, error);
    }
  }
}
```

## 🔧 Design System Integration

### Design Token Management
```javascript
// design-tokens.js
const figma = require('figma-api');

class DesignTokenManager {
  constructor(figmaAPI) {
    this.figmaAPI = figmaAPI;
  }

  async extractTokens(fileId) {
    const file = await this.figmaAPI.getFile(fileId);
    const tokens = {
      colors: this.extractColors(file),
      typography: this.extractTypography(file),
      spacing: this.extractSpacing(file),
      shadows: this.extractShadows(file),
      borders: this.extractBorders(file),
    };

    return tokens;
  }

  extractColors(file) {
    const colors = {};
    
    file.document.children.forEach(page => {
      page.children.forEach(node => {
        if (node.type === 'RECTANGLE' && node.fills) {
          node.fills.forEach(fill => {
            if (fill.type === 'SOLID') {
              const colorName = this.sanitizeName(node.name);
              colors[colorName] = {
                value: this.rgbToHex(fill.color),
                type: 'color',
                description: node.description || '',
              };
            }
          });
        }
      });
    });

    return colors;
  }

  extractTypography(file) {
    const typography = {};
    
    file.document.children.forEach(page => {
      page.children.forEach(node => {
        if (node.type === 'TEXT') {
          const fontName = this.sanitizeName(node.name);
          typography[fontName] = {
            fontFamily: node.style.fontFamily,
            fontSize: node.style.fontSize,
            fontWeight: node.style.fontWeight,
            lineHeight: node.style.lineHeightPx,
            letterSpacing: node.style.letterSpacing,
            type: 'typography',
          };
        }
      });
    });

    return typography;
  }

  extractSpacing(file) {
    const spacing = {};
    
    file.document.children.forEach(page => {
      page.children.forEach(node => {
        if (node.type === 'RECTANGLE' && node.name.includes('spacing')) {
          const spacingName = this.sanitizeName(node.name);
          spacing[spacingName] = {
            value: node.absoluteBoundingBox.width,
            type: 'spacing',
          };
        }
      });
    });

    return spacing;
  }

  sanitizeName(name) {
    return name.toLowerCase().replace(/\s+/g, '-').replace(/[^a-z0-9-]/g, '');
  }

  rgbToHex(color) {
    const r = Math.round(color.r * 255);
    const g = Math.round(color.g * 255);
    const b = Math.round(color.b * 255);
    return `#${r.toString(16).padStart(2, '0')}${g.toString(16).padStart(2, '0')}${b.toString(16).padStart(2, '0')}`;
  }
}
```

### Component Generation
```javascript
// component-generator.js
class ComponentGenerator {
  constructor(designTokens) {
    this.tokens = designTokens;
  }

  generateComponent(figmaNode) {
    const component = {
      name: this.sanitizeName(figmaNode.name),
      type: this.getComponentType(figmaNode),
      props: this.extractProps(figmaNode),
      styles: this.extractStyles(figmaNode),
      children: this.extractChildren(figmaNode),
    };

    return this.generateReactComponent(component);
  }

  getComponentType(node) {
    if (node.type === 'TEXT') return 'Text';
    if (node.type === 'RECTANGLE') return 'Box';
    if (node.type === 'FRAME') return 'Container';
    return 'View';
  }

  extractProps(node) {
    const props = [];
    
    if (node.type === 'TEXT') {
      props.push({
        name: 'children',
        type: 'string',
        defaultValue: node.characters,
      });
    }
    
    if (node.fills) {
      node.fills.forEach((fill, index) => {
        if (fill.type === 'SOLID') {
          props.push({
            name: `backgroundColor${index}`,
            type: 'string',
            defaultValue: this.rgbToHex(fill.color),
          });
        }
      });
    }
    
    return props;
  }

  extractStyles(node) {
    const styles = {};
    
    styles.width = node.absoluteBoundingBox.width;
    styles.height = node.absoluteBoundingBox.height;
    
    if (node.cornerRadius) {
      styles.borderRadius = node.cornerRadius;
    }
    
    if (node.fills) {
      node.fills.forEach(fill => {
        if (fill.type === 'SOLID') {
          styles.backgroundColor = this.rgbToHex(fill.color);
        }
      });
    }
    
    return styles;
  }

  generateReactComponent(component) {
    const props = component.props.map(prop => 
      `${prop.name}: ${prop.type}${prop.defaultValue ? ` = ${prop.defaultValue}` : ''}`
    ).join(', ');

    const styles = Object.entries(component.styles)
      .map(([key, value]) => `  ${key}: ${typeof value === 'string' ? `'${value}'` : value},`)
      .join('\n');

    return `
import React from 'react';

interface ${component.name}Props {
  ${props}
}

export const ${component.name}: React.FC<${component.name}Props> = ({ ${component.props.map(p => p.name).join(', ')} }) => {
  const styles = {
${styles}
  };

  return (
    <${component.type} style={styles}>
      {children}
    </${component.type}>
  );
};
    `;
  }
}
```

## 🎯 Workflow Integration

### CI/CD Integration
```yaml
# .github/workflows/design-sync.yml
name: Design Sync
on:
  schedule:
    - cron: '0 9 * * 1'  # Every Monday at 9 AM
  workflow_dispatch:

jobs:
  sync-design:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Extract design tokens
        run: npm run extract-tokens
        env:
          FIGMA_ACCESS_TOKEN: ${{ secrets.FIGMA_ACCESS_TOKEN }}
          FIGMA_FILE_ID: ${{ secrets.FIGMA_FILE_ID }}
      
      - name: Generate components
        run: npm run generate-components
      
      - name: Commit changes
        run: |
          git config --local user.email "action@github.com"
          git config --local user.name "GitHub Action"
          git add .
          git commit -m "Update design tokens and components" || exit 0
          git push
```

### Automated Testing
```javascript
// design-tests.js
const { extractDesignTokens } = require('./design-tokens');
const { generateComponent } = require('./component-generator');

describe('Design System', () => {
  test('should extract design tokens', async () => {
    const tokens = await extractDesignTokens('figma-file-id');
    
    expect(tokens.colors).toBeDefined();
    expect(tokens.typography).toBeDefined();
    expect(tokens.spacing).toBeDefined();
  });

  test('should generate valid components', async () => {
    const component = await generateComponent('node-id', 'figma-file-id');
    
    expect(component.name).toBeDefined();
    expect(component.props).toBeDefined();
    expect(component.styles).toBeDefined();
  });

  test('should maintain design consistency', () => {
    const tokens = require('./design-tokens.json');
    
    // Check color consistency
    Object.values(tokens.colors).forEach(color => {
      expect(color.value).toMatch(/^#[0-9A-F]{6}$/i);
    });
    
    // Check typography consistency
    Object.values(tokens.typography).forEach(font => {
      expect(font.fontSize).toBeGreaterThan(0);
      expect(font.fontFamily).toBeDefined();
    });
  });
});
```

## 🚨 Common Issues & Solutions

### 1. Design Token Sync Issues
```javascript
// ❌ Problem: Design tokens not syncing
// Manual token updates causing inconsistencies

// ✅ Solution: Automated token extraction
const cron = require('node-cron');

// Run every Monday at 9 AM
cron.schedule('0 9 * * 1', async () => {
  try {
    const tokens = await extractDesignTokens();
    await updateDesignTokens(tokens);
    console.log('Design tokens updated successfully');
  } catch (error) {
    console.error('Error updating design tokens:', error);
  }
});
```

### 2. Component Generation Issues
```javascript
// ❌ Problem: Generated components not working
// Missing props or incorrect types

// ✅ Solution: Validate generated components
function validateComponent(component) {
  const errors = [];
  
  if (!component.name) {
    errors.push('Component name is required');
  }
  
  if (!component.props || component.props.length === 0) {
    errors.push('Component must have at least one prop');
  }
  
  if (!component.styles || Object.keys(component.styles).length === 0) {
    errors.push('Component must have styles');
  }
  
  return errors;
}
```

### 3. Asset Export Issues
```javascript
// ❌ Problem: Assets not exporting correctly
// Missing or corrupted asset files

// ✅ Solution: Validate asset exports
async function validateAssets(assets, outputDir) {
  const errors = [];
  
  for (const asset of assets) {
    const filepath = path.join(outputDir, `${asset.name}.${asset.format}`);
    
    if (!fs.existsSync(filepath)) {
      errors.push(`Asset ${asset.name} not found`);
    }
    
    const stats = fs.statSync(filepath);
    if (stats.size === 0) {
      errors.push(`Asset ${asset.name} is empty`);
    }
  }
  
  return errors;
}
```

## 📚 Additional Resources

- [Figma API Documentation](https://www.figma.com/developers/api)
- [Zeplin API Documentation](https://docs.zeplin.io/)
- [Design System Guide](https://designsystemsrepo.com/)
- [Design Handoff Best Practices](https://www.designbetter.co/design-handoff-guide)
