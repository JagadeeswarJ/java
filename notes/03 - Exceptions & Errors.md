
> [!abstract] Overview In Java, **errors** and **exceptions** both disrupt the normal flow of a program — but they differ in origin, severity, and how they're handled.

---

## 🔴 Types of Errors

|Type|Description|
|---|---|
|**Syntax Error**|Violates the grammar rules of Java; caught at compile time|
|**Logical Error**|Code runs but produces incorrect output; hardest to detect|
|**Runtime Error**|Occurs during execution; causes abrupt program termination|

---

## ⚡ Types of Exceptions

```
java.lang.Throwable
├── Exception
│   ├── Checked Exception      (compile-time)
│   ├── Unchecked Exception    (runtime / RuntimeException)
│   └── User-Defined Exception (extends Exception)
└── Error
    ├── OutOfMemoryError
    └── StackOverflowError
```

> [!info] Checked Exception Checked at **compile time** — the programmer is _forced_ to handle these explicitly using `try-catch` or `throws`.
> 
> **Examples:** `IOException`, `SQLException`, `FileNotFoundException`, `ClassCastException`

> [!warning] Unchecked Exception Checked at **runtime** — do not require explicit handling at compile time. These extend `RuntimeException`.
> 
> **Examples:** `NullPointerException`, `ArrayIndexOutOfBoundsException`, `ArithmeticException`

> [!tip] User-Defined Exception You can create your own exceptions by **extending the `Exception` class**.
> 
> ```java
> class MyException extends Exception {
>     public MyException(String message) {
>         super(message);
>     }
> }
> ```

---

## ⚔️ Exception vs Error

|Feature|Exception|Error|
|---|---|---|
|**Definition**|Disrupts normal program flow; can be caught and handled|Serious JVM-level problem; generally unrecoverable|
|**Package**|`java.lang.Exception`|`java.lang.Error`|
|**Recoverable?**|✅ Yes — use `try-catch`|❌ No — usually fatal|
|**Examples**|`IOException`, `SQLException`, `ArithmeticException`|`OutOfMemoryError`, `StackOverflowError`|

---

## 🔄 How `try-catch` Works

```java
try {
    // ⚠️ Code that may throw an exception
} catch (ExceptionType e) {
    // 🛠️ Handle the exception
} finally {
    // 🔒 Always runs (with exceptions — see below)
}
```

### Execution Flow

```
Start try block
    │
    ├─ Exception thrown? ──No──► Continue normally
    │                                    │
   Yes                                   │
    │                                    │
    ▼                                    │
Skip remaining try code                  │
    │                                    │
    ▼                                    │
Matching catch found? ──No──► JVM Default Handler
    │
   Yes
    │
    ▼
Execute catch block
    │
    ▼
Execute finally block ◄──────────────────┘
    │
    ▼
Continue program
```

---

## 🗝️ Keywords

> [!note] `try` Wraps code that has the _potential_ to throw an exception.

> [!note] `catch` Handles the exception thrown in the `try` block. Multiple `catch` blocks are allowed to handle different exception types.

> [!note] `finally` **Always executes** — whether or not an exception was thrown.
> 
> **Exceptions where `finally` is skipped:**
> 
> - An infinite loop is running inside `try`
> - `System.exit()` is called before `finally` is reached
> - A system crash occurs before `finally` executes

---

## 🧩 Quick Reference

```java
try {
    int result = 10 / 0; // throws ArithmeticException
} catch (ArithmeticException e) {
    System.out.println("Caught: " + e.getMessage());
} catch (Exception e) {
    System.out.println("General exception: " + e.getMessage());
} finally {
    System.out.println("This always runs.");
}
```

---

#java #exceptions #error-handling #oops