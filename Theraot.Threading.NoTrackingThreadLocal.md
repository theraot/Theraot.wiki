`Theraot.Threading.NoTrackingThreadLocal<T>`
---

This class is the not tracking backend for `ThreadLocal`. The internal implementation uses `LocalDataStoreSlot` this means that:

- When each thread ends, the information stored for it is disposed.
- There is no way to access the information of another thread.

`NoTrackingThreadLocal<T>` in addition offers:

- `TryGetValue` will only return the value for the current thread if it has been already created.
- `EraseValue` uncreates the value for the current thread.