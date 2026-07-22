# Java Class Lifecycle: From Loading to Execution

A complete walkthrough of what happens internally when the JVM encounters `new Child()`, where `Child extends Parent`.

---

## Sample Code

```java
class Parent {
    int x = 10;

    Parent() {
        System.out.println("Parent constructor");
        hello();  // What gets called here? Keep reading.
        bye();
    }

    static void hello() {
        System.out.println("Base class says hello!");
    }

    void bye() {
        System.out.println("Base class says bye!");
    }
}

class Child extends Parent {
    int y = 20;

    Child() {
        // super(); ← implicitly inserted by the compiler
        System.out.println("Child constructor");
    }

    static void hello() {  // Method Hiding (not overriding)
        System.out.println("Child class says hello!");
    }

    @Override
    void bye() {           // Method Overriding
        System.out.println("Child class says bye!");
    }
}

public class Main {
    public static void main(String[] args) {
        Parent obj = new Child();
        obj.hello();
        obj.bye();
    }
}
```

---

## Phase 1 — Class Loading (Static Context)

Before any object is created, the JVM must **load**, **link**, and **initialize** the classes involved. This happens **only once per class** per ClassLoader.

### 1.1 Loading

The ClassLoader reads the `.class` bytecode file from disk (or network, jar, etc.) and creates a `java.lang.Class` object in the **Method Area (Metaspace)**.

|Step|What Happens|
|---|---|
|1|JVM encounters `new Child()` and asks the ClassLoader to load `Child`.|
|2|The ClassLoader sees `Child extends Parent` and **pauses** to load `Parent` first.|
|3|If `Parent extends Object` (implicitly), `Object` is loaded first (already loaded by the bootstrap classloader at JVM startup).|
|4|Loading order: `Object` → `Parent` → `Child`.|

> **ClassLoader Hierarchy (Delegation Model):** Bootstrap ClassLoader → Platform (Extension) ClassLoader → Application (System) ClassLoader → Custom ClassLoaders. Each loader delegates to its parent first before attempting to load a class itself.

### 1.2 Linking

Linking has three sub-phases:

|Sub-phase|Purpose|
|---|---|
|**Verification**|Ensures the bytecode is valid, well-formed, and doesn't violate JVM safety constraints (e.g., no illegal memory access, correct magic number `0xCAFEBABE`).|
|**Preparation**|Allocates memory for **static variables** and sets them to **default values** (`0`, `null`, `false`). Note: not their assigned values yet.|
|**Resolution** (optional, can be lazy)|Symbolic references in the constant pool (class names, method names, field names) are resolved to direct references (actual memory addresses).|

### 1.3 Initialization (Static Initialization)

The JVM executes the **`<clinit>`** method (class initializer), which is a compiler-generated method combining:

- All **static variable assignments** (in order of appearance).
- All **static initializer blocks** (in order of appearance).

**Execution order:**

1. `Parent`'s `<clinit>` runs first (static fields + static blocks of `Parent`).
2. `Child`'s `<clinit>` runs next (static fields + static blocks of `Child`).

```java
class Parent {
    static int A = 5;                 // ① assigned here
    static { System.out.println(A); } // ② runs after ①

    // Compiler generates <clinit> that does: A = 5; println(A);
}
```

> **Key point:** If the class has no static variables or static blocks, the compiler may not generate a `<clinit>` at all. The `static` methods like `hello()` are loaded into the Method Area but are **not executed** during this phase.

---

## Phase 2 — Object Instantiation (Instance Context)

Triggered by `new Child()`. This phase creates an actual object on the heap.

### 2.1 Memory Allocation

- The JVM calculates the total memory needed: fields from `Object` + `Parent` + `Child`.
- A contiguous block of memory is allocated on the **heap**.
- **All instance fields are set to default values** (`x = 0`, `y = 0`).
- An **object header** is created containing:
    - A pointer to the class metadata (for method dispatch).
    - The identity hash code.
    - GC age / flags.
    - Lock / monitor state.

### 2.2 Constructor Chaining

The JVM invokes the **`<init>`** method (instance initializer), which is the compiler's version of the constructor. Constructors always chain upward.

```
new Child()
  └─→ Child.<init>()
        └─→ super()  →  Parent.<init>()
                           └─→ super()  →  Object.<init>()
                                             └─→ (returns)
                           ← back in Parent.<init>
                           1. Parent instance variable initializers run  (x = 10)
                           2. Parent instance initializer blocks run     (if any)
                           3. Parent constructor body runs
                         ← back in Child.<init>
                         4. Child instance variable initializers run   (y = 20)
                         5. Child instance initializer blocks run      (if any)
                         6. Child constructor body runs
```

**Detailed execution order for `new Child()`:**

|#|What Happens|Where|
|---|---|---|
|1|`Child()` constructor is called|`Child`|
|2|Implicit `super()` calls `Parent()`|`Child → Parent`|
|3|Implicit `super()` in `Parent()` calls `Object()`|`Parent → Object`|
|4|`Object` constructor completes|`Object`|
|5|`Parent` instance variables initialized (`x = 10`)|`Parent`|
|6|`Parent` instance initializer blocks execute|`Parent`|
|7|`Parent` constructor body executes|`Parent`|
|8|`Child` instance variables initialized (`y = 20`)|`Child`|
|9|`Child` instance initializer blocks execute|`Child`|
|10|`Child` constructor body executes|`Child`|

### 2.3 The Constructor Trap (Calling Overridden Methods)

If the `Parent` constructor calls `bye()` during step 7 above, **the `Child`'s overridden `bye()` is invoked** — but `Child`'s fields are still at their default values (`y = 0`), because step 8 hasn't happened yet.

```java
Parent() {
    bye();  // Calls Child.bye() via dynamic dispatch!
            // At this point, Child's y is still 0, NOT 20.
}
```

> **Best practice:** Never call overridable methods from a constructor. Use `final` or `private` methods instead.

---

## Phase 3 — Execution (Method Calls)

After instantiation, the reference `obj` (declared type `Parent`) points to an object whose actual runtime type is `Child`.

```java
Parent obj = new Child();
```

### 3.1 Memory Layout

```
 Stack (main thread)              Heap
┌──────────────┐          ┌─────────────────────┐
│ obj [ref] ───┼─────────→│  Child object        │
└──────────────┘          │  ┌─────────────────┐ │
                          │  │ (Object header)  │ │
                          │  │ x = 10 (Parent)  │ │
                          │  │ y = 20 (Child)   │ │
                          │  └─────────────────┘ │
                          └─────────────────────┘

 Method Area (Metaspace)
┌──────────────────────────────────────┐
│ Parent.class  │ Child.class          │
│  - hello()    │  - hello()           │
│  - bye()      │  - bye() (override)  │
│  - <init>     │  - <init>            │
│  - <clinit>   │  - <clinit>          │
└──────────────────────────────────────┘
```

### 3.2 Static Method Call — Method Hiding

```java
obj.hello();  // → "Base class says hello!"
```

|Aspect|Detail|
|---|---|
|**Binding**|Compile-time (early/static binding)|
|**Resolved by**|The **declared type** of the reference (`Parent`)|
|**Mechanism**|`invokestatic` bytecode instruction|
|**Term**|**Method Hiding** — `Child.hello()` _hides_ `Parent.hello()`, it does NOT override it|

> Calling static methods on an instance reference (e.g., `obj.hello()`) is legal but misleading. The compiler resolves it using the reference type, ignoring the actual object. Prefer `Parent.hello()` for clarity.

### 3.3 Instance Method Call — Method Overriding

```java
obj.bye();  // → "Child class says bye!"
```

|Aspect|Detail|
|---|---|
|**Binding**|Runtime (late/dynamic binding)|
|**Resolved by**|The **actual object type** (`Child`) at runtime|
|**Mechanism**|`invokevirtual` bytecode instruction + **vtable lookup**|
|**Term**|**Method Overriding** — `Child.bye()` overrides `Parent.bye()`|

### 3.4 Virtual Method Table (vtable)

Every class has a **vtable** — an array of pointers to the actual method implementations. At runtime, `invokevirtual` indexes into the vtable of the _actual object's class_.

```
Parent vtable:           Child vtable:
┌───────────────────┐    ┌───────────────────┐
│ 0: Object.toString│    │ 0: Object.toString│
│ 1: Parent.bye()   │    │ 1: Child.bye()  ← │ overridden slot
│ ...               │    │ ...               │
└───────────────────┘    └───────────────────┘
```

Since `obj` actually points to a `Child` instance, the JVM looks up slot 1 in `Child`'s vtable and finds `Child.bye()`.

---

## Phase 4 — Garbage Collection (Object Teardown)

When `obj` goes out of scope (or is set to `null`) and no other reference points to the `Child` object, it becomes **eligible for garbage collection**.

|Concept|Detail|
|---|---|
|**Eligibility**|No live references point to the object.|
|**`finalize()`**|Deprecated since Java 9. Was called by the GC before reclaiming memory. Unreliable — never guaranteed to run.|
|**Cleaners / PhantomReferences**|The modern replacement for `finalize()`. Use `java.lang.ref.Cleaner` for custom cleanup logic.|
|**When it happens**|Non-deterministic. The GC runs when the JVM decides (based on heap pressure, GC algorithm, etc.).|
|**Class unloading**|The `Class` object itself is only unloaded if its ClassLoader becomes unreachable — rare for application classes.|

---

## Quick Reference: Binding Rules

|Feature|Static Binding (Compile-time)|Dynamic Binding (Runtime)|
|---|---|---|
|**Applies to**|`static` methods, `final` methods, `private` methods, fields|Instance methods (non-static, non-final, non-private)|
|**Resolved by**|Reference type|Actual object type|
|**Bytecode**|`invokestatic`, `invokespecial`|`invokevirtual`, `invokeinterface`|
|**Keyword**|Method Hiding (for static)|Method Overriding|
|**Polymorphic?**|No|Yes|
|**Fields**|Always reference type (no field overriding in Java)|N/A — fields don't participate in dynamic dispatch|

---

## Common Pitfalls

1. **Calling overridable methods in a constructor** — The subclass's override runs before the subclass's fields are initialized. Fields will have default values (`0`, `null`, `false`).
    
2. **Assuming static methods are overridden** — They are _hidden_, not overridden. The reference type determines which version is called.
    
3. **Field access is never polymorphic** — If both `Parent` and `Child` declare `int x`, then `obj.x` uses the reference type (`Parent.x`), not the object type.
    
4. **Forgetting the implicit `super()`** — If you don't call `super(...)` explicitly, the compiler inserts `super()` (no-arg). If the parent has no no-arg constructor, you get a compile error.
    
5. **Static initializer ordering** — Static fields and static blocks run in source-file order. Referencing a static field before its initializer line gives you the default value.
    

---

## Complete Output for the Sample Code

```
Parent constructor
Child class says bye!    ← bye() called in Parent(), dispatches to Child.bye()
Child constructor
Base class says hello!   ← obj.hello(), static binding to Parent.hello()
Child class says bye!    ← obj.bye(), dynamic binding to Child.bye()
```