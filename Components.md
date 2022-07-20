## Basic Usage

- Pure React Functional Components written in TypeScript.

- All Components should have an `interface` to help other developers understand how to use your component

- All Components **MUST** have tests

- Apply the Atomic Design Methodology to Components

## Example

```
Components/atoms/Heading
├── index.tsx
└── styles.module.scss
```

```
import React from 'react';
import { NextPage } from 'next';
import styles from './styles.module.scss';

export interface HeadingProps {

}

const Heading: NextPage<HeadingProps> = ({
  ...otherProps
}) => {
  return (
    <h1 className={styles.headingStyle}>
      {otherProps.children}
    </h1>
  );
};

export default Heading;

```