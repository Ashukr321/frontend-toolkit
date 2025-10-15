# Image Compression & Optimization

This guide covers comprehensive image optimization techniques, tools, and best practices to reduce file sizes while maintaining visual quality.

## 🚀 Getting Started

### Image Formats Overview
| Format | Best For | Compression | Browser Support |
|--------|----------|-------------|-----------------|
| **JPEG** | Photos, complex images | Lossy | Universal |
| **PNG** | Graphics, transparency | Lossless | Universal |
| **WebP** | Modern alternative | Lossy/Lossless | 95%+ |
| **AVIF** | Next-gen format | Lossy/Lossless | 80%+ |

### Quick Setup
```bash
# Install optimization tools
npm install --save-dev imagemin imagemin-mozjpeg imagemin-pngquant imagemin-webp

# Or use CLI tools
npm install -g imagemin-cli imagemin-mozjpeg imagemin-pngquant imagemin-webp
```

## 🛠️ Compression Tools

### 1. TinyPNG/TinyJPG (Online)
```bash
# API usage
curl --user api:YOUR_API_KEY \
     --data-binary @input.png \
     -o output.png \
     https://api.tinify.com/shrink
```

### 2. Squoosh (Web Tool)
- Visit [squoosh.app](https://squoosh.app/)
- Drag and drop images
- Compare different formats and settings
- Download optimized versions

### 3. ImageMagick (CLI)
```bash
# Install ImageMagick
# Ubuntu/Debian
sudo apt-get install imagemagick

# macOS
brew install imagemagick

# Windows
# Download from https://imagemagick.org/

# Basic compression
convert input.jpg -quality 80 output.jpg
convert input.png -strip -quality 85 output.png

# Resize and compress
convert input.jpg -resize 800x600 -quality 80 output.jpg

# Convert to WebP
convert input.jpg -quality 80 output.webp
```

### 4. Sharp (Node.js)
```javascript
const sharp = require('sharp');

// Basic compression
await sharp('input.jpg')
  .jpeg({ quality: 80 })
  .toFile('output.jpg');

// Resize and compress
await sharp('input.jpg')
  .resize(800, 600)
  .jpeg({ quality: 80, progressive: true })
  .toFile('output.jpg');

// Convert to WebP
await sharp('input.jpg')
  .webp({ quality: 80 })
  .toFile('output.webp');

// Convert to AVIF
await sharp('input.jpg')
  .avif({ quality: 80 })
  .toFile('output.avif');
```

## 📊 Format-Specific Optimization

### JPEG Optimization
```javascript
// Sharp configuration
const jpegConfig = {
  quality: 80,        // 60-90 for web
  progressive: true,  // Progressive loading
  mozjpeg: true,     // Use mozjpeg encoder
  chromaSubsampling: '4:4:4' // Better quality
};

// ImageMagick command
convert input.jpg -quality 80 -interlace Plane output.jpg

// Webpack loader
module.exports = {
  module: {
    rules: [
      {
        test: /\.(jpe?g)$/,
        use: [
          {
            loader: 'file-loader',
            options: { name: '[name].[contenthash].[ext]' }
          },
          {
            loader: 'image-webpack-loader',
            options: {
              mozjpeg: { progressive: true, quality: 80 }
            }
          }
        ]
      }
    ]
  }
};
```

### PNG Optimization
```javascript
// Sharp configuration
const pngConfig = {
  quality: 90,        // Higher quality for PNG
  compressionLevel: 9, // Maximum compression
  adaptiveFiltering: true,
  palette: true       // Use palette for simple images
};

// ImageMagick command
convert input.png -strip -quality 90 output.png

// PNGQuant for better compression
pngquant --quality=65-90 input.png --output output.png

// Webpack loader
module.exports = {
  module: {
    rules: [
      {
        test: /\.png$/,
        use: [
          {
            loader: 'file-loader',
            options: { name: '[name].[contenthash].[ext]' }
          },
          {
            loader: 'image-webpack-loader',
            options: {
              pngquant: { quality: [0.65, 0.90], speed: 4 }
            }
          }
        ]
      }
    ]
  }
};
```

### WebP Optimization
```javascript
// Sharp configuration
const webpConfig = {
  quality: 80,        // 60-90 for web
  lossless: false,    // Use lossy compression
  nearLossless: false,
  smartSubsample: true,
  reductionEffort: 4
};

// cwebp command line
cwebp -q 80 input.jpg -o output.webp

// Webpack loader
module.exports = {
  module: {
    rules: [
      {
        test: /\.(jpe?g|png)$/,
        use: [
          {
            loader: 'file-loader',
            options: { name: '[name].[contenthash].[ext]' }
          },
          {
            loader: 'image-webpack-loader',
            options: {
              webp: { quality: 80 }
            }
          }
        ]
      }
    ]
  }
};
```

### AVIF Optimization
```javascript
// Sharp configuration
const avifConfig = {
  quality: 50,        // AVIF is very efficient
  lossless: false,
  effort: 4          // Higher effort = better compression
};

// avifenc command line
avifenc --min 0 --max 63 -a end-usage=q -a cq-level=32 input.jpg output.avif

// Webpack loader (requires @squoosh/lib)
const { ImagePool } = require('@squoosh/lib');
const imagePool = new ImagePool();

// Process images
const image = imagePool.ingestImage('input.jpg');
await image.encode({
  avif: { quality: 50 }
});
```

## 🎯 Responsive Images

### HTML Implementation
```html
<!-- Modern responsive images -->
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <source media="(max-width: 768px)" srcset="image-mobile.jpg">
  <source media="(max-width: 1200px)" srcset="image-tablet.jpg">
  <img src="image-desktop.jpg" alt="Description" loading="lazy">
</picture>

<!-- Srcset for different densities -->
<img 
  srcset="image-320w.jpg 320w,
          image-640w.jpg 640w,
          image-1280w.jpg 1280w"
  sizes="(max-width: 768px) 100vw, 50vw"
  src="image-640w.jpg"
  alt="Description"
  loading="lazy"
>
```

### React Component
```jsx
import React from 'react';

const ResponsiveImage = ({ 
  src, 
  alt, 
  className = '', 
  sizes = '(max-width: 768px) 100vw, 50vw',
  loading = 'lazy'
}) => {
  const getSrcSet = (baseSrc, format) => {
    const baseName = baseSrc.replace(/\.[^/.]+$/, '');
    const extension = format || 'jpg';
    
    return [
      `${baseName}-320w.${extension} 320w`,
      `${baseName}-640w.${extension} 640w`,
      `${baseName}-1280w.${extension} 1280w`
    ].join(', ');
  };

  return (
    <picture>
      <source srcSet={getSrcSet(src, 'avif')} type="image/avif" />
      <source srcSet={getSrcSet(src, 'webp')} type="image/webp" />
      <img
        srcSet={getSrcSet(src)}
        sizes={sizes}
        src={src}
        alt={alt}
        className={className}
        loading={loading}
      />
    </picture>
  );
};

export default ResponsiveImage;
```

### Next.js Image Component
```jsx
import Image from 'next/image';

function OptimizedImage({ src, alt, width, height, priority = false }) {
  return (
    <Image
      src={src}
      alt={alt}
      width={width}
      height={height}
      priority={priority}
      placeholder="blur"
      blurDataURL="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQ..."
      sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
    />
  );
}
```

## 🔧 Build-Time Optimization

### Webpack Configuration
```javascript
// webpack.config.js
const ImageMinimizerPlugin = require('image-minimizer-webpack-plugin');

module.exports = {
  module: {
    rules: [
      {
        test: /\.(jpe?g|png|gif|svg)$/i,
        type: 'asset/resource',
        generator: {
          filename: 'images/[name].[contenthash][ext]'
        }
      }
    ]
  },
  plugins: [
    new ImageMinimizerPlugin({
      minimizer: {
        implementation: ImageMinimizerPlugin.imageminMinify,
        options: {
          plugins: [
            ['mozjpeg', { quality: 80, progressive: true }],
            ['pngquant', { quality: [0.65, 0.90], speed: 4 }],
            ['gifsicle', { interlaced: true }],
            ['svgo', {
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
            }],
          ],
        },
      },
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
          if (/\.(png|jpe?g|gif|svg)$/.test(assetInfo.name)) {
            return `images/[name]-[hash][extname]`;
          }
          return `assets/[name]-[hash][extname]`;
        },
      },
    },
  },
  plugins: [
    // Add image optimization plugin
    {
      name: 'image-optimization',
      generateBundle(options, bundle) {
        // Custom image optimization logic
      }
    }
  ],
});
```

## 🚀 Lazy Loading Implementation

### Native Lazy Loading
```html
<!-- Simple lazy loading -->
<img src="image.jpg" alt="Description" loading="lazy">

<!-- With intersection observer fallback -->
<img 
  src="placeholder.jpg" 
  data-src="image.jpg" 
  alt="Description" 
  loading="lazy"
  class="lazy-image"
>
```

### JavaScript Lazy Loading
```javascript
// Intersection Observer implementation
class LazyLoader {
  constructor() {
    this.imageObserver = new IntersectionObserver(
      this.handleIntersection.bind(this),
      {
        rootMargin: '50px 0px',
        threshold: 0.01
      }
    );
    
    this.init();
  }
  
  init() {
    const lazyImages = document.querySelectorAll('img[data-src]');
    lazyImages.forEach(img => this.imageObserver.observe(img));
  }
  
  handleIntersection(entries) {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        const img = entry.target;
        this.loadImage(img);
        this.imageObserver.unobserve(img);
      }
    });
  }
  
  loadImage(img) {
    const src = img.dataset.src;
    if (src) {
      img.src = src;
      img.classList.remove('lazy');
      img.classList.add('loaded');
    }
  }
}

// Initialize lazy loader
document.addEventListener('DOMContentLoaded', () => {
  new LazyLoader();
});
```

### React Hook
```jsx
import { useEffect, useRef, useState } from 'react';

function useLazyLoading() {
  const [isLoaded, setIsLoaded] = useState(false);
  const [isInView, setIsInView] = useState(false);
  const imgRef = useRef();

  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          setIsInView(true);
          observer.disconnect();
        }
      },
      { threshold: 0.1 }
    );

    if (imgRef.current) {
      observer.observe(imgRef.current);
    }

    return () => observer.disconnect();
  }, []);

  return { imgRef, isLoaded, isInView, setIsLoaded };
}

function LazyImage({ src, alt, ...props }) {
  const { imgRef, isLoaded, isInView, setIsLoaded } = useLazyLoading();

  return (
    <div ref={imgRef} {...props}>
      {isInView && (
        <img
          src={src}
          alt={alt}
          onLoad={() => setIsLoaded(true)}
          style={{ opacity: isLoaded ? 1 : 0 }}
        />
      )}
    </div>
  );
}
```

## 📊 Performance Monitoring

### Image Loading Metrics
```javascript
// Monitor image loading performance
class ImagePerformanceMonitor {
  constructor() {
    this.metrics = [];
    this.init();
  }
  
  init() {
    // Monitor all images
    document.addEventListener('load', (e) => {
      if (e.target.tagName === 'IMG') {
        this.recordMetric(e.target);
      }
    }, true);
    
    // Monitor lazy loaded images
    this.observeLazyImages();
  }
  
  observeLazyImages() {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          const img = entry.target;
          const startTime = performance.now();
          
          img.addEventListener('load', () => {
            const endTime = performance.now();
            this.recordMetric(img, endTime - startTime);
          });
        }
      });
    });
    
    document.querySelectorAll('img[loading="lazy"]').forEach(img => {
      observer.observe(img);
    });
  }
  
  recordMetric(img, loadTime = null) {
    const metric = {
      src: img.src,
      naturalWidth: img.naturalWidth,
      naturalHeight: img.naturalHeight,
      fileSize: this.estimateFileSize(img),
      loadTime: loadTime,
      timestamp: Date.now()
    };
    
    this.metrics.push(metric);
    
    // Send to analytics
    this.sendToAnalytics(metric);
  }
  
  estimateFileSize(img) {
    // Rough estimation based on dimensions
    const pixels = img.naturalWidth * img.naturalHeight;
    return Math.round(pixels * 0.5); // Assume 0.5 bytes per pixel
  }
  
  sendToAnalytics(metric) {
    // Send to your analytics service
    if (window.gtag) {
      gtag('event', 'image_load', {
        event_category: 'performance',
        event_label: metric.src,
        value: Math.round(metric.loadTime || 0)
      });
    }
  }
}

// Initialize monitor
new ImagePerformanceMonitor();
```

## 🚨 Common Issues & Solutions

### 1. Large File Sizes
```javascript
// ❌ Problem: Unoptimized images
<img src="large-photo-5mb.jpg" alt="Photo">

// ✅ Solution: Multiple formats and sizes
<picture>
  <source srcset="photo-800w.avif" type="image/avif" media="(max-width: 800px)">
  <source srcset="photo-800w.webp" type="image/webp" media="(max-width: 800px)">
  <source srcset="photo-800w.jpg" media="(max-width: 800px)">
  <source srcset="photo-1200w.avif" type="image/avif">
  <source srcset="photo-1200w.webp" type="image/webp">
  <img src="photo-1200w.jpg" alt="Photo" loading="lazy">
</picture>
```

### 2. Layout Shift
```css
/* ❌ Problem: Images without dimensions */
img {
  width: 100%;
}

/* ✅ Solution: Reserve space */
img {
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9; /* Set appropriate ratio */
}

/* Or use CSS aspect-ratio */
.image-container {
  aspect-ratio: 16 / 9;
  overflow: hidden;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

### 3. Poor Loading Experience
```javascript
// ❌ Problem: No loading states
<img src="image.jpg" alt="Description">

// ✅ Solution: Loading states and placeholders
function ImageWithPlaceholder({ src, alt, placeholder }) {
  const [isLoaded, setIsLoaded] = useState(false);
  const [hasError, setHasError] = useState(false);

  return (
    <div className="image-container">
      {!isLoaded && (
        <div className="placeholder">
          <img src={placeholder} alt="" />
        </div>
      )}
      <img
        src={src}
        alt={alt}
        onLoad={() => setIsLoaded(true)}
        onError={() => setHasError(true)}
        style={{ opacity: isLoaded ? 1 : 0 }}
      />
      {hasError && (
        <div className="error-placeholder">
          <span>Failed to load image</span>
        </div>
      )}
    </div>
  );
}
```

## 📚 Additional Resources

- [Web.dev Image Optimization](https://web.dev/fast/#optimize-your-images)
- [Squoosh - Image Compression Tool](https://squoosh.app/)
- [TinyPNG - Online Compression](https://tinypng.com/)
- [Sharp - Node.js Image Processing](https://sharp.pixelplumbing.com/)
- [ImageMagick Documentation](https://imagemagick.org/script/command-line-processing.php)
