
#java #collections #queue #data-structures #concurrency

---

## What is `Queue`?

`Queue<E>` is a **FIFO (First-In-First-Out)** data structure — elements are added at the **tail** (enqueue) and removed from the **head** (dequeue).

```
  enqueue (offer/add)                    dequeue (poll/remove)
        │                                       │
        ▼                                       ▼
  ┌─────────┬─────────┬─────────┬─────────┬─────────┐
  │  Newest │         │         │         │  Oldest  │
  │  (tail) │         │         │         │  (head)  │
  └─────────┴─────────┴─────────┴─────────┴─────────┘
        ◄──── elements flow this direction ────►
```

---

## Queue Hierarchy

```
              Collection<E>
                   │
              Queue<E>
        ┌────┬────┴──────┬──────────────┐
   Deque<E>  │     PriorityQueue   BlockingQueue<E>
     │       │                    ┌────┬────┴────┬──────────────┐
     │       │           ArrayBQ  LinkedBQ  PriorityBQ  SynchronousQ
     ├── ArrayDeque                                      DelayQueue
     ├── LinkedList
     ├── ConcurrentLinkedDeque
     └── LinkedBlockingDeque

  Non-blocking concurrent:
     ├── ConcurrentLinkedQueue
     └── ConcurrentLinkedDeque
```

---

## The Two API Styles

Every `Queue` method comes in **two flavors** — one throws an exception on failure, the other returns a special value (`null` or `false`).

|Operation|Throws Exception|Returns Special Value|
|---|:-:|:-:|
|**Insert**|`add(e)` → `IllegalStateException` if full|`offer(e)` → `false` if full|
|**Remove**|`remove()` → `NoSuchElementException` if empty|`poll()` → `null` if empty|
|**Examine**|`element()` → `NoSuchElementException` if empty|`peek()` → `null` if empty|

> [!tip] Rule of Thumb Use the **exception** variants when failure is a bug (shouldn't happen). Use the **special value** variants when empty/full is a normal condition you want to handle gracefully.

---

## 1️⃣ PriorityQueue

> **Elements ordered by priority, not insertion order** — backed by a min-heap.

### How It Works

- Internally a **binary min-heap** stored as a resizable array.
- The **head** is always the smallest element (or highest priority per comparator).
- **Not FIFO** — dequeue order depends on priority.
- ❌ Null values not allowed.
- ❌ Not thread-safe.

```
                    Heap Array:  [2, 5, 3, 8, 7, 6]

                    Tree View:
                         2          ← head (smallest)
                       /   \
                      5     3
                     / \   /
                    8   7 6

  Index relationship:
    parent(i) = (i - 1) / 2
    left(i)   = 2i + 1
    right(i)  = 2i + 2
```

### Operations & Complexity

|Operation|Time|How|
|---|:-:|---|
|`offer(e)` / `add(e)`|**O(log n)**|Insert at end, **sift up** to restore heap|
|`poll()` / `remove()`|**O(log n)**|Remove head, move last to root, **sift down**|
|`peek()`|**O(1)**|Head is always at index 0|
|`contains(o)`|**O(n)**|Linear scan (heap doesn't support fast search)|
|`remove(o)`|**O(n)**|Find + sift|

### Sift Up / Sift Down Visualized

```
offer(1):  Insert at end, then sift up

  Before:       2              After:        1       ← new root
              /   \                        /   \
             5     3                      5     2
            / \   / \                    / \   / \
           8   7 6   [1] ← new         8   7 6   3

  Sift up: 1 < 3? swap → 1 < 2? swap → done (root)
```

### Example

```java
// Min-heap (default — natural ordering)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(30);
minHeap.offer(10);
minHeap.offer(20);

minHeap.peek();    // 10 (smallest)
minHeap.poll();    // 10
minHeap.poll();    // 20
minHeap.poll();    // 30

// Max-heap (reverse comparator)
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
maxHeap.offer(30);
maxHeap.offer(10);
maxHeap.offer(20);
maxHeap.peek();    // 30 (largest)

// Custom priority (sort tasks by deadline)
record Task(String name, int deadline) {}

PriorityQueue<Task> taskQueue = new PriorityQueue<>(
    Comparator.comparingInt(Task::deadline)
);
taskQueue.offer(new Task("Deploy", 5));
taskQueue.offer(new Task("Review", 2));
taskQueue.offer(new Task("Test", 3));

taskQueue.poll();  // Task[name=Review, deadline=2]  ← earliest deadline first
```

> [!warning] Iteration Order ≠ Priority Order Iterating over a `PriorityQueue` with a for-each loop does **not** return elements in priority order. Only `poll()` guarantees the correct order. If you need sorted iteration, drain with `poll()` or copy to a sorted collection.

---

## 2️⃣ Deque (Double-Ended Queue)

> **Insert and remove from both ends** — can act as both a queue and a stack.

### API — Two Ends, Two Styles

|Operation|Throws Exception|Returns Special Value|
|---|:-:|:-:|
|**Insert at head**|`addFirst(e)`|`offerFirst(e)`|
|**Insert at tail**|`addLast(e)`|`offerLast(e)`|
|**Remove from head**|`removeFirst()`|`pollFirst()`|
|**Remove from tail**|`removeLast()`|`pollLast()`|
|**Examine head**|`getFirst()`|`peekFirst()`|
|**Examine tail**|`getLast()`|`peekLast()`|

### Deque as Stack vs Queue

```java
Deque<String> deque = new ArrayDeque<>();

// As a QUEUE (FIFO): add at tail, remove from head
deque.offerLast("A");     // [A]
deque.offerLast("B");     // [A, B]
deque.pollFirst();        // "A"  → [B]

// As a STACK (LIFO): add at head, remove from head
deque.push("X");          // push = addFirst → [X, B]
deque.push("Y");          // [Y, X, B]
deque.pop();              // pop = removeFirst → "Y"  → [X, B]
deque.peek();             // peek = peekFirst → "X"
```

```
              Deque<E>
             /        \
     ArrayDeque     LinkedList

  Use as Stack → push/pop/peek  (replaces legacy Stack class)
  Use as Queue → offerLast/pollFirst
```

### ArrayDeque — The Preferred Implementation

Internally uses a **circular (ring) array** with two pointers:

```
  Circular Array (capacity = 8):

  Index:    0     1     2     3     4     5     6     7
          ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
          │     │     │  C  │  D  │  E  │     │     │     │
          └─────┴─────┴──▲──┴─────┴──▲──┴─────┴─────┴─────┘
                         │           │
                        head        tail

  addFirst("B"):  head moves LEFT (wraps around)
  Index:    0     1     2     3     4     5     6     7
          ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
          │     │  B  │  C  │  D  │  E  │     │     │     │
          └─────┴──▲──┴─────┴─────┴──▲──┴─────┴─────┴─────┘
                   │                 │
                  head              tail

  addLast("F"):  tail moves RIGHT
  Index:    0     1     2     3     4     5     6     7
          ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
          │     │  B  │  C  │  D  │  E  │  F  │     │     │
          └─────┴──▲──┴─────┴─────┴─────┴──▲──┴─────┴─────┘
                   │                       │
                  head                    tail
```

When head meets tail → array doubles in size and elements are copied.

| Feature                |          ArrayDeque           |                   LinkedList                    |
| ---------------------- | :---------------------------: | :---------------------------------------------: |
| **Backing structure**  |        Circular array         |               Doubly-linked nodes               |
| **Memory per element** |          1 reference          | 3 references (prev, data, next) + object header |
| **Cache performance**  | Excellent (contiguous memory) |             Poor (scattered nodes)              |
| **Null elements**      |         ❌ Not allowed         |                    ✅ Allowed                    |
| **Random access**      |         ❌ No `get(i)`         |              ✅ `get(i)` (but O(n))              |
| **As Stack**           |  ✅ Preferred (`push`/`pop`)   |                     ✅ Works                     |
| **As Queue**           |          ✅ Preferred          |                     ✅ Works                     |

> [!tip] Prefer ArrayDeque Over LinkedList For both stack and queue usage, `ArrayDeque` is faster and uses less memory. Use `LinkedList` only when you need null elements or `List` interface compatibility.

---

## 3️⃣ BlockingQueue

> **Thread-safe queue that blocks on insert (when full) and remove (when empty)** — the backbone of producer-consumer patterns.

### The Third API Style — Blocking

`BlockingQueue` adds two more columns to the API:

|Operation|Exception|Special Value|**Blocks**|**Times Out**|
|---|:-:|:-:|:-:|:-:|
|**Insert**|`add(e)`|`offer(e)`|**`put(e)`**|`offer(e, time, unit)`|
|**Remove**|`remove()`|`poll()`|**`take()`**|`poll(time, unit)`|
|**Examine**|`element()`|`peek()`|—|—|

```
Producer Thread                          Consumer Thread
     │                                        │
     │  put(item)                              │  take()
     │     │                                   │     │
     │     ▼                                   │     ▼
     │  ┌──────────────────────────────────┐   │
     │  │ ////  QUEUE (bounded)  /////////│   │
     │  │  [A] [B] [C] [D] ... [capacity] │   │
     │  └──────────────────────────────────┘   │
     │     │                                   │     │
     │  BLOCKS if full                      BLOCKS if empty
     │  (waits for space)                   (waits for item)
```

### Producer-Consumer Example

```java
BlockingQueue<String> queue = new ArrayBlockingQueue<>(5);

// Producer thread
Thread producer = new Thread(() -> {
    try {
        queue.put("Task 1");   // blocks if queue is full
        queue.put("Task 2");
        queue.put("DONE");
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

// Consumer thread
Thread consumer = new Thread(() -> {
    try {
        while (true) {
            String task = queue.take();  // blocks if queue is empty
            if ("DONE".equals(task)) break;
            System.out.println("Processing: " + task);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

producer.start();
consumer.start();
```

---

## 4️⃣ ArrayBlockingQueue

> **Bounded blocking queue backed by a circular array.**

```
  ┌──────────────────────────────────┐
  │  Fixed-size circular array       │
  │  [A] [B] [C] [ ] [ ]            │
  │        ▲              ▲          │
  │       head           tail        │
  │                                  │
  │  SINGLE ReentrantLock            │
  │  (one lock for both put & take)  │
  └──────────────────────────────────┘
```

|Feature|Detail|
|---|---|
|**Bounded**|Capacity fixed at construction, cannot grow|
|**Locking**|Single `ReentrantLock` for both enqueue and dequeue|
|**Fairness**|Optional — `new ArrayBlockingQueue<>(cap, true)` for FIFO thread ordering|
|**Memory**|Low overhead (flat array, no node objects)|

> [!warning] Single Lock Bottleneck Since one lock guards both ends, producers and consumers **cannot operate concurrently**. Under high contention, this becomes a bottleneck. Use `LinkedBlockingQueue` for higher throughput.

```java
// Bounded queue with fair access
BlockingQueue<Integer> abq = new ArrayBlockingQueue<>(100, true);
```

---

## 5️⃣ LinkedBlockingQueue

> **Optionally-bounded blocking queue backed by linked nodes with two separate locks.**

```
  ┌──────────────────────────────────────────────┐
  │  Linked Nodes                                │
  │  [head] → [A] → [B] → [C] → [tail]           │  
  │    ▲                            ▲            │
  │  takeLock                    putLock         | 
  │  (dequeue lock)             (enqueue lock)   │
  │                                              │
  │  TWO separate ReentrantLocks                 │
  │  → producers and consumers work in parallel  │
  └──────────────────────────────────────────────┘
```

|Feature|Detail|
|---|---|
|**Bounded**|If capacity provided → bounded. Otherwise → `Integer.MAX_VALUE` (effectively unbounded)|
|**Locking**|**Two locks** — `putLock` and `takeLock` — separate for each end|
|**Throughput**|Higher than `ArrayBlockingQueue` under contention|
|**Memory**|Higher per-element (node objects with next pointers)|

```java
// Bounded (recommended — prevents memory exhaustion)
BlockingQueue<String> bounded = new LinkedBlockingQueue<>(1000);

// Unbounded (dangerous — can grow until OutOfMemoryError)
BlockingQueue<String> unbounded = new LinkedBlockingQueue<>();
```

> [!caution] Unbounded = Risky Without a capacity limit, a slow consumer lets the queue grow indefinitely. Always prefer setting an explicit capacity.

### ArrayBlockingQueue vs LinkedBlockingQueue

|Aspect|ArrayBlockingQueue|LinkedBlockingQueue|
|---|:-:|:-:|
|**Structure**|Circular array|Linked nodes|
|**Locks**|1 (single)|2 (put + take)|
|**Concurrency**|Lower (mutual exclusion)|Higher (independent ends)|
|**Memory**|Pre-allocated, compact|Per-node allocation|
|**Bounded**|Always (must specify)|Optional|
|**Best for**|Known small capacity, low contention|High producer-consumer throughput|

---

## 6️⃣ PriorityBlockingQueue

> **Unbounded, thread-safe priority queue** — blocking version of `PriorityQueue`.

```
                   Binary Heap (min-heap)
                         2
                       /   \
                      5     3        ← Thread-safe with ReentrantLock
                     / \             ← Unbounded (grows dynamically)
                    8   7            ← take() blocks when empty
                                     ← put() NEVER blocks (no capacity limit)
```

| Feature      | Detail                                                                  |
| ------------ | ----------------------------------------------------------------------- |
| **Bounded**  | ❌ Unbounded — grows like `PriorityQueue`                                |
| **Blocking** | `take()` blocks when empty. `put()` **never** blocks (always has space) |
| **Ordering** | Natural ordering or custom `Comparator`                                 |
| **Null**     | ❌ Not allowed                                                           |

```java
PriorityBlockingQueue<Integer> pbq = new PriorityBlockingQueue<>();
pbq.put(30);
pbq.put(10);
pbq.put(20);

pbq.take();  // 10 (smallest first)
pbq.take();  // 20
pbq.take();  // 30
```

---

## 7️⃣ SynchronousQueue

> **Zero-capacity queue** — every insert must wait for a corresponding remove, and vice versa.

```
  Producer                      Consumer
     │                              │
     │  put("X")                    │
     │  ─────── BLOCKS ──────►     │
     │                              │  take()
     │     ◄── HANDOFF ──►        │
     │  returns                     │  receives "X"
     │                              │

  No internal storage — direct handoff between threads.
```

|Feature|Detail|
|---|---|
|**Capacity**|**0** — cannot store even one element|
|**Behavior**|`put()` blocks until another thread calls `take()`, and vice versa|
|**Use case**|Direct thread-to-thread handoff, thread pool task queuing|
|**Fairness**|Optional — `new SynchronousQueue<>(true)` for FIFO thread ordering|
|**`peek()`**|Always returns `null` (nothing is ever "stored")|
|**`size()`**|Always returns `0`|

```java
SynchronousQueue<String> sq = new SynchronousQueue<>();

// Producer blocks until consumer takes
new Thread(() -> {
    try {
        sq.put("handoff-data");  // blocks here...
        System.out.println("Handed off!");
    } catch (InterruptedException e) { }
}).start();

// Consumer unblocks the producer
Thread.sleep(1000);
String data = sq.take();  // "handoff-data" — producer unblocks now
```

> [!info] Used Internally `Executors.newCachedThreadPool()` uses a `SynchronousQueue` — each submitted task is handed off directly to an available thread (or a new one is created).

---

## 8️⃣ DelayQueue

> **Unbounded blocking queue where elements become available only after their delay expires.**

### How It Works

```
  Elements ordered by remaining delay (least delay = head):

  ┌──────────┬──────────┬──────────┬──────────┐
  │ Task A   │ Task B   │ Task C   │ Task D   │
  │ delay:0s │ delay:3s │ delay:5s │ delay:10s│
  │ READY ✅ │ waiting  │ waiting  │ waiting  │
  └──────────┴──────────┴──────────┴──────────┘
       ▲
      head (only this can be taken)

  take() → blocks until head element's delay expires
  poll() → returns null if head isn't expired yet
```

### Elements Must Implement `Delayed`

```java
class ScheduledTask implements Delayed {
    private final String name;
    private final long executeAt;  // absolute time in ms

    public ScheduledTask(String name, long delayMs) {
        this.name = name;
        this.executeAt = System.currentTimeMillis() + delayMs;
    }

    @Override
    public long getDelay(TimeUnit unit) {
        long remaining = executeAt - System.currentTimeMillis();
        return unit.convert(remaining, TimeUnit.MILLISECONDS);
    }

    @Override
    public int compareTo(Delayed other) {
        return Long.compare(
            this.getDelay(TimeUnit.MILLISECONDS),
            other.getDelay(TimeUnit.MILLISECONDS)
        );
    }
}
```

### Example — Task Scheduler

```java
DelayQueue<ScheduledTask> scheduler = new DelayQueue<>();

scheduler.put(new ScheduledTask("Send email",     5000));  // 5s delay
scheduler.put(new ScheduledTask("Generate report", 2000)); // 2s delay
scheduler.put(new ScheduledTask("Cleanup temp",   10000)); // 10s delay

// Consumer — tasks fire in delay order
while (!scheduler.isEmpty()) {
    ScheduledTask task = scheduler.take();  // blocks until delay expires
    System.out.println("Executing: " + task.name);
}
// Output order: Generate report → Send email → Cleanup temp
```

> [!tip] Use Cases
> 
> - **Task schedulers** — execute jobs after a specified delay
> - **Cache expiration** — auto-evict entries after TTL
> - **Rate limiting** — release permits after cooldown periods
> - **Retry mechanisms** — requeue failed tasks with increasing delays

---

## 9️⃣ ConcurrentLinkedQueue

> **Non-blocking, thread-safe FIFO queue** — lock-free via CAS.

```
  ┌──────┐    ┌──────┐    ┌──────┐    ┌──────┐
  │  A   │───→│  B   │───→│  C   │───→│ null │
  └──────┘    └──────┘    └──────┘    └──────┘
     ▲                                    ▲
    head                                tail

  No locks — uses Compare-And-Swap (CAS) for thread safety
  offer() and poll() never block
```

|Feature|Detail|
|---|---|
|**Blocking**|❌ Never blocks — returns `null`/`false` instead|
|**Thread safety**|CAS-based (lock-free)|
|**Bounded**|❌ Unbounded|
|**`size()`**|⚠️ O(n) — traverses the entire list (not a constant-time field)|
|**Best for**|High-throughput scenarios where blocking is unacceptable|

### CAS Approach

```
Thread A: offer("D")

  1. Read tail → points to node C
  2. CAS: "if C.next is still null, set C.next = D"
     ├── Success → update tail to D ✅
     └── Failure → another thread added first → retry with new tail
```

```java
ConcurrentLinkedQueue<String> clq = new ConcurrentLinkedQueue<>();
clq.offer("A");
clq.offer("B");
clq.poll();     // "A" (no blocking, returns null if empty)
clq.peek();     // "B"
```

### When to Use: Blocking vs Non-Blocking

|Need|Use|
|---|---|
|Producer must wait when queue is full|`BlockingQueue` (`put`/`take`)|
|Consumer must wait when queue is empty|`BlockingQueue` (`put`/`take`)|
|Neither should ever block|`ConcurrentLinkedQueue` (`offer`/`poll`)|
|Backpressure / bounded capacity|`ArrayBlockingQueue` or `LinkedBlockingQueue`|

---

## 🔟 ConcurrentLinkedDeque

> **Non-blocking, thread-safe double-ended queue** — lock-free via CAS.

```
  null ◄── [A] ◄══► [B] ◄══► [C] ──► null
            ▲                   ▲
           head                tail

  offerFirst / pollFirst ←── head end
  offerLast  / pollLast  ←── tail end

  All operations lock-free (CAS)
```

|Feature|Detail|
|---|---|
|**Blocking**|❌ Never blocks|
|**Thread safety**|CAS-based (lock-free)|
|**Bounded**|❌ Unbounded|
|**Use case**|Concurrent work-stealing algorithms (e.g., `ForkJoinPool`)|

```java
ConcurrentLinkedDeque<String> cld = new ConcurrentLinkedDeque<>();
cld.offerFirst("A");
cld.offerLast("B");
cld.offerFirst("Z");     // [Z, A, B]

cld.pollFirst();          // "Z"
cld.pollLast();           // "B"
```

---

## 🧠 Quick Decision Guide

```
Do you need thread safety?
│
├── NO
│   ├── Need priority ordering?  → PriorityQueue
│   ├── Need double-ended?       → ArrayDeque ✅
│   └── Simple FIFO?             → ArrayDeque ✅ (or LinkedList)
│
└── YES
    ├── Need blocking (producer-consumer)?
    │   ├── Fixed capacity, low contention   → ArrayBlockingQueue
    │   ├── High throughput, two-lock design  → LinkedBlockingQueue
    │   ├── Priority ordering                 → PriorityBlockingQueue
    │   ├── Direct handoff, zero storage      → SynchronousQueue
    │   ├── Time-delayed elements             → DelayQueue
    │   └── Double-ended blocking             → LinkedBlockingDeque
    │
    └── Non-blocking (lock-free)?
        ├── FIFO                              → ConcurrentLinkedQueue
        └── Double-ended                      → ConcurrentLinkedDeque
```

---

## 📌 One-Line Summary

|Class|One-Liner|
|---|---|
|**PriorityQueue**|Min-heap ordered by priority, not FIFO, not thread-safe|
|**ArrayDeque**|Circular array, fastest stack/queue, no nulls, not thread-safe|
|**LinkedList**|Doubly-linked, implements both `List` and `Deque`, allows nulls|
|**ArrayBlockingQueue**|Bounded circular array, single lock, fair ordering option|
|**LinkedBlockingQueue**|Optionally-bounded linked nodes, two locks, higher concurrency|
|**PriorityBlockingQueue**|Unbounded thread-safe min-heap, `take()` blocks, `put()` never blocks|
|**SynchronousQueue**|Zero capacity, direct thread-to-thread handoff|
|**DelayQueue**|Elements available only after their delay expires, unbounded|
|**ConcurrentLinkedQueue**|Lock-free FIFO via CAS, never blocks, unbounded|
|**ConcurrentLinkedDeque**|Lock-free double-ended via CAS, never blocks, unbounded|

---

## 📊 Master Comparison Table

|Implementation|Ordered|Bounded|Blocking|Thread-Safe|Null|Locks|
|---|:-:|:-:|:-:|:-:|:-:|:-:|
|PriorityQueue|Priority|❌|❌|❌|❌|—|
|ArrayDeque|FIFO/LIFO|❌|❌|❌|❌|—|
|ArrayBlockingQueue|FIFO|✅|✅|✅|❌|1|
|LinkedBlockingQueue|FIFO|Optional|✅|✅|❌|2|
|PriorityBlockingQueue|Priority|❌|Partial|✅|❌|1|
|SynchronousQueue|FIFO|0 cap|✅|✅|❌|—|
|DelayQueue|Delay|❌|✅|✅|❌|1|
|ConcurrentLinkedQueue|FIFO|❌|❌|✅ (CAS)|❌|0|
|ConcurrentLinkedDeque|FIFO/LIFO|❌|❌|✅ (CAS)|❌|0|

---

#quick-recap #java-collections #interview-prep