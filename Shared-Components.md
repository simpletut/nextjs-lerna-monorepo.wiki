You can share components between apps using the `shared` package

- Pure React Functional Components written in TypeScript.

- All Components should have an `interface` to help other developers understand how to use your component

- All Components **MUST** have tests

- Apply the Atomic Design Methodology to Shared Components

**IMPORTANT!** Don't forget to import/export your shared components from the following file:

`packages/shared/src/index.tsx`

## Using Shared Components

Using a shared component is easy.

Simply import your components for the `shared` package

`import { Grid, Column } from 'shared';`

And then you will be able to use the component in your code

```
<Grid>
  <Column width={12}>
    
  </Column>
</Grid>
```