
> [!abstract] Overview Java manages memory automatically through the **JVM**, dividing it into two main regions — **Stack** and **Heap** — both created by the JVM and stored in RAM. Understanding how memory is allocated and reclaimed is key to writing efficient, leak-free Java programs.

---

## 🗂️ Memory at a Glance

```
RAM
├── Stack Memory (per thread)
│   ├── Primitive values
│   ├── Method frames (scopes)
│   └── References → Heap objects
│
└── Heap Memory (shared)
    ├── Young Generation
    │   ├── Eden
    │   ├── Survivor S0
    │   └── Survivor S1
    ├── Old Generation
    ├── String Pool (SCP)
    └── Metaspace (non-heap)
        └── Class metadata, static variables, constants
```

---

## 📚 Stack Memory

> [!info] What lives in the Stack?
> 
> - **Primitive variables** (stored by value)
> - **Method frames** — each method call creates a new scope block
> - **References** to objects that live on the Heap

- Each **thread** gets its own private stack
- Variables are only visible within their **scope** — once a scope closes (`}`), variables are popped in **LIFO** order
- Stack is **smaller** than Heap by design

> [!danger] Stack Overflow When the stack runs out of space (e.g., infinite recursion):
> 
> ```
> java.lang.StackOverflowError
> ```

### 🔍 Stack Walkthrough Example

```java
class MemoryManagement {
    public static void main(String[] args) {
        int primitiveVar = 10;                        // stored directly in stack
        Person personObj = new Person();              // reference on stack → object on heap
        String stringLiteral = "24";                  // reference → SCP in heap
        MemoryManagement memObj = new MemoryManagement();

        memObj.memoryManagementTest(personObj);       // new stack frame created ↓
    }

    void memoryManagementTest(Person personObj2) {
        // personObj2 → same heap object as personObj (not a copy!)
        String stringLiteral2 = "24";                 // → same SCP entry as "24" above
        String stringLiteral3 = new String("24");     // → NEW heap object (outside SCP)
    } // ← scope ends: frame popped, references removed
}     // ← main() ends: its frame popped, GC eligible for heap objects
```

```
STACK                          HEAP
─────────────────────          ──────────────────────────────
memoryManagementTest()         Person object (personObj)
  personObj2 ─────────────────►
  stringLiteral2 ──────────────────────────────► SCP: "24"
  stringLiteral3 ──────────────► String("24") [new heap obj]
─────────────────────
main()
  primitiveVar = 10
  personObj ───────────────────► same Person object ↑
  stringLiteral ───────────────────────────────► SCP: "24" ↑
  memObj ──────────────────────► MemoryManagement object
─────────────────────
```

---

## 🔗 Reference Types

References control **when** the Garbage Collector is allowed to reclaim an object.

|Reference Type|Collected When|Use Case|
|---|---|---|
|**Strong**|Never (as long as ref exists)|Default — all normal variables|
|**Soft**|Only when JVM is low on memory|Memory-sensitive caches|
|**Weak**|Next GC cycle (if no strong/soft ref)|Short-lived mappings, listeners|

```java
// Strong reference — default
Person person = new Person(); // never GC'd while person is in scope

// Soft reference
SoftReference<Person> softRef = new SoftReference<>(new Person());

// Weak reference
WeakReference<Person> weakRef = new WeakReference<>(new Person());
Person p = weakRef.get(); // may return null if already collected
```

### 🗑️ Making Objects GC-Eligible

```java
Person obj = new Person();  // obj → Person on heap

// Method 1: nullify the reference
obj = null;                 // ✅ Person now eligible for GC

// Method 2: reassign the reference
Person obj1 = new Person();
obj = obj1;                 // original Person now has no reference → GC eligible
```

---

## 🏔️ Heap Memory

Heap is **shared across all threads** and is where all objects live.

### Heap Layout

```
Heap
├── Young Generation  ← minor GC (frequent)
│   ├── Eden          ← new objects born here
│   ├── S0            ← survivors, age = 1
│   └── S1            ← survivors, age = 2
│
├── Old Generation    ← major / Full GC (infrequent)
│   └── objects with age ≥ threshold (usually 3–4 cycles)
│
└── String Pool (SCP) ← interned string literals
```

> [!danger] Heap Overflow When heap runs out of space:
> 
> ```
> java.lang.OutOfMemoryError
> ```

### 🔄 Object Lifecycle in Young Generation

```
New object created
       │
       ▼
    [ Eden ]
       │
   Minor GC triggered
   Mark & Sweep runs
       │
  ┌────┴────┐
  │         │
No ref     Has ref
  │         │
  ▼         ▼
Swept    Moved to S0
out      (age = 1)
              │
          Next GC
              │
         Moved to S1
         (age = 2)
              │
          Next GC
              │
       age ≥ threshold?
              │
             Yes
              │
              ▼
       [ Old Generation ]
       (major GC territory)
```

---

## 🗄️ Metaspace

> [!note] Metaspace (Java 8+) Metaspace replaced **PermGen** (Permanent Generation, used before Java 7). It is **non-heap** memory that stores:
> 
> - Class metadata
> - Static variables
> - Constants
> 
> Classes are loaded into Metaspace when the JVM first needs them and unloaded when they are no longer referenced.

---

## 🧹 Garbage Collection

> [!warning] GC is Expensive When GC runs, **all application threads pause** (Stop-The-World event). Minimizing GC pressure is a key performance concern in Java apps.

### Algorithms

|Algorithm|Description|
|---|---|
|**Mark and Sweep**|Marks unreachable objects, then sweeps (frees) them|
|**Mark, Sweep & Compact**|Same as above + compacts remaining objects to eliminate fragmentation|

### GC Versions

|Collector|Threads|Notes|
|---|---|---|
|**Serial GC**|Single thread|Simple; for small apps|
|**Parallel GC**|Multiple threads|Default in Java 8|
|**CMS** (Concurrent Mark & Sweep)|Concurrent with app|No stop-the-world guarantee; no compaction|
|**G1 GC**|Concurrent|✅ Guarantees app threads won't stop; compaction included|

```
Serial GC:   [App ──────] [GC ──────] [App ──────]
Parallel GC: [App ──────] [GC GC GC ] [App ──────]
CMS:         [App ───GC─────App──────GC──App──────]  (concurrent, best effort)
G1:          [App ─────────────────────────────── ]  (100% guarantee, compaction)
```

---

#java #memory-management #jvm #garbage-collection #heap #stack