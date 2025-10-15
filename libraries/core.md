# Core Libraries 🏗️

Essential frameworks and libraries that form the foundation of modern web applications.

## React

**Description**: A JavaScript library for building user interfaces, particularly single-page applications.

**Key Features**:
- Component-based architecture
- Virtual DOM for performance
- JSX syntax
- Unidirectional data flow
- Large ecosystem

**Installation**:
```bash
npm install react react-dom
```

**Basic Usage**:
```jsx
import React from 'react';

function App() {
  return (
    <div>
      <h1>Hello, World!</h1>
    </div>
  );
}

export default App;
```

**Use Cases**: Building user interfaces, single-page applications, mobile apps with React Native

## React DOM

**Description**: DOM-specific methods for React that enable rendering React components to the DOM.

**Key Features**:
- DOM manipulation utilities
- Server-side rendering support
- Hydration capabilities
- Portal support

**Installation**:
```bash
npm install react-dom
```

**Basic Usage**:
```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
```

**Use Cases**: Rendering React apps, server-side rendering, DOM manipulation

## React Router

**Description**: Declarative routing for React applications, enabling navigation between different components.

**Key Features**:
- Declarative routing
- Nested routes
- Route parameters
- Query parameters
- Programmatic navigation

**Installation**:
```bash
npm install react-router-dom
```

**Basic Usage**:
```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}
```

**Use Cases**: Single-page application routing, navigation, URL management

## Next.js

**Description**: The React framework for production with features like server-side rendering, static site generation, and more.

**Key Features**:
- Server-side rendering (SSR)
- Static site generation (SSG)
- API routes
- Automatic code splitting
- Built-in CSS support
- Image optimization
- Performance optimizations

**Installation**:
```bash
npx create-next-app@latest my-app
```

**Basic Usage**:
```jsx
// pages/index.js
export default function Home() {
  return (
    <div>
      <h1>Welcome to Next.js!</h1>
    </div>
  );
}

// pages/api/hello.js
export default function handler(req, res) {
  res.status(200).json({ message: 'Hello from API!' });
}
```

**Use Cases**: Full-stack React applications, static websites, e-commerce sites, blogs

## When to Use Each

- **React**: Use for any UI development where you need component-based architecture
- **React DOM**: Always needed with React for DOM rendering
- **React Router**: Use when building single-page applications with multiple routes
- **Next.js**: Use for production applications that need SSR, SSG, or full-stack capabilities

## Best Practices

1. Keep components small and focused
2. Use functional components with hooks
3. Implement proper error boundaries
4. Optimize performance with React.memo and useMemo
5. Use TypeScript for better development experience
6. Follow React's naming conventions and patterns
