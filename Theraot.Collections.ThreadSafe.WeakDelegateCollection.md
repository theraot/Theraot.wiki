`Theraot.Collections.ThreadSafe.WeakDelegateCollection`
---

This class does all the heavy work behind `WeakEvent<TEventArgs>`. So all the benefits listed for it - except the easy to use interface - are true for it... noting that WeakDelegateCollection is not generic.

- Controlling reentry: if the execution of the event handler causes the event to fire again, it will not stack them, nor starve other handlers. Instead the second firing of the event is automatically scheduled to run after the current one finishes. This is done thanks to `ReentryGuard`.
- Taking care of separating the reference to the object from the reference to the delegate. Internally `GCHandle` is used to keep a weak reference to the target `object` but a strong handle to the `MethodInfo` of the delegate. The `delegate` instance itself is discarded. This is done thanks to `WeakDelegateNeedle`.
- As a consequence of the above, you don't need the original delegate to unsubscribe from the event, meaning that you don't have to keep an strong reference yourself.
- All references that have dead delegates will be cleaned. This is done by `WeakCollection` by using the garbage collection notification mechanism provided by `GCMonitor` - which in turn is a weak event. This is a cyclic dependency.