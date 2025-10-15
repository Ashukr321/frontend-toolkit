# Form Handling 📝

Libraries for building and validating forms in React applications.

## React Hook Form

**Description**: Performant, flexible and extensible forms with easy validation for React applications.

**Key Features**:
- Uncontrolled components by default
- Minimal re-renders
- Built-in validation
- TypeScript support
- Easy integration with UI libraries
- Small bundle size

**Installation**:
```bash
npm install react-hook-form
```

**Basic Usage**:
```jsx
import { useForm } from 'react-hook-form';

function App() {
  const { register, handleSubmit, formState: { errors } } = useForm();

  const onSubmit = (data) => {
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <label>Name:</label>
        <input
          {...register('name', { required: 'Name is required' })}
        />
        {errors.name && <span>{errors.name.message}</span>}
      </div>
      
      <div>
        <label>Email:</label>
        <input
          {...register('email', {
            required: 'Email is required',
            pattern: {
              value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
              message: 'Invalid email address'
            }
          })}
        />
        {errors.email && <span>{errors.email.message}</span>}
      </div>
      
      <button type="submit">Submit</button>
    </form>
  );
}
```

**Use Cases**: Performance-critical forms, large forms, integration with UI libraries

## Formik

**Description**: Build forms without tears with a popular React form library that handles form state and validation.

**Key Features**:
- Form state management
- Validation and error messages
- Field arrays support
- Integration with validation libraries
- Large ecosystem
- Well-documented

**Installation**:
```bash
npm install formik
```

**Basic Usage**:
```jsx
import { Formik, Form, Field, ErrorMessage } from 'formik';

function App() {
  const initialValues = {
    name: '',
    email: ''
  };

  const validate = (values) => {
    const errors = {};
    if (!values.name) {
      errors.name = 'Required';
    }
    if (!values.email) {
      errors.email = 'Required';
    } else if (!/^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i.test(values.email)) {
      errors.email = 'Invalid email address';
    }
    return errors;
  };

  const onSubmit = (values, { setSubmitting }) => {
    setTimeout(() => {
      alert(JSON.stringify(values, null, 2));
      setSubmitting(false);
    }, 400);
  };

  return (
    <Formik
      initialValues={initialValues}
      validate={validate}
      onSubmit={onSubmit}
    >
      {({ isSubmitting }) => (
        <Form>
          <div>
            <label>Name:</label>
            <Field type="text" name="name" />
            <ErrorMessage name="name" component="div" />
          </div>
          
          <div>
            <label>Email:</label>
            <Field type="email" name="email" />
            <ErrorMessage name="email" component="div" />
          </div>
          
          <button type="submit" disabled={isSubmitting}>
            Submit
          </button>
        </Form>
      )}
    </Formik>
  );
}
```

**Use Cases**: Complex forms, forms with arrays, applications requiring extensive validation

## Yup

**Description**: JavaScript object schema validation library often used with form libraries for validation.

**Key Features**:
- Schema-based validation
- Async validation support
- Custom validation rules
- TypeScript support
- Lightweight
- Extensive validation methods

**Installation**:
```bash
npm install yup
```

**Basic Usage**:
```jsx
import * as yup from 'yup';

const schema = yup.object({
  name: yup.string().required('Name is required'),
  email: yup.string().email('Invalid email').required('Email is required'),
  age: yup.number().positive('Age must be positive').integer('Age must be an integer')
});

// With React Hook Form
import { useForm } from 'react-hook-form';
import { yupResolver } from '@hookform/resolvers/yup';

function App() {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: yupResolver(schema)
  });

  const onSubmit = (data) => {
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('name')} placeholder="Name" />
      {errors.name && <span>{errors.name.message}</span>}
      
      <input {...register('email')} placeholder="Email" />
      {errors.email && <span>{errors.email.message}</span>}
      
      <input {...register('age')} type="number" placeholder="Age" />
      {errors.age && <span>{errors.age.message}</span>}
      
      <button type="submit">Submit</button>
    </form>
  );
}
```

**Use Cases**: Schema validation, form validation, API validation

## Zod

**Description**: TypeScript-first schema validation library with static type inference.

**Key Features**:
- TypeScript-first
- Static type inference
- Runtime validation
- Composable schemas
- Small bundle size
- Excellent TypeScript support

**Installation**:
```bash
npm install zod
```

**Basic Usage**:
```jsx
import { z } from 'zod';

const schema = z.object({
  name: z.string().min(1, 'Name is required'),
  email: z.string().email('Invalid email'),
  age: z.number().min(0, 'Age must be positive')
});

// With React Hook Form
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';

function App() {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(schema)
  });

  const onSubmit = (data) => {
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('name')} placeholder="Name" />
      {errors.name && <span>{errors.name.message}</span>}
      
      <input {...register('email')} placeholder="Email" />
      {errors.email && <span>{errors.email.message}</span>}
      
      <input {...register('age')} type="number" placeholder="Age" />
      {errors.age && <span>{errors.age.message}</span>}
      
      <button type="submit">Submit</button>
    </form>
  );
}
```

**Use Cases**: TypeScript projects, API validation, form validation with type safety

## Comparison Table

| Library | Bundle Size | TypeScript | Performance | Learning Curve |
|---------|-------------|------------|-------------|----------------|
| React Hook Form | Small | Excellent | High | Low |
| Formik | Medium | Good | Medium | Low |
| Yup | Small | Good | High | Low |
| Zod | Small | Excellent | High | Medium |

## When to Use Each

- **React Hook Form**: When you need high performance and minimal re-renders
- **Formik**: When you need comprehensive form state management and validation
- **Yup**: When you need flexible schema validation with JavaScript/TypeScript
- **Zod**: When you're using TypeScript and want type-safe validation

## Best Practices

1. Choose validation library based on your TypeScript usage
2. Implement proper error handling and user feedback
3. Use uncontrolled components for better performance
4. Validate on both client and server side
5. Provide clear and helpful error messages
6. Test forms thoroughly across different scenarios
7. Consider accessibility requirements for form inputs
