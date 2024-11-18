Using SFA without a daemon

A user program will be provided to manually manage the semantic layer.

At request, the graph can be rebuild, updated and queried. This will be from the on-disk store.

Without a daemon, the abstraction will not be convergent, and constantly out of date with stale information. This may be
desirable for users who do not want the overhead of the daemon, or care little for absolute correctness in the system.