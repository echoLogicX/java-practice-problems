# 13 · Searching and Sorting

Input format: first line `n`, second line the array.

### 1. Binary Search (Iterative)  `Easy`
The last line is the key. Print the index or `-1`.

**Input**
```
6
2 5 8 12 16 23
16
```
**Output**
```
4
```

### 2. Bubble Sort  `Easy`
Print the array after each pass, and stop early if a pass makes no swaps.

**Input**
```
5
5 1 4 2 8
```
**Output**
```
1 4 2 5 8
1 2 4 5 8
1 2 4 5 8
```

### 3. Selection Sort  `Easy`
**Input**
```
5
64 25 12 22 11
```
**Output**
```
11 12 22 25 64
```

### 4. Insertion Sort  `Easy`
**Input**
```
5
12 11 13 5 6
```
**Output**
```
5 6 11 12 13
```

### 5. Merge Sort  `Medium`
**Input**
```
6
38 27 43 3 9 82
```
**Output**
```
3 9 27 38 43 82
```

### 6. Quick Sort  `Medium`
**Input**
```
6
10 7 8 9 1 5
```
**Output**
```
1 5 7 8 9 10
```

### 7. First and Last Occurrence  `Medium`
Using binary search, find the first and last index of the key (last line) in a sorted array.

**Input**
```
7
1 2 2 2 3 4 5
2
```
**Output**
```
First: 1
Last: 3
```

### 8. Count Occurrences in a Sorted Array  `Medium`
**Input**
```
7
1 2 2 2 3 4 5
2
```
**Output**
```
3
```

### 9. Square Root Using Binary Search  `Medium`
Find the integer part of √N without `Math.sqrt`.

**Input**
```
40
```
**Output**
```
6
```

### 10. Search in a Rotated Sorted Array  `Hard`
The last line is the key.

**Input**
```
7
4 5 6 7 0 1 2
0
```
**Output**
```
4
```

### 11. Find Peak Element  `Medium`
Find an index of an element that is greater than its neighbours (any valid peak is fine).

**Input**
```
5
1 3 20 4 1
```
**Output**
```
2
```

### 12. Count Inversions  `Hard`
Count pairs `(i, j)` where `i < j` and `a[i] > a[j]`.

**Input**
```
5
2 4 1 3 5
```
**Output**
```
3
```

### 13. Sort by Frequency  `Medium`
Sort elements by decreasing frequency; ties by smaller value first.

**Input**
```
7
4 5 6 5 4 3 4
```
**Output**
```
4 4 4 5 5 3 6
```
