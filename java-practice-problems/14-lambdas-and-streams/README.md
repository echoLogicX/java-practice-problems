# 14 · Lambdas and Streams

### 1. Lambda Basics  `Easy`
Write a lambda for an interface `Calculator { int operate(int a, int b); }` and use it for addition and multiplication.

**Input**
```
6 3
```
**Output**
```
Add: 9
Multiply: 18
```

### 2. Custom Functional Interface  `Easy`
Create a `@FunctionalInterface` called `Greeter` with `String greet(String name)`. Use a lambda to implement it.

**Input**
```
Asha
```
**Output**
```
Hello, Asha!
```

### 3. Built-in Functional Interfaces  `Easy`
Use `Predicate<Integer>` to test whether a number is even, `Function<Integer,Integer>` to square it, and `Consumer<Integer>` to print it.

**Input**
```
6
```
**Output**
```
Even: true
Square: 36
Printed: 6
```

### 4. Filter Even Numbers  `Easy`
**Input**
```
1 2 3 4 5 6
```
**Output**
```
[2, 4, 6]
```

### 5. Square Each Number  `Easy`
Use `map` and collect the result into a list.

**Input**
```
1 2 3 4
```
**Output**
```
[1, 4, 9, 16]
```

### 6. Sum, Min, Max and Average  `Easy`
Use `IntStream` or `mapToInt`.

**Input**
```
10 20 30 40
```
**Output**
```
Sum: 100
Min: 10
Max: 40
Average: 25.0
```

### 7. Sort Strings by Length  `Easy`
**Input**
```
banana kiwi apple fig
```
**Output**
```
[fig, kiwi, apple, banana]
```

### 8. Count Strings Starting with a Letter  `Easy`
**Input**
```
apple avocado banana apricot
a
```
**Output**
```
3
```

### 9. Distinct and Sorted  `Easy`
**Input**
```
5 3 5 1 3 2
```
**Output**
```
[1, 2, 3, 5]
```

### 10. Joining Strings  `Easy`
Convert every word to upper case and join with `", "`.

**Input**
```
java is fun
```
**Output**
```
JAVA, IS, FUN
```

### 11. Method References  `Medium`
Print each word using `System.out::println`, and convert each to its length using `String::length`.

**Input**
```
one three five
```
**Output**
```
one
three
five
[3, 5, 4]
```

### 12. Group By Length  `Medium`
Use `Collectors.groupingBy`.

**Input**
```
one two three four five six
```
**Output**
```
{3=[one, two, six], 4=[four, five], 5=[three]}
```

### 13. Partition Numbers  `Medium`
Split numbers into even and odd using `Collectors.partitioningBy`.

**Input**
```
1 2 3 4 5 6
```
**Output**
```
{false=[1, 3, 5], true=[2, 4, 6]}
```

### 14. Find Second Highest Number  `Medium`
**Input**
```
10 40 20 40 30
```
**Output**
```
30
```

### 15. Employee Stream Queries  `Medium`
Given employees `(name, dept, salary)`: print the highest-paid employee and the average salary per department.

**Input**
```
Asha IT 80000
Ravi IT 60000
Meena HR 50000
Kiran HR 70000
```
**Output**
```
Highest paid: Asha
IT = 70000.0
HR = 60000.0
```

### 16. Optional  `Medium`
Return an `Optional<String>` from a method that finds a name starting with "R". Print the name or `Not found`.

**Input**
```
Asha Ravi Meena
```
**Output**
```
Ravi
```

### 17. Character Frequency with Streams  `Hard`
**Input**
```
banana
```
**Output**
```
{a=3, b=1, n=2}
```

### 18. flatMap  `Hard`
Flatten a list of lists into a single sorted list.

**Input**
```
[[3, 1], [4, 1], [5, 9]]
```
**Output**
```
[1, 1, 3, 4, 5, 9]
```

### 19. Parallel Stream Sum  `Hard`
Sum the numbers from 1 to 1,000,000 using a parallel stream and compare with a sequential stream.

**Input**
```
1000000
```
**Output**
```
Sequential: 500000500000
Parallel: 500000500000
```
