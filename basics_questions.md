# Java for DSA Bootcamp - Practice Roadmap

---

# Session 1 - Java Fundamentals

## Level 1 - Basics

### 1. Hello World
Print the message:
```
Hello, World!
```

### 2. Personal Information
Print your:
- Name
- Age
- CGPA

Each on a new line.

### 3. Swap Two Numbers
Given two integers, swap their values and print the result.
- Solve using a temporary variable.
- (Optional) Solve without a temporary variable.

### 4. Area of a Circle
Given the radius, calculate and print the area of the circle.

Formula:
```
Area = π × r × r
```

### 5. Celsius to Fahrenheit
Given temperature in Celsius, convert it to Fahrenheit.

Formula:
```
F = (C × 9 / 5) + 32
```

---

## Level 2 - Conditionals

### 6. Even or Odd
Given an integer, determine whether it is even or odd.

### 7. Largest of Three Numbers
Given three integers, print the largest number.

### 8. Leap Year
Given a year, determine whether it is a leap year.

Rules:
- Divisible by 400 → Leap Year
- Divisible by 100 → Not Leap Year
- Divisible by 4 → Leap Year
- Otherwise → Not Leap Year

### 9. Calculator
Given:
- Two numbers
- An operator (`+`, `-`, `*`, `/`, `%`)

Perform the operation using a `switch` statement.

### 10. Positive, Negative or Zero
Given an integer, determine whether it is:
- Positive
- Negative
- Zero

---

## Level 3 - Loops

### 11. Multiplication Table
Given an integer `n`, print its multiplication table from 1 to 10.

Example:
```
5 x 1 = 5
...
5 x 10 = 50
```

### 12. Sum of First N Numbers
Given `n`, calculate the sum of numbers from `1` to `n`.

### 13. Reverse a Number
Given an integer, print its digits in reverse order.

Example:
```
Input: 12345
Output: 54321
```

### 14. Count Digits
Given an integer, count and print the total number of digits.

### 15. Palindrome Number
Determine whether a given integer is a palindrome.

Example:
```
121 -> Palindrome
123 -> Not Palindrome
```

### 16. Armstrong Number
Determine whether a given integer is an Armstrong number.

Example:
```
153 -> Armstrong
123 -> Not Armstrong
```

### 17. Prime Number
Determine whether a given integer is prime.

### 18. Factorial
Calculate the factorial of a given integer.

Example:
```
5! = 120
```

### 19. Fibonacci Series
Given `n`, print the first `n` Fibonacci numbers.

### 20. Greatest Common Divisor (GCD)
Given two integers, find and print their Greatest Common Divisor.

---

# Session 2 - Arrays

Read:
- Arrays

## Practice

### 21. Maximum Element
Find the largest element in an array.

### 22. Minimum Element
Find the smallest element in an array.

### 23. Second Largest Element
Find the second largest distinct element in an array.

### 24. Reverse an Array
Reverse the array in-place.

### 25. Linear Search
Given a target element, determine whether it exists in the array.

### 26. Frequency Count
Print the frequency of every element in the array.

Example:
```
1 2 2 3 1

1 -> 2
2 -> 2
3 -> 1
```

### 27. Move Zeroes
Move all zeroes to the end while maintaining the order of non-zero elements.

Example:
```
Input:
0 1 0 3 12

Output:
1 3 12 0 0
```

### 28. Remove Duplicates
Remove duplicate elements from a sorted array and return the new length.

---

# Session 3 - Strings

Read:
- Strings

## Practice

### 29. Reverse a String
Reverse the given string.

### 30. Palindrome String
Determine whether a string is a palindrome.

### 31. Count Vowels
Count the total number of vowels in a string.

### 32. Count Words
Count the total number of words in a sentence.

### 33. Toggle Case
Convert:
- Uppercase → Lowercase
- Lowercase → Uppercase

### 34. Longest Word
Find the longest word in a sentence.

---

# Session 4 - ArrayList

Read:
- ArrayList

Skip:
- Vector
- CopyOnWriteArrayList

## Practice

### 35. Store Student Marks
Store marks of students using an `ArrayList`.

### 36. Insert Element
Insert an element at a given index.

### 37. Delete Element
Remove an element by index.

### 38. Update Element
Replace an existing element.

### 39. Average Marks
Find the average of all marks stored in the `ArrayList`.

### 40. Maximum Marks
Find the highest mark in the `ArrayList`.

## DSA Problems

### 41. Two Sum
Return the indices of two numbers whose sum equals the target.

### 42. Contains Duplicate
Determine whether an array contains duplicate values.

---

# Session 5 - HashMap & HashSet

Read:
- HashMap
- HashSet

Skip:
- LinkedHashMap
- TreeMap
- WeakHashMap
- IdentityHashMap

## Practice

### 43. Frequency Count
Count the frequency of each element using a `HashMap`.

### 44. First Unique Character
Find the first character that appears only once in a string.

### 45. Majority Element
Find the element appearing more than `n / 2` times.

### 46. Intersection of Two Arrays
Return the common elements present in both arrays.

---

# Session 6 - Queue & PriorityQueue

Read:
- ArrayDeque
- PriorityQueue

Skip:
- BlockingQueue
- Concurrent Queues

## DSA Problems

### 47. Valid Parentheses
Determine whether an expression containing `()`, `{}`, and `[]` is balanced.

### 48. Implement Queue
Implement a Queue using either:
- Two Stacks, or
- `ArrayDeque`

### 49. Kth Largest Element
Find the Kth largest element in an array using a `PriorityQueue`.