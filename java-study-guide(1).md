# Java Assessment — Full Coverage Map

This is the master checklist. We'll go topic by topic in depth after this.

---

## 1. Java Basics
- Primitive types (8): sizes, ranges, default values, `byte/short/int/long/float/double/char/boolean`
- Wrapper classes: autoboxing/unboxing, `Integer` cache (-128 to 127) gotcha with `==`
- Variables: instance vs static vs local; default values (local vars have NONE — compile error if unused)
- Type casting: widening (implicit) vs narrowing (explicit), overflow behavior
- Operators: `==` vs `.equals()`, `&` vs `&&` (short-circuit), ternary, bitwise ops
- Control flow: switch (fall-through!), enhanced switch (`->`), labeled break/continue
- Arrays: fixed size, default values, `Arrays.sort()`, multi-dimensional (jagged arrays)
- String: immutability, String pool, `new String()` vs literal, `StringBuilder` vs `StringBuffer` (thread safety)
- `final` keyword: final variable/method/class — what each prevents

## 2. OOP — 4 Pillars
**Encapsulation**
- Private fields + public getters/setters, why (validation, control)

**Inheritance**
- `extends` (single inheritance for classes), `super()` call rules (must be first statement)
- Method overriding rules: same signature, covariant return types, can't reduce access modifier, can't throw broader checked exceptions
- Constructor chaining, no constructor inheritance

**Polymorphism**
- Compile-time (overloading) vs runtime (overriding)
- Overloading rules: differ by params (number/type/order), NOT by return type alone
- Dynamic method dispatch — object type decides at runtime, reference type decides at compile time (edge case: field access is NOT polymorphic, only methods)
- `instanceof` and downcasting, `ClassCastException`

**Abstraction**
- Abstract class vs Interface — key differences:
  - Abstract class: can have state, constructors, any access modifier on methods
  - Interface: only `public` (implicit), `static`/`default`/`private` methods since Java 8/9, fields are implicitly `public static final`
  - Multiple interface implementation vs single class extension
  - Diamond problem with default methods — resolution rules

## 3. Static
- Static variables: shared across instances, memory (class area)
- Static methods: no `this`, can't access instance members directly, can't be overridden (only hidden — method hiding vs overriding is a classic trick question)
- Static blocks: execution order (static blocks → instance blocks → constructor), run once at class load
- Static nested class vs inner class (non-static) — inner class needs outer instance
- Can you call static method via instance reference? (Yes, but discouraged — resolved at compile time)
- Static import

## 4. Access Modifiers
| Modifier | Class | Package | Subclass | World |
|---|---|---|---|---|
| private | ✅ | ❌ | ❌ | ❌ |
| default | ✅ | ✅ | ❌ | ❌ |
| protected | ✅ | ✅ | ✅ | ❌ |
| public | ✅ | ✅ | ✅ | ✅ |
- Edge case: protected subclass access only through subclass reference, not through unrelated object of same package in some cases
- Top-level class can only be `public` or default (no private/protected)
- Overriding can't narrow visibility

## 5. Collections Framework
- Hierarchy: `Collection` → `List`, `Set`, `Queue`; `Map` is separate (not a Collection)
- **List**: `ArrayList` (resizable array, fast random access, slow insert/delete mid-list) vs `LinkedList` (doubly linked, fast insert/delete, slow random access) vs `Vector`/`Stack` (legacy, synchronized)
- **Set**: `HashSet` (no order, O(1)), `LinkedHashSet` (insertion order), `TreeSet` (sorted, `Comparable`/`Comparator`, `NavigableSet` methods)
- **Map**: `HashMap` (allows one null key), `LinkedHashMap`, `TreeMap` (sorted by key), `Hashtable` (legacy, synchronized, no nulls)
- `HashMap` internals: hashing, buckets, load factor (0.75), resize/rehash, treeification (Java 8+, bucket→tree at 8 collisions)
- `equals()` + `hashCode()` contract — MUST override both together; consequences of breaking it in HashSet/HashMap
- `Comparable` (`compareTo`, natural ordering, one per class) vs `Comparator` (`compare`, multiple, external)
- Iterator vs ListIterator (bidirectional); `ConcurrentModificationException` — fail-fast (most collections) vs fail-safe (`CopyOnWriteArrayList`, `ConcurrentHashMap`)
- Removing while iterating: use `Iterator.remove()`, not collection's own remove
- `Collections` utility class: `sort`, `reverse`, `unmodifiableList`, `synchronizedList`
- Generics with collections: type erasure, bounded types (`<T extends Comparable<T>>`), wildcards (`? extends`, `? super`)

## 6. Stream API
- Creation: `.stream()`, `Stream.of()`, `IntStream.range()`
- Intermediate (lazy, return Stream): `filter`, `map`, `flatMap`, `sorted`, `distinct`, `limit`, `skip`, `peek`
- Terminal (eager, trigger execution): `collect`, `forEach`, `reduce`, `count`, `anyMatch/allMatch/noneMatch`, `findFirst/findAny`
- Streams are single-use — reusing a consumed stream throws `IllegalStateException`
- `map` vs `flatMap` — flattening nested structures (e.g., List<List<T>>)
- `Collectors`: `toList`, `toSet`, `toMap` (duplicate key merge function!), `groupingBy`, `partitioningBy`, `joining`, `counting`, `summingInt`
- `reduce()`: identity, accumulator, combiner — behavior with empty streams
- Parallel streams: `.parallelStream()`, when it helps vs hurts (small data = overhead), thread safety concerns
- `Optional`: `isPresent`, `orElse` vs `orElseGet` (eager vs lazy) vs `orElseThrow`, avoiding `Optional.get()` without check
- Functional interfaces used by streams: `Predicate`, `Function`, `Consumer`, `Supplier`, `BiFunction`
- Lambda syntax, method references (`Class::method`, `instance::method`, `Class::new`)

## 7. Commonly Bundled Extra Topics (likely to appear)
- Exception handling: checked vs unchecked, `try-with-resources`, finally execution guarantees, custom exceptions
- `this` vs `super`
- Interfaces functional (`@FunctionalInterface`) — SAM (Single Abstract Method) rule
- Immutability: how to make a class immutable (final class, final fields, no setters, defensive copies)
- `String.format`, `equals` chain pitfalls (null checks, `Objects.equals`)

---

Say which number (or topic name) you want to start with, and we'll go deep with examples + tricky MCQ-style edge cases.
