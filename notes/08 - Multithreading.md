
> [!abstract] Overview Multithreading allows a Java program to execute multiple threads concurrently, maximizing CPU utilization. Java's threading support lives in `java.lang` (basic threads) and `java.util.concurrent` (advanced concurrency tools).

---

## 🖥️ Foundations — CPU, Cores & Processes

### Key Terms

| Term        | Definition                                                                 |
| ----------- | -------------------------------------------------------------------------- |
| **CPU**     | The brain of the computer — executes instructions (arithmetic, logic, I/O) |
| **Core**    | An individual processing unit inside a CPU                                 |
| **Program** | A set of instructions written in a programming language                    |
| **Process** | A running instance of a program, managed by the OS                         |
| **Thread**  | The smallest unit of execution within a process                            |

> [!example] Quad-Core in Action A quad-core processor runs 4 tasks truly in parallel:
> 
> - Core 1 → Web browser
> - Core 2 → Music player
> - Core 3 → Download manager
> - Core 4 → Background system update

### Multitasking vs Multithreading

|                 | Multitasking                   | Multithreading                        |
| --------------- | ------------------------------ | ------------------------------------- |
| **Scope**       | Multiple *processes*           | Multiple *threads* within one process |
| **Single-core** | Time-slicing between processes | Time-slicing between threads          |
| **Multi-core**  | True parallel processes        | True parallel threads                 |
| **Memory**      | Separate memory per process    | Shared memory within process          |

---

### ⏱️ Time Slicing & Context Switching

> [!note] Time Slicing The OS divides CPU time into small intervals (**quanta**). Each process/thread gets a slice, preventing any one from monopolizing the CPU.

> [!note] Context Switching When a thread's time slice expires, the OS **saves its state** and **loads the next thread's state**. This creates the illusion of simultaneous execution on a single core.

```
Single-Core Timeline:
│──T1──│──T2──│──T1──│──T3──│──T2──│
         ↑ context switch each time

Multi-Core Timeline:
Core 1: │──T1──────────│──T1──────────│
Core 2: │──T2──────────│──T2──────────│  ← true parallelism
```

---

## ☕ Java Multithreading

### Creating Threads

**Option 1 — Extend `Thread`:**

```java
class MyThread extends Thread {
    public void run() {
        System.out.println("Thread running: " + Thread.currentThread().getName());
    }
}

MyThread t1 = new MyThread();
t1.start(); // ✅ starts a new thread — do NOT call run() directly
```

**Option 2 — Implement `Runnable`:**

```java
Runnable task = () -> System.out.println("Lambda thread!"); // lambda expression
Thread t1 = new Thread(task);
t1.start();
```

> [!tip] Prefer `Runnable` over extending `Thread` `Runnable` keeps your class free to extend other classes and separates the _task_ from the _thread mechanism_.

---

### 🔄 Thread Lifecycle

```
          start()
  NEW ──────────────► RUNNABLE
                          │
               CPU assigned│
                          ▼
                       RUNNING
                       │     │
          wait()/sleep()│     │run() complete
                          ▼     ▼
                    BLOCKED/  TERMINATED
                    WAITING
                       │
              notify()/interrupt()
                       │
                       ▼
                    RUNNABLE
```

| State                 | Description                                     |
| --------------------- | ----------------------------------------------- |
| **New**               | Thread created but `start()` not yet called     |
| **Runnable**          | `start()` called — ready, waiting for CPU time  |
| **Running**           | Actively executing on CPU                       |
| **Blocked / Waiting** | Waiting for a lock, resource, or another thread |
| **Terminated**        | Finished execution                              |

### ⚙️ Thread Utilities

```java
t1.setPriority(Thread.MAX_PRIORITY);   // 10 — highest
t1.setPriority(Thread.NORM_PRIORITY);  // 5  — default
t1.setPriority(Thread.MIN_PRIORITY);   // 1  — lowest

Thread.yield();        // hint to scheduler: yield slice to another thread

t1.setDaemon(true);    // make t1 a daemon (background) thread
t1.start();            // must call setDaemon BEFORE start()
```

> [!note] User Thread vs Daemon Thread
> 
> - **User thread** — does the actual work; JVM waits for all user threads to finish before exiting
> - **Daemon thread** — background service thread (e.g., GC); JVM does **not** wait for daemon threads to complete

---

## 🔒 Synchronization

### The Problem — Race Condition

```java
// Two threads incrementing the same counter simultaneously
// can cause lost updates due to non-atomic read-modify-write
counter++; // ← NOT thread-safe
```

### Intrinsic Locking — `synchronized`

```java
// Synchronized method
public synchronized void increment() {
    counter++;
}

// Synchronized block (more granular)
public void increment() {
    synchronized (this) {
        counter++;
    }
}
```

> [!warning] Disadvantages of `synchronized`
> 
> - No fairness guarantee (threads may starve)
> - Blocking — cannot be interrupted while waiting
> - No support for separate read/write locking

---

### Explicit Locking — `ReentrantLock`

```java
ReentrantLock lock = new ReentrantLock(true); // true = fair lock (FCFS order)

lock.lock();
try {
    // critical section
} finally {
    lock.unlock(); // always unlock in finally!
}
```

|Method|Description|
|---|---|
|`lock()`|Acquires the lock, blocks until available|
|`tryLock(time, unit)`|Tries to acquire within timeout, returns boolean|
|`lockInterruptibly()`|Acquires lock but can be interrupted while waiting|
|`unlock()`|Releases the lock|
|`getHoldCount()`|How many times current thread holds the lock|

> [!tip] Reentrant Behaviour The **same thread** can acquire the lock multiple times without deadlocking. An internal counter tracks this — `unlock()` must be called the same number of times.

---

### `ReentrantReadWriteLock`

```java
ReentrantReadWriteLock rwLock = new ReentrantReadWriteLock();

// Multiple readers allowed simultaneously
rwLock.readLock().lock();
try { /* read data */ }
finally { rwLock.readLock().unlock(); }

// Only one writer at a time — exclusive
rwLock.writeLock().lock();
try { /* write data */ }
finally { rwLock.writeLock().unlock(); }
```

> [!info] When to use `ReadWriteLock` Ideal when **reads vastly outnumber writes** — allows concurrent reads while ensuring exclusive writes.

---

## 💀 Deadlock

> [!danger] What is a Deadlock? Two or more threads wait **forever** for each other to release resources — a circular dependency on locks.

**Four conditions that must ALL be true for deadlock:**

|Condition|Description|
|---|---|
|**Mutual Exclusion**|Only one thread can hold a resource at a time|
|**Hold and Wait**|A thread holds a resource while waiting for another|
|**No Preemption**|Resources can't be forcibly taken away|
|**Circular Wait**|Thread A waits for B, B waits for A (circular chain)|

```java
// Classic deadlock
Thread A: lock(resource1) → waiting for resource2
Thread B: lock(resource2) → waiting for resource1
//         ↑ circular wait — both blocked forever
```

> [!tip] Deadlock Prevention Always acquire locks **in the same order** across all threads.
> 
> ```java
> // ✅ Both threads acquire lock1 first, then lock2
> lock1.lock(); lock2.lock();
> ```

---

## 📡 Thread Communication

```java
synchronized (sharedObj) {
    while (!conditionMet) {
        sharedObj.wait();        // releases lock and waits
    }
    // do work
    sharedObj.notify();          // wakes one waiting thread
    // sharedObj.notifyAll();    // wakes all waiting threads
}
```

> [!warning] Always call `wait()` inside a `while` loop, not `if` A thread may wake up spuriously — re-checking the condition prevents acting on a false wake.

---

## 🏊 Thread Pool & Executor Framework

> [!info] Why Thread Pools? Creating a new thread for every task is expensive. Thread pools **reuse** a fixed set of threads, reducing overhead and giving you control over concurrency level.

```
Task Queue
[T1][T2][T3][T4][T5]
       │
       ▼
  ExecutorService
  ┌──────────────────┐
  │ Thread 1 → T1   │
  │ Thread 2 → T2   │
  │ Thread 3 → T3   │
  └──────────────────┘
```

### Executor Types

|Type|Behaviour|Best For|
|---|---|---|
|`SingleThreadExecutor`|One thread, sequential execution|Ordered background tasks|
|`FixedThreadPool(n)`|Fixed n threads, extras queued|Predictable workloads|
|`CachedThreadPool`|Creates/reuses threads dynamically|Many short-lived tasks|
|`ScheduledThreadPool`|Runs tasks after delay or periodically|Scheduled jobs|

### Runnable vs Callable

| | `Runnable`|`Callable<T>`|
|---|---|---|
|**Method**|`run()`|`call()`|
|**Return type**|`void`|Returns `T`|
|**Throws checked exception**|❌|✅|

```java
ExecutorService executor = Executors.newFixedThreadPool(3);

// Runnable — fire and forget
executor.submit(() -> System.out.println("Task done"));

// Callable — get a result back
Future<Integer> future = executor.submit(() -> {
    return 42;
});

future.get();     // blocks until result is ready
future.isDone();  // non-blocking check
```

### `invokeAll()`

```java
List<Callable<String>> tasks = List.of(
    () -> "Task 1",
    () -> "Task 2",
    () -> "Task 3"
);

// Submits all, waits for ALL to complete
List<Future<String>> results = executor.invokeAll(tasks);
```

---

## ⏳ CountDownLatch

> A one-time gate — main thread waits until N tasks complete.

```java
CountDownLatch latch = new CountDownLatch(3); // wait for 3 tasks

executor.submit(() -> {
    try { doWork(); }
    finally { latch.countDown(); } // always decrement in finally
});
// ... submit 2 more tasks

latch.await(); // main thread blocks here until count reaches 0
System.out.println("All tasks complete!");
```

> [!warning] Safety Note `CountDownLatch` has **no built-in safety** — if count never reaches 0, `await()` hangs forever. Always call `countDown()` inside a `finally` block.

| |`CountDownLatch`|`join()`|
|---|---|---|
|**Focus**|Task coordination|Thread lifecycle|
|**Reusable**|❌ one-time use|N/A|
|**Works with pools**|✅|❌ tightly coupled to thread|

---

## 🔁 CyclicBarrier

> Like a meeting point — all threads must arrive before any can proceed. **Reusable** unlike CountDownLatch.

```java
CyclicBarrier barrier = new CyclicBarrier(3, () -> {
    System.out.println("All threads reached barrier — proceeding!"); // runs once all arrive
});

Runnable worker = () -> {
    doPhase1Work();
    barrier.await();  // wait for all threads
    doPhase2Work();   // barrier is reusable — can await again
};
```

> [!danger] `BrokenBarrierException` Thrown when a waiting thread is interrupted or the `await(timeout)` expires before all threads arrive.

| |`CountDownLatch`|`CyclicBarrier`|
|---|---|---|
|**Direction**|One thread waits for N tasks|N threads wait for each other|
|**Reusable**|❌|✅|
|**Barrier action**|❌|✅ runs when barrier breaks|
|**Use case**|Wait for services to start|Multi-phase parallel computation|

---

## 🚀 CompletableFuture

> [!abstract] A new era of async programming `CompletableFuture` enables **non-blocking**, chainable async code. The main thread is never blocked — results are handled via callbacks when tasks complete.

### Limitations of old `Future`

- ❌ Cannot be manually completed
- ❌ No chaining of multiple futures
- ❌ No combining futures
- ❌ Poor exception handling

### Core API

```java
// supplyAsync — async task with a result
CompletableFuture<String> cf = CompletableFuture.supplyAsync(() -> {
    return fetchDataFromDB(); // runs in separate thread
});

// runAsync — async task, no result
CompletableFuture<Void> cf2 = CompletableFuture.runAsync(() -> logEvent());

// Chain operations
cf.thenApply(data -> transform(data))       // transform the result
  .thenAccept(result -> display(result))    // consume the result
  .exceptionally(ex -> { handleError(ex); return null; }); // handle errors

// Combine two futures
CompletableFuture.thenCombine(cf1, cf2, (r1, r2) -> r1 + r2);

// Chain dependent futures (avoids nesting)
cf.thenCompose(result -> CompletableFuture.supplyAsync(() -> process(result)));

// Run multiple in parallel, wait for ALL
CompletableFuture.allOf(cf1, cf2, cf3).join();
```

### Method Reference

|Method|Description|
|---|---|
|`supplyAsync()`|Async task that returns a value|
|`runAsync()`|Async task with no return value|
|`thenApply()`|Transform the result (map)|
|`thenAccept()`|Consume the result (no return)|
|`thenCompose()`|Chain dependent async tasks|
|`thenCombine()`|Combine results of two independent futures|
|`allOf()`|Wait for all futures to complete|
|`exceptionally()`|Handle exceptions in the chain|

---

#java #multithreading #concurrency #threads #executor #completablefuture