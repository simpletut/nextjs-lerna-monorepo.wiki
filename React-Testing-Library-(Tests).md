We are using React Testing Library

Link: <a href="https://testing-library.com/">https://testing-library.com</a>

- Test files should use be called `spec.tsx`

## Page Components

Please use nested folders inside the `pages` directory of your Next JS app.

This will enable you to create individual `spec.tsx` files for your page components.

**Please note:** Your homepage should remain in the root of the `pages` directory.

For example

```
├── 404
|  ├── index.tsx
|  └── spec.tsx
├── _app
|  └── index.tsx
├── _document
|  └── index.tsx
├── _error
|  ├── index.tsx
|  └── spec.tsx
├── index.tsx
└── spec.tsx
```

## Running tests

**Please note** You must run tests in the project root directory.

`npm test`

## Watch Single Test File

`npm run test:watch <<Relative Path>>`

