Transformers are the engine of Biselect, allowing you to easily describe operations on large and complex data structures, such as a Redux store. Crucially, they are composable, which means you can build complex transformers from smaller, simpler ones.

### 1. Get

A `Get` has the same shape as Redux's `mapStateToProps`. It takes an input argument, an optional `params` argument, and derives a result.

This `Get` returns the `bar` property from a `Foo`:

```typescript
interface Foo { id: string, bar: number }

const getBar = Get.create<Foo, number>(foo => foo.bar)
getBar({ id: "1", bar: 5 }) // 5
```

This may not seem useful at first, but a `Get` is a fundamental building block of other transformers.

### 2. Set

Slightly more interesting than a `Get`, a `Set` is a function that updates some property of its input. `Set` is the other fundamental building block.

This `Set` sets the `bar` property on a `Foo`:

```typescript
const foo: Foo = { id: "a", bar: 1 }

const setBar = Set.create<Foo, number>((foo, _, bar) => ({ ...foo, bar }))
setBar(foo, 6) // { id: "a", bar: 6 }
```

The second parameter `_` here is the `Params` argument which in this case is ignored.

### 3. Modify

`Modify` combines a `Get` and a `Set` to perform updates on an object using a given function. This is key to performing immutable operations on deeply nested types. 

This `Modify` updates the `bar` property of a `Foo`:

```typescript
const foo: Foo = { id: "1", bar: 5 }

const modifyBar: Modify<Foo, number> = Modify.fromGetSet(getBar, setBar)

modifyBar(foo, x => x * 2) // { id: "1", bar: 10 }
```

### 4. Selector

`Selector` comprises a `Get` and a `Set`, and automatically creates a `Modify` from the two.

This `Selector` operates on the `bar` property of a `Foo`:

```typescript
const barSelector = Selector.create(getBar, setBar)
barSelector.get({ id: "1", bar: 5 }) // 5
barSelector.set({ id: "1", bar: 5 }, 6) // { id: "1", bar: 6 }
barSelector.modify({ id: "1", bar: 5 }, x => x * 2) // { id: "1", bar: 10 }
```

### 5. MaybeSelector

A `MaybeSelector` is like a `Selector`, but is useful if it's not certain that the result of the `Get` will be there.

In this example, the `firstElementSelector` operates on the first element of a list, if it is present.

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

A `Converter` is a two-way transformation between different data structures, with no information loss between the two.

In this example, the `Converter` converts between a string with comma-separated-values, and a list of strings:

```typescript
const converter = Converter.fromGets<string, string[]>(str => str.split(','), list => list.join(','))

converter.get("one,two,three") // ["one", "two", "three"]
converter.reverseGet(["one", "two", "three"]) // "one,two,three"
```

A `Converter` must always roundtrip. In other words,

`converter.reverseGet(converter.get(x)) === x`

### 7. MaybeConverter

A `MaybeConverter` is like a `Converter`, but unreliable in the primary direction - it may return `null`, but the reverse function should always work. 

In this example, the `MaybeConverter` converts between a `number` and a `string`:

```typescript
// change parseFloat into a format that returns null if it fails
const parseNum = (str: string) => {
  const num = parseFloat(str)
  return isNaN(num) ? null : num
}

const maybeConverter = MaybeConverter.fromGets<string, number>(parseNum, num => num.toString())

maybeConverter.get("10") // 10
maybeConverter.get("ten") // null
maybeConverter.reverseGet(10) // "ten"
```

A common use case for a `MaybeConverter` is narrowing down union types.