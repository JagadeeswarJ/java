
#java #collections #list #data-structures

---

## What is `List`?

`List<E>` is an **ordered collection** (sequence) under `java.util` that:

- ✅ Maintains **insertion order**
- ✅ Allows **duplicate** elements
- ✅ Allows **null** elements (except `CopyOnWriteArrayList` in some edge cases)
- ✅ Supports **zero-based indexing**

```
         Collection<E>
              │
           List<E>
     ┌────┬──┴───┬──────────────┐
 ArrayList  LinkedList  Vector  CopyOnWriteArrayList
                          │
                        Stack
```

---

## Common `List` Methods

```java
list.size()              // number of elements
list.get(i)              // element at index i
list.set(i, e)           // replace element at index i
list.add(e)              // append to end
list.add(i, e)           // insert at index i
list.remove(i)           // remove by index → returns removed element
list.remove(obj)         // remove first occurrence → returns boolean
list.contains(obj)       // true if present
list.isEmpty()           // true if size == 0
list.clear()             // remove all
list.indexOf(obj)        // first index, or -1
list.lastIndexOf(obj)    // last index, or -1
list.removeIf(predicate) // remove matching elements
list.removeAll(col)      // remove all found in given collection
list.subList(from, to)   // view of a portion (inclusive, exclusive)
```

---

## 1️⃣ ArrayList

> **Resizable array** — best for random access and iteration.

### Internal Working

- Backed by a plain `Object[]` array.
- **Default capacity:** `10` (allocated on first `add`, not at construction).
- **Growth formula:** `newCapacity = oldCapacity + (oldCapacity >> 1)` → **1.5×**
- When capacity is full → allocates a new array → copies elements via `Arrays.copyOf()`.

```
Initial:    [ _ _ _ _ _ _ _ _ _ _ ]   capacity = 10, size = 0
After 10:   [1 2 3 4 5 6 7 8 9 10]   capacity = 10, size = 10
After 11:   [1 2 3 4 5 6 7 8 9 10 11 _ _ _ _]  capacity = 15, size = 11
                                                  (grew by 1.5×)
```

### Performance

|Operation|Time Complexity|Why|
|---|:-:|---|
|`get(i)` / `set(i, e)`|**O(1)**|Direct index into the array|
|`add(e)` (end)|**O(1)** amortized|Occasional resize, but rare|
|`add(i, e)` (middle)|**O(n)**|Shifts all elements after index `i`|
|`remove(i)`|**O(n)**|Shifts elements to fill the gap|
|`contains(o)`|**O(n)**|Linear scan|

### Example

```java
ArrayList<String> fruits = new ArrayList<>();
fruits.add("Apple");
fruits.add("Banana");
fruits.add("Apple");       // duplicates allowed
fruits.add(null);          // null allowed
fruits.add(1, "Mango");   // insert at index 1

System.out.println(fruits);       // [Apple, Mango, Banana, Apple, null]
System.out.println(fruits.get(1)); // Mango

fruits.removeIf(f -> f == null);  // remove all nulls
```

> [!warning] Not Synchronized `ArrayList` is **not thread-safe**. For concurrent access, use `Collections.synchronizedList()` or `CopyOnWriteArrayList`.

### Creating Fixed / Unmodifiable Lists

```java
// Fixed-size list (can replace, CANNOT add/remove)
List<String> fixed = Arrays.asList("A", "B", "C");
fixed.set(0, "Z");    // ✅ works
fixed.add("D");       // ❌ UnsupportedOperationException

// Fully unmodifiable (no modifications at all)
List<String> immutable = List.of("A", "B", "C");
immutable.set(0, "Z"); // ❌ UnsupportedOperationException
immutable.add("D");    // ❌ UnsupportedOperationException
```

|Factory Method|Mutable?|Nulls?|Resizable?|
|---|:-:|:-:|:-:|
|`new ArrayList<>()`|✅|✅|✅|
|`Arrays.asList(...)`|Replace only|✅|❌|
|`List.of(...)`|❌|❌|❌|
|`List.copyOf(...)`|❌|❌|❌|

---

## 2️⃣ LinkedList

> **Doubly-linked list** — best for frequent insertions and deletions.

### Internal Working

Each element is stored in a **Node** with three fields:

```
         ┌──────┐     ┌──────┐     ┌──────┐
null ◄── │ prev │◄────│ prev │◄────│ prev │
         │ data │     │ data │     │ data │
         │ next │────►│ next │────►│ next │──► null
         └──────┘     └──────┘     └──────┘
          first                      last
```

- No initial capacity concept — nodes are created on demand.
- Implements both `List<E>` and `Deque<E>` (can be used as a queue or stack).

### Performance

|Operation|Time Complexity|Why|
|---|:-:|---|
|`get(i)`|**O(n)**|Must traverse from `first` or `last`|
|`add(e)` (end)|**O(1)**|Update `last.next` pointer|
|`addFirst(e)` / `addLast(e)`|**O(1)**|Direct pointer update|
|`add(i, e)` (middle)|**O(n)** traversal + **O(1)** insert|Find the node, then relink|
|`remove(i)`|**O(n)** traversal + **O(1)** unlink|No shifting, just pointer update|
|`contains(o)`|**O(n)**|Linear scan|

### Example

```java
LinkedList<String> tasks = new LinkedList<>();
tasks.add("Task B");
tasks.addFirst("Task A");     // [Task A, Task B]
tasks.addLast("Task C");      // [Task A, Task B, Task C]

String first = tasks.getFirst();  // Task A
String last  = tasks.getLast();   // Task C

tasks.removeFirst();              // [Task B, Task C]
```

> [!tip] ArrayList vs LinkedList
> 
> |Scenario|Prefer|
> |---|---|
> |Frequent `get(i)` / random access|`ArrayList`|
> |Frequent insert/delete at **ends**|`LinkedList`|
> |Frequent insert/delete in **middle** (with iterator)|`LinkedList`|
> |Memory-sensitive (less overhead)|`ArrayList`|
> |Use as Queue or Deque|`LinkedList`|

### Memory Overhead

Each `LinkedList` node stores **three references** (prev, data, next) plus object header overhead. An `ArrayList` stores just one reference per element in a contiguous array. For large lists, `LinkedList` can use **~3–4× more memory**.

---

## 3️⃣ Vector

> **Legacy synchronized dynamic array** — mostly replaced by `ArrayList`.

### Key Points

- Introduced in **JDK 1.0**, retrofitted to implement `List` in Java 1.2.
- **Every method is `synchronized`** → thread-safe but slow.
- **Growth formula:** `newCapacity = oldCapacity * 2` (doubles), unless `capacityIncrement` is set.
- You can read and set capacity directly via `capacity()` and `ensureCapacity()`.

### Example

```java
Vector<Integer> vector = new Vector<>(5);       // initial capacity = 5
System.out.println(vector.capacity());           // 5

vector.add(1); vector.add(2); vector.add(3);
vector.add(4); vector.add(5); vector.add(6);    // triggers resize

System.out.println(vector.capacity());           // 10 (doubled)

// With custom increment
Vector<Integer> v2 = new Vector<>(5, 3);         // capacity=5, increment=3
// When full, grows to 8, then 11, then 14...
```

### Vector vs ArrayList

|Aspect|Vector|ArrayList|
|---|---|---|
|**Synchronization**|Every method `synchronized`|Not synchronized|
|**Growth**|2× (or custom increment)|1.5×|
|**Performance**|Slower (lock overhead)|Faster|
|**Legacy**|Since JDK 1.0|Since JDK 1.2|
|**Use today?**|Rarely — prefer `ArrayList` + external sync|✅ Default choice|

> [!caution] Avoid in New Code Synchronizing every method individually doesn't guarantee compound-operation safety. Use `ArrayList` with `Collections.synchronizedList()` or `CopyOnWriteArrayList` for actual thread-safe needs.

---

## 4️⃣ Stack

> **LIFO (Last-In-First-Out)** data structure — subclass of `Vector`.

### Core Operations

```java
Stack<Integer> stack = new Stack<>();

stack.push(10);       // [10]
stack.push(20);       // [10, 20]
stack.push(30);       // [10, 20, 30]

stack.peek();         // 30  (view top, don't remove)
stack.pop();          // 30  (remove and return top)  → [10, 20]
stack.empty();        // false
stack.search(10);     // 2   (1-based position from top)
```

```
  push(30)       peek()        pop()
          │         │             │
          ▼         ▼             ▼
       ┌─────┐  ┌─────┐      ┌─────┐
       │ 30  │  │ 30  │ ←──  │     │
       ├─────┤  ├─────┤      ├─────┤
       │ 20  │  │ 20  │      │ 20  │ ← new top
       ├─────┤  ├─────┤      ├─────┤
       │ 10  │  │ 10  │      │ 10  │
       └─────┘  └─────┘      └─────┘
```

> [!warning] Stack is Legacy `Stack` extends `Vector`, meaning it inherits all `Vector` and `List` methods — you can `get(0)`, `remove(1)`, etc., which **breaks the LIFO contract**. Modern alternatives:
> 
> ```java
> // Preferred: Deque as a stack
> Deque<Integer> stack = new ArrayDeque<>();
> stack.push(10);
> stack.pop();
> stack.peek();
> ```
> 
> `ArrayDeque` is faster (no synchronization), has no legacy baggage, and enforces stack/queue discipline.

---

## 5️⃣ CopyOnWriteArrayList

> **Thread-safe ArrayList for read-heavy concurrent scenarios.**

### How It Works

- Lives in `java.util.concurrent` package.
- Every **write operation** (`add`, `set`, `remove`) creates a **fresh copy** of the entire internal array.
- **Read operations** (`get`, `contains`, iteration) work on the current snapshot — **no locking needed**.
- Iterators reflect the state at the time of their creation — they are **snapshot iterators**.

```
Thread A reads:      [ A, B, C ]  ← current array (no lock)

Thread B adds "D":   [ A, B, C ]  ← old array (Thread A still reads this)
                     [ A, B, C, D ] ← new array (swapped in atomically)

Thread A's iterator still sees [A, B, C] — no ConcurrentModificationException
```

### Example

```java
CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>();
list.add("A");
list.add("B");
list.add("C");

// Safe to iterate and "modify" — iterator sees a snapshot
for (String s : list) {
    if (s.equals("B")) {
        list.remove(s);   // ✅ No ConcurrentModificationException
    }
}
// Note: the iterator still sees "B" in its snapshot,
// but the underlying list has already removed it.

System.out.println(list);  // [A, C]
```

> [!important] When to Use
> 
> |Scenario|Use?|
> |---|:-:|
> |Reads vastly outnumber writes|✅ Perfect fit|
> |Frequent writes / large list|❌ Expensive (copies entire array each time)|
> |Need real-time iterator consistency|❌ Iterators are snapshots|
> |Replacement for `Vector`|✅ Better concurrent alternative|

### CopyOnWriteArrayList vs ArrayList vs Vector

|Feature|ArrayList|Vector|CopyOnWriteArrayList|
|---|:-:|:-:|:-:|
|Thread-safe|❌|✅ (method-level sync)|✅ (copy-on-write)|
|Read performance|Fast|Slower (lock)|Fast (no lock)|
|Write performance|Fast|Slower (lock)|Slow (array copy)|
|Iterator safety|Fail-fast|Fail-fast|Snapshot (safe)|
|Best for|Single-threaded|Legacy code|Read-heavy concurrency|

---

## 🔄 Iteration Methods

All `List` implementations support these iteration styles:

```java
List<String> list = new ArrayList<>(List.of("A", "B", "C"));

// 1. Classic for loop
for (int i = 0; i < list.size(); i++) {
    System.out.println(list.get(i));
}

// 2. Enhanced for-each
for (String s : list) {
    System.out.println(s);
}

// 3. Iterator (safe removal during iteration)
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    if (s.equals("B")) it.remove();  // ✅ safe
}

// 4. ListIterator (bidirectional, can add/set during iteration)
ListIterator<String> lit = list.listIterator();
while (lit.hasNext()) {
    String s = lit.next();
    if (s.equals("A")) lit.set("Z");   // replace
    if (s.equals("C")) lit.add("D");   // insert after
}

// 5. forEach + lambda
list.forEach(s -> System.out.println(s));

// 6. Stream API
list.stream()
    .filter(s -> s.startsWith("A"))
    .forEach(System.out::println);
```

> [!tip] Fail-Fast vs Fail-Safe
> 
> |Type|Behavior|Used By|
> |---|---|---|
> |**Fail-fast**|Throws `ConcurrentModificationException` if the list is modified during iteration (outside the iterator)|`ArrayList`, `LinkedList`, `Vector`|
> |**Fail-safe (snapshot)**|Iterates over a copy — no exception|`CopyOnWriteArrayList`|

---

## 🧠 Quick Decision Guide

```
Do you need thread safety?
├── No  → Is random access important?
│         ├── Yes → ArrayList ✅
│         └── No  → Frequent insert/delete at ends? → LinkedList
└── Yes → Are reads >> writes?
          ├── Yes → CopyOnWriteArrayList ✅
          └── No  → Collections.synchronizedList(new ArrayList<>())
                    (or consider ConcurrentLinkedDeque for queue patterns)

⚠️ Avoid Vector and Stack in new code — they are legacy.
```

---

## 📌 One-Line Summary

|Class|One-Liner|
|---|---|
|**ArrayList**|Resizable array, fast random access, not synchronized|
|**LinkedList**|Doubly-linked nodes, fast insert/delete, slow random access|
|**Vector**|Legacy synchronized ArrayList — avoid in new code|
|**Stack**|Legacy LIFO on top of Vector — use `ArrayDeque` instead|
|**CopyOnWriteArrayList**|Clones array on every write — ideal for read-heavy concurrency|

---

#quick-recap #java-collections #interview-prep