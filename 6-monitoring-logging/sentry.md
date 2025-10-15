# Sentry Error Tracking Guide

Sentry provides comprehensive error tracking and performance monitoring for frontend applications. This guide covers setup, configuration, and best practices for using Sentry effectively.

## 🚀 Getting Started

### Installation
```bash
# React
npm install @sentry/react @sentry/tracing

# Vue
npm install @sentry/vue @sentry/tracing

# Angular
npm install @sentry/angular @sentry/tracing

# Vanilla JavaScript
npm install @sentry/browser @sentry/tracing

# Node.js (for SSR)
npm install @sentry/node @sentry/tracing
```

### Basic Setup
```javascript
// sentry.js
import * as Sentry from '@sentry/react';
import { BrowserTracing } from '@sentry/tracing';

Sentry.init({
  dsn: process.env.REACT_APP_SENTRY_DSN,
  integrations: [
    new BrowserTracing({
      routingInstrumentation: Sentry.reactRouterV6Instrumentation(
        React.useEffect,
        useLocation,
        useNavigationType,
        createRoutesFromChildren,
        matchRoutes
      ),
    }),
  ],
  tracesSampleRate: 1.0,
  environment: process.env.NODE_ENV,
  beforeSend(event) {
    // Filter out non-critical errors
    if (event.exception) {
      const error = event.exception.values[0];
      if (error.type === 'ChunkLoadError') {
        return null; // Don't send chunk load errors
      }
    }
    return event;
  },
});
```

## ⚙️ Advanced Configuration

### React Integration
```javascript
// App.js
import * as Sentry from '@sentry/react';

function App() {
  return (
    <Sentry.ErrorBoundary fallback={ErrorFallback} showDialog>
      <Router>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
        </Routes>
      </Router>
    </Sentry.ErrorBoundary>
  );
}

function ErrorFallback({ error, resetError }) {
  return (
    <div className="error-boundary">
      <h2>Something went wrong:</h2>
      <pre>{error.message}</pre>
      <button onClick={resetError}>Try again</button>
    </div>
  );
}

export default Sentry.withProfiler(App);
```

### Vue Integration
```javascript
// main.js
import { createApp } from 'vue';
import * as Sentry from '@sentry/vue';
import { Integrations } from '@sentry/tracing';

const app = createApp(App);

Sentry.init({
  app,
  dsn: process.env.VUE_APP_SENTRY_DSN,
  integrations: [
    new Integrations.BrowserTracing({
      routingInstrumentation: Sentry.vueRouterInstrumentation(router),
      tracingOrigins: ['localhost', 'my-site-url.com', /^\//],
    }),
  ],
  tracesSampleRate: 1.0,
});

app.use(router);
app.mount('#app');
```

### Angular Integration
```javascript
// main.ts
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import * as Sentry from '@sentry/angular';
import { Integrations } from '@sentry/tracing';

import { AppModule } from './app/app.module';

Sentry.init({
  dsn: environment.sentryDsn,
  integrations: [
    new Integrations.BrowserTracing({
      routingInstrumentation: Sentry.routingInstrumentation,
    }),
  ],
  tracesSampleRate: 1.0,
});

platformBrowserDynamic()
  .bootstrapModule(AppModule)
  .catch(err => console.error(err));
```

## 🎯 Error Tracking

### Custom Error Boundaries
```javascript
// components/ErrorBoundary.js
import React from 'react';
import * as Sentry from '@sentry/react';

class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, eventId: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    Sentry.withScope((scope) => {
      scope.setTag('errorBoundary', true);
      scope.setContext('errorInfo', errorInfo);
      const eventId = Sentry.captureException(error);
      this.setState({ eventId });
    });
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-boundary">
          <h2>Something went wrong</h2>
          <p>Error ID: {this.state.eventId}</p>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

### Manual Error Tracking
```javascript
// utils/errorTracking.js
import * as Sentry from '@sentry/react';

export function trackError(error, context = {}) {
  Sentry.withScope((scope) => {
    // Add context
    Object.keys(context).forEach(key => {
      scope.setContext(key, context[key]);
    });
    
    // Add tags
    scope.setTag('errorType', 'manual');
    scope.setLevel('error');
    
    // Capture the error
    Sentry.captureException(error);
  });
}

export function trackMessage(message, level = 'info') {
  Sentry.withScope((scope) => {
    scope.setLevel(level);
    Sentry.captureMessage(message);
  });
}

// Usage
try {
  // Some risky operation
  riskyOperation();
} catch (error) {
  trackError(error, {
    operation: 'riskyOperation',
    userId: getCurrentUserId(),
    timestamp: new Date().toISOString(),
  });
}
```

### API Error Tracking
```javascript
// utils/apiErrorTracking.js
import * as Sentry from '@sentry/react';

export function trackAPIError(error, requestInfo) {
  Sentry.withScope((scope) => {
    scope.setTag('errorType', 'api');
    scope.setContext('request', {
      url: requestInfo.url,
      method: requestInfo.method,
      status: error.response?.status,
      statusText: error.response?.statusText,
    });
    
    if (error.response?.data) {
      scope.setContext('response', error.response.data);
    }
    
    Sentry.captureException(error);
  });
}

// Axios interceptor
axios.interceptors.response.use(
  (response) => response,
  (error) => {
    trackAPIError(error, {
      url: error.config?.url,
      method: error.config?.method,
    });
    return Promise.reject(error);
  }
);
```

## 📊 Performance Monitoring

### Web Vitals Tracking
```javascript
// utils/performanceTracking.js
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';
import * as Sentry from '@sentry/react';

function sendToSentry(metric) {
  Sentry.addBreadcrumb({
    message: `Web Vital: ${metric.name}`,
    level: 'info',
    data: {
      value: metric.value,
      delta: metric.delta,
      id: metric.id,
      navigationType: metric.navigationType,
    },
  });
}

// Track Core Web Vitals
getCLS(sendToSentry);
getFID(sendToSentry);
getFCP(sendToSentry);
getLCP(sendToSentry);
getTTFB(sendToSentry);
```

### Custom Performance Monitoring
```javascript
// utils/performanceMonitoring.js
import * as Sentry from '@sentry/react';

export function trackPerformance(name, startTime) {
  const endTime = performance.now();
  const duration = endTime - startTime;
  
  Sentry.addBreadcrumb({
    message: `Performance: ${name}`,
    level: 'info',
    data: {
      duration,
      startTime,
      endTime,
    },
  });
  
  // Send custom performance metric
  Sentry.addBreadcrumb({
    message: 'Custom Performance Metric',
    level: 'info',
    data: {
      name,
      value: duration,
      unit: 'milliseconds',
    },
  });
}

// Usage
const startTime = performance.now();
await heavyOperation();
trackPerformance('heavyOperation', startTime);
```

### Bundle Size Monitoring
```javascript
// utils/bundleMonitoring.js
import * as Sentry from '@sentry/react';

export function monitorBundleSize() {
  if (performance.memory) {
    const memoryInfo = {
      usedJSHeapSize: performance.memory.usedJSHeapSize,
      totalJSHeapSize: performance.memory.totalJSHeapSize,
      jsHeapSizeLimit: performance.memory.jsHeapSizeLimit,
    };
    
    Sentry.addBreadcrumb({
      message: 'Memory Usage',
      level: 'info',
      data: memoryInfo,
    });
    
    // Alert if memory usage is high
    const usagePercentage = memoryInfo.usedJSHeapSize / memoryInfo.jsHeapSizeLimit;
    if (usagePercentage > 0.8) {
      Sentry.captureMessage('High memory usage detected', 'warning');
    }
  }
}

// Monitor every 30 seconds
setInterval(monitorBundleSize, 30000);
```

## 🔧 User Context and Tags

### User Context
```javascript
// utils/userContext.js
import * as Sentry from '@sentry/react';

export function setUserContext(user) {
  Sentry.setUser({
    id: user.id,
    email: user.email,
    username: user.username,
    role: user.role,
  });
}

export function setCustomContext(key, value) {
  Sentry.setContext(key, value);
}

// Usage
useEffect(() => {
  if (user) {
    setUserContext(user);
    setCustomContext('userPreferences', {
      theme: user.theme,
      language: user.language,
      timezone: user.timezone,
    });
  }
}, [user]);
```

### Tags and Releases
```javascript
// utils/sentryConfig.js
import * as Sentry from '@sentry/react';

export function configureSentry() {
  Sentry.setTag('environment', process.env.NODE_ENV);
  Sentry.setTag('version', process.env.REACT_APP_VERSION);
  Sentry.setTag('build', process.env.REACT_APP_BUILD);
  
  Sentry.setRelease(process.env.REACT_APP_VERSION);
  
  Sentry.setContext('app', {
    name: 'My App',
    version: process.env.REACT_APP_VERSION,
    build: process.env.REACT_APP_BUILD,
  });
}
```

## 🎯 Error Filtering and Grouping

### Error Filtering
```javascript
// sentry.js
Sentry.init({
  dsn: process.env.REACT_APP_SENTRY_DSN,
  beforeSend(event) {
    // Filter out non-critical errors
    if (event.exception) {
      const error = event.exception.values[0];
      
      // Don't send chunk load errors
      if (error.type === 'ChunkLoadError') {
        return null;
      }
      
      // Don't send network errors
      if (error.type === 'NetworkError') {
        return null;
      }
      
      // Don't send errors from browser extensions
      if (error.stacktrace?.frames) {
        const hasExtensionFrame = error.stacktrace.frames.some(frame => 
          frame.filename?.includes('extension://')
        );
        if (hasExtensionFrame) {
          return null;
        }
      }
    }
    
    return event;
  },
});
```

### Custom Grouping
```javascript
// utils/errorGrouping.js
import * as Sentry from '@sentry/react';

export function configureErrorGrouping() {
  Sentry.init({
    dsn: process.env.REACT_APP_SENTRY_DSN,
    beforeSend(event) {
      // Custom grouping for API errors
      if (event.exception) {
        const error = event.exception.values[0];
        if (error.type === 'APIError') {
          event.fingerprint = ['api-error', error.value];
        }
      }
      
      return event;
    },
  });
}
```

## 📊 Dashboards and Alerts

### Performance Dashboard
```javascript
// utils/dashboardMetrics.js
import * as Sentry from '@sentry/react';

export function trackDashboardMetrics() {
  // Track page load time
  window.addEventListener('load', () => {
    const loadTime = performance.timing.loadEventEnd - performance.timing.navigationStart;
    
    Sentry.addBreadcrumb({
      message: 'Page Load Time',
      level: 'info',
      data: {
        loadTime,
        unit: 'milliseconds',
      },
    });
  });
  
  // Track user interactions
  document.addEventListener('click', (event) => {
    Sentry.addBreadcrumb({
      message: 'User Click',
      level: 'info',
      data: {
        element: event.target.tagName,
        className: event.target.className,
        id: event.target.id,
      },
    });
  });
}
```

### Custom Alerts
```javascript
// utils/alerting.js
import * as Sentry from '@sentry/react';

export function setupAlerts() {
  // Monitor error rate
  let errorCount = 0;
  const errorWindow = 5 * 60 * 1000; // 5 minutes
  
  const originalCaptureException = Sentry.captureException;
  Sentry.captureException = function(error) {
    errorCount++;
    
    // Alert if error rate is high
    if (errorCount > 10) {
      Sentry.captureMessage('High error rate detected', 'warning');
      errorCount = 0;
    }
    
    return originalCaptureException.call(this, error);
  };
  
  // Reset error count every 5 minutes
  setInterval(() => {
    errorCount = 0;
  }, errorWindow);
}
```

## 🚨 Common Issues & Solutions

### 1. Duplicate Errors
```javascript
// ❌ Problem: Duplicate errors from multiple sources
// Multiple error boundaries catching the same error

// ✅ Solution: Proper error boundary hierarchy
function App() {
  return (
    <Sentry.ErrorBoundary fallback={ErrorFallback}>
      <Router>
        <Routes>
          <Route path="/dashboard" element={
            <Sentry.ErrorBoundary fallback={DashboardErrorFallback}>
              <Dashboard />
            </Sentry.ErrorBoundary>
          } />
        </Routes>
      </Router>
    </Sentry.ErrorBoundary>
  );
}
```

### 2. Too Many Errors
```javascript
// ❌ Problem: Overwhelming error volume
// Every minor error being tracked

// ✅ Solution: Filter and sample errors
Sentry.init({
  dsn: process.env.REACT_APP_SENTRY_DSN,
  beforeSend(event) {
    // Sample errors in development
    if (process.env.NODE_ENV === 'development') {
      return Math.random() > 0.5 ? event : null;
    }
    
    return event;
  },
  sampleRate: 0.1, // Only send 10% of errors
});
```

### 3. Missing Context
```javascript
// ❌ Problem: Errors without context
// Hard to debug without user information

// ✅ Solution: Add context to errors
export function trackErrorWithContext(error, context) {
  Sentry.withScope((scope) => {
    // Add user context
    scope.setUser(context.user);
    
    // Add request context
    scope.setContext('request', context.request);
    
    // Add custom tags
    scope.setTag('feature', context.feature);
    scope.setTag('action', context.action);
    
    Sentry.captureException(error);
  });
}
```

## 📚 Additional Resources

- [Sentry Documentation](https://docs.sentry.io/)
- [Sentry React Integration](https://docs.sentry.io/platforms/javascript/guides/react/)
- [Sentry Performance Monitoring](https://docs.sentry.io/product/performance/)
- [Sentry Error Boundaries](https://docs.sentry.io/platforms/javascript/guides/react/features/error-boundaries/)
