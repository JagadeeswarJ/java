
#java #collections #set #data-structures

---

## What is `Set`?

`Set<E>` is a collection that stores **unique elements** — no duplicates allowed. It models the mathematical set abstraction.

- ✅ **No duplicates** (determined by `equals()` and `hashCode()`)
- ✅ Implements `Collection<E>` — shares methods with `List`
- ❌ No index-based access (`get(i)` doesn't exist)
- ⚠️ At most **one `null`** element (implementation-dependent)

---

## Set Hierarchy

```
                  Collection<E>
                       │
                    Set<E>
        ┌──────────┬───┴────┬──────────────────┐
    HashSet    SortedSet   CopyOnWriteArraySet  EnumSet
       │          │
  LinkedHashSet   NavigableSet
                  │
               TreeSet

  Concurrent:
     ├── ConcurrentSkipListSet
     └── Collections.synchronizedSet(set)  (wrapper)
```

---

## Common `Set` Methods

Since `Set` extends `Collection`, it shares the same core API — but with uniqueness enforced.

```java
set.add(e)              // true if added, false if duplicate
set.remove(o)           // true if removed
set.contains(o)         // true if present
set.size()              // number of elements
set.isEmpty()           // true if empty
set.clear()             // remove all
set.addAll(collection)  // union — adds all unique elements
set.retainAll(collection) // intersection — keeps only common elements
set.removeAll(collection) // difference — removes all found in collection
set.containsAll(collection) // true if all elements present (subset check)
set.removeIf(predicate) // remove matching elements
set.toArray()           // convert to Object[]
set.stream()            // Stream<E> for functional operations
```

### Set as Mathematical Operations

```java
Set<Integer> a = new HashSet<>(Set.of(1, 2, 3, 4));
Set<Integer> b = new HashSet<>(Set.of(3, 4, 5, 6));

// Union: {1, 2, 3, 4, 5, 6}
Set<Integer> union = new HashSet<>(a);
union.addAll(b);

// Intersection: {3, 4}
Set<Integer> intersection = new HashSet<>(a);
intersection.retainAll(b);

// Difference (A - B): {1, 2}
Set<Integer> difference = new HashSet<>(a);
difference.removeAll(b);

// Symmetric Difference (in A or B but not both): {1, 2, 5, 6}
Set<Integer> symDiff = new HashSet<>(union);
symDiff.removeAll(intersection);
```

```
  A = {1, 2, 3, 4}       B = {3, 4, 5, 6}

  Union:           ┌─────────────────────┐
                   │ 1  2 ┃ 3  4 ┃ 5  6  │
                   └──────┸──────┸────────┘

  Intersection:          ┃ 3  4 ┃

  A - B:           ┃ 1  2 ┃

  Symmetric Diff:  ┃ 1  2 ┃      ┃ 5  6 ┃
```

---

## 1️⃣ HashSet

> **Unordered, backed by a `HashMap`** — the default choice for uniqueness.

### Internal Working

A `HashSet` is literally a `HashMap` where every element is stored as a **key**, and the value is a shared dummy constant.

```java
// Simplified internal source code of HashSet
public class HashSet<E> {
    private transient HashMap<E, Object> map;
    private static final Object PRESENT = new Object();  // dummy value

    public boolean add(E e) {
        return map.put(e, PRESENT) == null;  // true if key was new
    }

    public boolean contains(Object o) {
        return map.containsKey(o);
    }

    public boolean remove(Object o) {
        return map.remove(o) == PRESENT;
    }
}
```

```
  HashSet<String>: {"Alice", "Bob", "Charlie"}

  Internally stored as HashMap:

  Bucket Array (Node<K,V>[])
  ┌───────┐
  0│  null  │
  ├───────┤
  2│  ──────┼──→ ["Bob"    : PRESENT]
  ├───────┤
  5│  ──────┼──→ ["Alice"  : PRESENT]
  ├───────┤
  9│  ──────┼──→ ["Charlie": PRESENT]
  ├───────┤
  └───────┘

  Same hashing, same collision handling (LinkedList → Red-Black Tree),
  same resizing (capacity × 2 at 0.75 load factor) as HashMap.
```

### Characteristics

|Feature|Detail|
|---|---|
|**Ordering**|❌ None guaranteed|
|**Null**|✅ One null allowed|
|**Thread-safe**|❌|
|**Default capacity**|16 (inherited from HashMap)|
|**Load factor**|0.75 (inherited from HashMap)|
|**Duplicate check**|`hashCode()` → bucket lookup → `equals()` comparison|

### Time Complexity

|Operation|Average|Worst (collisions)|
|---|:-:|:-:|
|`add(e)`|O(1)|O(log n)|
|`remove(o)`|O(1)|O(log n)|
|`contains(o)`|O(1)|O(log n)|
|Iteration|O(n + capacity)|—|

> [!warning] Iteration Cost Iterating a `HashSet` traverses all buckets including empty ones. A large capacity with few elements = wasted iteration. Use an appropriate initial capacity or `LinkedHashSet` if iteration performance matters.

### Example

```java
HashSet<String> fruits = new HashSet<>();
fruits.add("Apple");
fruits.add("Banana");
fruits.add("Apple");      // returns false — duplicate ignored
fruits.add(null);         // null allowed

System.out.println(fruits.size());      // 3 (Apple, Banana, null)
System.out.println(fruits.contains("Banana")); // true

fruits.remove("Banana");
```

### The `hashCode()` / `equals()` Contract (Critical)

For `HashSet` to work correctly with custom objects, **both methods must be overridden**:

```java
class Student {
    String id;
    String name;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Student s)) return false;
        return Objects.equals(id, s.id);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }
}

HashSet<Student> students = new HashSet<>();
students.add(new Student("101", "Alice"));
students.add(new Student("101", "Alice"));  // duplicate — ignored ✅

// WITHOUT overriding equals/hashCode:
// Both would be added (different object references = different hash)
```

> [!caution] The Rule
> 
> - `equals()` returns `true` → `hashCode()` **must** be the same
> - `hashCode()` is the same → `equals()` **may or may not** be true
> - Breaking this → duplicates silently enter the set, `contains()` fails to find elements

---

## 2️⃣ LinkedHashSet

> **HashSet + insertion order** — backed by a `LinkedHashMap`.

### Internal Working

Every entry maintains doubly-linked pointers preserving the order elements were added:

```
  Bucket array (same as HashSet/HashMap)
  ┌───┐
  2│ ──┼──→ [Bob : PRESENT]
  ├───┤
  5│ ──┼──→ [Alice : PRESENT]
  ├───┤
  9│ ──┼──→ [Charlie : PRESENT]
  └───┘

  Doubly-linked list (insertion order):
  head → [Alice] ═══► [Bob] ═══► [Charlie] ← tail
         (added 1st)  (added 2nd) (added 3rd)

  Iteration follows the linked list, NOT the bucket order.
```

|Feature|HashSet|LinkedHashSet|
|---|:-:|:-:|
|**Ordering**|None|Insertion order ✅|
|**Backed by**|`HashMap`|`LinkedHashMap`|
|**Memory**|Lower|Slightly higher (two extra pointers per entry)|
|**Iteration**|Unpredictable order, O(n + capacity)|Insertion order, O(n)|
|**Performance**|Marginally faster|Marginally slower (pointer maintenance)|

### Example

```java
LinkedHashSet<String> colors = new LinkedHashSet<>();
colors.add("Red");
colors.add("Green");
colors.add("Blue");
colors.add("Red");    // duplicate ignored, order unchanged

System.out.println(colors);  // [Red, Green, Blue] — insertion order preserved

for (String c : colors) {
    System.out.print(c + " ");  // Red Green Blue — guaranteed order
}
```

> [!tip] When to Choose LinkedHashSet
> 
> - You need uniqueness **and** predictable iteration order
> - You're converting a list to remove duplicates but want to **preserve original order**
> 
> ```java
> List<String> withDupes = List.of("B", "A", "C", "A", "B");
> Set<String> unique = new LinkedHashSet<>(withDupes);
> // [B, A, C] — duplicates removed, order preserved
> ```

---

## 3️⃣ TreeSet (SortedSet / NavigableSet)

> **Sorted set backed by a `TreeMap`** — elements always in natural or custom order.

### Hierarchy

```
SortedSet<E>         ← sorted, basic range operations
    │
NavigableSet<E>      ← adds navigation (lower, floor, ceiling, higher)
    │
TreeSet<E>           ← concrete implementation (Red-Black Tree via TreeMap)
```

### Internal Working

`TreeSet` is to `TreeMap` what `HashSet` is to `HashMap` — a wrapper.

```java
// Simplified internals
public class TreeSet<E> {
    private transient NavigableMap<E, Object> map;
    private static final Object PRESENT = new Object();

    public TreeSet() {
        this.map = new TreeMap<>();  // backed by TreeMap
    }

    public boolean add(E e) {
        return map.put(e, PRESENT) == null;
    }
}
```

```
  TreeSet<Integer>: {20, 10, 40, 30, 50}

  Stored as Red-Black Tree:
                   [30:black]
                  /           \
           [10:red]          [40:red]
                \                 \
              [20:black]       [50:black]

  Iteration (in-order traversal): 10, 20, 30, 40, 50  ← always sorted
```

### Time Complexity

|Operation|Time|Notes|
|---|:-:|---|
|`add(e)`|O(log n)|Tree insertion + rebalancing|
|`remove(o)`|O(log n)|Tree deletion + rebalancing|
|`contains(o)`|O(log n)|Tree traversal|
|`first()` / `last()`|O(log n)|Leftmost / rightmost node|

### SortedSet Methods

```java
SortedSet<Integer> ss = new TreeSet<>(Set.of(10, 20, 30, 40, 50));

ss.first();              // 10  (smallest)
ss.last();               // 50  (largest)
ss.headSet(30);          // [10, 20]       (elements < 30)
ss.tailSet(30);          // [30, 40, 50]   (elements >= 30)
ss.subSet(20, 40);       // [20, 30]       (from inclusive, to exclusive)
```

### NavigableSet Methods (Extra Power)

```java
NavigableSet<Integer> ns = new TreeSet<>(Set.of(10, 20, 30, 40, 50));

ns.lower(30);            // 20   (strictly less than)
ns.floor(30);            // 30   (less than or equal)
ns.ceiling(25);          // 30   (greater than or equal)
ns.higher(30);           // 40   (strictly greater than)

ns.descendingSet();      // [50, 40, 30, 20, 10]
ns.pollFirst();          // 10   (removes and returns smallest)
ns.pollLast();           // 50   (removes and returns largest)

// Descending iterator
Iterator<Integer> descIt = ns.descendingIterator();
```

### Custom Ordering

```java
// Natural order (ascending)
TreeSet<String> asc = new TreeSet<>();  // A, B, C...

// Reverse order
TreeSet<String> desc = new TreeSet<>(Comparator.reverseOrder());  // Z, Y, X...

// Custom: sort strings by length, then alphabetically
TreeSet<String> custom = new TreeSet<>(
    Comparator.comparingInt(String::length)
              .thenComparing(Comparator.naturalOrder())
);
custom.addAll(Set.of("fig", "apple", "kiwi", "banana"));
// [fig] → [kiwi] → [apple] → [banana]  (by length, then alpha)
```

> [!warning] Key Must Be Comparable Elements must implement `Comparable<T>`, or you must pass a `Comparator<T>` to the constructor. Otherwise → `ClassCastException` at the first `add()`.

> [!caution] Null Elements `TreeSet` does **not** allow `null` — it needs to compare every element, and `compareTo(null)` throws `NullPointerException`.

### Example

```java
TreeSet<Integer> scores = new TreeSet<>();
scores.add(85);
scores.add(92);
scores.add(78);
scores.add(92);   // duplicate ignored

System.out.println(scores);         // [78, 85, 92] — sorted
System.out.println(scores.first()); // 78
System.out.println(scores.last());  // 92

// Range query: scores between 80 and 90
System.out.println(scores.subSet(80, true, 90, true));  // [85]
```

---

## 4️⃣ EnumSet

> **Specialized set for enum types** — extremely compact and fast using bit vectors.

### Internal Working

Internally uses a `long` bitmask (or `long[]` for enums with >64 constants). Each enum constant corresponds to a single bit.

```java
enum Permission { READ, WRITE, EXECUTE, DELETE }

EnumSet<Permission> perms = EnumSet.of(Permission.READ, Permission.EXECUTE);
```

```
  Permission ordinals:  READ=0  WRITE=1  EXECUTE=2  DELETE=3

  Internal bitmask:     0 b 0 1 0 1
                            │ │ │ │
                            │ │ │ └─ READ    (bit 0) = 1 ✅
                            │ │ └── WRITE   (bit 1) = 0 ❌
                            │ └─── EXECUTE (bit 2) = 1 ✅
                            └──── DELETE   (bit 3) = 0 ❌

  add(WRITE):           0 b 0 1 1 1   (flip bit 1 to 1)
  contains(DELETE):     check bit 3 → 0 → false
  remove(READ):         0 b 0 1 1 0   (flip bit 0 to 0)
```

|Operation|Time|How|
|---|:-:|---|
|`add(e)`|O(1)|Single bitwise OR|
|`remove(e)`|O(1)|Single bitwise AND with complement|
|`contains(e)`|O(1)|Single bitwise AND|
|Iteration|O(n)|Scan bits (n = number of enum constants)|

### Factory Methods

```java
EnumSet<Permission> none   = EnumSet.noneOf(Permission.class);   // empty set
EnumSet<Permission> all    = EnumSet.allOf(Permission.class);    // all constants
EnumSet<Permission> some   = EnumSet.of(Permission.READ, Permission.WRITE);
EnumSet<Permission> range  = EnumSet.range(Permission.READ, Permission.EXECUTE);
                                                                 // READ, WRITE, EXECUTE
EnumSet<Permission> complement = EnumSet.complementOf(some);     // EXECUTE, DELETE
```

> [!tip] Always Use EnumSet for Enum Elements `EnumSet` outperforms `HashSet` by orders of magnitude for enum types — bit operations vs hashing. There's no reason to use `HashSet<MyEnum>`.

---

## 5️⃣ CopyOnWriteArraySet

> **Thread-safe set backed by `CopyOnWriteArrayList`** — for small, read-heavy concurrent sets.

### Internal Working

```java
// Simplified internals
public class CopyOnWriteArraySet<E> {
    private final CopyOnWriteArrayList<E> al;

    public boolean add(E e) {
        return al.addIfAbsent(e);  // linear scan for uniqueness, then copy
    }
}
```

```
Thread A reads:     [Apple, Banana, Cherry]  ← snapshot (no lock)

Thread B adds "Date":
  1. Lock acquired
  2. Copy array: [Apple, Banana, Cherry, Date]  ← new array
  3. Swap reference atomically
  4. Lock released

Thread A's iterator still sees [Apple, Banana, Cherry] — snapshot, no exception
```

|Feature|Detail|
|---|---|
|**Thread-safe**|✅ Copy-on-write semantics|
|**Duplicate check**|Linear scan O(n) on every `add()` — not hashing|
|**Write cost**|O(n) — copies entire array|
|**Read cost**|O(1) for `contains` (but linear scan, not hash-based)|
|**Iterator**|Snapshot — never throws `ConcurrentModificationException`|
|**Null**|✅ Allowed|

> [!warning] Performance Characteristics
> 
> - **`add()` is O(n)** — scans for duplicates + copies array
> - **`contains()` is O(n)** — linear scan, NOT hash-based
> - Suitable only for **small sets** with **rare writes and frequent reads**
> - For larger concurrent sets, prefer `ConcurrentHashMap.newKeySet()` or `ConcurrentSkipListSet`

```java
CopyOnWriteArraySet<String> set = new CopyOnWriteArraySet<>();
set.add("A");
set.add("B");
set.add("A");  // ignored — duplicate

// Safe concurrent iteration
for (String s : set) {
    set.add("C");  // ✅ No ConcurrentModificationException
                    // but iterator won't see "C" (snapshot)
}
```

---

## 6️⃣ ConcurrentSkipListSet

> **Thread-safe sorted set** — the concurrent version of `TreeSet`, backed by `ConcurrentSkipListMap`.

### Internal Working

```
  Skip List Structure:

  Level 3:  HEAD ────────────────────→ 40 ──────────→ null
  Level 2:  HEAD ──────→ 15 ────────→ 40 ──────────→ null
  Level 1:  HEAD ──→ 7 → 15 → 25 ──→ 40 ──→ 55 ──→ null
  Level 0:  HEAD → 3 → 7 → 10 → 15 → 20 → 25 → 40 → 50 → 55 → null

  Search for 25:
    Level 3: HEAD → 40 (overshoot) → drop down
    Level 2: HEAD → 15 → 40 (overshoot) → drop down
    Level 1: 15 → 25 ✅ Found!

  All operations: O(log n) average
  Thread safety: CAS (lock-free)
```

|Feature|TreeSet|ConcurrentSkipListSet|
|---|:-:|:-:|
|**Thread-safe**|❌|✅ (lock-free CAS)|
|**Ordering**|Sorted|Sorted|
|**Null**|❌|❌|
|**Structure**|Red-Black Tree|Skip List|
|**Performance**|O(log n)|O(log n) average|
|**Iterator**|Fail-fast|Weakly consistent|

### ConcurrentSkipListSet vs Collections.synchronizedSet()

```java
// Option 1: Wrap any set in synchronized wrapper
Set<Integer> syncSet = Collections.synchronizedSet(new TreeSet<>());
// Every method wrapped in synchronized(mutex) — coarse-grained locking
// Manual synchronization needed for iteration:
synchronized (syncSet) {
    for (Integer i : syncSet) { ... }  // must lock externally
}

// Option 2: ConcurrentSkipListSet (preferred)
ConcurrentSkipListSet<Integer> skipSet = new ConcurrentSkipListSet<>();
// Lock-free CAS operations — finer granularity
// Safe to iterate without external locking (weakly consistent)
for (Integer i : skipSet) { ... }  // ✅ no external lock needed
```

|Aspect|`Collections.synchronizedSet()`|`ConcurrentSkipListSet`|
|---|:-:|:-:|
|**Locking**|Single mutex (all methods)|Lock-free (CAS)|
|**Iteration**|Must synchronize externally|Weakly consistent, safe|
|**Concurrency**|Low (one thread at a time)|High (multiple concurrent ops)|
|**Ordering**|Depends on wrapped set|Always sorted|
|**Use case**|Quick thread-safety for existing set|Purpose-built concurrent sorted set|

```java
ConcurrentSkipListSet<Integer> css = new ConcurrentSkipListSet<>();
css.add(30);
css.add(10);
css.add(20);

System.out.println(css);        // [10, 20, 30] — sorted
System.out.println(css.first()); // 10
System.out.println(css.last());  // 30
css.lower(20);                   // 10
css.ceiling(15);                 // 20
```

> [!info] Weakly Consistent The iterator reflects the state of the set **at some point** during or since its creation. It will never throw `ConcurrentModificationException`, but may or may not show elements added/removed after the iterator was created.

---

## 7️⃣ Creating Immutable Sets

```java
// 1. Set.of() — true immutable, any number of elements
Set<String> immutable = Set.of("A", "B", "C", "D", "E");
// ❌ No nulls, ❌ No duplicates (throws IllegalArgumentException)
// ❌ No add/remove (UnsupportedOperationException)

// 2. Set.copyOf() — immutable copy of existing collection (Java 10+)
Set<String> mutable = new HashSet<>(Set.of("X", "Y"));
Set<String> frozen = Set.copyOf(mutable);
// Changes to mutable don't affect frozen

// 3. Collections.unmodifiableSet() — unmodifiable VIEW (not a true copy)
Set<String> view = Collections.unmodifiableSet(mutable);
mutable.add("Z");  // ⚠️ view now also sees "Z"!
```

|Method|Truly Immutable?|Null?|Duplicates?|
|---|:-:|:-:|:-:|
|`Set.of(...)`|✅|❌|❌ (throws exception)|
|`Set.copyOf(...)`|✅|❌|Silently deduped|
|`Collections.unmodifiableSet()`|❌ (view)|✅|N/A (wraps existing)|

> [!tip] Unlike `Map.of()`, `Set.of()` Has No 10-Element Limit `Set.of()` uses varargs and accepts any number of elements. `Map.of()` is limited to 10 key-value pairs (use `Map.ofEntries()` for more).

---

## 🧠 Quick Decision Guide

```
Do you need thread safety?
│
├── NO
│   ├── Need sorted order?          → TreeSet ✅
│   ├── Need insertion order?        → LinkedHashSet ✅
│   ├── Keys are enums?             → EnumSet ✅ (always — bit-level fast)
│   └── Just uniqueness, no order?  → HashSet ✅ (default choice)
│
└── YES
    ├── Need sorted order?
    │   └── ConcurrentSkipListSet ✅
    ├── Small set, rare writes?
    │   └── CopyOnWriteArraySet ✅
    ├── Large set, frequent writes?
    │   └── ConcurrentHashMap.newKeySet() ✅
    └── Quick wrapper for existing set?
        └── Collections.synchronizedSet()  (coarse-grained, last resort)
```

---

## 📊 Master Comparison Table

|Implementation|Ordered|Sorted|Thread-Safe|Null|Backed By|Add/Contains|
|---|:-:|:-:|:-:|:-:|---|:-:|
|HashSet|❌|❌|❌|✅ (one)|HashMap|O(1) avg|
|LinkedHashSet|Insertion|❌|❌|✅ (one)|LinkedHashMap|O(1) avg|
|TreeSet|Sorted|✅|❌|❌|TreeMap (Red-Black Tree)|O(log n)|
|EnumSet|Enum declaration|✅|❌|❌|Bit vector (`long`)|O(1)|
|CopyOnWriteArraySet|Insertion|❌|✅ (COW)|✅|CopyOnWriteArrayList|O(n)|
|ConcurrentSkipListSet|Sorted|✅|✅ (CAS)|❌|ConcurrentSkipListMap|O(log n) avg|

---

## 📌 One-Line Summary

|Class|One-Liner|
|---|---|
|**HashSet**|Unordered unique elements, O(1) operations, backed by HashMap|
|**LinkedHashSet**|Insertion-ordered HashSet, slightly more memory|
|**TreeSet**|Sorted unique elements via Red-Black Tree, O(log n) everything|
|**EnumSet**|Bit-vector set for enums — fastest Set implementation possible|
|**CopyOnWriteArraySet**|Thread-safe via array copy, O(n) everything, only for small read-heavy sets|
|**ConcurrentSkipListSet**|Thread-safe sorted set via skip list, lock-free CAS|

---

#quick-recap #java-collections #interview-prep