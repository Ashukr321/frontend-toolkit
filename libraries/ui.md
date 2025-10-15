# UI Libraries 🎨

Component libraries and design systems for creating beautiful user interfaces.

## Material-UI (MUI)

**Description**: React components implementing Google's Material Design with a comprehensive set of components.

**Key Features**:
- Material Design components
- Customizable theming
- Responsive design
- Accessibility built-in
- TypeScript support
- Extensive component library

**Installation**:
```bash
npm install @mui/material @emotion/react @emotion/styled
```

**Basic Usage**:
```jsx
import { Button, Typography, Container } from '@mui/material';

function App() {
  return (
    <Container>
      <Typography variant="h1">Hello MUI</Typography>
      <Button variant="contained" color="primary">
        Click me
      </Button>
    </Container>
  );
}
```

**Use Cases**: Enterprise applications, admin dashboards, mobile-first designs

## Chakra UI

**Description**: Simple, modular and accessible component library that gives you the building blocks you need.

**Key Features**:
- Simple and intuitive API
- Modular architecture
- Built-in dark mode
- Responsive design
- Accessibility first
- Emotion-based styling

**Installation**:
```bash
npm install @chakra-ui/react @emotion/react @emotion/styled framer-motion
```

**Basic Usage**:
```jsx
import { ChakraProvider, Box, Button, Heading } from '@chakra-ui/react';

function App() {
  return (
    <ChakraProvider>
      <Box p={8}>
        <Heading size="lg">Hello Chakra UI</Heading>
        <Button colorScheme="blue">Click me</Button>
      </Box>
    </ChakraProvider>
  );
}
```

**Use Cases**: Rapid prototyping, modern web applications, accessible interfaces

## Ant Design

**Description**: Enterprise-class UI design language and React UI library with a set of high-quality React components.

**Key Features**:
- Enterprise-class components
- Internationalization support
- TypeScript support
- Less-based theming
- Comprehensive design system
- Professional look and feel

**Installation**:
```bash
npm install antd
```

**Basic Usage**:
```jsx
import { Button, Typography, Layout } from 'antd';

const { Header, Content } = Layout;
const { Title } = Typography;

function App() {
  return (
    <Layout>
      <Header>
        <Title level={3}>Hello Ant Design</Title>
      </Header>
      <Content>
        <Button type="primary">Click me</Button>
      </Content>
    </Layout>
  );
}
```

**Use Cases**: Enterprise applications, admin interfaces, business dashboards

## ShadCN/UI

**Description**: Beautifully designed components built with Radix UI and Tailwind CSS, copy-paste friendly.

**Key Features**:
- Copy-paste components
- Built with Radix UI primitives
- Tailwind CSS styling
- Fully customizable
- TypeScript support
- Modern design aesthetic

**Installation**:
```bash
npx shadcn-ui@latest init
npx shadcn-ui@latest add button
```

**Basic Usage**:
```jsx
import { Button } from "@/components/ui/button"

function App() {
  return (
    <div>
      <h1>Hello ShadCN/UI</h1>
      <Button>Click me</Button>
    </div>
  );
}
```

**Use Cases**: Modern web applications, design systems, custom component libraries

## React Icons

**Description**: Popular icon libraries as React components with easy customization and extensive icon collections.

**Key Features**:
- Popular icon libraries included
- Easy to use React components
- Customizable size and color
- Tree-shakable imports
- TypeScript support
- No additional dependencies

**Installation**:
```bash
npm install react-icons
```

**Basic Usage**:
```jsx
import { FaHome, FaUser, FaSearch } from 'react-icons/fa';
import { MdEmail, MdPhone } from 'react-icons/md';
import { AiOutlineHeart, AiFillHeart } from 'react-icons/ai';

function App() {
  const [liked, setLiked] = useState(false);

  return (
    <div>
      {/* Font Awesome icons */}
      <FaHome size={24} color="#333" />
      <FaUser size={20} />
      <FaSearch size={18} />
      
      {/* Material Design icons */}
      <MdEmail size={24} color="#007bff" />
      <MdPhone size={20} />
      
      {/* Ant Design icons */}
      <button onClick={() => setLiked(!liked)}>
        {liked ? <AiFillHeart color="red" /> : <AiOutlineHeart />}
      </button>
    </div>
  );
}

// Custom icon component
import { FaStar } from 'react-icons/fa';

function StarRating({ rating, maxRating = 5 }) {
  return (
    <div>
      {Array.from({ length: maxRating }, (_, index) => (
        <FaStar
          key={index}
          color={index < rating ? '#ffc107' : '#e4e5e9'}
          size={16}
        />
      ))}
    </div>
  );
}

// Icon button component
function IconButton({ icon: Icon, onClick, ...props }) {
  return (
    <button
      onClick={onClick}
      className="p-2 hover:bg-gray-100 rounded-full transition-colors"
      {...props}
    >
      <Icon size={20} />
    </button>
  );
}

// Usage
function Header() {
  return (
    <header className="flex items-center justify-between p-4">
      <div className="flex items-center space-x-4">
        <FaHome size={24} />
        <span>My App</span>
      </div>
      
      <div className="flex items-center space-x-2">
        <IconButton icon={FaSearch} />
        <IconButton icon={FaUser} />
        <IconButton icon={MdEmail} />
      </div>
    </header>
  );
}
```

**Available Icon Libraries**:
- **Font Awesome** (`react-icons/fa`) - Most popular icon library
- **Material Design** (`react-icons/md`) - Google's Material Design icons
- **Ant Design** (`react-icons/ai`) - Ant Design icons
- **Bootstrap** (`react-icons/bs`) - Bootstrap icons
- **Feather** (`react-icons/fi`) - Simple, beautiful icons
- **Heroicons** (`react-icons/hi`) - Hand-crafted SVG icons
- **Lucide** (`react-icons/lu`) - Beautiful & consistent icon toolkit
- **Tabler** (`react-icons/tb`) - Free and open source icons
- **And many more...**

**Use Cases**: UI icons, navigation elements, action buttons, status indicators

## Comparison Table

| Library | Bundle Size | Learning Curve | Customization | Design System |
|---------|-------------|----------------|---------------|---------------|
| MUI | Large | Medium | High | Material Design |
| Chakra UI | Medium | Low | High | Custom |
| Ant Design | Large | Low | Medium | Enterprise |
| ShadCN/UI | Small | Medium | Very High | Modern/Custom |
| React Icons | Small | Low | High | Multiple Libraries |

## When to Use Each

- **MUI**: When you want Material Design and need a comprehensive component library
- **Chakra UI**: When you want simplicity and rapid development with good customization
- **Ant Design**: When building enterprise applications with professional requirements
- **ShadCN/UI**: When you want maximum control and modern aesthetics
- **React Icons**: When you need icons from popular libraries with easy React integration

## Best Practices

1. Choose based on your design requirements and team preferences
2. Consider bundle size impact on performance
3. Ensure accessibility compliance
4. Use consistent theming across your application
5. Customize components to match your brand
6. Test components across different devices and browsers
