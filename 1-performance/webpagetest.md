# WebPageTest Performance Testing

WebPageTest is a powerful tool for testing real-world performance from multiple locations worldwide. It provides detailed insights into loading performance, Core Web Vitals, and optimization opportunities.

## 🚀 Getting Started

### Web Interface
1. Visit [WebPageTest.org](https://www.webpagetest.org/)
2. Enter your website URL
3. Choose test location and device
4. Click **Start Test**

### API Access
```bash
# Install CLI tool
npm install -g webpagetest

# Run test
webpagetest test https://example.com --key YOUR_API_KEY

# Get results
webpagetest results TEST_ID --key YOUR_API_KEY
```

### API Integration
```javascript
// WebPageTest API wrapper
class WebPageTestAPI {
  constructor(apiKey) {
    this.apiKey = apiKey;
    this.baseUrl = 'https://www.webpagetest.org/runtest.php';
  }

  async runTest(url, options = {}) {
    const params = new URLSearchParams({
      url,
      key: this.apiKey,
      f: 'json',
      ...options,
    });

    const response = await fetch(`${this.baseUrl}?${params}`);
    return response.json();
  }

  async getResults(testId) {
    const response = await fetch(
      `https://www.webpagetest.org/jsonResult.php?test=${testId}`
    );
    return response.json();
  }
}

// Usage
const wpt = new WebPageTestAPI('YOUR_API_KEY');
const test = await wpt.runTest('https://example.com', {
  location: 'Dulles:Chrome',
  runs: 3,
  firstViewOnly: 0,
});
```

## 📊 Understanding WebPageTest Results

### Key Metrics

#### Core Web Vitals
- **LCP (Largest Contentful Paint)**: Time to render largest content
- **FID (First Input Delay)**: Time from first interaction to response
- **CLS (Cumulative Layout Shift)**: Visual stability measure

#### Performance Metrics
- **First Byte Time**: Server response time
- **Start Render**: Time to first visual content
- **Speed Index**: How quickly content becomes visible
- **Total Blocking Time**: Time when main thread was blocked

### Waterfall Chart
Shows the loading sequence of all resources:
- **Timeline**: When each resource loads
- **Size**: Resource size
- **Duration**: How long each resource takes
- **Blocking**: Resources that block rendering

### Filmstrip View
Visual timeline showing:
- Page loading progression
- When content becomes visible
- Layout shifts and visual changes

## 🛠️ Test Configuration Options

### Location Selection
```javascript
const locations = {
  // US Locations
  'Dulles:Chrome': 'Dulles, VA - Chrome',
  'Dulles:Firefox': 'Dulles, VA - Firefox',
  'Dulles:Edge': 'Dulles, VA - Edge',
  
  // International Locations
  'London:Chrome': 'London, UK - Chrome',
  'Frankfurt:Chrome': 'Frankfurt, Germany - Chrome',
  'Singapore:Chrome': 'Singapore - Chrome',
  'Sydney:Chrome': 'Sydney, Australia - Chrome',
  
  // Mobile Locations
  'Dulles_MotoG4:Chrome': 'Dulles, VA - Moto G4',
  'London_OnePlus5:Chrome': 'London, UK - OnePlus 5',
};
```

### Connection Types
```javascript
const connectionTypes = {
  'Cable': 'Cable/DSL (5/1 Mbps)',
  'DSL': 'DSL (1.5/384 Kbps)',
  '3G': '3G (1.6/768 Kbps)',
  '3GFast': '3G Fast (1.6/768 Kbps)',
  '4G': '4G (9/1.5 Mbps)',
  'LTE': 'LTE (12/1.5 Mbps)',
};
```

### Advanced Options
```javascript
const testOptions = {
  // Test runs
  runs: 3, // Number of test runs
  
  // Views
  firstViewOnly: 0, // 0 = both first and repeat view, 1 = first view only
  
  // Video
  video: 1, // Capture video (1) or not (0)
  
  // Custom metrics
  custom: 'lighthouse', // Enable Lighthouse audit
  
  // Authentication
  login: 'username:password', // For protected pages
  
  // Scripts
  script: `// Custom script
navigate https://example.com
waitForComplete
measure page_title
  `,
  
  // Headers
  headers: JSON.stringify({
    'User-Agent': 'Custom User Agent',
    'Authorization': 'Bearer token',
  }),
};
```

## 🎯 Real-World Testing Scenarios

### 1. Multi-Location Testing
```javascript
async function testMultipleLocations(url) {
  const locations = [
    'Dulles:Chrome',
    'London:Chrome', 
    'Singapore:Chrome',
    'Sydney:Chrome',
  ];
  
  const results = await Promise.all(
    locations.map(async (location) => {
      const test = await wpt.runTest(url, {
        location,
        runs: 3,
        firstViewOnly: 0,
      });
      
      return {
        location,
        testId: test.data.testId,
      };
    })
  );
  
  return results;
}
```

### 2. Device Testing
```javascript
async function testMultipleDevices(url) {
  const devices = [
    'Dulles:Chrome', // Desktop
    'Dulles_MotoG4:Chrome', // Mobile
    'Dulles_iPhone7:Chrome', // iOS
  ];
  
  const results = await Promise.all(
    devices.map(async (device) => {
      const test = await wpt.runTest(url, {
        location: device,
        runs: 3,
      });
      
      return {
        device,
        testId: test.data.testId,
      };
    })
  );
  
  return results;
}
```

### 3. Network Condition Testing
```javascript
async function testNetworkConditions(url) {
  const conditions = [
    { connection: 'Cable', label: 'Fast' },
    { connection: '3G', label: 'Slow' },
    { connection: '4G', label: 'Mobile' },
  ];
  
  const results = await Promise.all(
    conditions.map(async ({ connection, label }) => {
      const test = await wpt.runTest(url, {
        location: 'Dulles:Chrome',
        connection,
        runs: 3,
      });
      
      return {
        condition: label,
        connection,
        testId: test.data.testId,
      };
    })
  );
  
  return results;
}
```

## 🔧 CI/CD Integration

### GitHub Actions
```yaml
# .github/workflows/webpagetest.yml
name: WebPageTest Performance
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  performance-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Deploy to staging
        run: |
          # Your deployment script
          npm run build
          npm run deploy:staging
      
      - name: Run WebPageTest
        uses: machacekondra/webpagetest-action@v1
        with:
          url: ${{ env.STAGING_URL }}
          api-key: ${{ secrets.WEBPAGETEST_API_KEY }}
          location: 'Dulles:Chrome'
          runs: 3
          
      - name: Comment PR with results
        if: github.event_name == 'pull_request'
        uses: actions/github-script@v6
        with:
          script: |
            // Post results to PR
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: 'WebPageTest results: [View Report](URL)'
            });
```

### Custom CI Script
```javascript
// scripts/performance-test.js
const { execSync } = require('child_process');

async function runPerformanceTests() {
  const stagingUrl = process.env.STAGING_URL;
  const apiKey = process.env.WEBPAGETEST_API_KEY;
  
  if (!stagingUrl || !apiKey) {
    console.error('Missing required environment variables');
    process.exit(1);
  }
  
  try {
    // Run WebPageTest
    const testCommand = `webpagetest test ${stagingUrl} --key ${apiKey} --location Dulles:Chrome --runs 3`;
    const result = execSync(testCommand, { encoding: 'utf8' });
    
    const testId = JSON.parse(result).data.testId;
    console.log(`Test started: ${testId}`);
    
    // Wait for results
    await new Promise(resolve => setTimeout(resolve, 60000)); // Wait 1 minute
    
    // Get results
    const resultsCommand = `webpagetest results ${testId} --key ${apiKey}`;
    const results = execSync(resultsCommand, { encoding: 'utf8' });
    
    const data = JSON.parse(results).data;
    
    // Check performance thresholds
    const lcp = data.average.firstView['chromeUserTiming.LargestContentfulPaint'];
    const fid = data.average.firstView['chromeUserTiming.FirstInputDelay'];
    const cls = data.average.firstView['chromeUserTiming.CumulativeLayoutShift'];
    
    console.log(`LCP: ${lcp}ms (threshold: 2500ms)`);
    console.log(`FID: ${fid}ms (threshold: 100ms)`);
    console.log(`CLS: ${cls} (threshold: 0.1)`);
    
    // Fail if thresholds exceeded
    if (lcp > 2500 || fid > 100 || cls > 0.1) {
      console.error('Performance thresholds exceeded');
      process.exit(1);
    }
    
    console.log('Performance test passed');
    
  } catch (error) {
    console.error('Performance test failed:', error.message);
    process.exit(1);
  }
}

runPerformanceTests();
```

## 📈 Performance Monitoring Dashboard

### Real-Time Monitoring
```javascript
// Performance monitoring service
class PerformanceMonitor {
  constructor(apiKey) {
    this.apiKey = apiKey;
    this.wpt = new WebPageTestAPI(apiKey);
  }
  
  async monitorPage(url, options = {}) {
    const defaultOptions = {
      location: 'Dulles:Chrome',
      runs: 3,
      firstViewOnly: 0,
      video: 1,
      custom: 'lighthouse',
    };
    
    const test = await this.wpt.runTest(url, { ...defaultOptions, ...options });
    
    // Poll for results
    return this.pollResults(test.data.testId);
  }
  
  async pollResults(testId, maxAttempts = 20) {
    for (let i = 0; i < maxAttempts; i++) {
      const results = await this.wpt.getResults(testId);
      
      if (results.statusCode === 200) {
        return this.analyzeResults(results.data);
      }
      
      // Wait before next attempt
      await new Promise(resolve => setTimeout(resolve, 30000)); // 30 seconds
    }
    
    throw new Error('Test timeout');
  }
  
  analyzeResults(data) {
    const firstView = data.average.firstView;
    
    return {
      url: data.testUrl,
      timestamp: new Date().toISOString(),
      metrics: {
        lcp: firstView['chromeUserTiming.LargestContentfulPaint'],
        fid: firstView['chromeUserTiming.FirstInputDelay'],
        cls: firstView['chromeUserTiming.CumulativeLayoutShift'],
        fcp: firstView['chromeUserTiming.FirstContentfulPaint'],
        ttfb: firstView.TTFB,
        speedIndex: firstView.SpeedIndex,
        totalBlockingTime: firstView['TotalBlockingTime'],
      },
      scores: {
        performance: data.lighthouse.Performance,
        accessibility: data.lighthouse.Accessibility,
        bestPractices: data.lighthouse['Best Practices'],
        seo: data.lighthouse.SEO,
      },
      reportUrl: `https://www.webpagetest.org/result/${data.id}/`,
    };
  }
}

// Usage
const monitor = new PerformanceMonitor('YOUR_API_KEY');
const results = await monitor.monitorPage('https://example.com');
console.log(results);
```

### Historical Tracking
```javascript
// Performance tracking database
class PerformanceTracker {
  constructor(db) {
    this.db = db;
  }
  
  async trackPerformance(url, results) {
    const record = {
      url,
      timestamp: results.timestamp,
      metrics: results.metrics,
      scores: results.scores,
      reportUrl: results.reportUrl,
    };
    
    await this.db.collection('performance').insertOne(record);
    
    // Check for regressions
    await this.checkRegressions(url, results);
  }
  
  async checkRegressions(url, currentResults) {
    const recentTests = await this.db.collection('performance')
      .find({ url })
      .sort({ timestamp: -1 })
      .limit(10)
      .toArray();
    
    if (recentTests.length < 2) return;
    
    const previous = recentTests[1];
    const current = currentResults;
    
    const regressions = [];
    
    // Check for significant performance drops
    if (current.metrics.lcp > previous.metrics.lcp * 1.2) {
      regressions.push({
        metric: 'LCP',
        previous: previous.metrics.lcp,
        current: current.metrics.lcp,
        change: ((current.metrics.lcp - previous.metrics.lcp) / previous.metrics.lcp * 100).toFixed(1) + '%',
      });
    }
    
    if (regressions.length > 0) {
      await this.alertRegressions(url, regressions);
    }
  }
  
  async alertRegressions(url, regressions) {
    // Send alert (email, Slack, etc.)
    console.log(`Performance regressions detected for ${url}:`, regressions);
  }
}
```

## 🚨 Common Issues & Solutions

### 1. Test Timeouts
```javascript
// Handle test timeouts
async function runTestWithTimeout(url, timeoutMs = 300000) {
  const testPromise = wpt.runTest(url, { location: 'Dulles:Chrome' });
  const timeoutPromise = new Promise((_, reject) => 
    setTimeout(() => reject(new Error('Test timeout')), timeoutMs)
  );
  
  try {
    return await Promise.race([testPromise, timeoutPromise]);
  } catch (error) {
    if (error.message === 'Test timeout') {
      console.log('Test timed out, retrying with different location...');
      return wpt.runTest(url, { location: 'London:Chrome' });
    }
    throw error;
  }
}
```

### 2. Rate Limiting
```javascript
// Rate limiting wrapper
class RateLimitedWPT {
  constructor(apiKey, requestsPerMinute = 10) {
    this.apiKey = apiKey;
    this.requestsPerMinute = requestsPerMinute;
    this.requests = [];
  }
  
  async runTest(url, options) {
    await this.waitForRateLimit();
    
    const result = await wpt.runTest(url, options);
    this.requests.push(Date.now());
    
    return result;
  }
  
  async waitForRateLimit() {
    const now = Date.now();
    const oneMinuteAgo = now - 60000;
    
    // Remove old requests
    this.requests = this.requests.filter(time => time > oneMinuteAgo);
    
    if (this.requests.length >= this.requestsPerMinute) {
      const oldestRequest = Math.min(...this.requests);
      const waitTime = 60000 - (now - oldestRequest);
      
      if (waitTime > 0) {
        console.log(`Rate limit reached, waiting ${waitTime}ms...`);
        await new Promise(resolve => setTimeout(resolve, waitTime));
      }
    }
  }
}
```

### 3. Authentication Issues
```javascript
// Handle authentication for protected pages
async function testProtectedPage(url, credentials) {
  const script = `
navigate ${url}
waitForComplete
click name=username
type ${credentials.username}
click name=password  
type ${credentials.password}
click name=submit
waitForComplete
measure page_title
  `;
  
  return wpt.runTest(url, {
    script,
    location: 'Dulles:Chrome',
  });
}
```

## 📚 Additional Resources

- [WebPageTest Documentation](https://docs.webpagetest.org/)
- [WebPageTest API](https://docs.webpagetest.org/api/)
- [WebPageTest CLI](https://github.com/marcelduran/webpagetest-api)
- [Performance Budget Calculator](https://web.dev/performance-budget-calculator/)
- [Core Web Vitals Tools](https://web.dev/vitals-tools/)
