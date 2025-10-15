# React Profiler Guide

The React Profiler is a powerful tool for identifying performance bottlenecks in React applications. It helps you understand which components are re-rendering and how long they take to render.

## 🚀 Getting Started

### React DevTools Profiler
1. Install [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
2. Open DevTools → **Profiler** tab
3. Click **Record** to start profiling
4. Interact with your app
5. Click **Stop** to see results

### Programmatic Profiling
```javascript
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

## 📊 Understanding Profiler Results

### Key Metrics

#### Render Duration
- **Actual Duration**: Time spent rendering this component and its children
- **Base Duration**: Estimated time to render without memoization
- **Commit Time**: When React committed this update

#### Render Frequency
- **Mount**: Component rendered for the first time
- **Update**: Component re-rendered due to state/props change

### Flame Graph
- **Width**: Time spent rendering
- **Height**: Component tree depth
- **Color**: 
  - Yellow/Orange: Slow renders
  - Gray: Fast renders

### Ranked Chart
Shows components sorted by total render time.

## 🛠️ Common Performance Issues

### 1. Unnecessary Re-renders

#### Problem: Parent re-renders cause child re-renders
```javascript
// ❌ Child re-renders when parent updates
function Parent() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>Count: {count}</button>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <ExpensiveChild data={heavyData} />
    </div>
  );
}

function ExpensiveChild({ data }) {
  // This re-renders even when only count changes
  return <div>{/* Expensive rendering */}</div>;
}
```

#### Solution: React.memo with proper dependencies
```javascript
// ✅ Memoized component
const ExpensiveChild = React.memo(function ExpensiveChild({ data }) {
  return <div>{/* Expensive rendering */}</div>;
});

// ✅ Custom comparison function
const ExpensiveChild = React.memo(
  function ExpensiveChild({ data }) {
    return <div>{/* Expensive rendering */}</div>;
  },
  (prevProps, nextProps) => {
    // Only re-render if data actually changed
    return prevProps.data.id === nextProps.data.id;
  }
);
```

### 2. Expensive Calculations on Every Render

#### Problem: Heavy computation in render
```javascript
// ❌ Expensive calculation on every render
function ProductList({ products, filters }) {
  const filteredProducts = products
    .filter(p => p.category === filters.category)
    .filter(p => p.price <= filters.maxPrice)
    .sort((a, b) => a.name.localeCompare(b.name));
    
  return (
    <div>
      {filteredProducts.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}
```

#### Solution: useMemo for expensive calculations
```javascript
// ✅ Memoized expensive calculation
function ProductList({ products, filters }) {
  const filteredProducts = useMemo(() => {
    return products
      .filter(p => p.category === filters.category)
      .filter(p => p.price <= filters.maxPrice)
      .sort((a, b) => a.name.localeCompare(b.name));
  }, [products, filters.category, filters.maxPrice]);
    
  return (
    <div>
      {filteredProducts.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}
```

### 3. Creating Objects/Functions in Render

#### Problem: New objects/functions cause re-renders
```javascript
// ❌ New object/function on every render
function Parent() {
  const [count, setCount] = useState(0);
  
  return (
    <Child 
      style={{ margin: 10 }} // New object every render
      onClick={() => console.log('clicked')} // New function every render
    />
  );
}

const Child = React.memo(function Child({ style, onClick }) {
  return <button style={style} onClick={onClick}>Click me</button>;
});
```

#### Solution: useMemo and useCallback
```javascript
// ✅ Stable references
function Parent() {
  const [count, setCount] = useState(0);
  
  const style = useMemo(() => ({ margin: 10 }), []);
  const handleClick = useCallback(() => console.log('clicked'), []);
  
  return (
    <Child 
      style={style}
      onClick={handleClick}
    />
  );
}

const Child = React.memo(function Child({ style, onClick }) {
  return <button style={style} onClick={onClick}>Click me</button>;
});
```

## 🎯 Advanced Optimization Techniques

### 1. Virtual Scrolling
```javascript
import { FixedSizeList as List } from 'react-window';

function VirtualizedList({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      <ItemComponent item={items[index]} />
    </div>
  );

  return (
    <List
      height={600}
      itemCount={items.length}
      itemSize={100}
      width="100%"
    >
      {Row}
    </List>
  );
}
```

### 2. Code Splitting with React.lazy
```javascript
import { Suspense, lazy } from 'react';

const LazyComponent = lazy(() => import('./HeavyComponent'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <LazyComponent />
    </Suspense>
  );
}
```

### 3. Context Optimization
```javascript
// ❌ Single context with everything
const AppContext = createContext();

function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [notifications, setNotifications] = useState([]);
  
  const value = { user, setUser, theme, setTheme, notifications, setNotifications };
  
  return (
    <AppContext.Provider value={value}>
      {children}
    </AppContext.Provider>
  );
}

// ✅ Split contexts by update frequency
const UserContext = createContext();
const ThemeContext = createContext();
const NotificationContext = createContext();

// Memoize context values
function UserProvider({ children }) {
  const [user, setUser] = useState(null);
  const value = useMemo(() => ({ user, setUser }), [user]);
  
  return (
    <UserContext.Provider value={value}>
      {children}
    </UserContext.Provider>
  );
}
```

### 4. Intersection Observer for Lazy Loading
```javascript
function LazyImage({ src, alt, ...props }) {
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

## 🔧 Profiling Best Practices

### 1. Profile in Production Mode
```bash
# Build for production
npm run build

# Serve production build locally
npx serve -s build
```

### 2. Use Multiple Test Scenarios
- Initial page load
- User interactions
- Data updates
- Route changes

### 3. Focus on Real Bottlenecks
- Components taking >16ms to render
- Frequent re-renders
- Large component trees

### 4. Measure Before and After
```javascript
// Custom hook for measuring render time
function useRenderTime(componentName) {
  const renderStart = useRef();
  
  useEffect(() => {
    renderStart.current = performance.now();
  });
  
  useEffect(() => {
    const renderTime = performance.now() - renderStart.current;
    if (renderTime > 16) {
      console.warn(`${componentName} took ${renderTime.toFixed(2)}ms to render`);
    }
  });
}
```

## 📊 Performance Monitoring in Production

### 1. React Profiler API
```javascript
import { unstable_trace as trace } from 'scheduler/tracing';

function expensiveOperation() {
  return trace('expensive-operation', performance.now(), () => {
    // Expensive work
    return result;
  });
}
```

### 2. Custom Performance Hooks
```javascript
function usePerformanceMonitor(componentName) {
  useEffect(() => {
    const start = performance.now();
    
    return () => {
      const end = performance.now();
      const duration = end - start;
      
      // Send to analytics
      if (duration > 100) {
        analytics.track('slow-component', {
          component: componentName,
          duration: duration
        });
      }
    };
  });
}
```

### 3. Bundle Analysis Integration
```javascript
// Measure bundle impact
function measureBundleImpact() {
  const start = performance.now();
  
  import('./heavy-module').then(() => {
    const loadTime = performance.now() - start;
    console.log(`Heavy module loaded in ${loadTime}ms`);
  });
}
```

## 🚨 Common Pitfalls

### 1. Over-optimization
```javascript
// ❌ Don't memoize everything
const SimpleComponent = React.memo(function SimpleComponent({ text }) {
  return <div>{text}</div>; // Simple enough, memoization overhead not worth it
});

// ✅ Only memoize expensive components
const ExpensiveComponent = React.memo(function ExpensiveComponent({ data }) {
  return <div>{/* Complex rendering logic */}</div>;
});
```

### 2. Incorrect Dependencies
```javascript
// ❌ Missing dependencies
const memoizedValue = useMemo(() => {
  return expensiveCalculation(data, filter);
}, [data]); // Missing filter dependency

// ✅ Correct dependencies
const memoizedValue = useMemo(() => {
  return expensiveCalculation(data, filter);
}, [data, filter]);
```

### 3. Stale Closures
```javascript
// ❌ Stale closure
function Component() {
  const [count, setCount] = useState(0);
  
  const handleClick = useCallback(() => {
    setCount(count + 1); // Always uses initial count value
  }, []); // Missing count dependency
  
  return <button onClick={handleClick}>{count}</button>;
}

// ✅ Functional updates
function Component() {
  const [count, setCount] = useState(0);
  
  const handleClick = useCallback(() => {
    setCount(prevCount => prevCount + 1); // Uses current count
  }, []); // No dependencies needed
  
  return <button onClick={handleClick}>{count}</button>;
}
```

## 📚 Additional Resources

- [React DevTools Profiler](https://react.dev/learn/react-developer-tools#profiler)
- [React Performance Optimization](https://react.dev/learn/render-and-commit)
- [React Profiler API](https://react.dev/reference/react/Profiler)
- [Why Did You Render](https://github.com/welldone-software/why-did-you-render) - Debug unnecessary re-renders
