
> [!abstract] Overview Java is an **object-oriented**, platform-independent programming language built on the principle of **Write Once, Run Anywhere (WORA)** — compile once to bytecode and run on any device with a JVM.

---

## 🏗️ Java Development Environment

The Java ecosystem is made of three layered components:

```
┌──────────────────────────────────────────┐
│               JDK                        │
│  ┌───────────────────────────────────┐   │
│  │              JRE                  │   │
│  │  ┌─────────────────────────────┐  │   │
│  │  │          JVM                │  │   │
│  │  │  Converts bytecode →        │  │   │
│  │  │  machine code               │  │   │
│  │  └─────────────────────────────┘  │   │
│  │  + Libraries & Runtime Components │   │
│  └───────────────────────────────────┘   │
│  + Compiler (javac), Debugger, Tools     │
└──────────────────────────────────────────┘
```

| Component | Full Name                | Purpose                                                      |
| --------- | ------------------------ | ------------------------------------------------------------ |
| **JVM**   | Java Virtual Machine     | Executes Java bytecode, converts it to machine code          |
| **JRE**   | Java Runtime Environment | JVM + standard libraries — needed to _run_ Java programs     |
| **JDK**   | Java Development Kit     | JRE + compiler & dev tools — needed to _build_ Java programs |

---
## JIT (Just-In-Time Compiler) is part of the JVM

Yes, the **JIT compiler is a core component of the JVM**. It lives inside the JVM and is responsible for boosting runtime performance.

### Where JIT fits in the JVM architecture

```
JVM
├── Class Loader
├── Runtime Data Areas (Heap, Stack, etc.)
├── Execution Engine
│   ├── Interpreter        ← Executes bytecode line by line (slow)
│   ├── JIT Compiler  ✅   ← Compiles hot bytecode to native code (fast)
│   └── Garbage Collector
└── Native Interface (JNI)
```

### How JIT works

```
Bytecode → Interpreter (first few runs)
               ↓
        Profiler detects "hot" code (frequently executed)
               ↓
        JIT Compiler kicks in
               ↓
        Bytecode → Native Machine Code (cached)
               ↓
        Subsequent calls use native code directly ⚡
```

### Interpreter vs JIT

| |Interpreter|JIT Compiler|
|---|---|---|
|**How**|Executes bytecode line by line|Compiles entire method to native code|
|**Speed**|Slow|Fast|
|**Startup**|Fast|Slight delay (compilation overhead)|
|**Use case**|Code run once or rarely|"Hot" code run repeatedly|

### Key points

- JVM **starts with the interpreter**, then hands off to JIT for hot code — this is called **mixed mode execution**
- JIT-compiled native code is **cached in memory** (not saved to disk), so every fresh JVM startup re-JITs
- In **HotSpot JVM** (Oracle), there are actually **two JIT compilers**:
    - **C1 (Client compiler)** → fast compilation, less optimization
    - **C2 (Server compiler)** → slower compilation, aggressive optimization for long-running apps
So in short: **JIT is what makes Java fast at runtime**, despite the overhead of running on a virtual machine.
## 🔢 Data Types

### Primitive Types

| Type      | Size | Default  | Range              |
| --------- | ---- | -------- | ------------------ |
| `byte`    | 1B   | `0`      | -128 to 127        |
| `short`   | 2B   | `0`      | -32,768 to 32,767  |
| `int`     | 4B   | `0`      | -2³¹ to 2³¹-1      |
| `long`    | 8B   | `0L`     | -2⁶³ to 2⁶³-1      |
| `float`   | 4B   | `0.0f`   | ~7 decimal digits  |
| `double`  | 8B   | `0.0d`   | ~15 decimal digits |
| `char`    | 2B   | `\u0000` | Unicode characters |
| `boolean` | 1B   | `false`  | `true` / `false`   |

### Non-Primitive Types

These are **reference types** — they store a reference to an object in memory.

- `String` — sequence of characters
- `Array` — fixed-size collection of elements
- `Class` — blueprint for objects
- `Interface` — contract for behavior
- `Object` — root of the Java class hierarchy

```java
String name   = "Java";        // String
int[]  nums   = {1, 2, 3};    // Array
Object obj    = new Object();  // Object
```

---

## 📦 Variables

|Type|Where Declared|Scope|Notes|
|---|---|---|---|
|**Local**|Inside methods, constructors, blocks|That block only|No default value — must be initialized|
|**Instance**|Inside class, outside methods|Per object|Each object gets its own copy|
|**Static**|With `static` keyword|Shared across all objects|Belongs to the class, not instances|
|**Final**|With `final` keyword|Wherever declared|Value cannot be reassigned once set|

```java
class Example {
    static int count = 0;         // static variable
    String name;                  // instance variable
    final double PI = 3.14159;    // final variable

    void show() {
        int temp = 42;            // local variable
    }
}
```

---

## 🔑 Keywords

> [!note] Keywords are **reserved words** with predefined meanings in Java. They cannot be used as variable names, class names, or identifiers.
> 
> ```
> abstract  assert    boolean   break     byte      case
> catch     char      class     const     continue  default
> do        double    else      enum      extends   final
> finally   float     for       if        implements import
> instanceof int      interface long      native    new
> package   private   protected public    return    short
> static    strictfp  super     switch    synchronized this
> throw     throws    transient try       void      volatile
> while
> ```

---

## ⚙️ Operators

### Arithmetic

```java
int a = 10, b = 3;
a + b   // 13
a - b   // 7
a * b   // 30
a / b   // 3  (integer division)
a % b   // 1  (remainder)
```

### Relational

```java
a == b  // false    a != b  // true
a >  b  // true     a <  b  // false
a >= b  // true     a <= b  // false
```

### Logical

```java
true && false  // false  (AND)
true || false  // true   (OR)
!true          // false  (NOT)
```

### Assignment

```java
a = 5;   a += 5;   a -= 5;
a *= 5;  a /= 5;   a %= 5;
```

### Unary

```java
+a   -a   ++a   a++   --a   a--   !flag
```

### Ternary

```java
int max = (a > b) ? a : b;  // condition ? value_if_true : value_if_false
```

### Bitwise

```java
a & b    // AND
a | b    // OR
a ^ b    // XOR
~a       // NOT (bitwise complement)
a << 1   // left shift
a >> 1   // right shift
a >>> 1  // unsigned right shift
```

---

## 🔀 Control Statements

```java
// if / if-else / if-else-if
if (score >= 90) {
    grade = "A";
} else if (score >= 75) {
    grade = "B";
} else {
    grade = "C";
}

// switch-case
switch (day) {
    case 1  -> System.out.println("Monday");
    case 2  -> System.out.println("Tuesday");
    default -> System.out.println("Other");
}
```

---

## 🔁 Loops

```java
// for
for (int i = 0; i < 5; i++) { ... }

// while
while (condition) { ... }

// do-while — executes at least once
do { ... } while (condition);

// for-each — for arrays and collections
for (String item : list) { ... }
```

---

## 🔐 Access Modifiers

```
              Same Class  |  Same Package  |  Subclass  |  Everywhere
private           ✅      |       ❌       |     ❌     |     ❌
default           ✅      |       ✅       |     ❌     |     ❌
protected         ✅      |       ✅       |     ✅     |     ❌
public            ✅      |       ✅       |     ✅     |     ✅
```

```java
public    class Animal   { ... }
protected void breathe() { ... }
private   int  heartRate;
          int  defaultField; // package-private (no modifier)
```

---

## 🗃️ Arrays

> [!info] Key Properties
> 
> - Arrays are **objects** in Java
> - **Zero-based indexing**
> - **Fixed length** — cannot grow or shrink
> - **Contiguous memory** allocation
> - Backed by `length` property (not a method)

```java
// Declaration & initialization
int[] arr = {23, 12, 4, 5};

// Allocate with size (auto-initialized to defaults)
int[]     nums    = new int[5];     // → [0, 0, 0, 0, 0]
boolean[] flags   = new boolean[3]; // → [false, false, false]
String[]  words   = new String[3];  // → [null, null, null]

// Access & length
System.out.println(arr[0]);     // 23
System.out.println(arr.length); // 4

// Sorting
Arrays.sort(arr); // O(n log n)
```

### ⏱️ Time Complexity

| Operation       | Complexity     | Notes               |
| --------------- | -------------- | ------------------- |
| Access          | **O(1)**       | Direct index lookup |
| Insert at end   | **O(1)**       | If index == size    |
| Insert (middle) | **O(n)**       | Elements must shift |
| Delete          | **O(n)**       | Elements must shift |
| Sort            | **O(n log n)** | `Arrays.sort()`     |
