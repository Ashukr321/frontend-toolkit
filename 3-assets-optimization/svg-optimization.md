# SVG Optimization Guide

SVG optimization is crucial for web performance as vector graphics can be significantly reduced in size while maintaining quality. This guide covers tools, techniques, and best practices for SVG optimization.

## 🚀 Getting Started

### SVG Optimization Tools
```bash
# Install SVGO (SVG Optimizer)
npm install -g svgo

# Install with plugins
npm install -g svgo svgo-plugin-remove-attrs svgo-plugin-remove-style

# Install imagemin with SVGO
npm install --save-dev imagemin imagemin-svgo
```

### Quick Optimization
```bash
# Basic optimization
svgo input.svg -o output.svg

# Optimize with custom config
svgo input.svg -o output.svg --config custom-config.js

# Batch optimization
svgo -f input-folder -o output-folder
```

## ⚙️ SVGO Configuration

### Basic Configuration
```javascript
// svgo.config.js
module.exports = {
  plugins: [
    // Remove unused elements
    'removeDoctype',
    'removeXMLProcInst',
    'removeComments',
    'removeMetadata',
    'removeEditorsNSData',
    'cleanupAttrs',
    'mergeStyles',
    'inlineStyles',
    'minifyStyles',
    'removeUselessDefs',
    'removeUselessStrokeAndFill',
    'removeViewBox',
    'cleanupEnableBackground',
    'removeHiddenElems',
    'removeEmptyText',
    'convertShapeToPath',
    'convertEllipseToCircle',
    'moveElemsAttrsToGroup',
    'moveGroupAttrsToElems',
    'collapseGroups',
    'convertPathData',
    'convertTransform',
    'removeEmptyAttrs',
    'removeEmptyContainers',
    'mergePaths',
    'removeUnusedNS',
    'sortDefsChildren',
    'removeTitle',
    'removeDesc'
  ]
};
```

### Advanced Configuration
```javascript
// svgo.config.js
module.exports = {
  plugins: [
    // Basic cleanup
    'removeDoctype',
    'removeXMLProcInst',
    'removeComments',
    'removeMetadata',
    'removeEditorsNSData',
    
    // Attribute optimization
    {
      name: 'cleanupAttrs',
      params: {
        removeNewlines: true,
        removeEmptyAttrs: true
      }
    },
    
    // Style optimization
    {
      name: 'inlineStyles',
      params: {
        removeStyleElement: true
      }
    },
    
    // Path optimization
    {
      name: 'convertPathData',
      params: {
        floatPrecision: 2,
        transformPrecision: 2,
        applyTransforms: true
      }
    },
    
    // Transform optimization
    {
      name: 'convertTransform',
      params: {
        floatPrecision: 2
      }
    },
    
    // Group optimization
    'collapseGroups',
    'moveElemsAttrsToGroup',
    'moveGroupAttrsToElems',
    
    // Shape optimization
    'convertShapeToPath',
    'convertEllipseToCircle',
    
    // Remove unused elements
    'removeUselessDefs',
    'removeUselessStrokeAndFill',
    'removeHiddenElems',
    'removeEmptyText',
    'removeEmptyContainers',
    
    // Merge and cleanup
    'mergePaths',
    'removeUnusedNS',
    'sortDefsChildren',
    
    // Remove metadata
    'removeTitle',
    'removeDesc',
    
    // Custom plugin
    {
      name: 'removeAttrs',
      params: {
        attrs: ['fill', 'stroke']
      }
    }
  ]
};
```

## 🎯 Optimization Techniques

### 1. Path Optimization
```javascript
// Before optimization
<path d="M 10 10 L 20 10 L 20 20 L 10 20 Z"/>

// After optimization
<path d="M10 10h10v10H10z"/>
```

### 2. Attribute Cleanup
```javascript
// Before optimization
<rect x="0" y="0" width="100" height="100" fill="#000000" stroke="#000000"/>

// After optimization
<rect width="100" height="100"/>
```

### 3. Style Inlining
```javascript
// Before optimization
<svg>
  <style>
    .icon { fill: #000; stroke: #000; }
  </style>
  <path class="icon" d="..."/>
</svg>

// After optimization
<svg>
  <path fill="#000" stroke="#000" d="..."/>
</svg>
```

### 4. Group Collapsing
```javascript
// Before optimization
<g>
  <g>
    <path d="..."/>
  </g>
</g>

// After optimization
<path d="..."/>
```

## 🛠️ Build Integration

### Webpack Configuration
```javascript
// webpack.config.js
const ImageMinimizerPlugin = require('image-minimizer-webpack-plugin');

module.exports = {
  module: {
    rules: [
      {
        test: /\.svg$/,
        use: [
          {
            loader: 'file-loader',
            options: {
              name: '[name].[contenthash].[ext]',
              outputPath: 'icons/',
            },
          },
          {
            loader: 'image-webpack-loader',
            options: {
              svgo: {
                plugins: [
                  {
                    name: 'preset-default',
                    params: {
                      overrides: {
                        removeViewBox: false,
                        removeUselessStrokeAndFill: false,
                      },
                    },
                  },
                ],
              },
            },
          },
        ],
      },
    ],
  },
};
```

### Vite Configuration
```javascript
// vite.config.js
import { defineConfig } from 'vite';
import svgo from 'vite-plugin-svgo';

export default defineConfig({
  plugins: [
    svgo({
      plugins: [
        {
          name: 'preset-default',
          params: {
            overrides: {
              removeViewBox: false,
            },
          },
        },
      ],
    }),
  ],
});
```

### Rollup Configuration
```javascript
// rollup.config.js
import { imagemin } from 'rollup-plugin-imagemin';
import imageminSvgo from 'imagemin-svgo';

export default {
  plugins: [
    imagemin({
      plugins: [
        imageminSvgo({
          plugins: [
            {
              name: 'preset-default',
              params: {
                overrides: {
                  removeViewBox: false,
                },
              },
            },
          ],
        }),
      ],
    }),
  ],
};
```

## 🎨 SVG Strategies

### 1. Inline SVGs
```jsx
// React component for inline SVGs
const Icon = ({ name, size = 24, color = 'currentColor', ...props }) => {
  const iconPaths = {
    home: 'M10 20v-6h4v6h5v-8h3L12 3 2 12h3v8z',
    user: 'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z',
    // Add more icons...
  };

  return (
    <svg
      width={size}
      height={size}
      viewBox="0 0 24 24"
      fill={color}
      {...props}
    >
      <path d={iconPaths[name]} />
    </svg>
  );
};
```

### 2. SVG Sprites
```html
<!-- SVG sprite -->
<svg style="display: none;">
  <defs>
    <symbol id="icon-home" viewBox="0 0 24 24">
      <path d="M10 20v-6h4v6h5v-8h3L12 3 2 12h3v8z"/>
    </symbol>
    <symbol id="icon-user" viewBox="0 0 24 24">
      <path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/>
    </symbol>
  </defs>
</svg>

<!-- Usage -->
<svg class="icon">
  <use href="#icon-home"></use>
</svg>
```

### 3. Icon Fonts
```css
/* Icon font CSS */
@font-face {
  font-family: 'iconfont';
  src: url('iconfont.woff2') format('woff2'),
       url('iconfont.woff') format('woff');
  font-weight: normal;
  font-style: normal;
}

.icon {
  font-family: 'iconfont';
  speak: none;
  font-style: normal;
  font-weight: normal;
  font-variant: normal;
  text-transform: none;
  line-height: 1;
}

.icon-home:before { content: "\e900"; }
.icon-user:before { content: "\e901"; }
```

## 🔧 Advanced Optimization

### Custom SVGO Plugin
```javascript
// custom-svgo-plugin.js
const plugin = {
  name: 'removeSpecificAttrs',
  type: 'visitor',
  params: {
    attrs: ['data-name', 'data-id']
  },
  visitor: {
    element: {
      enter: (node, parentNode) => {
        const attrs = node.attributes;
        const params = plugin.params;
        
        if (attrs) {
          params.attrs.forEach(attr => {
            delete attrs[attr];
          });
        }
      }
    }
  }
};

module.exports = plugin;
```

### Batch Processing Script
```javascript
// optimize-svgs.js
const fs = require('fs');
const path = require('path');
const { optimize } = require('svgo');

const inputDir = './src/icons';
const outputDir = './dist/icons';

// Ensure output directory exists
if (!fs.existsSync(outputDir)) {
  fs.mkdirSync(outputDir, { recursive: true });
}

// Process all SVG files
fs.readdirSync(inputDir).forEach(file => {
  if (path.extname(file) === '.svg') {
    const inputPath = path.join(inputDir, file);
    const outputPath = path.join(outputDir, file);
    
    const svg = fs.readFileSync(inputPath, 'utf8');
    
    const result = optimize(svg, {
      plugins: [
        'preset-default',
        {
          name: 'removeAttrs',
          params: {
            attrs: ['fill', 'stroke']
          }
        }
      ]
    });
    
    fs.writeFileSync(outputPath, result.data);
    console.log(`Optimized: ${file}`);
  }
});
```

### Accessibility Optimization
```javascript
// Accessibility-focused SVGO config
module.exports = {
  plugins: [
    'preset-default',
    // Keep accessibility attributes
    {
      name: 'removeAttrs',
      params: {
        attrs: ['fill', 'stroke']
      }
    },
    // Preserve important attributes
    {
      name: 'removeUselessStrokeAndFill',
      params: {
        removeNone: true
      }
    }
  ]
};
```

## 📊 Performance Monitoring

### SVG Size Analysis
```javascript
// analyze-svg-sizes.js
const fs = require('fs');
const path = require('path');
const { optimize } = require('svgo');

function analyzeSVGs(dir) {
  const results = [];
  
  fs.readdirSync(dir).forEach(file => {
    if (path.extname(file) === '.svg') {
      const filePath = path.join(dir, file);
      const originalSize = fs.statSync(filePath).size;
      
      const svg = fs.readFileSync(filePath, 'utf8');
      const result = optimize(svg);
      const optimizedSize = Buffer.byteLength(result.data, 'utf8');
      
      const savings = ((originalSize - optimizedSize) / originalSize * 100).toFixed(1);
      
      results.push({
        file,
        originalSize,
        optimizedSize,
        savings: `${savings}%`
      });
    }
  });
  
  return results.sort((a, b) => b.originalSize - a.originalSize);
}

// Usage
const results = analyzeSVGs('./src/icons');
console.table(results);
```

### Bundle Size Impact
```javascript
// webpack-bundle-analyzer integration
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: 'static',
      openAnalyzer: false,
      reportFilename: 'svg-bundle-report.html'
    })
  ]
};
```

## 🚨 Common Issues & Solutions

### 1. ViewBox Removal
```javascript
// ❌ Problem: SVGO removes viewBox by default
// This breaks responsive SVGs

// ✅ Solution: Configure SVGO to preserve viewBox
module.exports = {
  plugins: [
    {
      name: 'removeViewBox',
      active: false // Disable viewBox removal
    }
  ]
};
```

### 2. Style Loss
```javascript
// ❌ Problem: Important styles removed
<svg>
  <style>
    .important { fill: red !important; }
  </style>
</svg>

// ✅ Solution: Configure style handling
module.exports = {
  plugins: [
    {
      name: 'inlineStyles',
      params: {
        removeStyleElement: false // Keep style elements
      }
    }
  ]
};
```

### 3. Accessibility Loss
```javascript
// ❌ Problem: Accessibility attributes removed
<svg role="img" aria-label="Home icon">
  <title>Home</title>
  <desc>Navigate to home page</desc>
</svg>

// ✅ Solution: Preserve accessibility attributes
module.exports = {
  plugins: [
    'removeTitle', // Remove this if you need titles
    'removeDesc',  // Remove this if you need descriptions
    {
      name: 'removeAttrs',
      params: {
        attrs: ['fill', 'stroke'] // Only remove specific attributes
      }
    }
  ]
};
```

### 4. Broken Animations
```javascript
// ❌ Problem: Animation attributes removed
<circle cx="50" cy="50" r="10">
  <animate attributeName="r" values="10;20;10" dur="2s" repeatCount="indefinite"/>
</circle>

// ✅ Solution: Preserve animation elements
module.exports = {
  plugins: [
    {
      name: 'removeEmptyContainers',
      params: {
        removeEmptyElements: false // Keep animated elements
      }
    }
  ]
};
```

## 📚 Additional Resources

- [SVGO Documentation](https://github.com/svg/svgo)
- [SVG Optimization Guide](https://css-tricks.com/understanding-and-manually-improving-svg-optimization/)
- [SVG Accessibility](https://www.w3.org/WAI/tutorials/images/vector/)
- [SVG Sprites Guide](https://css-tricks.com/svg-sprites-use-better-icon-fonts/)
- [SVG vs Icon Fonts](https://css-tricks.com/icon-fonts-vs-svg/)
