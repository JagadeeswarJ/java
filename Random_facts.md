## Unstructuredd Random Points..

in java,  int is not implicitly converted to boolean, in expression eval in if(cond..)


If the class is public, the filename must match it.


A common bug occurs when reading a number followed immediately by a text line. The nextInt() method reads only the number token, leaving the trailing newline character (\n) sitting in the buffer. A subsequent nextLine() will instantly consume that leftover newline and return an empty string instead of waiting for new user input

```java
int number = scanner.nextInt();
scanner.nextLine(); // Clear the buffer trash
String text = scanner.nextLine(); // Works as expected now

```

Automatic Resource Closing:

```java
     try (Scanner sc = new Scanner(System.in)) {
            double radius = sc.nextDouble();
            System.out.println("Area: " + pi * radius * radius);

        }

```
