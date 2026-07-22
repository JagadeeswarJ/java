
> [!abstract] Overview The **Iterable** interface provides a standard way to traverse a collection. Java collections expose **`Iterator`** and **`ListIterator`** — both designed for safe, in-flight modification of elements while looping.

---

## 🧭 Iterator

The basic cursor for moving through a collection — **forward only**.

```java
List<String> names = new ArrayList<>(List.of("Alice", "Bob", "Charlie"));
Iterator<String> it = names.iterator();

while (it.hasNext()) {
    String name = it.next();
    if (name.equals("Bob")) {
        it.remove(); // ✅ safe removal during iteration
    }
}
```

> [!warning] Never modify a collection directly while iterating Using `list.remove()` inside a regular `for-each` loop throws a **`ConcurrentModificationException`**. Always use the iterator's own methods instead.
> 
> ```java
> // ❌ Throws ConcurrentModificationException
> for (String name : names) {
>     if (name.equals("Bob")) names.remove(name);
> }
> 
> // ✅ Safe — use iterator.remove()
> Iterator<String> it = names.iterator();
> while (it.hasNext()) {
>     if (it.next().equals("Bob")) it.remove();
> }
> ```

### Iterator Methods

|Method|Description|
|---|---|
|`hasNext()`|Returns `true` if more elements exist|
|`next()`|Returns the next element and advances the cursor|
|`remove()`|Removes the last element returned by `next()`|

---

## 🔃 ListIterator

A more powerful iterator — available only on **`List`** types. Supports bidirectional traversal and in-flight add, update, and delete.

```java
List<String> items = new ArrayList<>(List.of("A", "B", "C"));
ListIterator<String> lit = items.listIterator();

// Forward pass — update elements
while (lit.hasNext()) {
    String item = lit.next();
    lit.set(item + "!"); // ✅ update in-flight
}

// Backward pass — iterate in reverse
while (lit.hasPrevious()) {
    System.out.println(lit.previous());
}
// Output: C!  B!  A!
```

### ListIterator Methods

|Method|Description|
|---|---|
|`hasNext()`|`true` if a next element exists|
|`next()`|Returns the next element|
|`hasPrevious()`|`true` if a previous element exists|
|`previous()`|Returns the previous element (moves cursor back)|
|`set(E e)`|Replaces the last element returned by `next()` or `previous()`|
|`add(E e)`|Inserts an element at the current cursor position|
|`remove()`|Removes the last element returned by `next()` or `previous()`|

---

## ⚡ Iterator vs ListIterator

|Feature|`Iterator`|`ListIterator`|
|---|---|---|
|**Direction**|Forward only ➡️|Bidirectional ↔️|
|**Works on**|Any `Collection`|`List` only|
|**`set()` (update)**|❌|✅|
|**`add()`**|❌|✅|
|**`remove()`**|✅|✅|
|**Index access**|❌|✅ `nextIndex()` / `previousIndex()`|

---

#java #collections #iterator #iterable