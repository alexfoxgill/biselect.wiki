To install:

`npm install --save biselect`

To import:

```typescript
import {Biselect} from "biselect" 
```

To create selectors:

```typescript
const fromRootToFoo = Biselect.from<Root>().prop('foo')
```