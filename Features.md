---
Features
---

Theraot's Libraries...

  - can be built for .NET 2.0, 3.0, 3.5, 4.0 and 4.5 with the help of conditional compilation to keep only the required code for the particular version.
  - includes lock-free and wait-free structures developed in `HashBucket` (another project of mine).
  - includes (among others) the following types to be used in old versions of .NET back to .NET 2.0:
    - `System.Collections.Concurrent.ConcurrentDictionary<TKey, TValue>`: Done
    - `System.Collections.Concurrent...`: Pending
    - `System.Collections.Generic.HashSet<T>`: Done [See Note 1]
    - `System.Collections.Generic.SortedSet<T>`: Done
    - `System.Collections.Linq`: Up to .NET 3.5
    - `System.Collections.Linq.Expressions`: Up to .NET 3.5
    - `System.Collections.ObjectModel.ObservableCollection<T>`: Work in progress
    - `System.Collections.ObjectModel.ReadOnlyDictionary<TKey, TValue>`: Done
    - `System.Collections.StructuralComparisons`: Done
    - `System.Numerics.BigInteger`: Done [Taken from Mono][See Note 2]
    - `System.Numerics.Complex`: Done [Taken from Mono]
    - `System.Runtime.CompilerServices.DynamicAttribute`: Done
    - `System.Runtime.CompilerServices.ExtensionAttribute`: Done
    - `System.Threading.Tasks`: Work in progress
    - `System.Therading.CancellationToken`: Done
    - `System.Therading.CountdownEvent`: Done
    - `System.Therading.ManualResetEventSlim`: Done
    - `System.Therading.SpinWait`: Done
    - `System.Therading.ThreadLocal<T>`: Done
    - `System.Therading.Volatile`: Done
    - `System.Action<*>`: Done
    - `System.AggregateException`: Done
    - `System.Func<*>`: Done
    - `System.IObservable<T>`: Done
    - `System.IObserver<T>`: Done
    - `System.Progress<T>`: Done
    - `System.Lazy<T>` & `System.Lazy<T, TMetadata>`: Done
    - `System.Tuple<*>`: Done
    - `System.WeakReference<T>`: Done
  - Uses less than 1MB in disk.
  - Keeps a consistent code style in the whole code [See Note 3]

Note 1: `HashSet<T>` is available in .NET 3.5 and even though Theraot.Core adds `ISet<T>` it wont cast to it on .NET 3.5.

Note 2: I have provided the optimization for the cast from `System.Numerics.BigInteger` to float and double. I have contributed code to Mono.

Note 3: I intent to keep the code readable, yet documentation is low priority at this point. 

---
**Extended Features**

Not everything in the code is a backport, some parts are utility and helper methods that has been developed along side the backport effort.

This are some parts worth of mention:

  - `Theraot.Collections`
    - `Specialized`
      - `AVLTree<TKey, TValue>`: A binary sorted and balanced tree.
      - `NullAwareDictionary<TKey, TValue>`: A dictionary that can store a null key.
    - `ThreadSafe`
      - `Bucket<T>`: A fixed-size wait-free collection.
      - `FixedSizeQueue<T>`: A fixed-size wait-free queue.
      - `SafeDictionary<TKey, TValue>`: A wait-free hash based dictionary.
      - `SafeSet<T>`: A wait-free hash based set.
      - `SafeQueuet<T>`: A wait-free queue.
      - `NeedleBucket<T, TNeedle>`: A fixed-size wait-free collection of a given Needle type.
      - `WeakDelegateSet`: A lock-free set of weak references to delegates.
      - `WeakEvent<TEventArgs>`: A weak event implementation.
      - `WeakSetBucket<T, TNeedle>`: A lock-free set of weak references.
    - `Extensions`: A huge plus beyond Linq.
    - `Progressive*<*>`: A set of classes that walk an `IEnumerable<T>` on demand and cache the result.
  - `Theraot.Core`
    - `ActionHelper`: A helper class with Lazy static Noop and Throw Actions.
    - `ComparerExtensions`: A helper class with Extension Methods for `IComparer<T>`
    - `EnumHelper`: A helper class for enums.
    - `EqualityComparerHelper<T>`: A helper class to create `IEqualityComparer<T>` for multiple types. [See Note 1]
    - `FuncHelper`: A helper class with Lazy static Default, Return and Throw Funcs.
    - `NumericHelper`: A helper class with methods from integer square root to primality test including extracting mantissa and exp from double value and more.
    - `StringHelper`: A helper class with methods from Append to Implode and more.
    - `StreamExtensions`: A helper class with Extension Methods for Stream.
    - `OrderedEnumerable`: A custom ordered Enumerable.
    - `TypeHelper`: A helper class with A bunch of type related helper methods.
  - `Theraot.Threading`
    - `Needles`: [See "Needle" below]
    - `Disposable`: A general purpose disposable object with Action callback.
    - `DisposableAkin`: Same as above, but disposable only by the thread that created it. [See Note 2]
    - `GCMonitor`: Allows to get notifications on Garbage Collection. [See Note 3]
    - `IExtendedDisposable`: A `IDisposible` that you can query to know if it was disposed. [See Note 4]
    - `NoTrackingThreadLocal<T>` & `TrackingThreadLocal<T>`: The backends for the backport of `System.Threading.ThreadLocal`.
    - `ReentryGuard`: A helper class that allows to protect a code from reentry.
    - `SingleTimeExecution`: A thread-safe way to wrap code to be called only once.
    - `ThreadinHelper`: Provides unique ids for managed threads, generic `VolatileRead` and *Write, and conditional `SpinWait`. [See Note 5]
    - `Work`: a task scheduler implementation, intended to be part of the backport of `System.Threading.Tasks`.

Note 1: `EqualityComparerHelper<T>` creates equality comparers for delegates, tuples, and Needles [See "Needle" below] among others. This facilitates their use as keys in dictionaries.

Note 2: Restricting `DisposableAkin` to only the same thread actually makes the implementation simpler and more efficient.

Note 3: The notifications of `GCMonitor` will run in a dedicated thread, make sure to not waste it's time. It is strongly suggested to use it to start asynchronous operations.

Note 4: Do not rely on the `IsDisposed` property as it may change any moment if another thread call `Dispose`, use `DisposedConditional` instead.

Note 5: The `SpinWait` methods in `ThreadingHelper` provides alternatives to `System.Threading.SpinWait`.

---
**Needles**

A needle is concept similar to "handle", "pointer", and "reference". A needle is an object that can be used to access a value.

The first needle is just `Needle<T>` and it is an strong reference. If you prefer a `struct` you should use StructNeedle<T>.

As counterpart of Needle<T> there is WeakNeedle<T> which is a weak reference.

LazyNeedle<T> and CacheNeedle<T> are the Lazy counterparts to Needle<T> and WeakNeedle<T> respectively.

This lazy initializable needles are `IPromise<T>` which represents needle that will be available in the future. Among those:
  - `PromiseNeedle<T>` is a needle that is initialized on demand by the process that created the object.
  - `FutureNeedle<T>` is a needle that is initialized on a asynchronous operation.

Finally, `Transact` and `Transact.Needle<T>` are used to create memory transaction [See below].

Other needles include: `NotNull<T>` and `WeakDelegateNeedle<T>`.

---
**Lockable Needles**

`LockableNeedle<T>` is only included in "FAT" builds. It provides functionality halfway between a `ReadWriteLock` and a transaction.

To modify a `LockableNeedle<T>` it is required to enter the `LockableContext` that was used to create the `LockableNeedle<T>`. Any other thread attempting to modify the `LockableNeedle<T>` will wait until the current thread leaves the `LockableNeedle<T>`.

There is no restriction to read `LockableNeedle<T>`, it will be an atomic operation if `T` is an atomic type (all classes and any primitive types with size not greater than that of IntPrt).

---
**Transactions**

Transactions are only included in "FAT" builds. Using them is easy, here is a simple example:

    var needle = Transact.CreateNeedle(1);

    using (var transaction = new Transact())
    {
        needle.Value = 2;
        transaction.Commit();
    }

Nesting transactions are also supported, refer to the tests for complex use cases.

They only work on `Transact.Needle`, disposing the Transact releases all changes done using it, which is equivalent to a rollback to the las time `Commit` was called.

If the value of any of the used `Transact.Needle` has changed by third party after it was readed under a transaction and before calling `Commit` then the call will fail (returns false).

The system requires a way to clone any type used in the `Transact.Needle`. The default clone behavior is as follows:

- value types are supported by default.
- if `IClonalbe` or `IClonable<T>` (added in FAT builds) are available they are used.
- if none of these are available the system will use serialization instead.

Otherwise provide an `ICloner<T>` (added in FAT builds), if one is provided it takes preference over default clone behavior. To get an `ICloner<T>` with the default behavior call `CloneHelper<T>.GetCloner()`.

It is also possible to explicitly call `Rollback` which will release all changes up to the last call to Commit. Multiple transactions over different needles can happen simultaneously without locking or waiting.

The system supports up to 512 threads attempting to Commit simultaneously per AppDomain, any extra thread calling `Commit` will wait. When multiple threads are trying to Commit on the same needles, it is guaranteed that at least one will succeed.

---
**Works**

Works are only included in "FAT" builds, and are a prototype for Task.

Currently Works require a `WorkContext` that serves as thread pool. A default `WorkContext` is provided with as many dedotated threads as `Environment.ProcessorCount`.

It is possible to wait a `Work` to complete, while doing so, the waiting thread donates it's time to execute pending works.