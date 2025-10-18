# Utilities 🛠️

Essential utility libraries for common programming tasks in modern web development.

## Lodash

**Description**: Modern JavaScript utility library delivering modularity, performance, and extras for common programming tasks.

**Key Features**:
- Modular architecture
- Performance optimized
- Extensive function library
- Functional programming utilities
- Object manipulation
- Array utilities
- String utilities

**Installation**:
```bash
npm install lodash
# or install specific functions
npm install lodash.debounce lodash.throttle
```

**Basic Usage**:
```jsx
import _ from 'lodash';
// or import specific functions
import { debounce, throttle, cloneDeep, groupBy } from 'lodash';

// Debouncing
const debouncedSearch = debounce((query) => {
  console.log('Searching for:', query);
}, 300);

// Throttling
const throttledScroll = throttle((event) => {
  console.log('Scroll position:', event.target.scrollTop);
}, 100);

// Array manipulation
const numbers = [1, 2, 3, 4, 5];
const doubled = _.map(numbers, n => n * 2); // [2, 4, 6, 8, 10]
const evens = _.filter(numbers, n => n % 2 === 0); // [2, 4]

// Object manipulation
const user = { name: 'John', age: 30, city: 'New York' };
const userCopy = _.cloneDeep(user);
const pickedUser = _.pick(user, ['name', 'age']); // { name: 'John', age: 30 }

// Grouping
const users = [
  { name: 'John', department: 'IT' },
  { name: 'Jane', department: 'HR' },
  { name: 'Bob', department: 'IT' }
];
const grouped = _.groupBy(users, 'department');
// { IT: [{ name: 'John', department: 'IT' }, { name: 'Bob', department: 'IT' }], HR: [{ name: 'Jane', department: 'HR' }] }

// String utilities
const text = 'hello world';
const capitalized = _.capitalize(text); // 'Hello world'
const camelCase = _.camelCase('hello-world'); // 'helloWorld'
```

**Use Cases**: Data manipulation, functional programming, performance optimization

## clsx

**Description**: Tiny utility for constructing className strings conditionally with a clean API.

**Key Features**:
- Tiny bundle size
- Conditional class names
- TypeScript support
- No dependencies
- Clean API
- Performance optimized

**Installation**:
```bash
npm install clsx
```

**Basic Usage**:
```jsx
import clsx from 'clsx';

// Basic usage
const className = clsx('foo', 'bar'); // 'foo bar'

// Conditional classes
const buttonClass = clsx('btn', {
  'btn-primary': isPrimary,
  'btn-disabled': isDisabled,
  'btn-loading': isLoading
});

// With arrays
const className = clsx('base', ['additional', 'classes'], {
  'conditional': someCondition
});

// React component example
function Button({ primary, disabled, loading, children, className, ...props }) {
  return (
    <button
      className={clsx(
        'px-4 py-2 rounded font-medium transition-colors',
        {
          'bg-blue-500 text-white hover:bg-blue-600': primary,
          'bg-gray-200 text-gray-500': !primary,
          'opacity-50 cursor-not-allowed': disabled,
          'animate-pulse': loading
        },
        className
      )}
      disabled={disabled || loading}
      {...props}
    >
      {loading ? 'Loading...' : children}
    </button>
  );
}

// Advanced usage with variants
const buttonVariants = {
  primary: 'bg-blue-500 text-white hover:bg-blue-600',
  secondary: 'bg-gray-200 text-gray-700 hover:bg-gray-300',
  danger: 'bg-red-500 text-white hover:bg-red-600'
};

function VariantButton({ variant = 'primary', ...props }) {
  return (
    <button
      className={clsx(
        'px-4 py-2 rounded font-medium transition-colors',
        buttonVariants[variant],
        props.className
      )}
      {...props}
    />
  );
}
```

**Use Cases**: Conditional styling, Tailwind CSS integration, dynamic class names

## tailwind-merge

**Description**: Utility function to merge Tailwind CSS classes without style conflicts.

**Key Features**:
- Merges Tailwind classes intelligently
- Resolves conflicts automatically
- TypeScript support
- Small bundle size
- Handles responsive and state variants
- Works with custom Tailwind configs

**Installation**:
```bash
npm install tailwind-merge
```

**Basic Usage**:
```jsx
import { twMerge } from 'tailwind-merge';

// Basic merging
const classes = twMerge('px-2 py-1', 'px-4 py-2'); // 'px-4 py-2'

// Resolves conflicts
const buttonClasses = twMerge(
  'bg-red-500 text-white',
  'bg-blue-500' // This overrides bg-red-500
); // 'text-white bg-blue-500'

// With conditional classes
function Button({ variant, size, className, ...props }) {
  return (
    <button
      className={twMerge(
        'px-4 py-2 rounded font-medium transition-colors',
        {
          'bg-blue-500 text-white hover:bg-blue-600': variant === 'primary',
          'bg-gray-200 text-gray-700 hover:bg-gray-300': variant === 'secondary',
          'px-2 py-1 text-sm': size === 'sm',
          'px-6 py-3 text-lg': size === 'lg',
        },
        className
      )}
      {...props}
    />
  );
}

// Custom configuration
import { extendTailwindMerge } from 'tailwind-merge';

const twMerge = extendTailwindMerge({
  extend: {
    classGroups: {
      'font-size': ['text-2xs', 'text-3xs'],
    },
  },
});

// Usage with custom classes
const customClasses = twMerge('text-2xs', 'text-lg'); // 'text-lg'
```

**Use Cases**: Dynamic Tailwind classes, component variants, class conflict resolution

## Comparison Table

| Library | Bundle Size | Tree Shakeable | TypeScript | Use Case |
|---------|-------------|----------------|------------|----------|
| Lodash | Large (full) | Yes (individual) | Good | Data manipulation |
| clsx | Tiny | N/A | Excellent | Conditional classes |
| tailwind-merge | Small | Yes | Excellent | Tailwind class merging |
| date-fns | Small (tree-shakeable) | Yes | Excellent | Date operations |
| UUID | Tiny | Yes | Excellent | Unique identifiers |

## date-fns

**Description**: Modern JavaScript date utility library with modular architecture and TypeScript support.

**Key Features**:
- Modular architecture
- Immutable functions
- TypeScript support
- Tree-shakable
- Locale support
- Extensive date operations
- Small bundle size

**Installation**:
```bash
npm install date-fns
```

**Basic Usage**:
```jsx
import {
  format,
  parseISO,
  addDays,
  subDays,
  differenceInDays,
  isAfter,
  isBefore,
  startOfDay,
  endOfDay
} from 'date-fns';

// Formatting dates
const date = new Date();
const formatted = format(date, 'yyyy-MM-dd'); // '2023-12-25'
const readable = format(date, 'MMMM do, yyyy'); // 'December 25th, 2023'

// Parsing dates
const parsedDate = parseISO('2023-12-25');

// Date arithmetic
const tomorrow = addDays(date, 1);
const yesterday = subDays(date, 1);

// Date comparison
const isFuture = isAfter(date, new Date('2023-01-01'));
const isPast = isBefore(date, new Date('2024-01-01'));

// Date calculations
const daysDiff = differenceInDays(new Date('2023-12-25'), new Date('2023-12-20')); // 5

// React component example
import { format, isToday, isYesterday, isTomorrow } from 'date-fns';

function DateDisplay({ date }) {
  const formatDate = (date) => {
    if (isToday(date)) return 'Today';
    if (isYesterday(date)) return 'Yesterday';
    if (isTomorrow(date)) return 'Tomorrow';
    return format(date, 'MMMM do, yyyy');
  };

  return (
    <div>
      <p>{formatDate(date)}</p>
      <p className="text-sm text-gray-500">
        {format(date, 'h:mm a')}
      </p>
    </div>
  );
}

// Relative time
import { formatDistanceToNow } from 'date-fns';

function RelativeTime({ date }) {
  return (
    <span className="text-gray-500">
      {formatDistanceToNow(date, { addSuffix: true })}
    </span>
  );
}

// Date ranges
import { eachDayOfInterval, startOfWeek, endOfWeek } from 'date-fns';

function WeekView({ date }) {
  const weekStart = startOfWeek(date);
  const weekEnd = endOfWeek(date);
  const weekDays = eachDayOfInterval({ start: weekStart, end: weekEnd });

  return (
    <div className="grid grid-cols-7 gap-2">
      {weekDays.map(day => (
        <div key={day.toISOString()} className="p-2 text-center">
          {format(day, 'EEE')}
        </div>
      ))}
    </div>
  );
}
```

**Use Cases**: Date formatting, date calculations, calendar components, relative time

## UUID

**Description**: Generate RFC4122 compliant UUIDs with various versions and formats.

**Key Features**:
- RFC4122 compliant
- Multiple versions (v1, v4, v5)
- Small bundle size
- No dependencies
- Browser and Node.js support
- TypeScript support

**Installation**:
```bash
npm install uuid
```

**Basic Usage**:
```jsx
import { v4 as uuidv4, v1 as uuidv1, validate as uuidValidate } from 'uuid';

// Generate random UUID (v4)
const id = uuidv4(); // '9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d'

// Generate timestamp-based UUID (v1)
const timestampId = uuidv1(); // '6ba7b810-9dad-11d1-80b4-00c04fd430c8'

// Validate UUID
const isValid = uuidValidate('9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d'); // true

// React component example
import { useState } from 'react';
import { v4 as uuidv4 } from 'uuid';

function TodoList() {
  const [todos, setTodos] = useState([]);
  const [newTodo, setNewTodo] = useState('');

  const addTodo = () => {
    if (newTodo.trim()) {
      setTodos(prev => [...prev, {
        id: uuidv4(),
        text: newTodo,
        completed: false,
        createdAt: new Date()
      }]);
      setNewTodo('');
    }
  };

  const toggleTodo = (id) => {
    setTodos(prev => prev.map(todo =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    ));
  };

  return (
    <div>
      <div>
        <input
          value={newTodo}
          onChange={(e) => setNewTodo(e.target.value)}
          placeholder="Add a new todo"
        />
        <button onClick={addTodo}>Add</button>
      </div>
      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id)}
            />
            <span className={todo.completed ? 'line-through' : ''}>
              {todo.text}
            </span>
          </li>
        ))}
      </ul>
    </div>
  );
}

// API integration example
const createUser = async (userData) => {
  const user = {
    id: uuidv4(),
    ...userData,
    createdAt: new Date().toISOString()
  };

  const response = await fetch('/api/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(user)
  });

  return response.json();
};
```

**Use Cases**: Unique identifiers, database keys, session IDs, temporary IDs

## Comparison Table

| Library | Bundle Size | Tree Shakeable | TypeScript | Use Case |
|---------|-------------|----------------|------------|----------|
| Lodash | Large (full) | Yes (individual) | Good | Data manipulation |
| clsx | Tiny | N/A | Excellent | Conditional classes |
| date-fns | Small (tree-shakeable) | Yes | Excellent | Date operations |
| UUID | Tiny | Yes | Excellent | Unique identifiers |

## When to Use Each

- **Lodash**: When you need comprehensive data manipulation utilities
- **clsx**: When you need conditional className construction
- **date-fns**: When you need date manipulation and formatting
- **UUID**: When you need unique identifiers

## Best Practices

1. **Tree Shaking**: Import only the functions you need from large libraries
2. **Performance**: Consider bundle size impact on performance
3. **TypeScript**: Use TypeScript for better type safety
4. **Immutability**: Use immutable functions when possible
5. **Testing**: Mock utility functions in tests when appropriate
6. **Documentation**: Document custom utility functions
7. **Consistency**: Use consistent utility patterns across your codebase

## Advanced Patterns

### Custom Hook with Utilities
```jsx
import { useCallback } from 'react';
import { debounce } from 'lodash';
import { v4 as uuidv4 } from 'uuid';

function useDebouncedCallback(callback, delay) {
  return useCallback(
    debounce(callback, delay),
    [callback, delay]
  );
}

function useUniqueId() {
  return useCallback(() => uuidv4(), []);
}
```

### Utility Composition
```jsx
import { compose, pipe } from 'lodash/fp';
import { format, addDays } from 'date-fns';

// Using compose (right to left)
const formatFutureDate = compose(
  (date) => format(date, 'yyyy-MM-dd'),
  (days) => addDays(new Date(), days)
);

// Using pipe (left to right)
const formatFutureDatePipe = pipe(
  (days) => addDays(new Date(), days),
  (date) => format(date, 'yyyy-MM-dd')
);
```
