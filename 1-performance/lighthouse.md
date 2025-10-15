# Lighthouse Performance Auditing

Lighthouse is Google's automated tool for improving web page quality. It provides detailed performance audits and actionable recommendations.

## 🚀 Getting Started

### Chrome DevTools
1. Open Chrome DevTools (F12)
2. Go to **Lighthouse** tab
3. Select **Performance** category
4. Click **Generate report**

### CLI Installation
```bash
npm install -g lighthouse
```

### Basic Usage
```bash
# Audit a URL
lighthouse https://example.com

# Generate HTML report
lighthouse https://example.com --output html --output-path ./report.html

# Run with specific settings
lighthouse https://example.com --only-categories=performance --throttling-method=devtools
```

## 📊 Understanding Lighthouse Scores

### Performance Score Breakdown
- **90-100**: Green (Good)
- **50-89**: Orange (Needs Improvement)  
- **0-49**: Red (Poor)

### Key Metrics Explained

#### LCP (Largest Contentful Paint)
**Target: ≤ 2.5s**
- Time when largest content element becomes visible
- Usually hero image, video, or large text block

**Optimization Strategies:**
```html
<!-- Preload critical images -->
<link rel="preload" as="image" href="hero-image.webp">

<!-- Optimize images -->
<img src="hero.webp" alt="Hero" loading="eager" fetchpriority="high">
```

#### FID (First Input Delay)
**Target: ≤ 100ms**
- Time from first user interaction to browser response

**Common Causes & Solutions:**
```javascript
// ❌ Long-running tasks
function heavyComputation() {
  // Blocking main thread
  for (let i = 0; i < 1000000; i++) {
    // Heavy work
  }
}

// ✅ Use Web Workers
const worker = new Worker('heavy-work.js');
worker.postMessage(data);
worker.onmessage = (e) => handleResult(e.data);

// ✅ Break up work with setTimeout
function processInChunks(array, chunkSize = 100) {
  let index = 0;
  
  function processChunk() {
    const end = Math.min(index + chunkSize, array.length);
    
    for (let i = index; i < end; i++) {
      // Process item
    }
    
    index = end;
    
    if (index < array.length) {
      setTimeout(processChunk, 0);
    }
  }
  
  processChunk();
}
```

#### CLS (Cumulative Layout Shift)
**Target: ≤ 0.1**
- Visual stability measure

**Common Causes & Solutions:**
```html
<!-- ❌ Images without dimensions -->
<img src="image.jpg" alt="Product">

<!-- ✅ Reserve space for images -->
<img src="image.jpg" alt="Product" width="400" height="300">

<!-- ❌ Fonts causing layout shift -->
<style>
  @import url('https://fonts.googleapis.com/css2?family=Roboto');
</style>

<!-- ✅ Preload fonts -->
<link rel="preload" href="https://fonts.googleapis.com/css2?family=Roboto" as="style">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Roboto">
```

## 🛠️ Advanced Lighthouse Usage

### Custom Configurations
```javascript
// lighthouse-config.js
module.exports = {
  extends: 'lighthouse:default',
  settings: {
    throttlingMethod: 'devtools',
    throttling: {
      rttMs: 40,
      throughputKbps: 10240,
      cpuSlowdownMultiplier: 1,
      requestLatencyMs: 0,
      downloadThroughputKbps: 0,
      uploadThroughputKbps: 0,
    },
  },
  categories: {
    performance: {
      weight: 1,
      auditRefs: [
        { id: 'first-contentful-paint', weight: 1 },
        { id: 'largest-contentful-paint', weight: 1 },
        { id: 'first-meaningful-paint', weight: 1 },
        { id: 'speed-index', weight: 1 },
        { id: 'interactive', weight: 1 },
        { id: 'cumulative-layout-shift', weight: 1 },
      ],
    },
  },
};
```

### CI/CD Integration
```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI
on: [push, pull_request]

jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install -g @lhci/cli
      - run: lhci autorun
        env:
          LHCI_GITHUB_APP_TOKEN: ${{ secrets.LHCI_GITHUB_APP_TOKEN }}
```

### Performance Budgets
```javascript
// lighthouse-budget.json
[
  {
    "path": "/*",
    "timings": [
      {
        "metric": "first-contentful-paint",
        "budget": 2000
      },
      {
        "metric": "largest-contentful-paint", 
        "budget": 2500
      }
    ],
    "resourceSizes": [
      {
        "resourceType": "script",
        "budget": 300
      },
      {
        "resourceType": "total",
        "budget": 1000
      }
    ]
  }
]
```

## 🎯 Common Optimizations

### 1. Eliminate Render-Blocking Resources
```html
<!-- ❌ Render-blocking CSS -->
<link rel="stylesheet" href="styles.css">

<!-- ✅ Non-blocking CSS -->
<link rel="preload" href="styles.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="styles.css"></noscript>

<!-- ✅ Critical CSS inline -->
<style>
  /* Critical above-the-fold styles */
  .hero { display: block; }
</style>
```

### 2. Optimize Images
```html
<!-- ✅ Modern formats with fallbacks -->
<picture>
  <source srcset="image.avif" type="image/avif">
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Description" width="800" height="600">
</picture>

<!-- ✅ Responsive images -->
<img 
  srcset="image-320w.jpg 320w, image-640w.jpg 640w, image-1280w.jpg 1280w"
  sizes="(max-width: 768px) 100vw, 50vw"
  src="image-640w.jpg"
  alt="Description"
>
```

### 3. Minimize Main Thread Work
```javascript
// ✅ Use requestIdleCallback for non-critical work
function scheduleWork() {
  if ('requestIdleCallback' in window) {
    requestIdleCallback(doNonCriticalWork);
  } else {
    setTimeout(doNonCriticalWork, 1);
  }
}

// ✅ Debounce expensive operations
function debounce(func, wait) {
  let timeout;
  return function executedFunction(...args) {
    const later = () => {
      clearTimeout(timeout);
      func(...args);
    };
    clearTimeout(timeout);
    timeout = setTimeout(later, wait);
  };
}

const debouncedSearch = debounce(performSearch, 300);
```

## 📈 Monitoring Performance

### Real User Monitoring (RUM)
```javascript
// Measure Core Web Vitals
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

getCLS(console.log);
getFID(console.log);
getFCP(console.log);
getLCP(console.log);
getTTFB(console.log);

// Send to analytics
function sendToAnalytics(metric) {
  gtag('event', metric.name, {
    event_category: 'Web Vitals',
    event_label: metric.id,
    value: Math.round(metric.name === 'CLS' ? metric.value * 1000 : metric.value),
    non_interaction: true,
  });
}
```

### Performance Observer
```javascript
// Monitor long tasks
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log('Long task:', entry.duration);
    // Send to analytics if > 50ms
  }
});

observer.observe({ entryTypes: ['longtask'] });
```

## 🔧 Troubleshooting Common Issues

### High LCP
1. **Check largest element**: Use DevTools Performance tab
2. **Optimize images**: Use WebP/AVIF, proper sizing
3. **Preload critical resources**: `<link rel="preload">`
4. **Server response time**: Optimize TTFB

### High FID
1. **Profile JavaScript**: Use Chrome DevTools
2. **Break up long tasks**: Use setTimeout, Web Workers
3. **Optimize third-party scripts**: Lazy load, async loading
4. **Reduce JavaScript execution time**: Code splitting, tree shaking

### High CLS
1. **Reserve space for images**: Set width/height attributes
2. **Preload fonts**: Use `<link rel="preload">`
3. **Avoid dynamic content injection**: Reserve space
4. **Use CSS aspect-ratio**: Maintain proportions

## 📚 Additional Resources

- [Lighthouse Documentation](https://developers.google.com/web/tools/lighthouse)
- [Web Vitals Extension](https://chrome.google.com/webstore/detail/web-vitals/ahfhijdlegdabablpippeagghigmibma)
- [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci)
- [Performance Budget Calculator](https://web.dev/performance-budget-calculator/)
