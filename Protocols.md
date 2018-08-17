# Blobbable
A **Blobbable** value is one which can be used in the `blobParts` array parameter to the [Blob constructor](https://developer.mozilla.org/en-US/docs/Web/API/Blob/Blob), i.e. one of the following must be true:
* `typeof blobbable === 'string'` _(to be encoded as UTF-8)_
* `blobbable instanceof ArrayBuffer`
* `ArrayBuffer.isView(blobbable)` _(so `Uint8Array`, `DataView` etc.)_
* `blobbable instanceof Blob`
