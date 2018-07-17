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