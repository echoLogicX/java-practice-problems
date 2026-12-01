# 09 · Methods and Recursion

### 1. Method to Add Two Numbers  `Easy`
Write a method `int add(int a, int b)` and call it from `main`.

**Input**
```
4 9
```
**Output**
```
13
```

### 2. Method Overloading  `Easy`
Write overloaded `area` methods: `area(double r)` for a circle, `area(int l, int b)` for a rectangle and `area(int s, int s2, int s3)` returning the volume of a cuboid. Call all three.

**Input**
```
Circle radius: 2.0
Rectangle: 4 5
Cuboid: 2 3 4
```
**Output**
```
Circle: 12.57
Rectangle: 20
Cuboid: 24
```

### 3. Varargs Sum  `Easy`
Write `int sum(int... nums)` and call it with different numbers of arguments.

**Input**
```
sum(1, 2, 3, 4)
sum(10)
sum()
```
**Output**
```
10
10
0
```

### 4. Pass by Value  `Medium`
Write a method that tries to swap two `int` parameters and another that modifies an array element. Print the values in `main` after each call and observe the difference.

**Input**
```
a = 1, b = 2, arr = [5, 6]
```
**Output**
```
After swap(a, b): a = 1, b = 2
After modify(arr): arr = [99, 6]
```

### 5. Factorial (Recursion)  `Easy`
**Input**
```
5
```
**Output**
```
120
```

### 6. Nth Fibonacci (Recursion)  `Easy`
Using `fib(0) = 0` and `fib(1) = 1`.

**Input**
```
6
```
**Output**
```
8
```

### 7. Sum of Digits (Recursion)  `Easy`
**Input**
```
1234
```
**Output**
```
10
```

### 8. Power (Recursion)  `Easy`
**Input**
```
2 5
```
**Output**
```
32
```

### 9. Reverse a String (Recursion)  `Easy`
**Input**
```
recursion
```
**Output**
```
noisrucer
```

### 10. Palindrome Check (Recursion)  `Easy`
**Input**
```
racecar
```
**Output**
```
Palindrome
```

### 11. GCD (Euclid, Recursion)  `Easy`
**Input**
```
48 18
```
**Output**
```
6
```

### 12. Print 1 to N and N to 1 (Recursion)  `Easy`
**Input**
```
5
```
**Output**
```
1 2 3 4 5
5 4 3 2 1
```

### 13. Tower of Hanoi  `Medium`
Print the moves to shift `n` disks from rod A to rod C using rod B.

**Input**
```
2
```
**Output**
```
Move disk 1 from A to B
Move disk 2 from A to C
Move disk 1 from B to C
```

### 14. Binary Search (Recursion)  `Medium`
The last line is the key. Print the index or `-1`.

**Input**
```
6
2 5 8 12 16 23
12
```
**Output**
```
3
```

### 15. Climbing Stairs  `Medium`
You can climb 1 or 2 steps at a time. Count the distinct ways to reach step `n`.

**Input**
```
4
```
**Output**
```
5
```

### 16. All Subsets  `Medium`
Print every subset of the given array (any order is fine).

**Input**
```
2
1 2
```
**Output**
```
[]
[1]
[2]
[1, 2]
```

### 17. Permutations of a String  `Hard`
Print every permutation (any order is fine).

**Input**
```
abc
```
**Output**
```
abc
acb
bac
bca
cab
cba
```

### 18. Subset Sum  `Hard`
Check whether any subset of the array adds up to the target (last line).

**Input**
```
5
3 34 4 12 5
9
```
**Output**
```
Yes
```

### 19. N-Queens (Count Solutions)  `Hard`
Count the ways to place `N` queens on an `N × N` board so none attack each other.

**Input**
```
4
```
**Output**
```
2
```

### 20. Generate Balanced Parentheses  `Hard`
Print all valid combinations of `n` pairs of parentheses.

**Input**
```
3
```
**Output**
```
((()))
(()())
(())()
()(())
()()()
```
