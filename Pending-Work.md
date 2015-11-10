* <strike>Update System.Linq.Expressions</strike>
* <strike>Update System.Numerics.BigInteger</strike>
* Add System.Diagnostics.Contracts.Assume, et al.
* Complete System.Threading.Tasks.Task (et al: TaskScheduler, TaskFactory)
  * Complete System.Threading.SemaphoreSlim (add Task support)
  * Improve System.Threading.Tasks.ThreadPoolTaskScheduler
  * Improve Theraot.Threading.ReentryGuard
  * Update corresponding Tests
  * Export FAT features to new projects (including memory Transactions, Needle, Collections, etc...)

---

Currently the backport of Task doens't support Continuations nor aggregate Waiting. There is no support of Async either.