# Transformers

Biselect offers seven different ways to transform data, which you can compose together to build more complex transformations:

### 1. Get

A `Get` has the same shape as Redux's `mapStateToProps`. It takes an input argument, an optional `params` argument, and derives a result.

```typescript
interface Foo { id: string, bar: number }

const getBar = Get.create<Foo, number>(foo => foo.bar)
getBar({ id: "1", bar: 5 }) // 5

const getBarWithParams = Get.create<Foo, number, { add: number }>((foo, params) => foo.bar + params.add)
getBarWithParams({ id: "1", bar: 5 }, { add: 1 }) // 6
```

This may not seem useful at first, but a `Get` is a fundamental building block of other transformers.

### 2. Set

Slightly more interesting than a `Get`, a `Set` is a function that updates some property of its input. `Set` is the other fundamental building block.

```typescript
const setBar = Set.create<Foo, number>((foo, _, bar) => ({ ...foo, bar }))
setBar({ id: "1", bar: 5 }, 6) // { id: "1", bar: 6 }
```

### 3. Modify

`Modify` combines a `Get` and a `Set` to perform updates on an object using a given function.

```typescript
const modifyBar = Modify.fromGetSet(getBar, setBar)
modifyBar({ id: "1", bar: 5 }, x => x * 2) // { id: "1", bar: 10 }
```

### 4. Selector

`Selector` comprises a `Get` and a `Set`, and automatically creates a `Modify` from the two.

```typescript
const barSelector = Selector.create(getBar, setBar)
barSelector.get({ id: "1", bar: 5 }) // 5
barSelector.set({ id: "1", bar: 5 }, 6) // { id: "1", bar: 6 }
barSelector.modify({ id: "1", bar: 5 }, x => x * 2) // { id: "1", bar: 10 }
```

### 5. MaybeSelector

A `MaybeSelector` is like a `Selector`, but is useful if it's not certain that the result of the `Get` will be there. In this example, the `firstElementSelector` operates on the first element of a list, if it is present.

```typescript
const firstElementSelector = MaybeSelector.fromGetSet<number[], number>(
  list => list[0],
  (list, _, x) => [x, ...list.slice(1)])

firstElementSelector.get([1, 2]) // 1
firstElementSelector.get([]) // null

firstElementSelector.set([1, 2], 3) // [3, 2]
firstElementSelector.set([], 3) // [3]

firstElementSelector.modify([1, 2], x => x + 2) // [3, 2]
firstElementSelector.modify([], x => x + 2) // []
```

### 6. Converter

### 7. MaybeConverter