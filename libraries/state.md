# State Management 🔄

Libraries for managing application state efficiently in React applications.

## Redux Toolkit

**Description**: The official, opinionated, batteries-included toolset for efficient Redux development.

**Key Features**:
- Simplified Redux logic
- Built-in Immer for immutable updates
- Redux DevTools integration
- RTK Query for data fetching
- TypeScript support
- Boilerplate reduction

**Installation**:
```bash
npm install @reduxjs/toolkit react-redux
```

**Basic Usage**:
```jsx
// store/slices/counterSlice.js
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: {
    value: 0
  },
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    },
    incrementByAmount: (state, action) => {
      state.value += action.payload;
    }
  }
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;

// store/index.js
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './slices/counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer
  }
});

// App.jsx
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement } from './store/slices/counterSlice';

function App() {
  const count = useSelector((state) => state.counter.value);
  const dispatch = useDispatch();

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
    </div>
  );
}
```

**Use Cases**: Large applications, complex state logic, time-travel debugging

## Zustand

**Description**: Small, fast and scalable bearbones state-management solution with a comfy API.

**Key Features**:
- Minimal boilerplate
- No providers needed
- TypeScript support
- DevTools support
- Middleware support
- Small bundle size

**Installation**:
```bash
npm install zustand
```

**Basic Usage**:
```jsx
import { create } from 'zustand';

const useStore = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
}));

function App() {
  const { count, increment, decrement } = useStore();

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
    </div>
  );
}
```

**Use Cases**: Medium to large applications, simple state management, React and non-React apps

## Recoil

**Description**: Experimental set of utilities for state management with React, providing a more intuitive way to work with state.

**Key Features**:
- React-specific design
- Atom-based state
- Derived state (selectors)
- Asynchronous data fetching
- Time-travel debugging
- Concurrent features support

**Installation**:
```bash
npm install recoil
```

**Basic Usage**:
```jsx
import { atom, useRecoilState, useRecoilValue } from 'recoil';

const countState = atom({
  key: 'countState',
  default: 0
});

function App() {
  const [count, setCount] = useRecoilState(countState);

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>+</button>
      <button onClick={() => setCount(count - 1)}>-</button>
    </div>
  );
}

// Wrap your app with RecoilRoot
import { RecoilRoot } from 'recoil';

function Root() {
  return (
    <RecoilRoot>
      <App />
    </RecoilRoot>
  );
}
```

**Use Cases**: React applications, experimental projects, complex derived state

## React Query (TanStack Query)

**Description**: Powerful data synchronization for React with server state management, caching, and synchronization.

**Key Features**:
- Server state management
- Automatic caching
- Background updates
- Optimistic updates
- Offline support
- DevTools integration

**Installation**:
```bash
npm install @tanstack/react-query
```

**Basic Usage**:
```jsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

function App() {
  const queryClient = useQueryClient();

  // Fetch data
  const { data, isLoading, error } = useQuery({
    queryKey: ['todos'],
    queryFn: async () => {
      const response = await fetch('/api/todos');
      return response.json();
    }
  });

  // Mutate data
  const mutation = useMutation({
    mutationFn: async (newTodo) => {
      const response = await fetch('/api/todos', {
        method: 'POST',
        body: JSON.stringify(newTodo)
      });
      return response.json();
    },
    onSuccess: () => {
      queryClient.invalidateQueries(['todos']);
    }
  });

  if (isLoading) return 'Loading...';
  if (error) return 'Error loading todos';

  return (
    <div>
      <h1>Todos</h1>
      {data?.map(todo => (
        <div key={todo.id}>{todo.title}</div>
      ))}
      <button onClick={() => mutation.mutate({ title: 'New Todo' })}>
        Add Todo
      </button>
    </div>
  );
}

// Wrap your app with QueryClient
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient();

function Root() {
  return (
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  );
}
```

**Use Cases**: Server state management, data fetching, caching, real-time updates

## Comparison Table

| Library | Bundle Size | Learning Curve | DevTools | Use Case |
|---------|-------------|----------------|----------|----------|
| Redux Toolkit | Medium | Medium | Excellent | Large apps, complex state |
| Zustand | Small | Low | Good | Medium apps, simple state |
| Recoil | Medium | Medium | Good | React apps, derived state |
| React Query | Small | Medium | Excellent | Server state, data fetching |

## When to Use Each

- **Redux Toolkit**: Large applications with complex state logic and team familiarity with Redux
- **Zustand**: When you want minimal setup and good performance for medium applications
- **Recoil**: React-specific applications with complex derived state requirements
- **React Query**: Any application that needs server state management and data fetching

## Best Practices

1. Choose based on your application size and complexity
2. Use React Query for server state, others for client state
3. Implement proper error handling
4. Use TypeScript for better type safety
5. Leverage DevTools for debugging
6. Consider performance implications of frequent updates
7. Implement proper cleanup and memory management
