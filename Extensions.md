Extensions in Biselect allow you to customize a transformer, and any further transformers that you create from that base. When calling `.extend(ext: Extension)` on a transformer, Biselect returns a duplicate of the transformer, applies the extension to the duplicate and then adds the extension to that its extension collection. When methods are called on the duplicate, the new extension is passed down to the its children.

### `Extension`

`Extension` has one method, `apply`, which is called on the transformer that you extend and all of its descendants

```typescript
export interface Extension {
  apply: <A, B, Params>(subject: All<A, B, Params>) => void
}
```

This lets you add functionality to an extension

### Built-in extensions

There are two built-in extensions which have their own methods of access: `Memoize` and `Debug`

#### Memoize

The Memoize extension applies simple memoization (reference equality for the state, shallow object equality for the props) to the `Get` of the transformer and any derived transformers. See [reselect's motivation for memoized selectors](https://github.com/reduxjs/reselect#motivation-for-memoized-selectors).

The [`.memoize()`](API#memoize) transformer method applies this extension.

#### Debug

The Debug extension adds log statements to the internal `Get`, `Set` and `Modify` transformers, to log the inputs and output as they are called. It is not intended to serve as a production logging system, just to help debug selector issues during development.

The [`.debug()`](API#debug) transformer method applies this extension.