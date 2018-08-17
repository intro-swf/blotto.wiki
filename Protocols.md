# Blobbable
A **Blobbable** value is one which can be used in the `blobParts` array parameter to the [Blob constructor](https://developer.mozilla.org/en-US/docs/Web/API/Blob/Blob), i.e. one of the following must be true:
* `typeof blobbable === 'string'` _(to be encoded as UTF-8)_
* `blobbable instanceof ArrayBuffer`
* `ArrayBuffer.isView(blobbable)` _(so `Uint8Array`, `DataView` etc.)_
* `blobbable instanceof Blob`

# Series&lt;T&gt;
* If `series[Symbol.for('as<T>Series')] === 'self'`,  then `series` is treated as a series containing one element, itself.
* If `typeof series[Symbol.for('as<T>Series')] === 'function'`, `series` is replaced with `series[Symbol.for('as<T>Series')]()`.
* If `typeof series[Symbol.iterator] === 'function'`, `series` is assumed to be an iterable of `T`.
* If `typeof series[Symbol.asyncIterator] === 'function'`, `series` is assumed to be an async iterable of `T`.
