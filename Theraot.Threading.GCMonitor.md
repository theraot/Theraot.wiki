GCMonitor
---

This class provides an static weak event `Collected` that serve as notification mechanism for garbage collections. It must be noted that it is only guaranteed to notify full garbage collections.

Also, since it is a weak event, subscribing to the event will not prevent the garbage collection of the subscriber.