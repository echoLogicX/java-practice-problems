# 07 · 2D Arrays

Input format: first line `rows cols`, followed by the matrix.

### 1. Read and Print a Matrix  `Easy`
**Input**
```
2 3
1 2 3
4 5 6
```
**Output**
```
1 2 3
4 5 6
```

### 2. Sum of All Elements  `Easy`
**Input**
```
2 2
1 2
3 4
```
**Output**
```
10
```

### 3. Row-wise and Column-wise Sum  `Easy`
**Input**
```
3 3
1 2 3
4 5 6
7 8 9
```
**Output**
```
Row sums: 6 15 24
Column sums: 12 15 18
```

### 4. Matrix Addition  `Easy`
Input has two matrices of the same size one after the other.

**Input**
```
2 2
1 2
3 4
5 6
7 8
```
**Output**
```
6 8
10 12
```

### 5. Transpose  `Easy`
**Input**
```
2 3
1 2 3
4 5 6
```
**Output**
```
1 4
2 5
3 6
```

### 6. Matrix Multiplication  `Medium`
Input has matrix A and then matrix B.

**Input**
```
2 2
1 2
3 4
2 2
5 6
7 8
```
**Output**
```
19 22
43 50
```

### 7. Diagonal Sums  `Easy`
**Input**
```
3 3
1 2 3
4 5 6
7 8 9
```
**Output**
```
Principal: 15
Secondary: 15
```

### 8. Symmetric Matrix  `Easy`
**Input**
```
3 3
1 2 3
2 4 5
3 5 6
```
**Output**
```
Symmetric
```

### 9. Upper Triangular Part  `Easy`
Print the matrix with all elements below the main diagonal replaced by 0.

**Input**
```
3 3
1 2 3
4 5 6
7 8 9
```
**Output**
```
1 2 3
0 5 6
0 0 9
```

### 10. Rotate Matrix 90° Clockwise  `Medium`
**Input**
```
3 3
1 2 3
4 5 6
7 8 9
```
**Output**
```
7 4 1
8 5 2
9 6 3
```

### 11. Spiral Traversal  `Medium`
**Input**
```
3 3
1 2 3
4 5 6
7 8 9
```
**Output**
```
1 2 3 6 9 8 7 4 5
```

### 12. Boundary Elements  `Easy`
Print only the elements on the outer boundary of the matrix, clockwise from the top-left.

**Input**
```
3 3
1 2 3
4 5 6
7 8 9
```
**Output**
```
1 2 3 6 9 8 7 4
```

### 13. Wave Print  `Medium`
Print column by column; even-indexed columns top to bottom, odd-indexed bottom to top.

**Input**
```
3 3
1 2 3
4 5 6
7 8 9
```
**Output**
```
1 4 7 8 5 2 3 6 9
```

### 14. Search in a Row-Column Sorted Matrix  `Hard`
Each row and each column is sorted ascending. Search for a key (last line) in O(rows + cols).

**Input**
```
3 3
1 4 7
2 5 8
3 6 9
6
```
**Output**
```
Found at (2, 1)
```

### 15. Jagged Array  `Easy`
Create a jagged array where row `i` has `i + 1` elements, fill it with consecutive numbers starting at 1, and print it.

**Input**
```
4
```
**Output**
```
1
2 3
4 5 6
7 8 9 10
```

### 16. Set Matrix Zeroes  `Hard`
If an element is 0, set its entire row and column to 0 (use O(1) extra space).

**Input**
```
3 3
1 1 1
1 0 1
1 1 1
```
**Output**
```
1 0 1
0 0 0
1 0 1
```
