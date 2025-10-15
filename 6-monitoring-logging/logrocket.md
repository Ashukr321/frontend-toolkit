# LogRocket Session Replay Guide

LogRocket provides session replay, performance monitoring, and user behavior analytics. This guide covers setup, configuration, and best practices for using LogRocket effectively.

## 🚀 Getting Started

### Installation
```bash
# npm
npm install logrocket

# yarn
yarn add logrocket

# CDN
<script src="https://cdn.logrocket.io/LogRocket.min.js" crossorigin="anonymous"></script>
```

### Basic Setup
```javascript
// logrocket.js
import LogRocket from 'logrocket';

LogRocket.init('YOUR_APP_ID', {
  // Configuration options
  release: process.env.REACT_APP_VERSION,
  environment: process.env.NODE_ENV,
  network: {
    requestSanitizer: (request) => {
      // Sanitize sensitive data
      if (request.url.includes('/api/auth')) {
        request.body = '[REDACTED]';
      }
      return request;
    },
    responseSanitizer: (response) => {
      // Sanitize sensitive responses
      if (response.url.includes('/api/user')) {
        response.body = '[REDACTED]';
      }
      return response;
    },
  },
  dom: {
    inputSanitizer: true,
    textSanitizer: true,
    attributeSanitizer: (attribute) => {
      // Sanitize sensitive attributes
      const sensitiveAttributes = ['password', 'ssn', 'credit-card'];
      return sensitiveAttributes.includes(attribute.name.toLowerCase());
    },
  },
});
```

## ⚙️ Advanced Configuration

### React Integration
```javascript
// App.js
import React from 'react';
import LogRocket from 'logrocket';

function App() {
  React.useEffect(() => {
    // Identify user when they log in
    const user = getCurrentUser();
    if (user) {
      LogRocket.identify(user.id, {
        name: user.name,
        email: user.email,
        role: user.role,
        plan: user.plan,
      });
    }
  }, []);

  return (
    <div className="app">
      {/* Your app components */}
    </div>
  );
}

export default App;
```

### Vue Integration
```javascript
// main.js
import { createApp } from 'vue';
import LogRocket from 'logrocket';

const app = createApp(App);

LogRocket.init('YOUR_APP_ID');

app.use(router);
app.mount('#app');
```

### Angular Integration
```javascript
// main.ts
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import LogRocket from 'logrocket';

LogRocket.init('YOUR_APP_ID');

platformBrowserDynamic()
  .bootstrapModule(AppModule)
  .catch(err => console.error(err));
```

## 🎯 Session Replay

### Basic Session Tracking
```javascript
// utils/sessionTracking.js
import LogRocket from 'logrocket';

export function startSessionTracking() {
  // Track page views
  LogRocket.track('Page View', {
    page: window.location.pathname,
    referrer: document.referrer,
    timestamp: new Date().toISOString(),
  });
  
  // Track user interactions
  document.addEventListener('click', (event) => {
    LogRocket.track('User Click', {
      element: event.target.tagName,
      className: event.target.className,
      id: event.target.id,
      text: event.target.textContent?.substring(0, 100),
    });
  });
  
  // Track form submissions
  document.addEventListener('submit', (event) => {
    LogRocket.track('Form Submit', {
      formId: event.target.id,
      formClass: event.target.className,
      action: event.target.action,
    });
  });
}
```

### Custom Event Tracking
```javascript
// utils/eventTracking.js
import LogRocket from 'logrocket';

export function trackUserAction(action, properties = {}) {
  LogRocket.track(action, {
    timestamp: new Date().toISOString(),
    userId: getCurrentUserId(),
    sessionId: getSessionId(),
    ...properties,
  });
}

export function trackFeatureUsage(feature, properties = {}) {
  LogRocket.track('Feature Used', {
    feature,
    timestamp: new Date().toISOString(),
    ...properties,
  });
}

export function trackError(error, context = {}) {
  LogRocket.captureException(error);
  
  LogRocket.track('Error Occurred', {
    error: error.message,
    stack: error.stack,
    timestamp: new Date().toISOString(),
    ...context,
  });
}

// Usage
trackUserAction('Button Clicked', {
  buttonId: 'submit-form',
  formType: 'contact',
});

trackFeatureUsage('Advanced Search', {
  filters: ['date', 'category', 'price'],
  resultCount: 25,
});
```

## 📊 Performance Monitoring

### Web Vitals Tracking
```javascript
// utils/performanceTracking.js
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';
import LogRocket from 'logrocket';

function trackWebVital(metric) {
  LogRocket.track('Web Vital', {
    name: metric.name,
    value: metric.value,
    delta: metric.delta,
    id: metric.id,
    navigationType: metric.navigationType,
    timestamp: new Date().toISOString(),
  });
}

// Track Core Web Vitals
getCLS(trackWebVital);
getFID(trackWebVital);
getFCP(trackWebVital);
getLCP(trackWebVital);
getTTFB(trackWebVital);
```

### Custom Performance Metrics
```javascript
// utils/customPerformance.js
import LogRocket from 'logrocket';

export function trackPageLoad() {
  window.addEventListener('load', () => {
    const loadTime = performance.timing.loadEventEnd - performance.timing.navigationStart;
    
    LogRocket.track('Page Load Time', {
      loadTime,
      page: window.location.pathname,
      timestamp: new Date().toISOString(),
    });
  });
}

export function trackAPIResponse(url, method, responseTime, status) {
  LogRocket.track('API Response', {
    url,
    method,
    responseTime,
    status,
    timestamp: new Date().toISOString(),
  });
}

export function trackBundleSize() {
  if (performance.memory) {
    const memoryInfo = {
      usedJSHeapSize: performance.memory.usedJSHeapSize,
      totalJSHeapSize: performance.memory.totalJSHeapSize,
      jsHeapSizeLimit: performance.memory.jsHeapSizeLimit,
    };
    
    LogRocket.track('Memory Usage', {
      ...memoryInfo,
      timestamp: new Date().toISOString(),
    });
  }
}
```

## 🔧 User Identification and Context

### User Identification
```javascript
// utils/userIdentification.js
import LogRocket from 'logrocket';

export function identifyUser(user) {
  LogRocket.identify(user.id, {
    name: user.name,
    email: user.email,
    role: user.role,
    plan: user.plan,
    signupDate: user.createdAt,
    lastLogin: user.lastLogin,
    preferences: user.preferences,
  });
}

export function clearUserIdentification() {
  LogRocket.identify(null);
}

// Usage in authentication
export function handleLogin(user) {
  identifyUser(user);
  
  LogRocket.track('User Login', {
    method: 'email',
    timestamp: new Date().toISOString(),
  });
}

export function handleLogout() {
  LogRocket.track('User Logout', {
    timestamp: new Date().toISOString(),
  });
  
  clearUserIdentification();
}
```

### Custom Context
```javascript
// utils/contextTracking.js
import LogRocket from 'logrocket';

export function setCustomContext(key, value) {
  LogRocket.setCustomProperty(key, value);
}

export function setUserContext(user) {
  setCustomContext('userId', user.id);
  setCustomContext('userRole', user.role);
  setCustomContext('userPlan', user.plan);
  setCustomContext('userPreferences', user.preferences);
}

export function setPageContext(page) {
  setCustomContext('currentPage', page);
  setCustomProperty('pageLoadTime', Date.now());
}
```

## 🎯 Error Tracking and Debugging

### Error Tracking
```javascript
// utils/errorTracking.js
import LogRocket from 'logrocket';

export function trackError(error, context = {}) {
  // Capture the error
  LogRocket.captureException(error);
  
  // Track additional context
  LogRocket.track('Error Occurred', {
    error: error.message,
    stack: error.stack,
    timestamp: new Date().toISOString(),
    ...context,
  });
}

export function trackAPIError(error, requestInfo) {
  LogRocket.captureException(error);
  
  LogRocket.track('API Error', {
    url: requestInfo.url,
    method: requestInfo.method,
    status: error.response?.status,
    statusText: error.response?.statusText,
    timestamp: new Date().toISOString(),
  });
}

// Global error handler
window.addEventListener('error', (event) => {
  trackError(event.error, {
    filename: event.filename,
    lineno: event.lineno,
    colno: event.colno,
  });
});

window.addEventListener('unhandledrejection', (event) => {
  trackError(event.reason, {
    type: 'unhandledrejection',
  });
});
```

### Debug Information
```javascript
// utils/debugTracking.js
import LogRocket from 'logrocket';

export function trackDebugInfo(message, data = {}) {
  LogRocket.track('Debug Info', {
    message,
    data,
    timestamp: new Date().toISOString(),
  });
}

export function trackUserFlow(step, data = {}) {
  LogRocket.track('User Flow', {
    step,
    data,
    timestamp: new Date().toISOString(),
  });
}

// Usage
trackDebugInfo('Component Mounted', {
  component: 'UserDashboard',
  props: { userId: 123 },
});

trackUserFlow('Checkout Started', {
  cartValue: 99.99,
  itemCount: 3,
});
```

## 📊 Analytics and Insights

### Conversion Tracking
```javascript
// utils/conversionTracking.js
import LogRocket from 'logrocket';

export function trackConversion(event, value = null) {
  LogRocket.track('Conversion', {
    event,
    value,
    timestamp: new Date().toISOString(),
  });
}

export function trackPurchase(order) {
  trackConversion('Purchase', order.total);
  
  LogRocket.track('Purchase Completed', {
    orderId: order.id,
    total: order.total,
    items: order.items.length,
    paymentMethod: order.paymentMethod,
    timestamp: new Date().toISOString(),
  });
}

export function trackSignup(user) {
  trackConversion('Signup');
  
  LogRocket.track('User Signup', {
    userId: user.id,
    email: user.email,
    signupMethod: user.signupMethod,
    timestamp: new Date().toISOString(),
  });
}
```

### A/B Testing Tracking
```javascript
// utils/abTesting.js
import LogRocket from 'logrocket';

export function trackABTest(testName, variant, userId) {
  LogRocket.track('A/B Test', {
    testName,
    variant,
    userId,
    timestamp: new Date().toISOString(),
  });
  
  // Set custom property for filtering
  LogRocket.setCustomProperty(`ab_test_${testName}`, variant);
}

export function trackABTestConversion(testName, variant, conversion) {
  LogRocket.track('A/B Test Conversion', {
    testName,
    variant,
    conversion,
    timestamp: new Date().toISOString(),
  });
}
```

## 🔧 Privacy and Security

### Data Sanitization
```javascript
// utils/dataSanitization.js
import LogRocket from 'logrocket';

export function configureDataSanitization() {
  LogRocket.init('YOUR_APP_ID', {
    // Network request sanitization
    network: {
      requestSanitizer: (request) => {
        // Sanitize sensitive endpoints
        if (request.url.includes('/api/auth')) {
          request.body = '[REDACTED]';
        }
        if (request.url.includes('/api/payment')) {
          request.body = '[REDACTED]';
        }
        return request;
      },
      responseSanitizer: (response) => {
        // Sanitize sensitive responses
        if (response.url.includes('/api/user')) {
          response.body = '[REDACTED]';
        }
        return response;
      },
    },
    
    // DOM sanitization
    dom: {
      inputSanitizer: true,
      textSanitizer: true,
      attributeSanitizer: (attribute) => {
        const sensitiveAttributes = [
          'password',
          'ssn',
          'credit-card',
          'cvv',
          'pin',
        ];
        return sensitiveAttributes.includes(attribute.name.toLowerCase());
      },
    },
  });
}
```

### GDPR Compliance
```javascript
// utils/gdprCompliance.js
import LogRocket from 'logrocket';

export function handleGDPRConsent(consent) {
  if (consent) {
    LogRocket.init('YOUR_APP_ID');
  } else {
    LogRocket.shutdown();
  }
}

export function handleDataDeletion(userId) {
  LogRocket.track('Data Deletion Request', {
    userId,
    timestamp: new Date().toISOString(),
  });
  
  // LogRocket will handle data deletion according to their privacy policy
}
```

## 🚨 Common Issues & Solutions

### 1. Too Much Data
```javascript
// ❌ Problem: Capturing too much sensitive data
// LogRocket capturing all user input

// ✅ Solution: Configure proper sanitization
LogRocket.init('YOUR_APP_ID', {
  dom: {
    inputSanitizer: true,
    textSanitizer: true,
    attributeSanitizer: (attribute) => {
      return ['password', 'ssn', 'credit-card'].includes(attribute.name.toLowerCase());
    },
  },
});
```

### 2. Performance Impact
```javascript
// ❌ Problem: LogRocket affecting performance
// Too many events being tracked

// ✅ Solution: Throttle events and use sampling
export function trackUserAction(action, properties = {}) {
  // Only track every 10th action to reduce overhead
  if (Math.random() > 0.1) return;
  
  LogRocket.track(action, properties);
}
```

### 3. Missing Context
```javascript
// ❌ Problem: Sessions without proper context
// Hard to understand user behavior

// ✅ Solution: Add proper user identification and context
export function initializeUserTracking(user) {
  LogRocket.identify(user.id, {
    name: user.name,
    email: user.email,
    role: user.role,
    plan: user.plan,
  });
  
  LogRocket.setCustomProperty('userPreferences', user.preferences);
  LogRocket.setCustomProperty('signupDate', user.createdAt);
}
```

## 📚 Additional Resources

- [LogRocket Documentation](https://docs.logrocket.com/)
- [LogRocket React Integration](https://docs.logrocket.com/docs/react)
- [LogRocket Privacy Guide](https://docs.logrocket.com/docs/privacy)
- [LogRocket Performance Monitoring](https://docs.logrocket.com/docs/performance-monitoring)
