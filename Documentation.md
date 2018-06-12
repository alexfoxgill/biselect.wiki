# Transformers

Biselect offers seven different ways to transform data, which you can compose together to build more complex transformations:

### 1. Get
```typescript
interface Foo { id: string, bar: number }
const getBar = Get.create<Foo, number>(foo => foo.bar)
getBar({ id: "1", bar: 5 }) // 5
```

This may not seem useful at first, but a `Get` is a fundamental building block of other transformers.

### 2. Set
```typescript
const setBar = Set.create<Foo, number>((foo, _, bar) => ({ ...foo, bar }))
setBar({ id: "1", bar: 5 }, 6) // { id: "1", bar: 6 }
```

Slightly more interesting than a `Get`, a `Set` is a function that updates some property of its input. `Set` is the other fundamental building block.

### 3. Modify
```typescript
const modifyBar = Modify.fromGetSet(getBar, setBar)
modifyBar({ id: "1", bar: 5 }, x => x * 2) // { id: "1", bar: 10 }
```

`Modify` combines a `Get` and a `Set` to perform updates on an object using a given function.

### 4. Selector
```typescript
const barSelector = Selector.create(getBar, setBar)
barSelector.get({ id: "1", bar: 5 }) // 5
barSelector.set({ id: "1", bar: 5 }, 6) // { id: "1", bar: 6 }
barSelector.modify({ id: "1", bar: 5 }, x => x * 2) // { id: "1", bar: 10 }
```

`Selector` comprises a `Get` and a `Set`

### 5. MaybeSelector

### 6. Converter

### 7. MaybeConverter