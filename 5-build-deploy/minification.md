# Minification & Compression Guide

Minification and compression are crucial for reducing bundle sizes and improving loading performance. This guide covers various minification techniques, compression strategies, and optimization tools.

## 🚀 Getting Started

### Minification Benefits
- **Reduced Bundle Size**: 30-70% size reduction
- **Faster Downloads**: Less data to transfer
- **Better Caching**: Smaller files cache more efficiently
- **Improved Performance**: Faster parsing and execution

### Types of Minification
1. **JavaScript Minification**: Remove whitespace, shorten variables
2. **CSS Minification**: Remove unnecessary characters
3. **HTML Minification**: Compress markup
4. **Asset Compression**: Images, fonts, and other assets

## 🛠️ JavaScript Minification

### Terser Configuration
```javascript
// webpack.config.js
const TerserPlugin = require('terser-webpack-plugin');

module.exports = {
  optimization: {
    minimize: true,
    minimizer: [
      new TerserPlugin({
        terserOptions: {
          compress: {
            drop_console: true,        // Remove console.log statements
            drop_debugger: true,       // Remove debugger statements
            pure_funcs: ['console.log', 'console.info'], // Remove specific functions
            dead_code: true,           // Remove unreachable code
            conditionals: true,        // Optimize if statements
            evaluate: true,            // Evaluate constant expressions
            booleans: true,            // Optimize boolean expressions
            loops: true,               // Optimize loops
            unused: true,              // Remove unused variables
            if_return: true,           // Optimize if-return statements
            join_vars: true,           // Join variable declarations
            cascade: true,             // Cascade variable assignments
            side_effects: false,       // Assume no side effects
          },
          mangle: {
            toplevel: true,            // Mangle top-level names
            eval: true,                // Mangle names in eval
            keep_fnames: false,        // Don't preserve function names
            reserved: ['$', 'exports', 'require'], // Reserved names
          },
          format: {
            comments: false,           // Remove comments
            beautify: false,           // Don't beautify output
            ecma: 2020,               // Target ECMAScript version
          },
          ecma: 2020,                 // Parse as ECMAScript 2020
          ie8: false,                 // Don't support IE8
          safari10: true,             // Support Safari 10
        },
        extractComments: false,        // Don't extract comments to separate file
        parallel: true,               // Use parallel processing
      }),
    ],
  },
};
```

### Advanced Terser Options
```javascript
// Advanced terser configuration
const TerserPlugin = require('terser-webpack-plugin');

module.exports = {
  optimization: {
    minimizer: [
      new TerserPlugin({
        terserOptions: {
          compress: {
            // Advanced compression options
            arguments: true,           // Replace arguments[index] with parameter name
            arrows: true,              // Convert functions to arrow functions
            collapse_vars: true,       // Collapse single-use variables
            comparisons: true,         // Optimize comparisons
            computed_props: true,      // Optimize computed properties
            hoist_funs: true,          // Hoist function declarations
            hoist_props: true,         // Hoist property access
            hoist_vars: false,         // Don't hoist var declarations
            inline: 3,                 // Inline functions with 3 or fewer statements
            keep_fargs: false,         // Don't keep function arguments
            keep_fnames: false,        // Don't keep function names
            keep_infinity: true,       // Keep Infinity
            loops: true,               // Optimize loops
            negate_iife: true,         // Negate immediately invoked functions
            properties: true,          // Optimize property access
            reduce_funcs: true,        // Reduce function expressions
            reduce_vars: true,         // Reduce variable declarations
            sequences: true,           // Combine statements
            switches: true,            // Optimize switch statements
            typeofs: true,             // Optimize typeof expressions
            unsafe: false,             // Don't use unsafe optimizations
            unsafe_arrows: false,      // Don't use unsafe arrow functions
            unsafe_comps: false,       // Don't use unsafe comparisons
            unsafe_Function: false,    // Don't use unsafe Function constructor
            unsafe_math: false,        // Don't use unsafe math operations
            unsafe_proto: false,       // Don't use unsafe prototype access
            unsafe_regexp: false,      // Don't use unsafe regexp operations
            unsafe_undefined: false,   // Don't use unsafe undefined access
            unused: true,              // Remove unused variables
          },
          mangle: {
            // Advanced mangling options
            properties: {
              regex: /^_/,             // Mangle properties starting with _
            },
          },
        },
      }),
    ],
  },
};
```

### SWC Minification
```javascript
// webpack.config.js with SWC
const { swcMinify } = require('swc-loader');

module.exports = {
  module: {
    rules: [
      {
        test: /\.js$/,
        use: {
          loader: 'swc-loader',
          options: {
            jsc: {
              parser: {
                syntax: 'ecmascript',
                jsx: true,
              },
              transform: {
                react: {
                  pragma: 'React.createElement',
                },
              },
              minify: {
                compress: {
                  drop_console: true,
                  drop_debugger: true,
                },
                mangle: true,
              },
            },
          },
        },
      },
    ],
  },
};
```

## 🎯 CSS Minification

### CSS Minimizer Plugin
```javascript
// webpack.config.js
const CssMinimizerPlugin = require('css-minimizer-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/,
        use: [
          MiniCssExtractPlugin.loader,
          'css-loader',
          'postcss-loader',
        ],
      },
    ],
  },
  plugins: [
    new MiniCssExtractPlugin({
      filename: 'css/[name].[contenthash].css',
    }),
  ],
  optimization: {
    minimizer: [
      new CssMinimizerPlugin({
        minimizerOptions: {
          preset: [
            'default',
            {
              discardComments: { removeAll: true },
              normalizeWhitespace: true,
              minifySelectors: true,
              minifyParams: true,
              minifyGradients: true,
              minifyFontValues: true,
              minifyTimingFunctions: true,
              minifyTransform: true,
              normalizeUrl: true,
              mergeRules: true,
              mergeLonghand: true,
              mergeAtRules: true,
              removeEmpty: true,
              removeUnusedAtRules: true,
              reduceIdents: true,
              normalizeDisplayValues: true,
              normalizePositions: true,
              normalizeRepeatStyle: true,
              normalizeString: true,
              normalizeUnicode: true,
              normalizeUnits: true,
              reduceTransforms: true,
              reduceInitial: true,
              reduceInheritance: true,
              reduceMedia: true,
              reduceNonAdjacentRules: true,
              reduceOutlines: true,
              reducePositions: true,
              reduceTimingFunctions: true,
              reduceTransforms: true,
              svgo: true,
            },
          ],
        },
      }),
    ],
  },
};
```

### PostCSS Minification
```javascript
// postcss.config.js
module.exports = {
  plugins: [
    require('cssnano')({
      preset: [
        'default',
        {
          discardComments: { removeAll: true },
          normalizeWhitespace: true,
          minifySelectors: true,
          minifyParams: true,
          minifyGradients: true,
          minifyFontValues: true,
          minifyTimingFunctions: true,
          minifyTransform: true,
          normalizeUrl: true,
          mergeRules: true,
          mergeLonghand: true,
          mergeAtRules: true,
          removeEmpty: true,
          removeUnusedAtRules: true,
          reduceIdents: true,
          normalizeDisplayValues: true,
          normalizePositions: true,
          normalizeRepeatStyle: true,
          normalizeString: true,
          normalizeUnicode: true,
          normalizeUnits: true,
          reduceTransforms: true,
          reduceInitial: true,
          reduceInheritance: true,
          reduceMedia: true,
          reduceNonAdjacentRules: true,
          reduceOutlines: true,
          reducePositions: true,
          reduceTimingFunctions: true,
          reduceTransforms: true,
          svgo: true,
        },
      ],
    }),
  ],
};
```

## 🔧 HTML Minification

### HTML Webpack Plugin
```javascript
// webpack.config.js
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html',
      minify: {
        removeComments: true,
        collapseWhitespace: true,
        removeRedundantAttributes: true,
        useShortDoctype: true,
        removeEmptyAttributes: true,
        removeStyleLinkTypeAttributes: true,
        keepClosingSlash: true,
        minifyJS: true,
        minifyCSS: true,
        minifyURLs: true,
      },
    }),
  ],
};
```

### HTML Minifier Options
```javascript
// html-minifier configuration
const minify = require('html-minifier').minify;

const minifyOptions = {
  removeComments: true,              // Remove HTML comments
  collapseWhitespace: true,          // Collapse whitespace
  removeRedundantAttributes: true,   // Remove redundant attributes
  useShortDoctype: true,             // Use short DOCTYPE
  removeEmptyAttributes: true,       // Remove empty attributes
  removeStyleLinkTypeAttributes: true, // Remove type attributes
  keepClosingSlash: true,            // Keep closing slash
  minifyJS: true,                    // Minify inline JavaScript
  minifyCSS: true,                   // Minify inline CSS
  minifyURLs: true,                  // Minify URLs
  removeAttributeQuotes: true,       // Remove unnecessary quotes
  removeOptionalTags: true,          // Remove optional tags
  removeEmptyElements: true,         // Remove empty elements
  lint: false,                       // Don't lint
  caseSensitive: false,              // Case insensitive
  conservativeCollapse: false,       // Don't conservatively collapse
  preserveLineBreaks: false,         // Don't preserve line breaks
  sortAttributes: true,              // Sort attributes
  sortClassName: true,               // Sort class names
  trimCustomFragments: true,         // Trim custom fragments
};
```

## 📊 Compression Strategies

### Gzip Compression
```javascript
// webpack.config.js
const CompressionPlugin = require('compression-webpack-plugin');

module.exports = {
  plugins: [
    new CompressionPlugin({
      algorithm: 'gzip',
      test: /\.(js|css|html|svg)$/,
      threshold: 8192,               // Only compress files larger than 8KB
      minRatio: 0.8,                 // Only compress if ratio is better than 80%
      deleteOriginalAssets: false,   // Keep original files
    }),
  ],
};
```

### Brotli Compression
```javascript
// webpack.config.js
const CompressionPlugin = require('compression-webpack-plugin');

module.exports = {
  plugins: [
    new CompressionPlugin({
      algorithm: 'brotliCompress',
      test: /\.(js|css|html|svg)$/,
      threshold: 8192,
      minRatio: 0.8,
      deleteOriginalAssets: false,
      compressionOptions: {
        level: 11,                   // Maximum compression level
        chunkSize: 32 * 1024,        // 32KB chunks
        params: {
          [require('zlib').constants.BROTLI_PARAM_MODE]: require('zlib').constants.BROTLI_MODE_TEXT,
          [require('zlib').constants.BROTLI_PARAM_QUALITY]: 11,
        },
      },
    }),
  ],
};
```

### Multiple Compression Formats
```javascript
// webpack.config.js
const CompressionPlugin = require('compression-webpack-plugin');

module.exports = {
  plugins: [
    // Gzip compression
    new CompressionPlugin({
      algorithm: 'gzip',
      test: /\.(js|css|html|svg)$/,
      threshold: 8192,
      minRatio: 0.8,
      filename: '[path][base].gz',
    }),
    
    // Brotli compression
    new CompressionPlugin({
      algorithm: 'brotliCompress',
      test: /\.(js|css|html|svg)$/,
      threshold: 8192,
      minRatio: 0.8,
      filename: '[path][base].br',
    }),
  ],
};
```

## 🎯 Advanced Optimization

### Tree Shaking Configuration
```javascript
// webpack.config.js
module.exports = {
  optimization: {
    usedExports: true,               // Enable tree shaking
    sideEffects: false,              // Mark as side-effect free
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        sideEffects: false,          // Mark JavaScript files as side-effect free
      },
    ],
  },
};

// package.json
{
  "sideEffects": [
    "*.css",
    "*.scss",
    "./src/setupTests.js"
  ]
}
```

### Dead Code Elimination
```javascript
// webpack.config.js
module.exports = {
  optimization: {
    usedExports: true,
    sideEffects: false,
    providedExports: true,
    concatenateModules: true,        // Enable module concatenation
  },
  plugins: [
    new webpack.DefinePlugin({
      'process.env.NODE_ENV': JSON.stringify('production'),
    }),
  ],
};
```

### Source Map Optimization
```javascript
// webpack.config.js
module.exports = {
  devtool: 'source-map',             // Generate source maps
  optimization: {
    minimizer: [
      new TerserPlugin({
        terserOptions: {
          sourceMap: true,            // Generate source maps for minified code
        },
      }),
    ],
  },
  plugins: [
    new webpack.SourceMapDevToolPlugin({
      filename: 'sourcemaps/[file].map',
      publicPath: 'https://example.com/sourcemaps/',
      fileContext: 'public',
    }),
  ],
};
```

## 📊 Performance Monitoring

### Bundle Size Analysis
```javascript
// scripts/analyze-bundle.js
const fs = require('fs');
const path = require('path');
const gzipSize = require('gzip-size');

function analyzeBundleSize() {
  const distPath = path.join(__dirname, 'dist');
  const files = fs.readdirSync(distPath, { recursive: true });
  
  const stats = files
    .filter(file => /\.(js|css)$/.test(file))
    .map(file => {
      const filePath = path.join(distPath, file);
      const content = fs.readFileSync(filePath);
      const originalSize = content.length;
      const gzippedSize = gzipSize.sync(content);
      
      return {
        file,
        originalSize: Math.round(originalSize / 1024),
        gzippedSize: Math.round(gzippedSize / 1024),
        compressionRatio: Math.round((1 - gzippedSize / originalSize) * 100),
      };
    })
    .sort((a, b) => b.originalSize - a.originalSize);
  
  console.log('Bundle Size Analysis:');
  console.table(stats);
  
  const totalOriginal = stats.reduce((sum, file) => sum + file.originalSize, 0);
  const totalGzipped = stats.reduce((sum, file) => sum + file.gzippedSize, 0);
  
  console.log(`Total original size: ${totalOriginal}KB`);
  console.log(`Total gzipped size: ${totalGzipped}KB`);
  console.log(`Overall compression: ${Math.round((1 - totalGzipped / totalOriginal) * 100)}%`);
}

analyzeBundleSize();
```

### Compression Monitoring
```javascript
// scripts/compression-monitor.js
const fs = require('fs');
const path = require('path');
const gzipSize = require('gzip-size');
const brotliSize = require('brotli-size');

function monitorCompression() {
  const distPath = path.join(__dirname, 'dist');
  const files = fs.readdirSync(distPath, { recursive: true });
  
  const results = files
    .filter(file => /\.(js|css|html|svg)$/.test(file))
    .map(file => {
      const filePath = path.join(distPath, file);
      const content = fs.readFileSync(filePath);
      const originalSize = content.length;
      const gzippedSize = gzipSize.sync(content);
      const brotliSizeValue = brotliSize.sync(content);
      
      return {
        file,
        original: Math.round(originalSize / 1024),
        gzip: Math.round(gzippedSize / 1024),
        brotli: Math.round(brotliSizeValue / 1024),
        gzipRatio: Math.round((1 - gzippedSize / originalSize) * 100),
        brotliRatio: Math.round((1 - brotliSizeValue / originalSize) * 100),
      };
    });
  
  console.log('Compression Analysis:');
  console.table(results);
}

monitorCompression();
```

## 🚨 Common Issues & Solutions

### 1. Minification Breaking Code
```javascript
// ❌ Problem: Minification breaks code
const config = {
  apiUrl: process.env.NODE_ENV === 'production' ? 'https://api.example.com' : 'http://localhost:3000'
};

// ✅ Solution: Use webpack DefinePlugin
// webpack.config.js
new webpack.DefinePlugin({
  'process.env.NODE_ENV': JSON.stringify('production'),
  'process.env.API_URL': JSON.stringify('https://api.example.com'),
});
```

### 2. Source Map Issues
```javascript
// ❌ Problem: Source maps not working
module.exports = {
  devtool: 'source-map',
  optimization: {
    minimizer: [
      new TerserPlugin({
        terserOptions: {
          sourceMap: false, // Missing source map
        },
      }),
    ],
  },
};

// ✅ Solution: Enable source maps
module.exports = {
  devtool: 'source-map',
  optimization: {
    minimizer: [
      new TerserPlugin({
        terserOptions: {
          sourceMap: true, // Enable source maps
        },
      }),
    ],
  },
};
```

### 3. Compression Not Working
```javascript
// ❌ Problem: Compression not applied
module.exports = {
  plugins: [
    new CompressionPlugin({
      algorithm: 'gzip',
      test: /\.(js|css)$/,
      threshold: 8192,
      minRatio: 0.8,
    }),
  ],
};

// ✅ Solution: Check server configuration
// nginx.conf
location ~* \.(js|css)$ {
    gzip_static on;
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

## 📚 Additional Resources

- [Terser Documentation](https://terser.org/docs/api-reference.html)
- [CSS Nano Documentation](https://cssnano.co/)
- [HTML Minifier Documentation](https://github.com/kangax/html-minifier)
- [Compression Plugin](https://github.com/webpack-contrib/compression-webpack-plugin)
- [Bundle Analysis Tools](https://webpack.js.org/guides/code-splitting/)
