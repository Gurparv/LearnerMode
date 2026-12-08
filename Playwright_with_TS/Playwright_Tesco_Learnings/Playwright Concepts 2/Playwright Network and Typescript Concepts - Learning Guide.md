Typescript import syntaxes.
1. Value import
2. type-only import

Value import
It brings in a real object or piece of code that exists when the program runs. You can use `API_Routes` in the Javascript produced by Typescript.
```Typescript title="example.ts"
import { API_ROUTES } from '../../../support/apiRoutes';
```

This is inline type reference
```Typescript title="example.ts"
let unfilteredResponse: import('@playwright/test').Response;
```

Here , `import('@playwright/test')` is a Typescript-only construct. It asks Typescript for the `Response` type so it can check the variable, but it produces zero runtime code: it is completely erased when compiled to javascript.

It is equivalent to writing this at the top of of the file
```Typescript title="example.ts"
import type { Resource } from '@playwright/test';
let unfilteredResponse: Response;
```
 The inline is shorthand .