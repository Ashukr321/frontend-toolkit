# React DevTools Debugging Guide

React DevTools is an essential browser extension for debugging React applications. This guide covers installation, usage, and advanced debugging techniques.

## 🚀 Getting Started

### Installation
```bash
# Chrome Extension
# Install from Chrome Web Store: React Developer Tools

# Firefox Extension
# Install from Firefox Add-ons: React Developer Tools

# Standalone App
npm install -g react-devtools
react-devtools
```

### Browser Extension Setup
1. Install React DevTools extension
2. Open your React application
3. Open browser DevTools (F12)
4. Look for "Components" and "Profiler" tabs

## ⚙️ Basic Usage

### Components Tab
```javascript
// Inspect component tree
function App() {
  return (
    <div className="app">
      <Header />
      <MainContent />
      <Footer />
    </div>
  );
}

// In DevTools:
// - View component hierarchy
// - Inspect props and state
// - Edit props in real-time
// - Search for components
```

### Profiler Tab
```javascript
// Profile component performance
import { Profiler } from 'react';

function onRenderCallback(id, phase, actualDuration, baseDuration, startTime, commitTime) {
  console.log('Profiler:', {
    id,
    phase, // "mount" or "update"
    actualDuration,
    baseDuration,
    startTime,
    commitTime,
  });
}

function App() {
  return (
    <Profiler id="App" onRender={onRenderCallback}>
      <Header />
      <MainContent />
      <Footer />
    </Profiler>
  );
}
```

## 🎯 Advanced Debugging

### State Inspection
```javascript
// Debug component state
function Counter() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');

  return (
    <div>
      <h1>Count: {count}</h1>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}

// In DevTools:
// - View current state values
// - Edit state values directly
// - See state changes in real-time
```

### Props Debugging
```javascript
// Debug component props
function UserCard({ user, onEdit, onDelete }) {
  return (
    <div className="user-card">
      <h2>{user.name}</h2>
      <p>{user.email}</p>
      <button onClick={() => onEdit(user.id)}>Edit</button>
      <button onClick={() => onDelete(user.id)}>Delete</button>
    </div>
  );
}

// In DevTools:
// - View all props passed to component
// - Edit props to test different scenarios
// - See prop changes in real-time
```

### Context Debugging
```javascript
// Debug React Context
const ThemeContext = createContext();

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  const value = {
    theme,
    setTheme,
  };

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

// In DevTools:
// - View context values
// - See context changes
// - Debug context providers and consumers
```

## 🔧 Performance Debugging

### Component Profiling
```javascript
// Profile component performance
import { Profiler } from 'react';

function ExpensiveComponent({ data }) {
  // Expensive computation
  const processedData = useMemo(() => {
    return data.map(item => ({
      ...item,
      processed: true,
    }));
  }, [data]);

  return (
    <div>
      {processedData.map(item => (
        <div key={item.id}>{item.name}</div>
      ))}
    </div>
  );
}

function App() {
  return (
    <Profiler id="ExpensiveComponent" onRender={onRenderCallback}>
      <ExpensiveComponent data={largeData} />
    </Profiler>
  );
}

// In DevTools Profiler:
// - Record component renders
// - Analyze render times
// - Identify performance bottlenecks
// - View component hierarchy during renders
```

### Memory Usage
```javascript
// Monitor memory usage
function MemoryMonitor() {
  useEffect(() => {
    const monitor = () => {
      if (performance.memory) {
        console.log('Memory usage:', {
          used: Math.round(performance.memory.usedJSHeapSize / 1024 / 1024) + ' MB',
          total: Math.round(performance.memory.totalJSHeapSize / 1024 / 1024) + ' MB',
          limit: Math.round(performance.memory.jsHeapSizeLimit / 1024 / 1024) + ' MB',
        });
      }
    };

    const interval = setInterval(monitor, 5000);
    return () => clearInterval(interval);
  }, []);

  return null;
}

// In DevTools:
// - Monitor memory usage
// - Detect memory leaks
// - Analyze component memory footprint
```

## 🎯 Debugging Techniques

### Breakpoints and Debugging
```javascript
// Set breakpoints in components
function DebugComponent({ data }) {
  // Set breakpoint here
  debugger;
  
  const processedData = data.map(item => ({
    ...item,
    processed: true,
  }));

  return (
    <div>
      {processedData.map(item => (
        <div key={item.id}>{item.name}</div>
      ))}
    </div>
  );
}

// In DevTools:
// - Use breakpoints in component code
// - Inspect variables and state
// - Step through component logic
```

### Console Debugging
```javascript
// Console debugging in components
function DebugComponent({ data }) {
  console.log('Component props:', { data });
  console.log('Component state:', { /* current state */ });
  
  useEffect(() => {
    console.log('Component mounted');
    return () => console.log('Component unmounted');
  }, []);

  useEffect(() => {
    console.log('Data changed:', data);
  }, [data]);

  return <div>Debug Component</div>;
}

// In DevTools Console:
// - View component logs
// - Inspect component lifecycle
// - Debug component behavior
```

### Error Boundaries
```javascript
// Debug error boundaries
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught by boundary:', error);
    console.error('Error info:', errorInfo);
    
    // Log to error tracking service
    // trackError(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h2>Something went wrong.</h2>
          <details>
            <summary>Error details</summary>
            <pre>{this.state.error?.stack}</pre>
          </details>
        </div>
      );
    }

    return this.props.children;
  }
}

// In DevTools:
// - View error boundary state
// - Inspect error details
// - Debug error recovery
```

## 🔧 Advanced Features

### Custom Hooks Debugging
```javascript
// Debug custom hooks
function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);
  
  const increment = useCallback(() => {
    setCount(prev => prev + 1);
  }, []);
  
  const decrement = useCallback(() => {
    setCount(prev => prev - 1);
  }, []);
  
  // Debug hook state
  useEffect(() => {
    console.log('Counter hook state:', { count });
  }, [count]);

  return { count, increment, decrement };
}

// In DevTools:
// - View hook state and functions
// - Debug hook behavior
// - Inspect hook dependencies
```

### Redux DevTools Integration
```javascript
// Redux DevTools integration
import { createStore } from 'redux';
import { devToolsEnhancer } from 'redux-devtools-extension';

const store = createStore(
  rootReducer,
  devToolsEnhancer({
    name: 'My App',
    trace: true,
    traceLimit: 25,
  })
);

// In DevTools:
// - View Redux state
// - Time-travel debugging
// - Action replay
// - State diff visualization
```

### Context Debugging
```javascript
// Debug context providers and consumers
const DebugContext = createContext();

function DebugProvider({ children }) {
  const [state, setState] = useState({});
  
  const value = {
    state,
    setState,
    // Debug context value
    __debug: {
      contextName: 'DebugContext',
      stateKeys: Object.keys(state),
    },
  };

  return (
    <DebugContext.Provider value={value}>
      {children}
    </DebugContext.Provider>
  );
}

// In DevTools:
// - View context values
// - Debug context changes
// - Inspect context providers
```

## 📊 Performance Analysis

### Render Performance
```javascript
// Analyze render performance
import { Profiler } from 'react';

function PerformanceAnalyzer() {
  const [data, setData] = useState([]);
  
  // Simulate expensive operation
  const expensiveData = useMemo(() => {
    return data.map(item => ({
      ...item,
      processed: expensiveProcessing(item),
    }));
  }, [data]);

  return (
    <Profiler id="PerformanceAnalyzer" onRender={onRenderCallback}>
      <div>
        {expensiveData.map(item => (
          <div key={item.id}>{item.name}</div>
        ))}
      </div>
    </Profiler>
  );
}

// In DevTools Profiler:
// - Record component renders
// - Analyze render times
// - Identify performance bottlenecks
// - View component hierarchy
```

### Bundle Analysis
```javascript
// Analyze bundle impact
function BundleAnalyzer() {
  useEffect(() => {
    // Monitor bundle loading
    const startTime = performance.now();
    
    import('./HeavyComponent').then(() => {
      const loadTime = performance.now() - startTime;
      console.log('Bundle load time:', loadTime);
    });
  }, []);

  return <div>Bundle Analyzer</div>;
}

// In DevTools:
// - Monitor bundle loading
// - Analyze bundle size impact
// - Debug code splitting
```

## 🚨 Common Issues & Solutions

### 1. DevTools Not Showing
```javascript
// ❌ Problem: DevTools not appearing
// React DevTools not detecting React app

// ✅ Solution: Check React version and setup
// Ensure React is in development mode
if (process.env.NODE_ENV === 'development') {
  console.log('React DevTools should be available');
}
```

### 2. Performance Issues
```javascript
// ❌ Problem: DevTools causing performance issues
// Profiler slowing down app

// ✅ Solution: Use Profiler conditionally
const isDevelopment = process.env.NODE_ENV === 'development';

function App() {
  return isDevelopment ? (
    <Profiler id="App" onRender={onRenderCallback}>
      <MainApp />
    </Profiler>
  ) : (
    <MainApp />
  );
}
```

### 3. Memory Leaks
```javascript
// ❌ Problem: Memory leaks in components
// Components not cleaning up properly

// ✅ Solution: Proper cleanup in useEffect
function Component() {
  useEffect(() => {
    const interval = setInterval(() => {
      // Do something
    }, 1000);

    // Cleanup function
    return () => clearInterval(interval);
  }, []);

  return <div>Component</div>;
}
```

## 📚 Additional Resources

- [React DevTools Documentation](https://react.dev/learn/react-developer-tools)
- [React Profiler Guide](https://react.dev/reference/react/Profiler)
- [React Debugging Techniques](https://react.dev/learn/react-developer-tools)
- [Browser DevTools Guide](https://developer.chrome.com/docs/devtools/)
