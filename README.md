# assignment-2-paulekenneth-delarosa

# **1. Why is message passing required in distributed systems?**

In distributed systems, processes run separately and do not share the same memory. Because of this, they cannot directly access each other’s data. Message passing is needed so they can communicate by sending and receiving information. Without it, they would not be able to share results or work together.

# **2. What happens if one process fails?**

If one process fails, the other processes may keep waiting for a message that will never come. This can cause the program to freeze or stop working. In basic MPI systems, there is usually no automatic recovery, so the whole program may end.

# **3. How does this model differ from shared-memory programming?**

In message-passing systems, processes communicate only by sending messages and do not share memory. In shared-memory programming, processes use the same memory space and can access data directly. Shared memory can be faster, but it needs synchronization to avoid errors when multiple processes change data at the same time.
