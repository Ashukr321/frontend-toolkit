# Google Analytics & Tracking Guide

Google Analytics provides comprehensive web analytics and user behavior tracking. This guide covers setup, configuration, and best practices for using Google Analytics 4 (GA4) effectively.

## 🚀 Getting Started

### Installation
```bash
# React
npm install react-ga4

# Vue
npm install vue-gtag

# Angular
npm install @angular/fire

# Vanilla JavaScript
# Use Google Tag Manager or direct implementation
```

### Basic Setup
```javascript
// analytics.js
import ReactGA from 'react-ga4';

// Initialize GA4
ReactGA.initialize(process.env.REACT_APP_GA_ID, {
  debug: process.env.NODE_ENV === 'development',
  titleCase: false,
  gaOptions: {
    sampleRate: 100,
    siteSpeedSampleRate: 100,
  },
});

// Track page views
export function trackPageView(path) {
  ReactGA.send({ hitType: 'pageview', page: path });
}

// Track custom events
export function trackEvent(action, category, label, value) {
  ReactGA.event({
    action,
    category,
    label,
    value,
  });
}
```

## ⚙️ Advanced Configuration

### React Integration
```javascript
// App.js
import React, { useEffect } from 'react';
import { useLocation } from 'react-router-dom';
import ReactGA from 'react-ga4';

function App() {
  const location = useLocation();
  
  useEffect(() => {
    // Track page views on route changes
    ReactGA.send({ hitType: 'pageview', page: location.pathname });
  }, [location]);
  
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
import VueGtag from 'vue-gtag';

const app = createApp(App);

app.use(VueGtag, {
  config: {
    id: process.env.VUE_APP_GA_ID,
    params: {
      send_page_view: false,
    },
  },
});

app.use(router);
app.mount('#app');
```

### Angular Integration
```javascript
// main.ts
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AngularFireModule } from '@angular/fire/compat';
import { AngularFireAnalyticsModule } from '@angular/fire/compat/analytics';

const firebaseConfig = {
  measurementId: process.env['FIREBASE_MEASUREMENT_ID'],
};

platformBrowserDynamic()
  .bootstrapModule(AppModule)
  .catch(err => console.error(err));
```

## 🎯 Event Tracking

### Custom Event Tracking
```javascript
// utils/analytics.js
import ReactGA from 'react-ga4';

export function trackUserAction(action, parameters = {}) {
  ReactGA.event({
    action,
    category: parameters.category || 'User Interaction',
    label: parameters.label,
    value: parameters.value,
    custom_parameter_1: parameters.custom1,
    custom_parameter_2: parameters.custom2,
  });
}

export function trackFeatureUsage(feature, details = {}) {
  ReactGA.event({
    action: 'feature_used',
    category: 'Feature',
    label: feature,
    value: details.value,
    feature_name: feature,
    feature_category: details.category,
    usage_count: details.count,
  });
}

export function trackError(error, context = {}) {
  ReactGA.event({
    action: 'error_occurred',
    category: 'Error',
    label: error.message,
    error_type: error.name,
    error_message: error.message,
    error_stack: error.stack,
    page_url: window.location.href,
    user_agent: navigator.userAgent,
    ...context,
  });
}

// Usage
trackUserAction('button_clicked', {
  category: 'Navigation',
  label: 'header_menu',
  value: 1,
});

trackFeatureUsage('advanced_search', {
  category: 'Search',
  value: 5,
  count: 1,
});
```

### E-commerce Tracking
```javascript
// utils/ecommerceTracking.js
import ReactGA from 'react-ga4';

export function trackPurchase(order) {
  ReactGA.event({
    action: 'purchase',
    category: 'E-commerce',
    transaction_id: order.id,
    value: order.total,
    currency: order.currency,
    items: order.items.map(item => ({
      item_id: item.id,
      item_name: item.name,
      category: item.category,
      quantity: item.quantity,
      price: item.price,
    })),
  });
}

export function trackAddToCart(item) {
  ReactGA.event({
    action: 'add_to_cart',
    category: 'E-commerce',
    item_id: item.id,
    item_name: item.name,
    category: item.category,
    quantity: item.quantity,
    price: item.price,
  });
}

export function trackRemoveFromCart(item) {
  ReactGA.event({
    action: 'remove_from_cart',
    category: 'E-commerce',
    item_id: item.id,
    item_name: item.name,
    category: item.category,
    quantity: item.quantity,
    price: item.price,
  });
}

export function trackBeginCheckout(cart) {
  ReactGA.event({
    action: 'begin_checkout',
    category: 'E-commerce',
    value: cart.total,
    currency: cart.currency,
    items: cart.items.map(item => ({
      item_id: item.id,
      item_name: item.name,
      category: item.category,
      quantity: item.quantity,
      price: item.price,
    })),
  });
}
```

## 📊 Performance Tracking

### Core Web Vitals
```javascript
// utils/webVitalsTracking.js
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';
import ReactGA from 'react-ga4';

function trackWebVital(metric) {
  ReactGA.event({
    action: 'web_vital',
    category: 'Performance',
    label: metric.name,
    value: Math.round(metric.value),
    metric_name: metric.name,
    metric_value: metric.value,
    metric_delta: metric.delta,
    metric_id: metric.id,
    navigation_type: metric.navigationType,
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
// utils/performanceTracking.js
import ReactGA from 'react-ga4';

export function trackPageLoad() {
  window.addEventListener('load', () => {
    const loadTime = performance.timing.loadEventEnd - performance.timing.navigationStart;
    
    ReactGA.event({
      action: 'page_load',
      category: 'Performance',
      label: window.location.pathname,
      value: loadTime,
      load_time: loadTime,
      page_url: window.location.href,
    });
  });
}

export function trackAPIResponse(url, method, responseTime, status) {
  ReactGA.event({
    action: 'api_response',
    category: 'Performance',
    label: `${method} ${url}`,
    value: responseTime,
    api_url: url,
    api_method: method,
    response_time: responseTime,
    status_code: status,
  });
}

export function trackBundleSize() {
  if (performance.memory) {
    const memoryInfo = {
      usedJSHeapSize: performance.memory.usedJSHeapSize,
      totalJSHeapSize: performance.memory.totalJSHeapSize,
      jsHeapSizeLimit: performance.memory.jsHeapSizeLimit,
    };
    
    ReactGA.event({
      action: 'memory_usage',
      category: 'Performance',
      value: memoryInfo.usedJSHeapSize,
      used_heap: memoryInfo.usedJSHeapSize,
      total_heap: memoryInfo.totalJSHeapSize,
      heap_limit: memoryInfo.jsHeapSizeLimit,
    });
  }
}
```

## 🔧 User Behavior Tracking

### User Journey Tracking
```javascript
// utils/userJourney.js
import ReactGA from 'react-ga4';

export function trackUserJourney(step, data = {}) {
  ReactGA.event({
    action: 'user_journey',
    category: 'User Flow',
    label: step,
    step_name: step,
    step_order: data.order,
    time_spent: data.timeSpent,
    ...data,
  });
}

export function trackUserFlow(flowName, step, data = {}) {
  ReactGA.event({
    action: 'user_flow',
    category: 'User Flow',
    label: `${flowName}_${step}`,
    flow_name: flowName,
    flow_step: step,
    step_data: data,
  });
}

// Usage
trackUserJourney('landing_page_viewed', {
  order: 1,
  timeSpent: 0,
});

trackUserFlow('signup', 'form_started', {
  formType: 'email',
  source: 'homepage',
});
```

### Engagement Tracking
```javascript
// utils/engagementTracking.js
import ReactGA from 'react-ga4';

export function trackEngagement(type, data = {}) {
  ReactGA.event({
    action: 'engagement',
    category: 'User Engagement',
    label: type,
    engagement_type: type,
    engagement_data: data,
  });
}

export function trackScrollDepth(depth) {
  ReactGA.event({
    action: 'scroll_depth',
    category: 'User Engagement',
    label: `${depth}%`,
    value: depth,
    scroll_depth: depth,
  });
}

export function trackTimeOnPage(timeSpent) {
  ReactGA.event({
    action: 'time_on_page',
    category: 'User Engagement',
    value: timeSpent,
    time_spent: timeSpent,
    page_url: window.location.href,
  });
}

export function trackVideoEngagement(videoId, action, progress) {
  ReactGA.event({
    action: 'video_engagement',
    category: 'User Engagement',
    label: videoId,
    video_id: videoId,
    video_action: action,
    video_progress: progress,
  });
}
```

## 🎯 Conversion Tracking

### Goal Tracking
```javascript
// utils/goalTracking.js
import ReactGA from 'react-ga4';

export function trackConversion(goalName, value = null, parameters = {}) {
  ReactGA.event({
    action: 'conversion',
    category: 'Goal',
    label: goalName,
    value: value,
    goal_name: goalName,
    goal_value: value,
    ...parameters,
  });
}

export function trackSignup(method, source) {
  trackConversion('signup', 1, {
    signup_method: method,
    signup_source: source,
  });
}

export function trackPurchase(order) {
  trackConversion('purchase', order.total, {
    order_id: order.id,
    currency: order.currency,
    items_count: order.items.length,
  });
}

export function trackLeadGeneration(leadType, source) {
  trackConversion('lead_generation', 1, {
    lead_type: leadType,
    lead_source: source,
  });
}
```

### Funnel Tracking
```javascript
// utils/funnelTracking.js
import ReactGA from 'react-ga4';

export function trackFunnelStep(funnelName, step, data = {}) {
  ReactGA.event({
    action: 'funnel_step',
    category: 'Conversion Funnel',
    label: `${funnelName}_${step}`,
    funnel_name: funnelName,
    funnel_step: step,
    step_data: data,
  });
}

export function trackCheckoutFunnel(step, data = {}) {
  trackFunnelStep('checkout', step, data);
}

export function trackSignupFunnel(step, data = {}) {
  trackFunnelStep('signup', step, data);
}

// Usage
trackCheckoutFunnel('cart_viewed', {
  cart_value: 99.99,
  items_count: 3,
});

trackCheckoutFunnel('payment_started', {
  payment_method: 'credit_card',
  cart_value: 99.99,
});
```

## 🔧 A/B Testing Integration

### A/B Test Tracking
```javascript
// utils/abTesting.js
import ReactGA from 'react-ga4';

export function trackABTest(testName, variant, userId) {
  ReactGA.event({
    action: 'ab_test',
    category: 'A/B Testing',
    label: testName,
    test_name: testName,
    test_variant: variant,
    user_id: userId,
  });
}

export function trackABTestConversion(testName, variant, conversion) {
  ReactGA.event({
    action: 'ab_test_conversion',
    category: 'A/B Testing',
    label: `${testName}_${variant}`,
    test_name: testName,
    test_variant: variant,
    conversion_type: conversion,
  });
}

export function trackABTestInteraction(testName, variant, interaction) {
  ReactGA.event({
    action: 'ab_test_interaction',
    category: 'A/B Testing',
    label: `${testName}_${variant}`,
    test_name: testName,
    test_variant: variant,
    interaction_type: interaction,
  });
}
```

## 📊 Custom Dimensions and Metrics

### Custom Dimensions
```javascript
// utils/customDimensions.js
import ReactGA from 'react-ga4';

export function setCustomDimension(dimension, value) {
  ReactGA.gtag('config', process.env.REACT_APP_GA_ID, {
    [`custom_map.dimension${dimension}`]: value,
  });
}

export function trackWithCustomDimensions(event, customDimensions = {}) {
  ReactGA.event({
    ...event,
    ...customDimensions,
  });
}

// Usage
setCustomDimension(1, 'premium_user');
setCustomDimension(2, 'mobile_user');

trackWithCustomDimensions({
  action: 'feature_used',
  category: 'Feature',
  label: 'advanced_search',
}, {
  user_type: 'premium',
  device_type: 'mobile',
});
```

### Enhanced E-commerce
```javascript
// utils/enhancedEcommerce.js
import ReactGA from 'react-ga4';

export function trackProductView(product) {
  ReactGA.event({
    action: 'view_item',
    category: 'E-commerce',
    item_id: product.id,
    item_name: product.name,
    item_category: product.category,
    item_brand: product.brand,
    price: product.price,
    currency: product.currency,
  });
}

export function trackProductClick(product, listName) {
  ReactGA.event({
    action: 'select_item',
    category: 'E-commerce',
    item_id: product.id,
    item_name: product.name,
    item_category: product.category,
    item_list_name: listName,
    index: product.index,
  });
}

export function trackPromotionView(promotion) {
  ReactGA.event({
    action: 'view_promotion',
    category: 'E-commerce',
    promotion_id: promotion.id,
    promotion_name: promotion.name,
    creative_name: promotion.creative,
    creative_slot: promotion.slot,
  });
}
```

## 🚨 Common Issues & Solutions

### 1. Duplicate Events
```javascript
// ❌ Problem: Events being tracked multiple times
// Multiple event listeners or components tracking the same event

// ✅ Solution: Use event deduplication
const trackedEvents = new Set();

export function trackEventOnce(eventKey, eventData) {
  if (trackedEvents.has(eventKey)) return;
  
  trackedEvents.add(eventKey);
  ReactGA.event(eventData);
}
```

### 2. Missing User Context
```javascript
// ❌ Problem: Events without user identification
// Hard to analyze user behavior

// ✅ Solution: Set user ID and properties
export function setUserProperties(user) {
  ReactGA.gtag('config', process.env.REACT_APP_GA_ID, {
    user_id: user.id,
    custom_map: {
      user_type: user.type,
      user_plan: user.plan,
    },
  });
}
```

### 3. GDPR Compliance
```javascript
// ❌ Problem: Tracking without user consent
// GDPR compliance issues

// ✅ Solution: Implement consent management
export function handleConsent(consent) {
  if (consent) {
    ReactGA.initialize(process.env.REACT_APP_GA_ID);
  } else {
    // Disable tracking
    ReactGA.gtag('consent', 'update', {
      analytics_storage: 'denied',
    });
  }
}
```

## 📚 Additional Resources

- [Google Analytics 4 Documentation](https://developers.google.com/analytics/devguides/collection/ga4)
- [React GA4 Documentation](https://github.com/PriceRunner/react-ga4)
- [Google Tag Manager](https://developers.google.com/tag-manager)
- [Enhanced E-commerce Guide](https://developers.google.com/analytics/devguides/collection/ga4/ecommerce)
