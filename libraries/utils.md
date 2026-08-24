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

## Moment.js (moment)

**Description**: JavaScript date library for parsing, validating, manipulating, and formatting dates with an object-oriented chainable API.

**Key Features**:
- Object-oriented date manipulation
- Human-readable date parsing & formatting
- Relative time formatting ("3 days ago", "in 2 hours")
- Multi-language locale support
- Duration and unit calculation
- Timezone support (via `moment-timezone`)

**Installation**:
```bash
npm install moment
```

**Basic Usage**:
```jsx
import moment from 'moment';

// Formatting dates
const now = moment();
console.log(now.format('YYYY-MM-DD HH:mm:ss'));

// Relative time
console.log(moment('2026-01-01').fromNow());

// Date manipulation (mutable chaining)
const nextWeek = moment().add(7, 'days').subtract(1, 'month');

// Date comparison
const isBefore = moment('2025-12-25').isBefore('2026-01-01'); // true

// React component example
import { useState, useEffect } from 'react';

function RelativeTimestamp({ timestamp }) {
  const [timeAgo, setTimeAgo] = useState(moment(timestamp).fromNow());

  useEffect(() => {
    const interval = setInterval(() => {
      setTimeAgo(moment(timestamp).fromNow());
    }, 60000);
    return () => clearInterval(interval);
  }, [timestamp]);

  return <span title={moment(timestamp).format('LLLL')}>{timeAgo}</span>;
}
```

**Use Cases**: Legacy codebases, object-oriented date chaining, rich relative time display.

## query-string

**Description**: Powerful utility for parsing and stringifying URL query strings with advanced options like array formats and type casting.

**Key Features**:
- Parse query strings into JavaScript objects
- Stringify objects into URL query parameters
- Array formatting options (`bracket`, `comma`, `index`, `separator`, `none`)
- Boolean and number type casting
- URL parsing (extracts path and query params separately)
- Custom encoder / decoder support

**Installation**:
```bash
npm install query-string
```

**Basic Usage**:
```jsx
import queryString from 'query-string';

// Basic parsing
const parsed = queryString.parse('?name=John&age=30&active=true', { parseBooleans: true, parseNumbers: true });
// Output: { name: 'John', age: 30, active: true }

// Basic stringifying
const stringified = queryString.stringify({ category: 'tech', tags: ['react', 'js'] }, { arrayFormat: 'bracket' });
// Output: 'category=tech&tags[]=react&tags[]=js'

// Full URL handling
const parsedUrl = queryString.parseUrl('https://example.com/search?q=frontend&page=2');

const newUrl = queryString.stringifyUrl({
  url: 'https://example.com/search',
  query: { q: 'react', page: 1, filter: 'recent' }
});

// React Router integration example
import { useLocation, useNavigate } from 'react-router-dom';

function SearchFilters() {
  const location = useLocation();
  const navigate = useNavigate();
  
  const queryParams = queryString.parse(location.search);

  const updateSearch = (newTerm) => {
    const updatedQuery = queryString.stringify({
      ...queryParams,
      q: newTerm,
      page: 1
    });
    navigate(`/search?${updatedQuery}`);
  };

  return (
    <div>
      <input
        type="text"
        defaultValue={queryParams.q || ''}
        onBlur={(e) => updateSearch(e.target.value)}
        placeholder="Search..."
      />
    </div>
  );
}
```

**Use Cases**: Handling URL search parameters, deep-linking, pagination filtering, API request formatting.

## file-saver

**Description**: The HTML5 `saveAs()` solution for saving files on the client side, ideal for downloading Blobs, generated files, and images.

**Key Features**:
- Cross-browser client-side file saving
- Saves Blobs, Files, and Canvas drawings
- Automatic filename handling and MIME types
- Handles fallback for older browsers

**Installation**:
```bash
npm install file-saver
npm install --save-dev @types/file-saver
```

**Basic Usage**:
```jsx
import { saveAs } from 'file-saver';

// Save plain text file
const blob = new Blob(["Hello, world!"], { type: "text/plain;charset=utf-8" });
saveAs(blob, "hello.txt");

// Save Canvas image
const canvas = document.getElementById("my-canvas");
canvas.toBlob((blob) => {
  saveAs(blob, "image.png");
});
```

**Use Cases**: Exporting user-generated files, downloading generated reports/images, client-side Blob saving.

## js-file-download

**Description**: Lightweight JavaScript function for triggering file downloads programmatically from strings, buffers, or Blobs.

**Key Features**:
- Minimalist zero-dependency helper
- Triggers standard browser download dialog
- Accepts raw string data, ArrayBuffers, or Blobs

**Installation**:
```bash
npm install js-file-download
```

**Basic Usage**:
```jsx
import fileDownload from 'js-file-download';
import axios from 'axios';

// Download file from API response
const downloadReport = async () => {
  const response = await axios.get('/api/reports/pdf', { responseType: 'blob' });
  fileDownload(response.data, 'report.pdf');
};
```

**Use Cases**: Direct file download triggers from API binary responses, quick client-side file downloads.

## ExcelJS

**Description**: Comprehensive spreadsheet library for reading, manipulating, and writing XLSX spreadsheets with custom formatting, styling, and formulas.

**Key Features**:
- Read & Write Excel files (XLSX, CSV)
- Rich cell styling (fonts, fills, borders, alignment)
- Formulas & conditional formatting
- Support for images & charts inside sheets
- Streaming API for handling massive datasets with low memory

**Installation**:
```bash
npm install exceljs
```

**Basic Usage**:
```jsx
import ExcelJS from 'exceljs';
import { saveAs } from 'file-saver';

const exportToExcel = async (userData) => {
  const workbook = new ExcelJS.Workbook();
  const worksheet = workbook.addWorksheet('Users');

  worksheet.columns = [
    { header: 'ID', key: 'id', width: 10 },
    { header: 'Name', key: 'name', width: 25 },
    { header: 'Email', key: 'email', width: 30 },
  ];

  userData.forEach(user => worksheet.addRow(user));

  // Style header row
  worksheet.getRow(1).font = { bold: true, color: { argb: 'FFFFFF' } };
  worksheet.getRow(1).fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: '4F46E5' } };

  const buffer = await workbook.xlsx.writeBuffer();
  saveAs(new Blob([buffer]), 'UsersList.xlsx');
};
```

**Use Cases**: Complex Excel export/import with cell styling, multi-sheet workbook generation, enterprise reporting.

## Comparison Table

| Library | Bundle Size | Tree Shakeable | TypeScript | Use Case |
|---------|-------------|----------------|------------|----------|
| Lodash | Large (full) | Yes (individual) | Good | Data manipulation |
| clsx | Tiny | N/A | Excellent | Conditional classes |
| tailwind-merge | Small | Yes | Excellent | Tailwind class merging |
| date-fns | Small (tree-shakeable) | Yes | Excellent | Date operations (immutable, modern) |
| Moment.js | Large (~70kB) | No | Good | Date operations (mutable, OOP, legacy) |
| query-string | Small | Yes | Excellent | URL query string parsing & stringifying |
| UUID | Tiny | Yes | Excellent | Unique identifiers |
| file-saver | Tiny | Yes | Good | Saving client-side Blobs/Files |
| js-file-download | Tiny | N/A | Good | Binary/API file download trigger |
| ExcelJS | Medium | Yes | Excellent | XLSX export with styles & formulas |

## When to Use Each

- **Lodash**: When you need comprehensive data manipulation utilities
- **clsx**: When you need conditional className construction
- **tailwind-merge**: When you need to resolve Tailwind CSS class conflicts
- **date-fns**: When you need light, modular, immutable date operations
- **Moment.js**: When working with legacy projects or preferring an object-oriented chainable date API
- **query-string**: When parsing or formatting URL query parameters and complex search state
- **UUID**: When you need unique identifiers
- **file-saver**: When saving generated Blobs, canvas images, or files in browser
- **js-file-download**: When triggering immediate download of binary API responses
- **ExcelJS**: When creating styled multi-sheet Excel reports with custom cell formats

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
