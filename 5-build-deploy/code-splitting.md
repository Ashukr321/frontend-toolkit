# Code Splitting Strategies

Code splitting is essential for optimizing bundle sizes and improving loading performance. This guide covers various splitting strategies, implementation techniques, and best practices.

## 🚀 Getting Started

### Benefits of Code Splitting
- **Reduced Initial Bundle Size**: Faster initial page load
- **Better Caching**: Changes to one chunk don't invalidate others
- **Improved Performance**: Load code only when needed
- **Better User Experience**: Progressive loading of features

### Types of Code Splitting
1. **Route-based**: Split by pages/routes
2. **Component-based**: Split by features/components
3. **Vendor splitting**: Separate third-party libraries
4. **Dynamic imports**: Load code on demand

## 🛠️ Route-Based Splitting

### React Router Implementation
```javascript
// App.js
import { Suspense, lazy } from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';

// Lazy load route components
const Home = lazy(() => import('./pages/Home'));
const About = lazy(() => import('./pages/About'));
const Contact = lazy(() => import('./pages/Contact'));
const Dashboard = lazy(() => import('./pages/Dashboard'));

// Loading component
const LoadingSpinner = () => (
  <div className="loading-spinner">
    <div className="spinner"></div>
    <p>Loading...</p>
  </div>
);

function App() {
  return (
    <Router>
      <div className="app">
        <Suspense fallback={<LoadingSpinner />}>
          <Routes>
            <Route path="/" element={<Home />} />
            <Route path="/about" element={<About />} />
            <Route path="/contact" element={<Contact />} />
            <Route path="/dashboard" element={<Dashboard />} />
          </Routes>
        </Suspense>
      </div>
    </Router>
  );
}

export default App;
```

### Next.js Route Splitting
```javascript
// pages/_app.js
import dynamic from 'next/dynamic';

// Dynamic imports with loading components
const Header = dynamic(() => import('../components/Header'), {
  loading: () => <div>Loading header...</div>,
});

const Footer = dynamic(() => import('../components/Footer'), {
  loading: () => <div>Loading footer...</div>,
});

function MyApp({ Component, pageProps }) {
  return (
    <div>
      <Header />
      <Component {...pageProps} />
      <Footer />
    </div>
  );
}

export default MyApp;
```

### Advanced Route Splitting with Preloading
```javascript
// hooks/usePreloadRoute.js
import { useCallback } from 'react';

export function usePreloadRoute() {
  const preloadRoute = useCallback((routeComponent) => {
    // Preload the component when user hovers over link
    routeComponent();
  }, []);

  return { preloadRoute };
}

// components/Navigation.js
import { lazy } from 'react';
import { Link, useLocation } from 'react-router-dom';
import { usePreloadRoute } from '../hooks/usePreloadRoute';

// Lazy load components
const Home = lazy(() => import('../pages/Home'));
const About = lazy(() => import('../pages/About'));
const Contact = lazy(() => import('../pages/Contact'));

function Navigation() {
  const { preloadRoute } = usePreloadRoute();
  const location = useLocation();

  const routes = [
    { path: '/', component: Home, label: 'Home' },
    { path: '/about', component: About, label: 'About' },
    { path: '/contact', component: Contact, label: 'Contact' },
  ];

  return (
    <nav>
      {routes.map(({ path, component, label }) => (
        <Link
          key={path}
          to={path}
          className={location.pathname === path ? 'active' : ''}
          onMouseEnter={() => preloadRoute(component)}
        >
          {label}
        </Link>
      ))}
    </nav>
  );
}

export default Navigation;
```

## 🎯 Component-Based Splitting

### Feature-Based Splitting
```javascript
// components/FeatureContainer.js
import { Suspense, lazy, useState } from 'react';

// Lazy load feature components
const UserProfile = lazy(() => import('./features/UserProfile'));
const Settings = lazy(() => import('./features/Settings'));
const Analytics = lazy(() => import('./features/Analytics'));

function FeatureContainer() {
  const [activeFeature, setActiveFeature] = useState('profile');

  const renderFeature = () => {
    switch (activeFeature) {
      case 'profile':
        return <UserProfile />;
      case 'settings':
        return <Settings />;
      case 'analytics':
        return <Analytics />;
      default:
        return null;
    }
  };

  return (
    <div className="feature-container">
      <div className="feature-tabs">
        <button onClick={() => setActiveFeature('profile')}>
          Profile
        </button>
        <button onClick={() => setActiveFeature('settings')}>
          Settings
        </button>
        <button onClick={() => setActiveFeature('analytics')}>
          Analytics
        </button>
      </div>
      
      <Suspense fallback={<div>Loading feature...</div>}>
        {renderFeature()}
      </Suspense>
    </div>
  );
}

export default FeatureContainer;
```

### Modal and Overlay Splitting
```javascript
// components/ModalManager.js
import { Suspense, lazy, useState } from 'react';

// Lazy load modal components
const LoginModal = lazy(() => import('./modals/LoginModal'));
const SignupModal = lazy(() => import('./modals/SignupModal'));
const ContactModal = lazy(() => import('./modals/ContactModal'));

function ModalManager() {
  const [activeModal, setActiveModal] = useState(null);

  const openModal = (modalType) => {
    setActiveModal(modalType);
  };

  const closeModal = () => {
    setActiveModal(null);
  };

  const renderModal = () => {
    switch (activeModal) {
      case 'login':
        return <LoginModal onClose={closeModal} />;
      case 'signup':
        return <SignupModal onClose={closeModal} />;
      case 'contact':
        return <ContactModal onClose={closeModal} />;
      default:
        return null;
    }
  };

  return (
    <>
      <div className="modal-triggers">
        <button onClick={() => openModal('login')}>Login</button>
        <button onClick={() => openModal('signup')}>Signup</button>
        <button onClick={() => openModal('contact')}>Contact</button>
      </div>

      {activeModal && (
        <div className="modal-overlay" onClick={closeModal}>
          <div className="modal-content" onClick={(e) => e.stopPropagation()}>
            <Suspense fallback={<div>Loading modal...</div>}>
              {renderModal()}
            </Suspense>
          </div>
        </div>
      )}
    </>
  );
}

export default ModalManager;
```

## 🔧 Vendor Splitting

### Webpack Configuration
```javascript
// webpack.config.js
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
          priority: 10,
        },
        react: {
          test: /[\\/]node_modules[\\/](react|react-dom)[\\/]/,
          name: 'react',
          chunks: 'all',
          priority: 20,
        },
        ui: {
          test: /[\\/]node_modules[\\/](@mui|@material-ui|antd)[\\/]/,
          name: 'ui',
          chunks: 'all',
          priority: 15,
        },
        utils: {
          test: /[\\/]node_modules[\\/](lodash|date-fns|moment)[\\/]/,
          name: 'utils',
          chunks: 'all',
          priority: 12,
        },
      },
    },
  },
};
```

### Vite Configuration
```javascript
// vite.config.js
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          ui: ['@mui/material', '@mui/icons-material'],
          utils: ['lodash', 'date-fns'],
          router: ['react-router-dom'],
          charts: ['chart.js', 'recharts'],
        },
      },
    },
  },
});
```

## 🎯 Dynamic Imports

### Basic Dynamic Import
```javascript
// utils/lazyImport.js
export function lazyImport(importFunc) {
  return React.lazy(importFunc);
}

// Usage
const HeavyComponent = lazyImport(() => import('./HeavyComponent'));
const ChartComponent = lazyImport(() => import('./ChartComponent'));
```

### Advanced Dynamic Import with Error Handling
```javascript
// hooks/useLazyComponent.js
import { useState, useEffect } from 'react';

export function useLazyComponent(importFunc, fallback = null) {
  const [Component, setComponent] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    setLoading(true);
    setError(null);

    importFunc()
      .then((module) => {
        setComponent(() => module.default);
        setLoading(false);
      })
      .catch((err) => {
        setError(err);
        setLoading(false);
      });
  }, [importFunc]);

  return { Component, loading, error, fallback };
}

// Usage
function MyComponent() {
  const { Component, loading, error } = useLazyComponent(
    () => import('./HeavyComponent')
  );

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error loading component</div>;
  if (!Component) return null;

  return <Component />;
}
```

### Conditional Dynamic Imports
```javascript
// components/ConditionalLoader.js
import { Suspense, lazy, useState, useEffect } from 'react';

function ConditionalLoader({ condition, importFunc, fallback }) {
  const [Component, setComponent] = useState(null);

  useEffect(() => {
    if (condition) {
      importFunc().then((module) => {
        setComponent(() => module.default);
      });
    }
  }, [condition, importFunc]);

  if (!condition || !Component) {
    return fallback;
  }

  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Component />
    </Suspense>
  );
}

// Usage
function App() {
  const [showChart, setShowChart] = useState(false);

  return (
    <div>
      <button onClick={() => setShowChart(!showChart)}>
        Toggle Chart
      </button>
      
      <ConditionalLoader
        condition={showChart}
        importFunc={() => import('./ChartComponent')}
        fallback={<div>Chart not loaded</div>}
      />
    </div>
  );
}
```

## 📊 Performance Optimization

### Preloading Strategies
```javascript
// hooks/usePreload.js
import { useCallback } from 'react';

export function usePreload() {
  const preloadComponent = useCallback((importFunc) => {
    // Preload component when user shows interest
    importFunc();
  }, []);

  const preloadOnHover = useCallback((importFunc) => {
    let timeout;
    
    const handleMouseEnter = () => {
      timeout = setTimeout(() => {
        preloadComponent(importFunc);
      }, 200); // Preload after 200ms hover
    };

    const handleMouseLeave = () => {
      clearTimeout(timeout);
    };

    return { onMouseEnter: handleMouseEnter, onMouseLeave: handleMouseLeave };
  }, [preloadComponent]);

  return { preloadComponent, preloadOnHover };
}

// Usage
function Navigation() {
  const { preloadOnHover } = usePreload();

  return (
    <nav>
      <Link
        to="/dashboard"
        {...preloadOnHover(() => import('../pages/Dashboard'))}
      >
        Dashboard
      </Link>
    </nav>
  );
}
```

### Intersection Observer for Lazy Loading
```javascript
// hooks/useIntersectionObserver.js
import { useEffect, useRef, useState } from 'react';

export function useIntersectionObserver(options = {}) {
  const [isIntersecting, setIsIntersecting] = useState(false);
  const [hasIntersected, setHasIntersected] = useState(false);
  const ref = useRef();

  useEffect(() => {
    const element = ref.current;
    if (!element) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        setIsIntersecting(entry.isIntersecting);
        if (entry.isIntersecting && !hasIntersected) {
          setHasIntersected(true);
        }
      },
      {
        threshold: 0.1,
        ...options,
      }
    );

    observer.observe(element);

    return () => observer.disconnect();
  }, [options, hasIntersected]);

  return { ref, isIntersecting, hasIntersected };
}

// Usage
function LazySection() {
  const { ref, hasIntersected } = useIntersectionObserver();
  const [Component, setComponent] = useState(null);

  useEffect(() => {
    if (hasIntersected && !Component) {
      import('./HeavyComponent').then((module) => {
        setComponent(() => module.default);
      });
    }
  }, [hasIntersected, Component]);

  return (
    <div ref={ref}>
      {Component ? <Component /> : <div>Loading...</div>}
    </div>
  );
}
```

## 🔧 Bundle Analysis

### Webpack Bundle Analyzer
```javascript
// webpack.config.js
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: 'static',
      openAnalyzer: false,
      reportFilename: 'bundle-report.html',
      generateStatsFile: true,
      statsFilename: 'bundle-stats.json',
    }),
  ],
};
```

### Custom Bundle Analysis
```javascript
// scripts/analyze-chunks.js
const fs = require('fs');
const path = require('path');

function analyzeChunks() {
  const statsPath = path.join(__dirname, 'dist/bundle-stats.json');
  const stats = JSON.parse(fs.readFileSync(statsPath, 'utf8'));

  const chunks = stats.chunks.map(chunk => ({
    name: chunk.names[0] || 'unnamed',
    size: chunk.size,
    sizeKB: Math.round(chunk.size / 1024),
    modules: chunk.modules.length,
    entry: chunk.entry,
  }));

  console.log('Chunk Analysis:');
  console.table(chunks.sort((a, b) => b.size - a.size));

  const totalSize = chunks.reduce((sum, chunk) => sum + chunk.size, 0);
  console.log(`Total bundle size: ${Math.round(totalSize / 1024)}KB`);
}

analyzeChunks();
```

## 🚨 Common Issues & Solutions

### 1. Loading States
```javascript
// ❌ Problem: No loading states
const Component = lazy(() => import('./Component'));

function App() {
  return (
    <div>
      <Component />
    </div>
  );
}

// ✅ Solution: Proper loading states
const Component = lazy(() => import('./Component'));

function App() {
  return (
    <div>
      <Suspense fallback={<LoadingSpinner />}>
        <Component />
      </Suspense>
    </div>
  );
}
```

### 2. Error Boundaries
```javascript
// ❌ Problem: No error handling for failed imports
const Component = lazy(() => import('./Component'));

// ✅ Solution: Error boundaries
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return <div>Something went wrong loading this component.</div>;
    }

    return this.props.children;
  }
}

function App() {
  return (
    <ErrorBoundary>
      <Suspense fallback={<LoadingSpinner />}>
        <Component />
      </Suspense>
    </ErrorBoundary>
  );
}
```

### 3. Chunk Loading Failures
```javascript
// ❌ Problem: No retry mechanism for failed chunks
const Component = lazy(() => import('./Component'));

// ✅ Solution: Retry mechanism
function retryImport(importFunc, retries = 3) {
  return importFunc().catch((error) => {
    if (retries > 0) {
      console.warn(`Chunk loading failed, retrying... (${retries} attempts left)`);
      return retryImport(importFunc, retries - 1);
    }
    throw error;
  });
}

const Component = lazy(() => retryImport(() => import('./Component')));
```

## 📚 Additional Resources

- [React Code Splitting](https://reactjs.org/docs/code-splitting.html)
- [Webpack Code Splitting](https://webpack.js.org/guides/code-splitting/)
- [Vite Code Splitting](https://vitejs.dev/guide/features.html#code-splitting)
- [Bundle Analysis Tools](https://webpack.js.org/guides/code-splitting/)
