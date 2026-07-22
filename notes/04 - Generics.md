
> [!abstract] Overview **Generics** introduce _parameterized types_ — letting you write a single class, interface, or method that works safely with different data types, while catching type errors at **compile time** rather than runtime.

---

## 📦 Core Concepts

> [!note] Type Parameters Generics use placeholder symbols called **type parameters** (e.g., `<T>`) that get replaced with real types when used.
> 
> **⚠️ Primitives are NOT allowed.** Use wrapper classes instead.
> 
> |❌ Invalid|✅ Valid|
> |---|---|
> |`<int>`|`<Integer>`|
> |`<char>`|`<Character>`|
> |`<double>`|`<Double>`|

### 🏷️ Naming Conventions

|Symbol|Represents|
|---|---|
|`T`|Type|
|`E`|Element|
|`K`|Key|
|`V`|Value|
|`N`|Number|

---

## 🧱 Types of Java Generics

### 1. Generic Class

A class that can operate on different types using a type parameter.

```java
class Box<T> {
    private T value;

    public void set(T value) { this.value = value; }
    public T get() { return value; }
}

// Usage
Box<Integer> intBox = new Box<>();
intBox.set(42);

Box<String> strBox = new Box<>();
strBox.set("Hello");
```

> [!tip] Bounded Type Parameters You can restrict the types a generic class accepts.
> 
> ```java
> // T must be a Number AND implement Printable
> // Rule: class first, then interfaces (chained with &)
> class Container<T extends Number & Printable> { ... }
> ```

---

### 2. Generic Method

A method that defines its own type parameter, independent of the class.

```java
public class Utils {
    public <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.print(element + " ");
        }
    }
}

// Usage — compiler infers the type
Utils u = new Utils();
u.printArray(new Integer[]{1, 2, 3});
u.printArray(new String[]{"a", "b", "c"});
```

> [!info] Syntax
> 
> ```java
> public <T> ReturnType methodName(T parameter) {
>     // method body
> }
> ```
> 
> The `<T>` before the return type declares the type parameter for that method.

---

### 3. Generic Interface

An interface with type parameters that implementing classes must resolve.

```java
interface Repository<T> {
    void save(T item);
    T findById(int id);
}

// Concrete implementation — type is specified
class UserRepository implements Repository<User> {
    public void save(User item) { ... }
    public User findById(int id) { ... }
}

// Generic implementation — stays generic
class GenericRepository<T> implements Repository<T> {
    public void save(T item) { ... }
    public T findById(int id) { ... }
}
```

> [!tip] Bounded + Wildcard in Interfaces
> 
> ```java
> interface Processor<T extends Number> { ... }  // bounded
> interface Printer<?>  { ... }                   // wildcard for flexibility
> ```

---

### 4. Generic Constructor

A constructor can have its own type parameter — **independent** of the class's type parameter.

```java
class Wrapper<T> {
    private T classValue;
    private Object constructorValue;

    // U is independent of T
    public <U> Wrapper(T classVal, U constructorVal) {
        this.classValue = classVal;
        this.constructorValue = constructorVal;
    }
}

// Usage
Wrapper<String> w = new Wrapper<>("hello", 42); // T=String, U=Integer
```

> [!info] Bounded Constructor
> 
> ```java
> public <U extends Number> Wrapper(U input) { ... }
> ```

---

### 5. Generic Static Members

> [!warning] Static fields cannot use the class's type parameter Static members belong to the **class itself**, not any instance — so the instance-bound `T` doesn't apply.
> 
> ```java
> class Container<T> {
>     // ❌ Not allowed
>     static T staticValue;
> 
>     // ✅ Allowed — static method with its OWN type parameter
>     public static <U> void staticPrint(U value) {
>         System.out.println(value);
>     }
> }
> ```

---

### 6. Generic Enums

> [!note] Enums are inherently type-safe but **do not natively support generics**. To add generic behavior, pair them with generic classes or methods.
> 
> ```java
> enum Status { SUCCESS, FAILURE }
> 
> class Result<T> {
>     private Status status;
>     private T data;
> 
>     public Result(Status status, T data) {
>         this.status = status;
>         this.data = data;
>     }
> }
> 
> // Usage
> Result<String> r = new Result<>(Status.SUCCESS, "Done");
> ```

---

## 🃏 Wildcards (`?`)

Wildcards let you use generics **more flexibly** when the exact type doesn't need to be known.

> [!warning] Wildcards are generally read-only When using wildcards, you can **read** from a collection safely, but **cannot add** to it in a type-safe way (except `null` for upper-bounded).

---

### Upper-Bounded Wildcard — `<? extends T>` (Covariance)

> Accepts `T` **or any subclass** of `T`. Use when you want to **read** data.

```java
public double sumList(List<? extends Number> list) {
    double sum = 0;
    for (Number n : list) {
        sum += n.doubleValue(); // ✅ safe to read
    }
    return sum;
}

List<Integer> ints = List.of(1, 2, 3);
List<Double>  dbls = List.of(1.1, 2.2);

sumList(ints); // ✅
sumList(dbls); // ✅

// ❌ Cannot add elements
list.add(5); // Compile error — type-unsafe
```

---

### Lower-Bounded Wildcard — `<? super T>` (Contravariance)

> Accepts `T` **or any superclass** of `T`. Use when you want to **write** data.

```java
public void addNumbers(List<? super Integer> list) {
    list.add(1);   // ✅ safe to add Integer
    list.add(2);
}

List<Number>  numbers = new ArrayList<>();
List<Object>  objects = new ArrayList<>();

addNumbers(numbers); // ✅ Number is a superclass of Integer
addNumbers(objects); // ✅ Object is a superclass of Integer
```

### 🧭 Wildcard Quick Reference

| Wildcard      | Syntax          | Direction      | Use For                      |
| ------------- | --------------- | -------------- | ---------------------------- |
| Upper-bounded | `<? extends T>` | Covariance     | **Reading** from a structure |
| Lower-bounded | `<? super T>`   | Contravariance | **Writing** to a structure   |
| Unbounded     | `<?>`           | Either         | When type doesn't matter     |

> [!tip] PECS Principle **Producer Extends, Consumer Super**
> 
> - If the collection _produces_ (gives you) values → `extends`
> - If the collection _consumes_ (accepts) values → `super`

---

## 🧹 Type Erasure

> [!info] What is Type Erasure? Java implements generics through **type erasure** — at compile time, all generic type information is stripped out and replaced with `Object` (or the bound type). The bytecode contains only ordinary classes, fields, and methods.
> 
> ```java
> // What you write
> List<String> names = new ArrayList<>();
> 
> // What the compiler sees after erasure
> List names = new ArrayList();  // raw type
> ```
> 
> This is why generics are a **compile-time** safety feature — at runtime, the JVM has no knowledge of `<T>`.

---

## 💥 Generic Exceptions

> [!warning] Java does NOT support generic exception classes Because of type erasure, generic type info is gone at runtime — but `catch` blocks rely on runtime type matching. This makes generic exceptions impossible to catch correctly.
> 
> ```java
> // ❌ Not allowed
> class MyException<T> extends Exception { ... }
> 
> try { ... }
> catch (MyException<String> e) { } // type erased — JVM can't distinguish this
> ```

### ✅ Workarounds

**1. Generic constructor in a custom exception:**

```java
class AppException extends Exception {
    public <T> AppException(T context) {
        super("Error with context: " + context.toString());
    }
}
```

**2. Generic fields inside the exception:**

```java
class DataException extends RuntimeException {
    private final Object payload; // or use a generic wrapper

    public <T> DataException(String message, T payload) {
        super(message);
        this.payload = payload;
    }

    public Object getPayload() { return payload; }
}
```

---

## ⚠️ Common Mistakes

> [!danger] Adding to an upper-bounded wildcard collection
> 
> ```java
> List<? extends Number> list = new ArrayList<Integer>();
> list.add(5);    // ❌ Compile error
> list.add(null); // ✅ Only null is allowed
> ```

> [!danger] Using primitives as type parameters
> 
> ```java
> List<int> list = new ArrayList<>();    // ❌
> List<Integer> list = new ArrayList<>(); // ✅
> ```

> [!danger] Static fields with class type parameters
> 
> ```java
> class Box<T> {
>     static T instance; // ❌ Not allowed
> }
> ```

---

#java #generics #type-safety #collections