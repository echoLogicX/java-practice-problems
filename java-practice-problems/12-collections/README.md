# 12 · Collections

### 1. ArrayList Operations  `Easy`
Add 10, 20, 30 to an `ArrayList`, insert 15 at index 1, remove the element 30 and print the list and its size.

**Input**
```
(none)
```
**Output**
```
[10, 15, 20]
Size: 3
```

### 2. Reverse and Sort a List  `Easy`
**Input**
```
5 3 8 1
```
**Output**
```
Sorted: [1, 3, 5, 8]
Reversed: [8, 5, 3, 1]
```

### 3. Remove Duplicates Using a Set  `Easy`
**Input**
```
1 2 2 3 4 4 5
```
**Output**
```
[1, 2, 3, 4, 5]
```

### 4. Word Count with HashMap  `Easy`
Print each word and its frequency in order of first appearance (use `LinkedHashMap`).

**Input**
```
to be or not to be
```
**Output**
```
to = 2
be = 2
or = 1
not = 1
```

### 5. TreeMap Sorted Keys  `Easy`
Store name → marks in a `TreeMap` and print the entries sorted by name.

**Input**
```
Ravi 80, Asha 92, Meena 75
```
**Output**
```
Asha = 92
Meena = 75
Ravi = 80
```

### 6. Find Common Elements  `Easy`
Print elements that appear in both lists (use a `Set`).

**Input**
```
1 2 3 4 5
4 5 6 7
```
**Output**
```
[4, 5]
```

### 7. Union and Intersection of Sets  `Easy`
**Input**
```
1 2 3
2 3 4
```
**Output**
```
Union: [1, 2, 3, 4]
Intersection: [2, 3]
```

### 8. Iterate a HashMap  `Easy`
Iterate using `entrySet()` and print key-value pairs, then print only the keys and only the values.

**Input**
```
{1=A, 2=B, 3=C}
```
**Output**
```
1 -> A
2 -> B
3 -> C
Keys: [1, 2, 3]
Values: [A, B, C]
```

### 9. LinkedList as Queue and Deque  `Medium`
Perform `addFirst(1)`, `addLast(2)`, `addFirst(3)`, `removeLast()`, and print the list.

**Input**
```
(none)
```
**Output**
```
[3, 1]
```

### 10. Stack: Reverse a String  `Easy`
**Input**
```
stack
```
**Output**
```
kcats
```

### 11. Stack: Balanced Brackets  `Medium`
**Input**
```
{[(a+b)*c]-d}
```
**Output**
```
Balanced
```

### 12. Queue Using Two Stacks  `Medium`
Implement `enqueue` and `dequeue` using only two `Stack` objects.

**Input**
```
enqueue 1, enqueue 2, dequeue, enqueue 3, dequeue
```
**Output**
```
1
2
```

### 13. PriorityQueue: K Largest Elements  `Medium`
**Input**
```
6
3 2 1 5 6 4
2
```
**Output**
```
6 5
```

### 14. Sort Objects with Comparator  `Medium`
Create a `Student(name, marks)` list. Sort by marks descending, then by name ascending for ties.

**Input**
```
Ravi 80, Asha 92, Meena 80
```
**Output**
```
Asha 92
Meena 80
Ravi 80
```

### 15. Two Sum Using HashMap  `Medium`
Print the indices of two numbers adding to the target in O(n).

**Input**
```
2 7 11 15
9
```
**Output**
```
0 1
```

### 16. Group Anagrams  `Medium`
**Input**
```
eat tea tan ate nat bat
```
**Output**
```
[eat, tea, ate]
[tan, nat]
[bat]
```

### 17. First Non-Repeating Character Using LinkedHashMap  `Medium`
**Input**
```
loveleetcode
```
**Output**
```
v
```

### 18. Iterator and Safe Removal  `Medium`
Remove all even numbers from a list while iterating (use `Iterator.remove()` to avoid `ConcurrentModificationException`).

**Input**
```
1 2 3 4 5 6
```
**Output**
```
[1, 3, 5]
```

### 19. LRU Cache  `Hard`
Implement an LRU cache of capacity 2 (hint: `LinkedHashMap`).

**Input**
```
put(1,1), put(2,2), get(1), put(3,3), get(2), get(3)
```
**Output**
```
1
-1
3
```

### 20. Top K Frequent Words  `Hard`
Print the `k` most frequent words, ties broken alphabetically.

**Input**
```
i love java i love code java is fun i
2
```
**Output**
```
i
java
```
