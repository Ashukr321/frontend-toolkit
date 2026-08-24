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

## Input OTP

**Description**: One-time password input component for React with customizable styling and validation.

**Key Features**:
- OTP input fields
- Auto-focus navigation
- Paste support
- Customizable length
- TypeScript support
- Accessible
- Mobile-friendly
- Validation support

**Installation**:
```bash
npm install input-otp
```

**Basic Usage**:
```jsx
import { InputOTP, InputOTPGroup, InputOTPSlot } from 'input-otp';

function OTPInput() {
  const [value, setValue] = useState('');

  return (
    <div className="space-y-4">
      <InputOTP
        maxLength={6}
        value={value}
        onChange={setValue}
      >
        <InputOTPGroup>
          <InputOTPSlot index={0} />
          <InputOTPSlot index={1} />
          <InputOTPSlot index={2} />
          <InputOTPSlot index={3} />
          <InputOTPSlot index={4} />
          <InputOTPSlot index={5} />
        </InputOTPGroup>
      </InputOTP>
      
      <p className="text-sm text-gray-500">
        Enter the 6-digit code sent to your phone
      </p>
    </div>
  );
}

// With validation
function OTPForm() {
  const [value, setValue] = useState('');
  const [isValid, setIsValid] = useState(false);

  const handleComplete = (otp) => {
    // Validate OTP
    const valid = otp.length === 6 && /^\d+$/.test(otp);
    setIsValid(valid);
    
    if (valid) {
      // Submit OTP
      console.log('OTP submitted:', otp);
    }
  };

  return (
    <div className="space-y-4">
      <InputOTP
        maxLength={6}
        value={value}
        onChange={setValue}
        onComplete={handleComplete}
      >
        <InputOTPGroup>
          {Array.from({ length: 6 }, (_, i) => (
            <InputOTPSlot 
              key={i} 
              index={i}
              className={isValid ? 'border-green-500' : 'border-gray-300'}
            />
          ))}
        </InputOTPGroup>
      </InputOTP>
      
      {isValid && (
        <p className="text-sm text-green-600">
          ✓ Valid OTP entered
        </p>
      )}
    </div>
  );
}

// With custom styling
function CustomOTP() {
  return (
    <InputOTP maxLength={4}>
      <InputOTPGroup className="gap-2">
        <InputOTPSlot 
          index={0} 
          className="w-12 h-12 text-center border-2 border-gray-300 rounded-lg focus:border-blue-500"
        />
        <InputOTPSlot 
          index={1} 
          className="w-12 h-12 text-center border-2 border-gray-300 rounded-lg focus:border-blue-500"
        />
        <InputOTPSlot 
          index={2} 
          className="w-12 h-12 text-center border-2 border-gray-300 rounded-lg focus:border-blue-500"
        />
        <InputOTPSlot 
          index={3} 
          className="w-12 h-12 text-center border-2 border-gray-300 rounded-lg focus:border-blue-500"
        />
      </InputOTPGroup>
    </InputOTP>
  );
}
```

**Use Cases**: Two-factor authentication, phone verification, email verification, security codes

## React Day Picker

**Description**: Flexible date picker component for React with customizable styling and date selection.

**Key Features**:
- Date selection
- Date range selection
- Customizable styling
- TypeScript support
- Internationalization
- Keyboard navigation
- Accessible
- Multiple selection modes

**Installation**:
```bash
npm install react-day-picker
```

**Basic Usage**:
```jsx
import { DayPicker } from 'react-day-picker';
import 'react-day-picker/dist/style.css';

function DatePicker() {
  const [selected, setSelected] = useState();

  return (
    <DayPicker
      mode="single"
      selected={selected}
      onSelect={setSelected}
      className="rounded-lg border p-4"
    />
  );
}

// Date range picker
function DateRangePicker() {
  const [range, setRange] = useState();

  return (
    <DayPicker
      mode="range"
      selected={range}
      onSelect={setRange}
      numberOfMonths={2}
      className="rounded-lg border p-4"
    />
  );
}

// With custom styling
function CustomDatePicker() {
  const [selected, setSelected] = useState();

  return (
    <DayPicker
      mode="single"
      selected={selected}
      onSelect={setSelected}
      className="rdp"
      classNames={{
        months: 'flex flex-col sm:flex-row space-y-4 sm:space-x-4 sm:space-y-0',
        month: 'space-y-4',
        caption: 'flex justify-center pt-1 relative items-center',
        caption_label: 'text-sm font-medium',
        nav: 'space-x-1 flex items-center',
        nav_button: 'h-7 w-7 bg-transparent p-0 opacity-50 hover:opacity-100',
        nav_button_previous: 'absolute left-1',
        nav_button_next: 'absolute right-1',
        table: 'w-full border-collapse space-y-1',
        head_row: 'flex',
        head_cell: 'text-gray-500 rounded-md w-9 font-normal text-[0.8rem]',
        row: 'flex w-full mt-2',
        cell: 'text-center text-sm p-0 relative [&:has([aria-selected])]:bg-blue-500 first:[&:has([aria-selected])]:rounded-l-md last:[&:has([aria-selected])]:rounded-r-md focus-within:relative focus-within:z-20',
        day: 'h-9 w-9 p-0 font-normal aria-selected:opacity-100',
        day_selected: 'bg-blue-500 text-white hover:bg-blue-600 focus:bg-blue-500',
        day_today: 'bg-gray-100 text-gray-900',
        day_outside: 'text-gray-400 opacity-50',
        day_disabled: 'text-gray-400 opacity-50',
        day_range_middle: 'aria-selected:bg-blue-500 aria-selected:text-white',
        day_hidden: 'invisible',
      }}
    />
  );
}

// With form integration
function FormDatePicker() {
  const { register, setValue, watch } = useForm();
  const [selected, setSelected] = useState();

  const handleSelect = (date) => {
    setSelected(date);
    setValue('date', date);
  };

  return (
    <div className="space-y-2">
      <label className="text-sm font-medium">Select Date</label>
      <DayPicker
        mode="single"
        selected={selected}
        onSelect={handleSelect}
        className="rounded-lg border p-4"
      />
      <input
        type="hidden"
        {...register('date')}
      />
    </div>
  );
}
```

**Use Cases**: Date selection, booking systems, calendar widgets, date range selection

## react-phone-number-input

**Description**: International phone number input component for React with country selector dropdown, flag icons, and E.164 phone formatting.

**Key Features**:
- Country selection dropdown with flag icons
- Automatic E.164 phone number formatting
- Phone number validation (`isValidPhoneNumber`)
- Seamless integration with React Hook Form
- Highly customizable input styling and country flags
- Accessible keyboard navigation

**Installation**:
```bash
npm install react-phone-number-input
```

**Basic Usage**:
```jsx
import 'react-phone-number-input/style.css';
import PhoneInput, { isValidPhoneNumber } from 'react-phone-number-input';
import { useState } from 'react';

function PhoneForm() {
  const [value, setValue] = useState();

  return (
    <div>
      <PhoneInput
        placeholder="Enter phone number"
        defaultCountry="US"
        value={value}
        onChange={setValue}
      />
      {value && !isValidPhoneNumber(value) && (
        <span className="text-red-500 text-sm">Invalid phone number</span>
      )}
    </div>
  );
}

// With React Hook Form
import { useForm, Controller } from 'react-hook-form';

function HookFormPhone() {
  const { control, handleSubmit } = useForm();

  const onSubmit = (data) => console.log(data);

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Controller
        name="phone"
        control={control}
        rules={{ validate: isValidPhoneNumber }}
        render={({ field: { onChange, value } }) => (
          <PhoneInput
            defaultCountry="US"
            value={value}
            onChange={onChange}
          />
        )}
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

**Use Cases**: International phone inputs, SMS verification forms, checkout contact details.

## React Dropzone (react-dropzone)

**Description**: Flexible, unstyled HTML5 drag-and-drop file upload zone component and React hook (`useDropzone`).

**Key Features**:
- Unstyled React hook (`useDropzone`) for complete design control
- Drag and drop file handling
- File type (MIME) and file size validation
- Multiple file selection and image previews
- Seamless integration with React Hook Form

**Installation**:
```bash
npm install react-dropzone
```

**Basic Usage**:
```jsx
import { useDropzone } from 'react-dropzone';
import { useCallback, useState } from 'react';

function DropzoneExample() {
  const [files, setFiles] = useState([]);

  const onDrop = useCallback((acceptedFiles) => {
    setFiles(acceptedFiles.map(file => Object.assign(file, {
      preview: URL.createObjectURL(file)
    })));
  }, []);

  const { getRootProps, getInputProps, isDragActive } = useDropzone({
    onDrop,
    accept: { 'image/*': [] },
    maxSize: 5242880 // 5MB
  });

  return (
    <div
      {...getRootProps()}
      className={`p-8 border-2 border-dashed rounded-lg text-center cursor-pointer ${
        isDragActive ? 'border-blue-500 bg-blue-50' : 'border-gray-300'
      }`}
    >
      <input {...getInputProps()} />
      {isDragActive ? (
        <p>Drop the files here...</p>
      ) : (
        <p>Drag & drop files here, or click to select files</p>
      )}
    </div>
  );
}
```

**Use Cases**: Custom drag-and-drop upload fields, avatar uploaders, attachment form inputs.

## Uppy (@uppy/react)

**Description**: Modular, enterprise-grade JavaScript file uploader with ready-to-use React UI components (Dashboard, Drag & Drop), progress bars, and resumable uploads.

**Key Features**:
- Complete ready-to-use Dashboard modal or inline widget
- Drag and drop, camera capture, and remote URL file imports
- Resumable uploads via Tus protocol
- Direct uploads to AWS S3, Google Cloud Storage, or custom servers
- Image preview, thumbnail generation, and metadata editing

**Installation**:
```bash
npm install @uppy/core @uppy/react @uppy/dashboard @uppy/xhr-upload
npm install @uppy/core/dist/style.css @uppy/dashboard/dist/style.css
```

**Basic Usage**:
```jsx
import React, { useState } from 'react';
import Uppy from '@uppy/core';
import XHRUpload from '@uppy/xhr-upload';
import { Dashboard } from '@uppy/react';

import '@uppy/core/dist/style.min.css';
import '@uppy/dashboard/dist/style.min.css';

function UppyUploader() {
  const [uppy] = useState(() =>
    new Uppy({ autoProceed: false }).use(XHRUpload, {
      endpoint: '/api/upload',
      fieldName: 'file',
    })
  );

  return (
    <Dashboard
      uppy={uppy}
      plugins={[]}
      showProgressDetails={true}
      width="100%"
      height={400}
    />
  );
}
```

**Use Cases**: Complex file uploads, cloud storage uploads (S3), resumable large file transfers, multi-source file pickers.

## Comparison Table

| Library | Bundle Size | TypeScript | Performance | Learning Curve | Use Case |
|---------|-------------|------------|-------------|----------------|----------|
| React Hook Form | Small | Excellent | High | Low | Form state management |
| Formik | Medium | Good | Medium | Low | Form state management |
| Yup | Small | Good | High | Low | Schema validation |
| Zod | Small | Excellent | High | Medium | TypeScript type-safe validation |
| Input OTP | Small | Excellent | High | Low | OTP verification inputs |
| React Day Picker | Medium | Excellent | High | Low | Date picker component |
| React Phone Input | Medium | Excellent | High | Low | Phone number inputs with country flags |
| React Dropzone | Small | Excellent | High | Low | Custom drag-and-drop file upload zones |
| Uppy | Medium | Excellent | High | Medium | Enterprise file upload Dashboard & S3 integration |

## When to Use Each

- **React Hook Form**: When you need high performance and minimal re-renders
- **Formik**: When you need comprehensive form state management and validation
- **Yup**: When you need flexible schema validation with JavaScript/TypeScript
- **Zod**: When you're using TypeScript and want type-safe validation
- **React Phone Input**: When you need international phone inputs with country flag selection
- **React Dropzone**: When building customized drag-and-drop file upload fields inside forms
- **Uppy**: When requiring a full-featured file upload UI widget with cloud storage (S3) or resumable uploads

## Best Practices

1. Choose validation library based on your TypeScript usage
2. Implement proper error handling and user feedback
3. Use uncontrolled components for better performance
4. Validate on both client and server side
5. Provide clear and helpful error messages
6. Test forms thoroughly across different scenarios
7. Consider accessibility requirements for form inputs
