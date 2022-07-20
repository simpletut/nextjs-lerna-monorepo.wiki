## Basic usage

- Global SCSS
path `styles/global.scss`

Use global.scss to set global/common styles that are not specific to a single component. We will import this stylesheet into our custom App Component.

- SCSS Partials
`styles/_variables.scss`

Use `_variables` to set design tokens & mixins for common styles that can be imported and used in multiple stylesheets.

**Please note:** You will need to import these partials into all stylesheets

```
@import 'styles/_variables';
```

- SCSS Modules

You can create stylesheets for your components using modules by appending `.module.scss` to the filename and then importing it into the component

For example

```
Components/atoms/Heading
├── index.tsx
└── styles.module.scss
```

```
import React from 'react';
import styles from './styles.module.scss';

export interface HeadingProps {

}

const Heading: React.FC<HeadingProps> = ({
  ...otherProps
}) => {
  return (
    ... component
```

## ClassNames

Assign classNames to elements using `styles`

```
.wrap {
  display: block;

  .headingStyle {
    display: block;
    width: 100%;
    color: red;
  }
}
```

```
return (
  <div className={styles.wrap}>
    <h1 className={styles.headingStyle}>
      Some text...
    </h1>
  </div>
);
```

## Overview

![nextJSV5-Sass](https://user-images.githubusercontent.com/20645523/180019841-89ced222-6306-4cad-a4a5-17d2ff9170b7.png)

