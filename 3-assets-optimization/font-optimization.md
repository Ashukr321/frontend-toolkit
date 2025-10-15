# Font Optimization Guide

Font optimization is crucial for web performance as fonts can significantly impact loading times and user experience. This guide covers Google Fonts optimization, custom font loading strategies, and best practices.

## 🚀 Getting Started

### Font Formats Overview
| Format | Browser Support | Compression | Best For |
|--------|----------------|-------------|----------|
| **WOFF2** | 95%+ | Excellent | Modern browsers |
| **WOFF** | 90%+ | Good | Fallback |
| **TTF/OTF** | Universal | Poor | Legacy support |

### Quick Setup
```html
<!-- Optimized Google Fonts loading -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&display=swap" rel="stylesheet">
```

## 🛠️ Google Fonts Optimization

### 1. Preconnect and Preload
```html
<!-- Preconnect to Google Fonts domains -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<!-- Preload critical fonts -->
<link rel="preload" href="https://fonts.googleapis.com/css2?family=Roboto:wght@400&display=swap" as="style">
<link rel="preload" href="https://fonts.gstatic.com/s/roboto/v30/KFOmCnqEu92Fr1Mu4mxK.woff2" as="font" type="font/woff2" crossorigin>
```

### 2. Font Display Strategy
```html
<!-- Swap display for better performance -->
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&display=swap" rel="stylesheet">
```

```css
/* CSS font-display options */
@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  font-display: swap; /* auto, block, swap, fallback, optional */
}
```

### 3. Font Subsetting
```html
<!-- Subset fonts for specific languages -->
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400&text=ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789" rel="stylesheet">

<!-- Or use Google Fonts subset parameter -->
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400&subset=latin,latin-ext" rel="stylesheet">
```

### 4. Variable Fonts
```html
<!-- Single variable font instead of multiple weights -->
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@100..900&display=swap" rel="stylesheet">
```

```css
/* Use variable font weights */
.roboto-light { font-family: 'Roboto', sans-serif; font-weight: 300; }
.roboto-regular { font-family: 'Roboto', sans-serif; font-weight: 400; }
.roboto-bold { font-family: 'Roboto', sans-serif; font-weight: 700; }
```

## 🔧 Custom Font Loading

### 1. Font Face Declaration
```css
@font-face {
  font-family: 'CustomFont';
  src: url('fonts/custom-font.woff2') format('woff2'),
       url('fonts/custom-font.woff') format('woff'),
       url('fonts/custom-font.ttf') format('truetype');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'CustomFont';
  src: url('fonts/custom-font-bold.woff2') format('woff2'),
       url('fonts/custom-font-bold.woff') format('woff');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
```

### 2. Font Loading API
```javascript
// Modern font loading with Font Loading API
class FontLoader {
  constructor() {
    this.loadedFonts = new Set();
    this.loadingFonts = new Map();
  }
  
  async loadFont(fontFamily, fontUrl, options = {}) {
    const fontKey = `${fontFamily}-${fontUrl}`;
    
    if (this.loadedFonts.has(fontKey)) {
      return Promise.resolve();
    }
    
    if (this.loadingFonts.has(fontKey)) {
      return this.loadingFonts.get(fontKey);
    }
    
    const fontFace = new FontFace(fontFamily, `url(${fontUrl})`, options);
    
    const loadPromise = fontFace.load().then(() => {
      document.fonts.add(fontFace);
      this.loadedFonts.add(fontKey);
      this.loadingFonts.delete(fontKey);
    }).catch(error => {
      console.error(`Failed to load font ${fontFamily}:`, error);
      this.loadingFonts.delete(fontKey);
      throw error;
    });
    
    this.loadingFonts.set(fontKey, loadPromise);
    return loadPromise;
  }
  
  async loadFonts(fonts) {
    const loadPromises = fonts.map(font => 
      this.loadFont(font.family, font.url, font.options)
    );
    
    return Promise.allSettled(loadPromises);
  }
}

// Usage
const fontLoader = new FontLoader();

fontLoader.loadFonts([
  {
    family: 'CustomFont',
    url: '/fonts/custom-font.woff2',
    options: { weight: '400', style: 'normal' }
  },
  {
    family: 'CustomFont',
    url: '/fonts/custom-font-bold.woff2',
    options: { weight: '700', style: 'normal' }
  }
]).then(() => {
  console.log('All fonts loaded');
});
```

### 3. Fallback Fonts
```css
/* Font stack with fallbacks */
body {
  font-family: 'CustomFont', 'Helvetica Neue', Helvetica, Arial, sans-serif;
}

/* System font stack for better performance */
.system-fonts {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 
               'Helvetica Neue', Arial, sans-serif;
}
```

## 🎯 Advanced Optimization Techniques

### 1. Font Preloading
```html
<!-- Preload critical fonts -->
<link rel="preload" href="/fonts/custom-font.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="/fonts/custom-font-bold.woff2" as="font" type="font/woff2" crossorigin>
```

```javascript
// Dynamic preloading
function preloadFont(href, type = 'font/woff2') {
  const link = document.createElement('link');
  link.rel = 'preload';
  link.href = href;
  link.as = 'font';
  link.type = type;
  link.crossOrigin = 'anonymous';
  document.head.appendChild(link);
}

// Preload fonts based on user interaction
document.addEventListener('mouseover', () => {
  preloadFont('/fonts/custom-font.woff2');
}, { once: true });
```

### 2. Font Subsetting
```javascript
// Using fonttools for subsetting
// Install: pip install fonttools

// Command line subsetting
// pyftsubset font.ttf --text-file=chars.txt --output-file=font-subset.ttf

// JavaScript subsetting with fontkit
const fontkit = require('fontkit');
const fs = require('fs');

function subsetFont(inputPath, outputPath, text) {
  const font = fontkit.openSync(inputPath);
  const subset = font.createSubset();
  
  // Add characters from text
  for (const char of text) {
    subset.includeGlyphForString(char);
  }
  
  const buffer = subset.encode();
  fs.writeFileSync(outputPath, buffer);
}

// Usage
subsetFont('font.ttf', 'font-subset.ttf', 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789');
```

### 3. Variable Fonts
```css
/* Variable font definition */
@font-face {
  font-family: 'VariableFont';
  src: url('fonts/variable-font.woff2') format('woff2-variations');
  font-weight: 100 900;
  font-stretch: 75% 125%;
  font-style: normal;
  font-display: swap;
}

/* Using variable fonts */
.variable-font {
  font-family: 'VariableFont', sans-serif;
  font-weight: 400;
  font-stretch: 100%;
}

.variable-font-bold {
  font-weight: 700;
}

.variable-font-condensed {
  font-stretch: 75%;
}
```

## 🔧 Build Integration

### Webpack Configuration
```javascript
// webpack.config.js
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  module: {
    rules: [
      {
        test: /\.(woff|woff2|eot|ttf|otf)$/,
        use: {
          loader: 'file-loader',
          options: {
            name: 'fonts/[name].[contenthash].[ext]',
            outputPath: 'fonts/',
          },
        },
      },
      {
        test: /\.css$/,
        use: [
          MiniCssExtractPlugin.loader,
          'css-loader',
          {
            loader: 'postcss-loader',
            options: {
              postcssOptions: {
                plugins: [
                  require('autoprefixer'),
                  require('postcss-font-magician')({
                    foundries: ['google'],
                    variants: {
                      'Roboto': {
                        '300': [],
                        '400': [],
                        '700': []
                      }
                    },
                    foundries: ['google']
                  })
                ]
              }
            }
          }
        ]
      }
    ]
  },
  plugins: [
    new MiniCssExtractPlugin({
      filename: 'styles/[name].[contenthash].css',
    }),
  ],
};
```

### Vite Configuration
```javascript
// vite.config.js
import { defineConfig } from 'vite';

export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        assetFileNames: (assetInfo) => {
          if (/\.(woff|woff2|eot|ttf|otf)$/.test(assetInfo.name)) {
            return 'fonts/[name]-[hash][extname]';
          }
          return 'assets/[name]-[hash][extname]';
        },
      },
    },
  },
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `@import "src/styles/fonts.scss";`
      }
    }
  }
});
```

### PostCSS Configuration
```javascript
// postcss.config.js
module.exports = {
  plugins: [
    require('autoprefixer'),
    require('postcss-font-magician')({
      foundries: ['google'],
      variants: {
        'Roboto': {
          '300': [],
          '400': [],
          '700': []
        }
      },
      display: 'swap',
      foundries: ['google']
    })
  ]
};
```

## 📊 Performance Monitoring

### Font Loading Metrics
```javascript
// Monitor font loading performance
class FontPerformanceMonitor {
  constructor() {
    this.metrics = [];
    this.init();
  }
  
  init() {
    // Monitor font loading events
    document.fonts.addEventListener('loading', (event) => {
      console.log('Font loading:', event.fontface.family);
    });
    
    document.fonts.addEventListener('loadingdone', (event) => {
      console.log('Font loaded:', event.fontface.family);
      this.recordMetric(event.fontface);
    });
    
    document.fonts.addEventListener('loadingerror', (event) => {
      console.error('Font loading error:', event.fontface.family);
    });
    
    // Monitor layout shifts
    this.observeLayoutShifts();
  }
  
  observeLayoutShifts() {
    if ('PerformanceObserver' in window) {
      const observer = new PerformanceObserver((list) => {
        for (const entry of list.getEntries()) {
          if (entry.hadRecentInput) continue;
          
          const fontShift = entry.sources?.find(source => 
            source.node?.tagName === 'FONT' || 
            source.node?.style?.fontFamily
          );
          
          if (fontShift) {
            this.recordLayoutShift(entry);
          }
        }
      });
      
      observer.observe({ entryTypes: ['layout-shift'] });
    }
  }
  
  recordMetric(fontface) {
    const metric = {
      family: fontface.family,
      weight: fontface.weight,
      style: fontface.style,
      status: fontface.status,
      timestamp: Date.now()
    };
    
    this.metrics.push(metric);
    this.sendToAnalytics(metric);
  }
  
  recordLayoutShift(entry) {
    const metric = {
      type: 'layout-shift',
      value: entry.value,
      sources: entry.sources,
      timestamp: Date.now()
    };
    
    this.metrics.push(metric);
    
    if (entry.value > 0.1) {
      console.warn('Font-related layout shift detected:', entry.value);
    }
  }
  
  sendToAnalytics(metric) {
    if (window.gtag) {
      gtag('event', 'font_load', {
        event_category: 'performance',
        event_label: metric.family,
        value: metric.value || 0
      });
    }
  }
}

// Initialize monitor
new FontPerformanceMonitor();
```

### Font Size Analysis
```javascript
// Analyze font file sizes
function analyzeFontSizes(fontDir) {
  const fs = require('fs');
  const path = require('path');
  
  const results = [];
  
  fs.readdirSync(fontDir).forEach(file => {
    const filePath = path.join(fontDir, file);
    const stats = fs.statSync(filePath);
    const ext = path.extname(file).toLowerCase();
    
    results.push({
      file,
      size: stats.size,
      sizeKB: Math.round(stats.size / 1024),
      format: ext.slice(1).toUpperCase()
    });
  });
  
  return results.sort((a, b) => b.size - a.size);
}

// Usage
const fontSizes = analyzeFontSizes('./public/fonts');
console.table(fontSizes);
```

## 🚨 Common Issues & Solutions

### 1. Flash of Unstyled Text (FOUT)
```css
/* ❌ Problem: FOUT with font-display: swap */
@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  font-display: swap; /* Causes FOUT */
}

/* ✅ Solution: Use font-display: optional */
@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  font-display: optional; /* Prevents FOUT */
}

/* ✅ Alternative: Preload fonts */
<link rel="preload" href="/fonts/custom-font.woff2" as="font" type="font/woff2" crossorigin>
```

### 2. Layout Shift
```css
/* ❌ Problem: No fallback font metrics */
body {
  font-family: 'CustomFont', sans-serif;
}

/* ✅ Solution: Match fallback font metrics */
body {
  font-family: 'CustomFont', 'Helvetica Neue', Helvetica, Arial, sans-serif;
  font-size-adjust: 0.5; /* Adjust fallback font size */
}

/* ✅ Alternative: Use font-feature-settings */
.custom-font {
  font-family: 'CustomFont', sans-serif;
  font-feature-settings: 'kern' 1;
  font-kerning: normal;
}
```

### 3. Large Font Files
```javascript
// ❌ Problem: Loading entire font family
@font-face {
  font-family: 'Roboto';
  src: url('roboto-all-weights.woff2') format('woff2');
}

// ✅ Solution: Load only needed weights
@font-face {
  font-family: 'Roboto';
  src: url('roboto-400.woff2') format('woff2');
  font-weight: 400;
}

@font-face {
  font-family: 'Roboto';
  src: url('roboto-700.woff2') format('woff2');
  font-weight: 700;
}

// ✅ Alternative: Use variable fonts
@font-face {
  font-family: 'Roboto';
  src: url('roboto-variable.woff2') format('woff2-variations');
  font-weight: 100 900;
}
```

### 4. Poor Loading Experience
```html
<!-- ❌ Problem: Blocking font loading -->
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700" rel="stylesheet">

<!-- ✅ Solution: Non-blocking loading -->
<link rel="preload" href="https://fonts.googleapis.com/css2?family=Roboto:wght@400&display=swap" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Roboto:wght@400&display=swap"></noscript>
```

## 📚 Additional Resources

- [Web.dev Font Optimization](https://web.dev/font-best-practices/)
- [Google Fonts Optimization](https://developers.google.com/fonts/docs/getting_started)
- [Font Loading API](https://developer.mozilla.org/en-US/docs/Web/API/Font_Loading_API)
- [Variable Fonts Guide](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Fonts/Variable_Fonts_Guide)
- [Font Display Strategy](https://css-tricks.com/font-display-masses/)
