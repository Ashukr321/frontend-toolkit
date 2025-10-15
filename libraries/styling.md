# Styling Solutions 💅

CSS frameworks, styling libraries, and animation tools for modern web applications.

## Tailwind CSS

**Description**: Utility-first CSS framework packed with classes that can be composed to build any design.

**Key Features**:
- Utility-first approach
- Responsive design utilities
- Dark mode support
- Customizable design system
- JIT compilation
- Small bundle size

**Installation**:
```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

**Configuration** (tailwind.config.js):
```javascript
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

**Basic Usage**:
```jsx
function App() {
  return (
    <div className="min-h-screen bg-gray-100 flex items-center justify-center">
      <div className="bg-white p-8 rounded-lg shadow-lg">
        <h1 className="text-2xl font-bold text-gray-800 mb-4">
          Hello Tailwind CSS
        </h1>
        <button className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
          Click me
        </button>
      </div>
    </div>
  );
}
```

**Use Cases**: Rapid prototyping, utility-first styling, design system implementation

## Styled Components

**Description**: CSS-in-JS library that allows you to write actual CSS in your JavaScript.

**Key Features**:
- CSS-in-JS approach
- Component-scoped styling
- Dynamic styling with props
- Server-side rendering support
- Theming capabilities
- Automatic vendor prefixing

**Installation**:
```bash
npm install styled-components
```

**Basic Usage**:
```jsx
import styled from 'styled-components';

const Container = styled.div`
  min-height: 100vh;
  background-color: #f3f4f6;
  display: flex;
  align-items: center;
  justify-content: center;
`;

const Card = styled.div`
  background: white;
  padding: 2rem;
  border-radius: 0.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
`;

const Button = styled.button`
  background-color: ${props => props.primary ? '#3b82f6' : 'transparent'};
  color: ${props => props.primary ? 'white' : '#3b82f6'};
  border: 2px solid #3b82f6;
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
  cursor: pointer;
  
  &:hover {
    opacity: 0.8;
  }
`;

function App() {
  return (
    <Container>
      <Card>
        <h1>Hello Styled Components</h1>
        <Button primary>Primary Button</Button>
        <Button>Secondary Button</Button>
      </Card>
    </Container>
  );
}
```

**Use Cases**: Component-based styling, dynamic theming, React applications

## Emotion

**Description**: CSS-in-JS library designed for high performance with a powerful and predictable style composition.

**Key Features**:
- High performance
- Framework agnostic
- Server-side rendering
- Source maps support
- TypeScript support
- Small bundle size

**Installation**:
```bash
npm install @emotion/react @emotion/styled
```

**Basic Usage**:
```jsx
import { css } from '@emotion/react';
import styled from '@emotion/styled';

const containerStyle = css`
  min-height: 100vh;
  background-color: #f3f4f6;
  display: flex;
  align-items: center;
  justify-content: center;
`;

const StyledCard = styled.div`
  background: white;
  padding: 2rem;
  border-radius: 0.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
`;

function App() {
  return (
    <div css={containerStyle}>
      <StyledCard>
        <h1>Hello Emotion</h1>
        <button>Click me</button>
      </StyledCard>
    </div>
  );
}
```

**Use Cases**: Performance-critical applications, complex styling requirements

## Framer Motion

**Description**: Production-ready motion library for React with declarative animations and gestures.

**Key Features**:
- Declarative animations
- Gesture recognition
- Layout animations
- SVG animations
- Scroll-triggered animations
- Performance optimized

**Installation**:
```bash
npm install framer-motion
```

**Basic Usage**:
```jsx
import { motion } from 'framer-motion';

function App() {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.5 }}
      className="p-8"
    >
      <motion.h1
        whileHover={{ scale: 1.1 }}
        className="text-2xl font-bold mb-4"
      >
        Hello Framer Motion
      </motion.h1>
      <motion.button
        whileHover={{ scale: 1.05 }}
        whileTap={{ scale: 0.95 }}
        className="bg-blue-500 text-white px-4 py-2 rounded"
      >
        Animated Button
      </motion.button>
    </motion.div>
  );
}
```

**Use Cases**: Interactive animations, micro-interactions, complex motion design

## Comparison Table

| Library | Approach | Bundle Size | Performance | Learning Curve |
|---------|----------|-------------|-------------|----------------|
| Tailwind CSS | Utility-first | Small | High | Medium |
| Styled Components | CSS-in-JS | Medium | Medium | Low |
| Emotion | CSS-in-JS | Small | High | Medium |
| Framer Motion | Animation | Medium | High | Medium |

## When to Use Each

- **Tailwind CSS**: When you prefer utility-first approach and rapid development
- **Styled Components**: When you want CSS-in-JS with React integration
- **Emotion**: When you need high-performance CSS-in-JS
- **Framer Motion**: When you need complex animations and interactions

## Best Practices

1. Choose based on your team's preferences and project requirements
2. Consider bundle size impact on performance
3. Use consistent naming conventions
4. Implement proper responsive design
5. Optimize animations for 60fps performance
6. Test across different devices and browsers
7. Use design tokens for consistency
