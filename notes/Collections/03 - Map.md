
#java #collections #map #data-structures

---

## What is `Map`?

`Map<K, V>` is a **separate interface** — it does **not** extend `Collection`. It maps **unique keys** to values.

- ✅ One value per key (put same key again → overwrites)
- ✅ Keys must be unique
- ✅ Values can be duplicated
- ❌ Not iterable directly (but `entrySet()`, `keySet()`, `values()` are)

```
                     Map<K,V>
        ┌──────────┬────┴─────┬──────────────┐
    HashMap    SortedMap    Hashtable    ConcurrentHashMap
     │  │         │
     │  │      NavigableMap
     │  │         │
     │  └── LinkedHashMap    TreeMap
     │
  IdentityHashMap
  WeakHashMap
  EnumMap
```

---

## Common `Map` Methods

```java
map.put(k, v)                  // insert or update → returns old value (or null)
map.putIfAbsent(k, v)          // insert only if key missing
map.get(k)                     // value for key, or null
map.getOrDefault(k, default)   // value for key, or default if missing
map.containsKey(k)             // true if key exists
map.containsValue(v)           // true if value exists (O(n) scan)
map.remove(k)                  // remove by key → returns old value
map.remove(k, v)               // remove only if key maps to value
map.replace(k, v)              // replace only if key exists
map.replace(k, oldV, newV)     // replace only if key→oldV
map.keySet()                   // Set<K> view
map.values()                   // Collection<V> view
map.entrySet()                 // Set<Map.Entry<K,V>> view
map.size()                     // number of entries
map.isEmpty()                  // true if empty
map.clear()                    // remove all
map.forEach((k, v) -> ...)     // iterate with BiConsumer
map.merge(k, v, remappingFn)   // merge logic for duplicate keys
map.compute(k, (k, v) -> ...)  // compute new value from key + existing value
map.computeIfAbsent(k, k -> v) // compute only if key missing
map.computeIfPresent(k, (k,v) -> newV)
```

---

## 1️⃣ HashMap

> **Unordered, hash-table-backed map** — the default choice for most use cases.

### Characteristics

- ❌ No ordering guarantee
- ✅ Allows **one `null` key** and **multiple `null` values**
- ❌ Not synchronized
- ⚡ O(1) average for `get`, `put`, `remove`

### Internal Working — Bucket Array + Chaining

```
put("name", "Alice")

Step 1: hashCode("name")  →  3373752
Step 2: index = hash ^ (hash >>> 16)  then  index & (n - 1)  →  bucket 4
Step 3: Store entry at bucket 4

    Bucket Array (Node<K,V>[])
    ┌───────┐
  0 │  null │
    ├───────┤
  1 │  null │
    ├───────┤
  2 │  ─────┼──→ [age:25] → null
    ├───────┤
  3 │  null │
    ├───────┤
  4 │  ─────┼──→ [name:Alice] → [city:Chennai] → null   ← collision chain
    ├───────┤
  . │  ...  │
    ├───────┤
 15 │  null │
    └───────┘
    capacity = 16 (default)
```

### Hash Function Deep Dive

```java
// Simplified internal hash spread
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
    //                          └─── XOR high bits into low bits
    //                               to reduce collisions in small arrays
}
```

Properties of a good hash function:

|Property|Meaning|
|---|---|
|**Deterministic**|Same input → same output, always|
|**Uniform distribution**|Spreads keys evenly across buckets|
|**Fixed output size**|Regardless of input size, hash is always an `int` (32-bit)|
|**Fast to compute**|O(1) per key|

### Collision Handling — LinkedList → Red-Black Tree

When two different keys hash to the **same bucket index**, that's a **collision**.

```
Java 7:   Bucket → LinkedList of entries (O(n) worst case)

Java 8+:  Bucket → LinkedList  ──(size ≥ 8)──→  Red-Black Tree
                                                  (O(log n) worst case)
                  Red-Black Tree ──(size ≤ 6)──→  LinkedList
                                                  (untreeify)
```

> [!info] Treeification Threshold
> 
> - **TREEIFY_THRESHOLD = 8** → LinkedList converts to Red-Black Tree
> - **UNTREEIFY_THRESHOLD = 6** → Tree converts back to LinkedList
> - **MIN_TREEIFY_CAPACITY = 64** → Treeification only happens if the total table size ≥ 64, otherwise the table is resized instead

### Resizing (Rehashing)

```
Default capacity     = 16
Default load factor  = 0.75
Threshold            = capacity × load factor = 12

When size > threshold:
  1. New array = capacity × 2  (16 → 32 → 64 → ...)
  2. ALL existing entries are rehashed (new index = hash & (newCapacity - 1))
  3. Expensive operation — O(n) to redistribute everything
```

```
Before resize:  [16 buckets]  threshold = 12
                 12 entries filled → RESIZE triggered

After resize:   [32 buckets]  threshold = 24
                 all 12 entries rehashed to new positions
```

> [!warning] Correction to Your Notes The growth formula is `newCapacity = oldCapacity × 2` (doubles), not `× 1.5`. ArrayList grows by 1.5×, but HashMap doubles.

### Time Complexity

|Operation|Average|Worst (collisions)|Notes|
|---|:-:|:-:|---|
|`put(k, v)`|O(1)|O(log n)|O(n) before Java 8|
|`get(k)`|O(1)|O(log n)|Tree lookup in worst case|
|`remove(k)`|O(1)|O(log n)||
|`containsKey(k)`|O(1)|O(log n)|Same as `get`|
|`containsValue(v)`|**O(n)**|**O(n)**|Scans all buckets + chains|
|`size()`|O(1)|O(1)|Stored as a field|

### Example

```java
HashMap<String, Integer> scores = new HashMap<>();
scores.put("Alice", 95);
scores.put("Bob", 87);
scores.put("Alice", 99);          // overwrites → {Alice=99, Bob=87}
scores.put(null, 0);              // null key allowed
scores.putIfAbsent("Bob", 100);   // Bob exists, no change

scores.getOrDefault("Charlie", -1);  // -1 (not found)

// Iterate
for (Map.Entry<String, Integer> e : scores.entrySet()) {
    System.out.println(e.getKey() + " → " + e.getValue());
}

// Compute pattern
scores.merge("Bob", 10, Integer::sum);  // Bob = 87 + 10 = 97
```

### Key Contract: `hashCode()` and `equals()`

For HashMap to work correctly, custom key classes **must** override both:

```java
class Student {
    String id;

    @Override
    public int hashCode() {
        return Objects.hash(id);      // same id → same hash
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Student)) return false;
        return Objects.equals(id, ((Student) o).id);
    }
}
```

> [!caution] The Contract
> 
> - If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` **must** be true.
> - If `hashCode` is the same, `equals` may or may not be true (collision).
> - Breaking this contract → entries "disappear" from the map (you can `put` but never `get`).

---

## 2️⃣ LinkedHashMap

> **HashMap + insertion-order tracking** via a doubly-linked list.

### Internal Working

Every entry node has two extra pointers (`before`, `after`) linking entries in insertion order:

```
    Bucket Array (same as HashMap)
    ┌───┐
  0 │   │
    ├───┤                   Doubly-Linked List (insertion order)
  2 │ ──┼───→ [age:25] ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐
    ├───┤                                              │
  4 │ ──┼───→ [name:Alice] ◄═══════╗                   │
    ├───┤                          ║  (linked list)    │
    └───┘           head → [name:Alice] ═══► [age:25] ═╧═► [city:Chennai] ← tail
                           (inserted 1st)  (inserted 2nd)  (inserted 3rd)
```

- **Iteration order = insertion order** (by default)
- Slight memory overhead per entry (two extra pointers)

### Access-Order Mode (LRU Cache)

```java
// accessOrder = true → most recently accessed entry moves to tail
LinkedHashMap<String, Integer> lru = new LinkedHashMap<>(16, 0.75f, true);
lru.put("A", 1);
lru.put("B", 2);
lru.put("C", 3);
// Order: A → B → C

lru.get("A");
// Order: B → C → A  (A moved to tail because it was accessed)
```

### Building an LRU Cache

```java
class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    public LRUCache(int capacity) {
        super(capacity, 0.75f, true);  // accessOrder = true
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;  // auto-evict when over capacity
    }
}

LRUCache<String, String> cache = new LRUCache<>(3);
cache.put("A", "1");
cache.put("B", "2");
cache.put("C", "3");
cache.put("D", "4");  // "A" evicted (eldest, least recently used)
// Cache: B → C → D
```

> [!tip] Key Insight `accessOrder = true` alone doesn't remove anything — it only reorders on access. You **must** override `removeEldestEntry()` to get automatic eviction.

---

## 3️⃣ IdentityHashMap

> **Uses `==` (reference equality) instead of `.equals()` for key comparison.**

### How It Differs

|Aspect|HashMap|IdentityHashMap|
|---|---|---|
|**Key equality**|`key1.equals(key2)`|`key1 == key2`|
|**Hash function**|`key.hashCode()`|`System.identityHashCode(key)` (memory-based)|
|**Internal structure**|Array of buckets with chaining|Flat array with **linear probing**|

### Example

```java
IdentityHashMap<String, Integer> map = new IdentityHashMap<>();

String k1 = new String("hello");
String k2 = new String("hello");

map.put(k1, 1);
map.put(k2, 2);

System.out.println(map.size());  // 2 ← both stored! (k1 != k2 by reference)

// In a regular HashMap:
HashMap<String, Integer> hm = new HashMap<>();
hm.put(k1, 1);
hm.put(k2, 2);
System.out.println(hm.size());  // 1 ← k2 overwrites k1 (k1.equals(k2) is true)
```

> [!info] Use Cases
> 
> - Serialization / deep-copy frameworks (tracking visited objects by identity)
> - Topology-preserving graph traversals
> - When you intentionally want reference semantics

---

## 4️⃣ WeakHashMap

> **Entries are automatically removed when the key is garbage collected.**

### How It Works

- Keys are wrapped in `java.lang.ref.WeakReference`.
- When no strong references to a key exist outside the map, the GC can reclaim it.
- On the next map operation, stale entries are cleaned up.

```
Strong ref:     String key = "hello";
                WeakHashMap.put(key, value)   ← entry alive

key = null;     // no more strong references to "hello"
System.gc();    // GC reclaims the key

map.size();     // entry silently removed → 0
```

### Example

```java
WeakHashMap<Object, String> map = new WeakHashMap<>();

Object key = new Object();
map.put(key, "value");
System.out.println(map.size());  // 1

key = null;       // remove the only strong reference
System.gc();      // hint GC to run
Thread.sleep(100);

System.out.println(map.size());  // 0 (entry was garbage collected)
```

> [!tip] Use Cases
> 
> - **Caches** where entries should auto-expire when the key is no longer in use elsewhere
> - **Metadata maps** — associate extra data with objects without preventing their GC
> - **Canonicalization maps** — avoid memory leaks in long-running applications

> [!warning] Pitfall String literals (`"hello"`) are interned in the string pool and **never garbage collected**. Using them as WeakHashMap keys means entries will never be removed.

---

## 5️⃣ TreeMap (SortedMap / NavigableMap)

> **Sorted map backed by a Red-Black Tree** — keys are always in order.

### Hierarchy

```
SortedMap<K,V>          ← sorted keys, basic range ops
    │
NavigableMap<K,V>       ← extends SortedMap, adds navigation methods
    │
TreeMap<K,V>            ← concrete implementation (Red-Black Tree)
```

### How It Works

A **Red-Black Tree** is a self-balancing binary search tree with these properties:

```
                     [M:black]
                    /          \
             [D:red]            [T:red]
            /       \          /       \
       [B:black] [G:black] [P:black] [X:black]

- Every node is red or black
- Root is always black
- No two consecutive red nodes (red parent → black children)
- Every path from root to null has the same number of black nodes
- Guarantees O(log n) height
```

### Time Complexity

|Operation|Time|Notes|
|---|:-:|---|
|`put(k, v)`|O(log n)|Tree insertion + rebalancing|
|`get(k)`|O(log n)|Tree traversal|
|`remove(k)`|O(log n)|Tree deletion + rebalancing|
|`firstKey()` / `lastKey()`|O(log n)|Leftmost / rightmost node|
|`containsKey(k)`|O(log n)|Tree search|

### SortedMap Methods

```java
SortedMap<String, Integer> sm = new TreeMap<>();
sm.put("Charlie", 3);
sm.put("Alice", 1);
sm.put("Bob", 2);

sm.firstKey();              // "Alice"   (smallest)
sm.lastKey();               // "Charlie" (largest)
sm.headMap("Charlie");      // {Alice=1, Bob=2}       (keys < "Charlie")
sm.tailMap("Bob");          // {Bob=2, Charlie=3}     (keys >= "Bob")
sm.subMap("Alice","Charlie"); // {Alice=1, Bob=2}     (from inclusive, to exclusive)
```

### NavigableMap Methods (Extra Power)

```java
NavigableMap<Integer, String> nmap = new TreeMap<>();
nmap.put(10, "A");
nmap.put(20, "B");
nmap.put(30, "C");
nmap.put(40, "D");

nmap.lowerKey(25);       // 20   (strictly less than)
nmap.floorKey(30);       // 30   (less than or equal)
nmap.ceilingKey(25);     // 30   (greater than or equal)
nmap.higherKey(30);      // 40   (strictly greater than)

nmap.lowerEntry(25);     // 20=B (returns Map.Entry)
nmap.higherEntry(30);    // 40=D

nmap.descendingMap();    // {40=D, 30=C, 20=B, 10=A}
nmap.pollFirstEntry();   // removes and returns 10=A
nmap.pollLastEntry();    // removes and returns 40=D
```

### Custom Ordering

```java
// Natural order (ascending)
TreeMap<String, Integer> asc = new TreeMap<>();

// Reverse order
TreeMap<String, Integer> desc = new TreeMap<>(Comparator.reverseOrder());

// Custom comparator (by string length, then alphabetical)
TreeMap<String, Integer> custom = new TreeMap<>(
    Comparator.comparingInt(String::length).thenComparing(Comparator.naturalOrder())
);
```

> [!warning] Key Must Be Comparable Keys must either implement `Comparable<T>` or you must pass a `Comparator<T>` to the constructor. Otherwise → `ClassCastException` at runtime.

---

## 6️⃣ Hashtable (Legacy)

> **Synchronized hash table** — the original Map implementation from JDK 1.0.

|Aspect|HashMap|Hashtable|
|---|---|---|
|**Synchronized**|❌|✅ (every method)|
|**Null key**|✅ (one)|❌ `NullPointerException`|
|**Null value**|✅ (many)|❌ `NullPointerException`|
|**Collision**|LinkedList → Red-Black Tree|LinkedList only|
|**Performance**|Faster|Slower (lock overhead)|
|**Introduced**|Java 1.2|Java 1.0|
|**Extends**|`AbstractMap`|`Dictionary` (legacy)|

```java
Hashtable<String, Integer> ht = new Hashtable<>();
ht.put("A", 1);
ht.put(null, 2);  // ❌ NullPointerException
```

> [!caution] Avoid in New Code Hashtable locks the **entire table** on every operation. Use `ConcurrentHashMap` for thread-safe needs — it's faster and more scalable.

---

## 7️⃣ ConcurrentHashMap

> **High-performance thread-safe HashMap** — the modern replacement for Hashtable.

### Java 7 — Segment-Based Locking

```
ConcurrentHashMap (Java 7)
┌──────────┬──────────┬──────────┬──────────┐
│ Segment 0│ Segment 1│ Segment 2│  ... ×16 │
│  [lock]  │  [lock]  │  [lock]  │  [lock]  │
│ ┌──────┐ │ ┌──────┐ │ ┌──────┐ │          │
│ │bucket│ │ │bucket│ │ │bucket│ │          │
│ │array │ │ │array │ │ │array │ │          │
│ └──────┘ │ └──────┘ │ └──────┘ │          │
└──────────┴──────────┴──────────┴──────────┘
Thread A locks Segment 0  ─┐
Thread B locks Segment 1  ─┤── concurrent writes!
Thread C reads Segment 0  ─┘── reads rarely blocked
```

- 16 segments by default, each with its own `ReentrantLock`
- Multiple threads can write simultaneously (to different segments)
- Reads are mostly lock-free (volatile reads)

### Java 8+ — CAS + Node-Level Synchronization

```
ConcurrentHashMap (Java 8+)
┌──────────────────────────────┐
│  Single flat Node[] array    │
│  ┌───┬───┬───┬───┬───┬───┐  │
│  │ 0 │ 1 │ 2 │ 3 │...│ n │  │
│  └─┬─┴───┴─┬─┴───┴───┴───┘  │
│    │       │                 │
│    ▼       ▼                 │
│  [Node]  [Node → Node]      │
│                              │
│  Write to empty bucket: CAS  │
│  Write to occupied: sync on  │
│  the head node of that bucket│
└──────────────────────────────┘
```

|Operation|Mechanism|
|---|---|
|**Read**|No lock — volatile reads of node values|
|**Write (empty bucket)**|**CAS** (Compare-And-Swap) — atomic, lock-free|
|**Write (occupied bucket)**|`synchronized` on the **head node** of that bucket only|
|**Resize**|Cooperative — multiple threads help transfer nodes|

### CAS (Compare-And-Swap) Explained

```
Thread A wants to set bucket[4] = newNode:

1. Read current value:     expected = null  (bucket is empty)
2. Atomic CAS operation:   "If bucket[4] is still null, set it to newNode"
3a. Success:               bucket[4] = newNode ✅
3b. Failure (another       Someone else wrote first → retry with new expected value
    thread wrote first):
```

### Example

```java
ConcurrentHashMap<String, Integer> cmap = new ConcurrentHashMap<>();

cmap.put("A", 1);
cmap.putIfAbsent("A", 2);     // no change, A already exists

// Atomic compute operations (no external locking needed)
cmap.compute("A", (k, v) -> v + 10);           // A = 11
cmap.merge("B", 1, Integer::sum);              // B = 1
cmap.merge("B", 1, Integer::sum);              // B = 2

// Bulk parallel operations (Java 8+)
cmap.forEach(2, (k, v) ->                      // parallelism threshold = 2
    System.out.println(k + "=" + v));

long sum = cmap.reduceValuesToLong(2, Long::sum, 0L);
```

> [!important] Key Differences from HashMap
> 
> |Feature|HashMap|ConcurrentHashMap|
> |---|---|---|
> |Null key|✅|❌|
> |Null value|✅|❌|
> |Thread-safe|❌|✅|
> |Iterator|Fail-fast|Weakly consistent|
> |`size()`|Exact|Approximate (under concurrency)|

---

## 8️⃣ ConcurrentSkipListMap

> **Thread-safe sorted map** — the concurrent version of `TreeMap`.

### What Is a Skip List?

A probabilistic data structure with multiple layers of linked lists for O(log n) search:

```
Level 3:  HEAD ──────────────────────────────→ 40 ─────────→ null
Level 2:  HEAD ──────────→ 15 ───────────────→ 40 ─────────→ null
Level 1:  HEAD ────→ 7 ──→ 15 ──→ 25 ───────→ 40 ──→ 55 ──→ null
Level 0:  HEAD → 3 → 7 → 10 → 15 → 20 → 25 → 40 → 50 → 55 → null
                                     (base level: complete sorted list)

Search for 25:
  Start at Level 3 HEAD → 40 (too far) → drop to Level 2
  Level 2: HEAD → 15 → 40 (too far) → drop to Level 1
  Level 1: 15 → 25 ✅ Found!
```

|Feature|ConcurrentSkipListMap|ConcurrentHashMap|
|---|:-:|:-:|
|**Ordering**|Sorted (natural/comparator)|Unordered|
|**`get`/`put`**|O(log n)|O(1) average|
|**Range queries**|✅ `subMap`, `headMap`, `tailMap`|❌|
|**Implements**|`NavigableMap`, `SortedMap`|`ConcurrentMap`|
|**Use case**|Need sorted + concurrent|Need fast + concurrent|

---

## 9️⃣ EnumMap

> **Specialized map for enum keys** — compact and extremely fast.

### How It Works

```java
enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }

EnumMap<Day, String> schedule = new EnumMap<>(Day.class);
schedule.put(Day.MON, "Work");
schedule.put(Day.SAT, "Relax");
```

Internally it's just an **array indexed by the enum's `ordinal()`**:

```
Day.ordinal():   MON=0  TUE=1  WED=2  THU=3  FRI=4  SAT=5  SUN=6

Internal array:  ["Work", null, null, null, null, "Relax", null]
                   ↑ index 0                       ↑ index 5
```

|Advantage|Why|
|---|---|
|**No hashing**|Direct array index via `ordinal()`|
|**No collisions**|Each enum constant maps to a unique index|
|**Cache-friendly**|Contiguous array in memory|
|**Faster than HashMap**|Array access vs hash computation + bucket traversal|
|**Less memory**|No Entry objects, no linked nodes, just a flat array|

> [!tip] Always Use EnumMap When Keys Are Enums `EnumMap` outperforms `HashMap` in every measurable way when keys are enum constants. There's no reason to use `HashMap<MyEnum, V>`.

---

## 🔒 Creating Immutable Maps

Three approaches, each with different constraints:

```java
// 1. Wrap an existing map (view-based, changes to original reflected)
Map<String, Integer> mutable = new HashMap<>();
mutable.put("A", 1);
Map<String, Integer> unmodifiable = Collections.unmodifiableMap(mutable);
unmodifiable.put("B", 2);  // ❌ UnsupportedOperationException
mutable.put("B", 2);       // ⚠️ unmodifiable map now sees B=2!

// 2. Map.of() — true immutable, up to 10 entries
Map<String, Integer> small = Map.of("A", 1, "B", 2, "C", 3);
// No nulls allowed, no duplicate keys

// 3. Map.ofEntries() — true immutable, unlimited entries
Map<String, Integer> large = Map.ofEntries(
    Map.entry("A", 1),
    Map.entry("B", 2),
    Map.entry("C", 3),
    Map.entry("D", 4)
    // ... as many as you need
);

// 4. Map.copyOf() — true immutable copy (Java 10+)
Map<String, Integer> copy = Map.copyOf(mutable);  // snapshot, not a view
```

|Method|Truly Immutable?|Null Keys/Values?|Max Size|
|---|:-:|:-:|:-:|
|`Collections.unmodifiableMap()`|❌ (view)|✅|Unlimited|
|`Map.of(...)`|✅|❌|10 pairs|
|`Map.ofEntries(...)`|✅|❌|Unlimited|
|`Map.copyOf(...)`|✅|❌|Unlimited|

---

## 🧠 Quick Decision Guide

```
Which Map do you need?

Need ordering?
├── No ordering needed
│   ├── Single-threaded?  → HashMap ✅
│   ├── Thread-safe (read-heavy)?  → ConcurrentHashMap ✅
│   └── Keys are enums?  → EnumMap ✅ (always, it's faster)
│
├── Insertion order
│   └── LinkedHashMap
│       └── Need LRU behavior?  → accessOrder=true + removeEldestEntry()
│
└── Sorted by key
    ├── Single-threaded?  → TreeMap ✅
    └── Thread-safe?  → ConcurrentSkipListMap ✅

Special cases:
├── Reference equality (==) for keys?  → IdentityHashMap
├── Auto-evict when key is GC'd?  → WeakHashMap
└── Legacy synchronized?  → Hashtable ❌ (use ConcurrentHashMap instead)
```

---

## 📌 One-Line Summary

|Class|One-Liner|
|---|---|
|**HashMap**|Unordered, O(1) access, allows null, not thread-safe|
|**LinkedHashMap**|Insertion-ordered HashMap, can double as LRU cache|
|**TreeMap**|Sorted by key (Red-Black Tree), O(log n) everything|
|**IdentityHashMap**|Uses `==` and `System.identityHashCode()` instead of `.equals()`|
|**WeakHashMap**|Entries auto-removed when key is garbage collected|
|**Hashtable**|Legacy synchronized map — don't use, prefer ConcurrentHashMap|
|**ConcurrentHashMap**|High-performance thread-safe map (CAS + per-bucket locks)|
|**ConcurrentSkipListMap**|Thread-safe sorted map (skip list based)|
|**EnumMap**|Array-backed map for enum keys — fastest possible|

---

#quick-recap #java-collections #interview-prep