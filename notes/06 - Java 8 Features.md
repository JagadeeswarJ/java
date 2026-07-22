
> **Java 8** (released March 2014) was one of the most significant releases in Java's history, introducing functional programming capabilities, a new Date/Time API, and much more.

---

## Table of Contents

1. [[#Lambda Expressions]]
2. [[#Functional Interfaces]]
3. [[#Method References]]
4. [[#Stream API]]
5. [[#Optional Class]]
6. [[#Default and Static Methods in Interfaces]]
7. [[#New Date and Time API]]
8. [[#Collectors]]
9. [[#forEach and Iterable]]
10. [[#Base64 Encoding & Decoding]]
11. [[#Nashorn JavaScript Engine]]

---

## Lambda Expressions

Lambda expressions bring **functional programming** to Java. They are anonymous functions that can be passed as arguments or stored in variables.

### Syntax

```java
(parameters) -> expression
(parameters) -> { statements; }
```

### Examples

```java
// Before Java 8 — using anonymous class
Runnable r1 = new Runnable() {
    @Override
    public void run() {
        System.out.println("Hello from anonymous class");
    }
};

// Java 8 — using lambda
Runnable r2 = () -> System.out.println("Hello from lambda");

// Lambda with parameters
Comparator<String> comp = (a, b) -> a.compareTo(b);

// Lambda with block body
Comparator<Integer> byLength = (x, y) -> {
    int diff = x - y;
    return diff;
};

// Sorting a list with lambda
List<String> names = Arrays.asList("Charlie", "Alice", "Bob");
names.sort((a, b) -> a.compareTo(b));
System.out.println(names); // [Alice, Bob, Charlie]
```

### Effectively Final Variables

Lambdas can access local variables only if they are **effectively final** (not reassigned after initialization).

```java
String prefix = "Hello";
// prefix = "Hi"; // ❌ Would cause compile error if uncommented
Runnable r = () -> System.out.println(prefix + ", World!");
r.run(); // Hello, World!
```

---

## Functional Interfaces

A **functional interface** has exactly one abstract method. The `@FunctionalInterface` annotation enforces this at compile time.

### Built-in Functional Interfaces

|Interface|Method|Description|
|---|---|---|
|`Predicate<T>`|`boolean test(T t)`|Test a condition|
|`Function<T,R>`|`R apply(T t)`|Transform T → R|
|`Consumer<T>`|`void accept(T t)`|Consume a value|
|`Supplier<T>`|`T get()`|Produce a value|
|`BiFunction<T,U,R>`|`R apply(T t, U u)`|Two inputs → one output|
|`UnaryOperator<T>`|`T apply(T t)`|Same type in/out|
|`BinaryOperator<T>`|`T apply(T t1, T t2)`|Two same-type inputs|

### Examples

```java
// Predicate — test a condition
Predicate<String> isEmpty = String::isEmpty;
Predicate<String> isNotEmpty = isEmpty.negate();
System.out.println(isNotEmpty.test("Java")); // true

// Combining predicates
Predicate<Integer> isPositive = n -> n > 0;
Predicate<Integer> isEven = n -> n % 2 == 0;
Predicate<Integer> isPositiveAndEven = isPositive.and(isEven);
System.out.println(isPositiveAndEven.test(4));  // true
System.out.println(isPositiveAndEven.test(-4)); // false

// Function — transform a value
Function<String, Integer> strToLength = String::length;
Function<Integer, String> intToStr = Object::toString;
Function<String, String> combined = strToLength.andThen(intToStr);
System.out.println(combined.apply("Hello")); // "5"

// Consumer — perform an action
Consumer<String> printer = System.out::println;
Consumer<String> upperPrinter = s -> System.out.println(s.toUpperCase());
Consumer<String> both = printer.andThen(upperPrinter);
both.accept("java"); // prints: java \n JAVA

// Supplier — produce a value
Supplier<List<String>> listFactory = ArrayList::new;
List<String> list = listFactory.get();
list.add("item");

// BiFunction
BiFunction<String, Integer, String> repeat = (s, n) -> s.repeat(n);
System.out.println(repeat.apply("ab", 3)); // ababab
```

### Custom Functional Interface

```java
@FunctionalInterface
interface Transformer<T> {
    T transform(T input);

    // Default methods are allowed
    default Transformer<T> andThen(Transformer<T> after) {
        return input -> after.transform(this.transform(input));
    }
}

Transformer<String> trim = String::trim;
Transformer<String> upper = String::toUpperCase;
Transformer<String> trimAndUpper = trim.andThen(upper);

System.out.println(trimAndUpper.transform("  hello  ")); // HELLO
```

---

## Method References

Method references are shorthand for lambdas that just call an existing method.

### Types of Method References

|Type|Syntax|Equivalent Lambda|
|---|---|---|
|Static method|`ClassName::staticMethod`|`(args) -> ClassName.staticMethod(args)`|
|Instance method (specific instance)|`instance::method`|`(args) -> instance.method(args)`|
|Instance method (arbitrary instance)|`ClassName::instanceMethod`|`(obj, args) -> obj.method(args)`|
|Constructor|`ClassName::new`|`(args) -> new ClassName(args)`|

### Examples

```java
// Static method reference
List<String> names = Arrays.asList("Bob", "Alice", "Charlie");
names.forEach(System.out::println); // same as s -> System.out.println(s)

// Instance method reference (specific object)
String prefix = "Hello, ";
Function<String, String> greeter = prefix::concat;
System.out.println(greeter.apply("World")); // Hello, World

// Instance method reference (arbitrary instance of type)
List<String> words = Arrays.asList("banana", "apple", "cherry");
words.sort(String::compareTo);
System.out.println(words); // [apple, banana, cherry]

Function<String, String> toUpper = String::toUpperCase;
System.out.println(toUpper.apply("java")); // JAVA

// Constructor reference
Supplier<ArrayList<String>> listMaker = ArrayList::new;
ArrayList<String> myList = listMaker.get();

Function<String, StringBuilder> sbMaker = StringBuilder::new;
StringBuilder sb = sbMaker.apply("Hello");
System.out.println(sb.reverse()); // olleH
```

---

## Stream API

The **Stream API** allows functional-style operations on sequences of elements (from collections, arrays, I/O, etc.).

### Stream Pipeline

```
Source → Intermediate Operations (lazy) → Terminal Operation (eager)
```

### Creating Streams

```java
// From a Collection
List<String> list = List.of("a", "b", "c");
Stream<String> s1 = list.stream();

// Parallel stream
Stream<String> s2 = list.parallelStream();

// From an array
Stream<Integer> s3 = Arrays.stream(new Integer[]{1, 2, 3});

// Stream.of
Stream<String> s4 = Stream.of("x", "y", "z");

// Infinite streams
Stream<Integer> naturals = Stream.iterate(1, n -> n + 1);
Stream<Double> randoms  = Stream.generate(Math::random);
```

### Intermediate Operations (return a Stream)

```java
List<String> words = Arrays.asList("hello", "world", "java", "stream", "api");

// filter — keep elements matching predicate
words.stream()
     .filter(w -> w.length() > 4)
     .forEach(System.out::println); // hello, world, stream

// map — transform each element
words.stream()
     .map(String::toUpperCase)
     .forEach(System.out::println); // HELLO, WORLD, JAVA, STREAM, API

// flatMap — flatten nested streams
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3, 4));
nested.stream()
      .flatMap(Collection::stream)
      .forEach(System.out::print); // 1234

// distinct, sorted, limit, skip
Stream.of(3, 1, 4, 1, 5, 9, 2, 6, 5)
      .distinct()          // [3, 1, 4, 5, 9, 2, 6]
      .sorted()            // [1, 2, 3, 4, 5, 6, 9]
      .skip(2)             // [3, 4, 5, 6, 9]
      .limit(3)            // [3, 4, 5]
      .forEach(System.out::print); // 345

// peek — for debugging, passes element through unchanged
List<Integer> result = Stream.of(1, 2, 3, 4, 5)
      .peek(n -> System.out.println("Before: " + n))
      .filter(n -> n % 2 == 0)
      .peek(n -> System.out.println("After filter: " + n))
      .collect(Collectors.toList());
```

### Terminal Operations (produce a result)

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// collect
List<Integer> evens = numbers.stream()
    .filter(n -> n % 2 == 0)
    .collect(Collectors.toList());
// [2, 4, 6, 8, 10]

// count
long count = numbers.stream().filter(n -> n > 5).count();
// 5

// reduce
int sum = numbers.stream().reduce(0, Integer::sum);
// 55

Optional<Integer> max = numbers.stream().reduce(Integer::max);
max.ifPresent(System.out::println); // 10

// min / max
Optional<Integer> min = numbers.stream().min(Integer::compareTo);
// Optional[1]

// findFirst / findAny
Optional<Integer> first = numbers.stream().filter(n -> n > 3).findFirst();
// Optional[4]

// anyMatch / allMatch / noneMatch
boolean anyOver5  = numbers.stream().anyMatch(n -> n > 5);   // true
boolean allOver0  = numbers.stream().allMatch(n -> n > 0);   // true
boolean noneNeg   = numbers.stream().noneMatch(n -> n < 0);  // true

// forEach
numbers.stream().forEach(n -> System.out.print(n + " "));

// toArray
Object[] arr = numbers.stream().filter(n -> n < 4).toArray();
// [1, 2, 3]
```

### Numeric Streams

```java
// IntStream, LongStream, DoubleStream — avoid boxing overhead
IntStream.range(1, 6).forEach(System.out::print);  // 12345
IntStream.rangeClosed(1, 5).sum();                  // 15

// Convert to numeric stream
int total = Stream.of("a", "bb", "ccc")
                  .mapToInt(String::length)
                  .sum(); // 6

OptionalDouble avg = IntStream.of(1, 2, 3, 4, 5).average();
// OptionalDouble[3.0]

// IntStream.of
IntStream.of(5, 3, 1, 4, 2)
         .sorted()
         .boxed()
         .collect(Collectors.toList()); // [1, 2, 3, 4, 5]
```

---

## Optional Class

`Optional<T>` is a container that may or may not hold a non-null value. It eliminates `NullPointerException` by forcing explicit null handling.

### Creating an Optional

```java
Optional<String> full    = Optional.of("Hello");       // non-null value
Optional<String> empty   = Optional.empty();           // empty
Optional<String> nullable = Optional.ofNullable(null); // may be null
```

### Using an Optional

```java
Optional<String> name = Optional.of("Java 8");

// Check presence
name.isPresent();   // true
name.isEmpty();     // false (Java 11+, but worth noting)

// Get value (throws NoSuchElementException if empty — use sparingly)
name.get(); // "Java 8"

// ifPresent — run action only if value exists
name.ifPresent(n -> System.out.println("Name: " + n));

// orElse — default if empty
String val = Optional.<String>empty().orElse("default"); // "default"

// orElseGet — lazy default via Supplier
String val2 = Optional.<String>empty().orElseGet(() -> "computed default");

// orElseThrow — throw exception if empty
String val3 = name.orElseThrow(() -> new IllegalStateException("Missing name"));

// map — transform if present
Optional<Integer> len = name.map(String::length); // Optional[6]

// flatMap — when mapping returns Optional
Optional<Optional<String>> nested = name.map(Optional::of);
Optional<String> flat = name.flatMap(Optional::of); // Optional[Java 8]

// filter — keep only if predicate matches
Optional<String> longName = name.filter(n -> n.length() > 3); // Optional[Java 8]
Optional<String> shortName = name.filter(n -> n.length() < 3); // Optional.empty
```

### Real-world Pattern

```java
// Without Optional (error-prone)
public String getCityOld(User user) {
    if (user != null && user.getAddress() != null) {
        return user.getAddress().getCity();
    }
    return "Unknown";
}

// With Optional (clean, safe)
public String getCity(User user) {
    return Optional.ofNullable(user)
                   .map(User::getAddress)
                   .map(Address::getCity)
                   .orElse("Unknown");
}
```

---

## Default and Static Methods in Interfaces

Java 8 allows interfaces to have **default** (concrete) and **static** methods, enabling backward-compatible API evolution.

### Default Methods

```java
interface Vehicle {
    String getBrand();

    default String describe() {
        return "Vehicle brand: " + getBrand();
    }

    default void start() {
        System.out.println(getBrand() + " is starting...");
    }
}

class Car implements Vehicle {
    @Override
    public String getBrand() { return "Toyota"; }
    // inherits describe() and start() from interface
}

class SportsCar implements Vehicle {
    @Override
    public String getBrand() { return "Ferrari"; }

    @Override
    public void start() { // override if needed
        System.out.println(getBrand() + " ROARS to life!");
    }
}

Vehicle car = new Car();
car.start(); // Toyota is starting...
```

### Resolving Diamond Problem

```java
interface A {
    default String hello() { return "Hello from A"; }
}
interface B extends A {
    default String hello() { return "Hello from B"; }
}

class C implements A, B {
    @Override
    public String hello() {
        return B.super.hello(); // explicitly choose B's version
    }
}
```

### Static Methods in Interfaces

```java
interface MathUtils {
    static int square(int n) { return n * n; }
    static int cube(int n)   { return n * n * n; }
}

// Called via interface name — NOT via instance
System.out.println(MathUtils.square(5)); // 25
System.out.println(MathUtils.cube(3));   // 27
```

---

## New Date and Time API

`java.time` (inspired by Joda-Time) replaces the broken `java.util.Date` and `java.util.Calendar`. All classes are **immutable** and **thread-safe**.

### Core Classes

| Class               | Description                                 |
| ------------------- | ------------------------------------------- |
| `LocalDate`         | Date without time (2024-01-15)              |
| `LocalTime`         | Time without date (14:30:00)                |
| `LocalDateTime`     | Date + time, no timezone                    |
| `ZonedDateTime`     | Date + time + timezone                      |
| `Instant`           | Machine timestamp (epoch-based)             |
| `Duration`          | Time-based amount (hours, minutes, seconds) |
| `Period`            | Date-based amount (years, months, days)     |
| `DateTimeFormatter` | Format/parse dates                          |

### Examples

```java
// LocalDate
LocalDate today = LocalDate.now();             // 2026-05-04
LocalDate birthday = LocalDate.of(1995, 6, 15);
LocalDate nextWeek = today.plusDays(7);
LocalDate lastMonth = today.minusMonths(1);

System.out.println(today.getDayOfWeek());     // MONDAY
System.out.println(today.isLeapYear());       // false
System.out.println(birthday.isBefore(today)); // true

// LocalTime
LocalTime now = LocalTime.now();               // e.g. 10:30:45.123
LocalTime meeting = LocalTime.of(14, 30, 0);
LocalTime oneHourLater = meeting.plusHours(1);

System.out.println(meeting.getHour());         // 14
System.out.println(meeting.isAfter(now));      // true or false

// LocalDateTime
LocalDateTime ldt = LocalDateTime.now();
LocalDateTime specific = LocalDateTime.of(2026, Month.JUNE, 15, 10, 30);
LocalDateTime tomorrow = ldt.plusDays(1);

// ZonedDateTime
ZonedDateTime utc = ZonedDateTime.now(ZoneId.of("UTC"));
ZonedDateTime ist = ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));
System.out.println(ist.getOffset()); // +05:30

// Convert between zones
ZonedDateTime nyTime = utc.withZoneSameInstant(ZoneId.of("America/New_York"));

// Instant (UTC machine time)
Instant start = Instant.now();
// ... some operation ...
Instant end = Instant.now();
Duration elapsed = Duration.between(start, end);
System.out.println(elapsed.toMillis() + " ms");

// Period (date difference)
LocalDate from = LocalDate.of(2020, 1, 1);
LocalDate to   = LocalDate.of(2026, 5, 4);
Period period  = Period.between(from, to);
System.out.printf("%d years, %d months, %d days%n",
    period.getYears(), period.getMonths(), period.getDays());
// 6 years, 4 months, 3 days

// DateTimeFormatter
DateTimeFormatter fmt1 = DateTimeFormatter.ofPattern("dd-MM-yyyy");
String formatted = today.format(fmt1);          // 04-05-2026
LocalDate parsed = LocalDate.parse("15-06-1995", fmt1);

DateTimeFormatter fmt2 = DateTimeFormatter.ofPattern("dd MMM yyyy HH:mm");
System.out.println(LocalDateTime.now().format(fmt2)); // 04 May 2026 10:30

// ISO formatters
System.out.println(today.format(DateTimeFormatter.ISO_DATE)); // 2026-05-04
```

---

## Collectors

`Collectors` is a utility class providing common `Collector` implementations for the `Stream.collect()` terminal operation.

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie", "Anna", "Brian");
List<Integer> nums  = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// toList / toSet / toUnmodifiableList
List<String> list     = names.stream().collect(Collectors.toList());
Set<String>  set      = names.stream().collect(Collectors.toSet());

// toMap
Map<String, Integer> nameLengths = names.stream()
    .collect(Collectors.toMap(
        n -> n,          // key
        String::length   // value
    ));
// {Alice=5, Bob=3, Charlie=7, Anna=4, Brian=5}

// groupingBy — group elements by a classifier
Map<Integer, List<String>> byLength = names.stream()
    .collect(Collectors.groupingBy(String::length));
// {3=[Bob], 4=[Anna], 5=[Alice, Brian], 7=[Charlie]}

// groupingBy with downstream collector
Map<Integer, Long> countByLength = names.stream()
    .collect(Collectors.groupingBy(String::length, Collectors.counting()));
// {3=1, 4=1, 5=2, 7=1}

// partitioningBy — split into true/false map
Map<Boolean, List<Integer>> partition = nums.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));
// {false=[1,3,5,7,9], true=[2,4,6,8,10]}

// joining — concatenate strings
String joined = names.stream()
    .collect(Collectors.joining(", ", "[", "]"));
// [Alice, Bob, Charlie, Anna, Brian]

// summarizingInt
IntSummaryStatistics stats = nums.stream()
    .collect(Collectors.summarizingInt(Integer::intValue));
System.out.println(stats.getMin());     // 1
System.out.println(stats.getMax());     // 10
System.out.println(stats.getAverage()); // 5.5
System.out.println(stats.getSum());     // 55
System.out.println(stats.getCount());   // 10

// counting
long countA = names.stream()
    .filter(n -> n.startsWith("A"))
    .collect(Collectors.counting()); // 2

// toUnmodifiableList (Java 10+), but Collectors.toList() is common in Java 8
```

---

## forEach and Iterable

Java 8 adds `forEach` to `Iterable` (and `Map`).

```java
// Iterable.forEach
List<String> fruits = Arrays.asList("Apple", "Banana", "Cherry");
fruits.forEach(System.out::println);
fruits.forEach(f -> System.out.println(f.toLowerCase()));

// Map.forEach
Map<String, Integer> scores = new HashMap<>();
scores.put("Alice", 95);
scores.put("Bob", 80);
scores.put("Charlie", 90);

scores.forEach((name, score) ->
    System.out.println(name + " scored " + score));

// Map.getOrDefault
int aliceScore = scores.getOrDefault("Alice", 0);   // 95
int daveScore  = scores.getOrDefault("Dave", 0);    // 0

// Map.putIfAbsent
scores.putIfAbsent("Dave", 70);  // adds Dave=70
scores.putIfAbsent("Alice", 0);  // Alice stays 95

// Map.computeIfAbsent / computeIfPresent
Map<String, List<String>> groups = new HashMap<>();
groups.computeIfAbsent("fruits", k -> new ArrayList<>()).add("Apple");
groups.computeIfAbsent("fruits", k -> new ArrayList<>()).add("Mango");
// {fruits=[Apple, Mango]}

scores.computeIfPresent("Bob", (k, v) -> v + 5); // Bob becomes 85

// Map.merge
scores.merge("Alice", 5, Integer::sum); // Alice becomes 100
scores.merge("Eve", 88, Integer::sum);  // Eve is new, gets 88
```

---

## Base64 Encoding & Decoding

Java 8 ships with a built-in `java.util.Base64` class.

```java
// Basic encoding/decoding
String original = "Hello, Java 8!";
String encoded  = Base64.getEncoder().encodeToString(original.getBytes());
System.out.println(encoded); // SGVsbG8sIEphdmEgOCE=

byte[] decodedBytes = Base64.getDecoder().decode(encoded);
String decoded      = new String(decodedBytes);
System.out.println(decoded); // Hello, Java 8!

// URL-safe encoding (replaces + with - and / with _)
String urlEncoded = Base64.getUrlEncoder().encodeToString(original.getBytes());

// MIME encoding (line-length 76 chars, CRLF line separator)
String mimeEncoded = Base64.getMimeEncoder().encodeToString(original.getBytes());

// Encoding without padding
String noPad = Base64.getEncoder().withoutPadding()
                     .encodeToString(original.getBytes());
```

---

## Nashorn JavaScript Engine

Java 8 ships with **Nashorn**, a high-performance JavaScript engine (replaced Rhino).

> ⚠️ Nashorn was deprecated in Java 11 and removed in Java 15. Prefer GraalVM for modern polyglot use.

```java
import javax.script.*;

ScriptEngine engine = new ScriptEngineManager().getEngineByName("nashorn");

// Evaluate JavaScript
engine.eval("print('Hello from JavaScript!')");

// Pass Java values to JS
engine.put("name", "Java 8");
engine.eval("print('Hello from ' + name)");

// Get results back
Object result = engine.eval("2 + 2");
System.out.println(result); // 4

// Call a JS function from Java
engine.eval("function greet(name) { return 'Hello, ' + name + '!'; }");
Invocable invocable = (Invocable) engine;
String greeting = (String) invocable.invokeFunction("greet", "World");
System.out.println(greeting); // Hello, World!
```

---

## Summary Table

|Feature|Package / Class|Key Benefit|
|---|---|---|
|Lambda Expressions|`java.util.function`|Concise anonymous functions|
|Functional Interfaces|`java.util.function`|Type-safe function objects|
|Method References|—|Even shorter lambdas|
|Stream API|`java.util.stream`|Declarative data processing|
|Optional|`java.util.Optional`|Null-safe containers|
|Default Methods|Interfaces|Backward-compatible APIs|
|Date/Time API|`java.time`|Immutable, thread-safe dates|
|Collectors|`java.util.stream.Collectors`|Rich stream aggregations|
|Base64|`java.util.Base64`|Built-in encoding/decoding|
|Nashorn|`javax.script`|JS scripting (deprecated in 11)|

---

## Tags

#java #java8 #lambdas #streams #functionalprogramming #backend #reference