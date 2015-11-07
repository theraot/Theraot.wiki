`Theraot.Collections.ThreadSafe.WeakEvent<TEventArgs>`
---

When creating an event in .NET what you are actually doing is creating a list of delegates to be called. This means that wherever you have an event, you also are keeping references to all the subribed methods and objects... that will prevent them to be garbage collected...

Instead you could use `WeakReference` to keep track of the delegates. This is what `WeakEvent` is here to solve.

---

These are the headaches it will save from you...

Thanks to `WeakDelegateCollection`:

- Controlling reentry: if the execution of the event handler causes the event to fire again, it will not stack them, nor starve other handlers. Instead the second firing of the event is automatically scheduled to run after the current one finishes. This is done thanks to `ReentryGuard`.
- Taking care of separating the reference to the object from the reference to the delegate. Internally `GCHandle` is used to keep a weak reference to the target `object` but a strong handle to the `MethodInfo` of the delegate. The `delegate` instance itself is discarded. This is done thanks to `WeakDelegateNeedle`.
- As a consequence of the above, you don't need the original delegate to unsubscribe from the event, meaning that you don't have to keep an strong reference yourself.
- All references that have dead delegates will be cleaned. This is done by `WeakCollection` by using the garbage collection notification mechanism provided by `GCMonitor` - which in turn is a weak event. This is a cyclic dependency.

Thanks to `WeakEvent`:

- Simple and easy to use interface to provide weak events with all of the benefits listed above.