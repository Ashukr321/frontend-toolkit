# Assets Optimization Guide

Optimizing assets (images, SVGs, fonts) is crucial for web performance. This section covers techniques, tools, and best practices for reducing asset sizes while maintaining quality.

## 🎯 Optimization Goals

### Performance
- Reduce file sizes by 60-80%
- Faster page load times
- Lower bandwidth usage
- Better Core Web Vitals scores

### Quality
- Maintain visual quality
- Support high-DPI displays
- Preserve accessibility features
- Ensure cross-browser compatibility

### User Experience
- Faster loading images
- Progressive enhancement
- Responsive images
- Lazy loading

## 🛠️ Tools Covered

| Tool | Purpose | Best For |
|------|---------|----------|
| [Image Compression](./image-compression.md) | Reduce image file sizes | JPEG, PNG, WebP, AVIF optimization |
| [SVG Optimization](./svg-optimization.md) | Optimize vector graphics | Icons, illustrations, logos |
| [Font Optimization](./font-optimization.md) | Optimize web fonts | Google Fonts, custom fonts, loading strategies |

## 📊 Asset Types & Optimization

### Images
- **JPEG**: Photos, complex images (lossy compression)
- **PNG**: Graphics with transparency (lossless compression)
- **WebP**: Modern format (25-35% smaller than JPEG)
- **AVIF**: Next-gen format (50% smaller than JPEG)

### Vector Graphics
- **SVG**: Scalable icons and illustrations
- **Icon fonts**: Icon collections
- **CSS sprites**: Multiple small images

### Fonts
- **WOFF2**: Modern web font format
- **WOFF**: Fallback for older browsers
- **Variable fonts**: Single font file with multiple weights/styles

## 🚀 Quick Start Checklist

### Image Optimization
- [ ] Convert to modern formats (WebP/AVIF)
- [ ] Implement responsive images
- [ ] Add lazy loading
- [ ] Use appropriate compression levels
- [ ] Optimize for different screen densities

### SVG Optimization
- [ ] Remove unnecessary elements
- [ ] Optimize paths and shapes
- [ ] Minimize file size
- [ ] Ensure accessibility
- [ ] Use inline or sprite strategies

### Font Optimization
- [ ] Use WOFF2 format
- [ ] Implement font display strategies
- [ ] Preload critical fonts
- [ ] Use font subsetting
- [ ] Consider variable fonts

## 🔧 Build Integration

### Webpack Configuration
```javascript
// webpack.config.js
module.exports = {
  module: {
    rules: [
      {
        test: /\.(png|jpe?g|gif|svg)$/,
        use: [
          {
            loader: 'file-loader',
            options: {
              name: '[name].[contenthash].[ext]',
              outputPath: 'images/',
            },
          },
          {
            loader: 'image-webpack-loader',
            options: {
              mozjpeg: { progressive: true, quality: 80 },
              optipng: { enabled: false },
              pngquant: { quality: [0.65, 0.90], speed: 4 },
              gifsicle: { interlaced: false },
              webp: { quality: 80 },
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

export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        assetFileNames: (assetInfo) => {
          const info = assetInfo.name.split('.');
          const ext = info[info.length - 1];
          if (/\.(png|jpe?g|gif|svg)$/.test(assetInfo.name)) {
            return `images/[name]-[hash][extname]`;
          }
          return `assets/[name]-[hash][extname]`;
        },
      },
    },
  },
});
```

## 📈 Performance Impact

### Before Optimization
- **Large images**: 500KB - 2MB
- **Unoptimized SVGs**: 10-50KB
- **Multiple font files**: 200-500KB total
- **Poor loading experience**: Layout shifts, slow loading

### After Optimization
- **Optimized images**: 50-200KB (60-80% reduction)
- **Optimized SVGs**: 2-10KB (70-90% reduction)
- **Optimized fonts**: 50-150KB (70-80% reduction)
- **Better UX**: Faster loading, no layout shifts

## 🔗 Related Sections

- [Performance](../1-performance/) - Performance monitoring and optimization
- [Build & Deploy](../5-build-deploy/) - Build-time asset optimization
- [Network & API](../4-network-api/) - Caching and delivery optimization

## 📚 Additional Resources

- [Web.dev Image Optimization](https://web.dev/fast/#optimize-your-images)
- [Google Images Best Practices](https://developers.google.com/search/docs/advanced/guidelines/google-images)
- [SVG Optimization Guide](https://css-tricks.com/understanding-and-manually-improving-svg-optimization/)
- [Web Font Optimization](https://web.dev/font-best-practices/)
