# Bundle Analysis Guide

Bundle analysis helps you understand what's contributing to your JavaScript bundle size and identify optimization opportunities. This guide covers tools and techniques for analyzing webpack, Vite, and other bundlers.

## 🚀 Getting Started

### Webpack Bundle Analyzer
```bash
# Install
npm install --save-dev webpack-bundle-analyzer

# Add to package.json
{
  "scripts": {
    "analyze": "npm run build && npx webpack-bundle-analyzer build/static/js/*.js"
  }
}

# Run analysis
npm run analyze
```

### Vite Bundle Analyzer
```bash
# Install
npm install --save-dev rollup-plugin-visualizer

# vite.config.js
import { visualizer } from 'rollup-plugin-visualizer';

export default {
  plugins: [
    // ... other plugins
    visualizer({
      filename: 'dist/stats.html',
      open: true,
      gzipSize: true,
      brotliSize: true,
    }),
  ],
};
```

## 📊 Understanding Bundle Analysis

### Key Metrics

#### Bundle Size Breakdown
- **Gzipped Size**: Compressed bundle size (most important)
- **Parsed Size**: Uncompressed bundle size
- **Stat Size**: Raw file size

#### Module Analysis
- **Node Modules**: Third-party dependencies
- **Source Code**: Your application code
- **Assets**: Images, fonts, etc.

### Common Visualization Types

#### Treemap View
- **Box size**: Represents file size
- **Color**: Represents file type
- **Hierarchy**: Shows import relationships

#### Network View
- Shows how modules are loaded
- Identifies code splitting opportunities
- Reveals duplicate dependencies

## 🛠️ Webpack Analysis

### Basic Configuration
```javascript
// webpack.config.js
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  // ... other config
  plugins: [
    // Only analyze when ANALYZE=true
    process.env.ANALYZE && new BundleAnalyzerPlugin({
      analyzerMode: 'server',
      openAnalyzer: true,
    }),
  ].filter(Boolean),
};
```

### Advanced Analysis
```javascript
// webpack.config.js
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  // ... other config
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: 'static',
      reportFilename: 'bundle-report.html',
      openAnalyzer: false,
      generateStatsFile: true,
      statsFilename: 'bundle-stats.json',
      statsOptions: {
        source: false,
        modules: false,
        chunks: false,
        chunkModules: false,
        chunkOrigins: false,
        providedExports: false,
        optimizationBailout: false,
        errorDetails: false,
        reasons: false,
        usedExports: false,
      },
    }),
  ],
};
```

### Custom Analysis Script
```javascript
// scripts/analyze-bundle.js
const fs = require('fs');
const path = require('path');
const { execSync } = require('child_process');

// Generate stats
execSync('npm run build', { stdio: 'inherit' });

// Read stats file
const statsPath = path.join(__dirname, '../dist/bundle-stats.json');
const stats = JSON.parse(fs.readFileSync(statsPath, 'utf8'));

// Analyze chunks
const chunks = stats.chunks;
const largeChunks = chunks.filter(chunk => chunk.size > 100000); // > 100KB

console.log('Large chunks:', largeChunks.map(chunk => ({
  name: chunk.names[0],
  size: `${(chunk.size / 1024).toFixed(2)}KB`,
  modules: chunk.modules.length,
})));

// Analyze modules
const modules = stats.modules;
const largeModules = modules
  .filter(module => module.size > 50000) // > 50KB
  .sort((a, b) => b.size - a.size)
  .slice(0, 10);

console.log('\nLargest modules:');
largeModules.forEach(module => {
  console.log(`${module.name}: ${(module.size / 1024).toFixed(2)}KB`);
});
```

## 🎯 Common Bundle Issues & Solutions

### 1. Large Third-Party Libraries

#### Problem: Entire library imported
```javascript
// ❌ Importing entire lodash
import _ from 'lodash';

// ❌ Importing entire moment.js
import moment from 'moment';
```

#### Solution: Tree shaking and selective imports
```javascript
// ✅ Import only what you need
import { debounce, throttle } from 'lodash';

// ✅ Use tree-shakeable alternatives
import dayjs from 'dayjs'; // 2KB vs moment's 67KB
import dateFns from 'date-fns'; // Modular date library

// ✅ Dynamic imports for large libraries
const Chart = lazy(() => import('chart.js'));
```

### 2. Duplicate Dependencies

#### Problem: Multiple versions of same library
```bash
# Check for duplicates
npm ls --depth=0

# Common duplicates
npm ls react
npm ls lodash
```

#### Solution: Resolve duplicates
```javascript
// webpack.config.js - resolve duplicates
module.exports = {
  resolve: {
    alias: {
      'react': path.resolve('./node_modules/react'),
      'react-dom': path.resolve('./node_modules/react-dom'),
    },
  },
  optimization: {
    splitChunks: {
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        },
      },
    },
  },
};
```

### 3. Unused Code

#### Problem: Dead code not removed
```javascript
// ❌ Unused imports
import { unusedFunction } from './utils';
import { AnotherUnused } from './components';

// ❌ Unused CSS
import './old-styles.css';
```

#### Solution: Tree shaking and dead code elimination
```javascript
// ✅ Use ES modules
export const usedFunction = () => {};
export const unusedFunction = () => {}; // Will be tree-shaken

// ✅ Configure tree shaking
// webpack.config.js
module.exports = {
  mode: 'production',
  optimization: {
    usedExports: true,
    sideEffects: false,
  },
};
```

### 4. Large Images in Bundle

#### Problem: Images imported as modules
```javascript
// ❌ Large images as imports
import heroImage from './images/hero.jpg'; // 2MB image
import logo from './images/logo.svg';
```

#### Solution: External assets and optimization
```javascript
// ✅ Use public folder for large images
// Move to public/images/ and reference directly
<img src="/images/hero.jpg" alt="Hero" />

// ✅ Optimize images
// Use WebP/AVIF formats
// Implement lazy loading
// Use responsive images
```

## 🔧 Advanced Optimization Techniques

### 1. Code Splitting Strategies

#### Route-based Splitting
```javascript
// ✅ Lazy load routes
import { lazy, Suspense } from 'react';

const Home = lazy(() => import('./pages/Home'));
const About = lazy(() => import('./pages/About'));
const Contact = lazy(() => import('./pages/Contact'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Router>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/contact" element={<Contact />} />
      </Router>
    </Suspense>
  );
}
```

#### Component-based Splitting
```javascript
// ✅ Lazy load heavy components
const Chart = lazy(() => import('./components/Chart'));
const DataTable = lazy(() => import('./components/DataTable'));
const RichTextEditor = lazy(() => import('./components/RichTextEditor'));

function Dashboard() {
  const [activeTab, setActiveTab] = useState('overview');
  
  return (
    <div>
      <Tabs value={activeTab} onChange={setActiveTab}>
        <Tab value="overview" label="Overview" />
        <Tab value="analytics" label="Analytics" />
        <Tab value="content" label="Content" />
      </Tabs>
      
      {activeTab === 'overview' && <Overview />}
      {activeTab === 'analytics' && (
        <Suspense fallback={<div>Loading chart...</div>}>
          <Chart />
        </Suspense>
      )}
      {activeTab === 'content' && (
        <Suspense fallback={<div>Loading editor...</div>}>
          <RichTextEditor />
        </Suspense>
      )}
    </div>
  );
}
```

### 2. Bundle Optimization

#### Webpack Optimization
```javascript
// webpack.config.js
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        // Vendor libraries
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
          priority: 10,
        },
        // Common chunks
        common: {
          name: 'common',
          minChunks: 2,
          chunks: 'all',
          priority: 5,
          reuseExistingChunk: true,
        },
        // React specific
        react: {
          test: /[\\/]node_modules[\\/](react|react-dom)[\\/]/,
          name: 'react',
          chunks: 'all',
          priority: 20,
        },
      },
    },
    // Runtime chunk
    runtimeChunk: {
      name: 'runtime',
    },
  },
};
```

#### Vite Optimization
```javascript
// vite.config.js
export default {
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          // Vendor chunks
          vendor: ['react', 'react-dom'],
          ui: ['@mui/material', '@mui/icons-material'],
          utils: ['lodash', 'date-fns'],
        },
      },
    },
    // Enable compression
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,
        drop_debugger: true,
      },
    },
  },
};
```

### 3. Bundle Size Monitoring

#### CI/CD Integration
```yaml
# .github/workflows/bundle-analysis.yml
name: Bundle Analysis
on: [push, pull_request]

jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run build
      - uses: preactjs/compressed-size-action@v2
        with:
          repo-token: ${{ secrets.GITHUB_TOKEN }}
          pattern: './dist/**/*.{js,css}'
          exclude: '{**/*.map,**/node_modules/**}'
```

#### Bundle Size Budget
```javascript
// webpack.config.js
module.exports = {
  performance: {
    hints: 'warning',
    maxEntrypointSize: 512000, // 500KB
    maxAssetSize: 512000, // 500KB
    assetFilter: function(assetFilename) {
      return assetFilename.endsWith('.js') || assetFilename.endsWith('.css');
    },
  },
};
```

## 📊 Analysis Tools Comparison

| Tool | Best For | Features |
|------|----------|----------|
| **Webpack Bundle Analyzer** | Webpack projects | Interactive treemap, detailed stats |
| **Vite Bundle Analyzer** | Vite projects | Fast analysis, modern UI |
| **Source Map Explorer** | Any bundler | Source map analysis |
| **Bundlephobia** | Package analysis | Individual package size |
| **Webpack Bundle Size Analyzer** | CI/CD | Automated analysis |

### Source Map Explorer
```bash
# Install
npm install --save-dev source-map-explorer

# Analyze
npx source-map-explorer 'build/static/js/*.js'
```

### Bundlephobia API
```javascript
// Check package size before installing
const packageSize = await fetch(
  'https://bundlephobia.com/api/size?package=lodash'
).then(r => r.json());

console.log(`lodash: ${packageSize.gzip} gzipped`);
```

## 🚨 Common Pitfalls

### 1. Over-optimization
```javascript
// ❌ Don't split everything
const TinyComponent = lazy(() => import('./TinyComponent')); // 1KB component

// ✅ Only split significant chunks
const HeavyChart = lazy(() => import('./HeavyChart')); // 500KB component
```

### 2. Incorrect Chunk Configuration
```javascript
// ❌ Too many small chunks
splitChunks: {
  chunks: 'all',
  minSize: 1000, // Too small
  maxSize: 2000, // Too small
}

// ✅ Reasonable chunk sizes
splitChunks: {
  chunks: 'all',
  minSize: 20000, // 20KB minimum
  maxSize: 244000, // 244KB maximum
}
```

### 3. Missing Compression
```javascript
// ❌ No compression
module.exports = {
  mode: 'production',
  // Missing compression plugin
};

// ✅ Enable compression
const CompressionPlugin = require('compression-webpack-plugin');

module.exports = {
  plugins: [
    new CompressionPlugin({
      algorithm: 'gzip',
      test: /\.(js|css|html|svg)$/,
      threshold: 8192,
      minRatio: 0.8,
    }),
  ],
};
```

## 📚 Additional Resources

- [Webpack Bundle Analyzer](https://github.com/webpack-contrib/webpack-bundle-analyzer)
- [Bundlephobia](https://bundlephobia.com/) - Package size analysis
- [Source Map Explorer](https://github.com/danvk/source-map-explorer)
- [Webpack Performance Guide](https://webpack.js.org/guides/caching/)
- [Vite Build Options](https://vitejs.dev/config/build-options.html)
