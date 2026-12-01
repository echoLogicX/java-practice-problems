# 15 · Multithreading

Thread output order can vary between runs. Where the order is not guaranteed the sample is marked.

### 1. Create a Thread by Extending `Thread`  `Easy`
**Input**
```
(none)
```
**Output**
```
Thread running: Thread-0
```

### 2. Create a Thread with `Runnable`  `Easy`
**Input**
```
(none)
```
**Output**
```
Runnable running
```

### 3. Print Numbers from Two Threads  `Easy`
Start two threads, one printing 1 to 3 and the other printing 4 to 6. (Order may vary.)

**Input**
```
(none)
```
**Output**
```
1
4
2
5
3
6
```

### 4. Using `sleep`  `Easy`
Print "Tick" five times with a 1-second pause between each.

**Input**
```
(none)
```
**Output**
```
Tick
Tick
Tick
Tick
Tick
```

### 5. Using `join`  `Easy`
Start a worker thread and make `main` wait for it before printing the final line.

**Input**
```
(none)
```
**Output**
```
Worker finished
Main continues
```

### 6. Thread Names and Priorities  `Easy`
Name two threads "A" and "B", set different priorities and print them.

**Input**
```
A priority 10, B priority 1
```
**Output**
```
A -> 10
B -> 1
```

### 7. Race Condition  `Medium`
Two threads each increment a shared counter 10,000 times without synchronization. Print the final value and observe that it is often less than 20000.

**Input**
```
(none)
```
**Output**
```
Final count: 18734   (varies)
```

### 8. Fix with `synchronized`  `Medium`
Fix the previous problem using a `synchronized` method.

**Input**
```
(none)
```
**Output**
```
Final count: 20000
```

### 9. `AtomicInteger`  `Medium`
Solve the same problem using `AtomicInteger` and no `synchronized`.

**Input**
```
(none)
```
**Output**
```
Final count: 20000
```

### 10. Even-Odd Printing with Two Threads  `Hard`
One thread prints even numbers and another prints odd numbers, alternating in order from 1 to N.

**Input**
```
6
```
**Output**
```
1
2
3
4
5
6
```

### 11. Producer-Consumer  `Hard`
Use `wait()`/`notify()` (or `BlockingQueue`) so a producer adds 5 items to a buffer of size 2 and a consumer removes them.

**Input**
```
(none)
```
**Output**
```
Produced 1
Produced 2
Consumed 1
Produced 3
Consumed 2
Consumed 3
...
```

### 12. ExecutorService  `Medium`
Create a fixed pool of 3 threads and submit 5 tasks that each print their task number and thread name. (Order may vary.)

**Input**
```
Tasks: 5, Pool size: 3
```
**Output**
```
Task 1 on pool-1-thread-1
Task 2 on pool-1-thread-2
Task 3 on pool-1-thread-3
Task 4 on pool-1-thread-1
Task 5 on pool-1-thread-2
```

### 13. `Callable` and `Future`  `Medium`
Submit a `Callable` that returns the sum of 1 to N and get the result using `Future.get()`.

**Input**
```
100
```
**Output**
```
Result: 5050
```

### 14. `CompletableFuture` Chain  `Hard`
Run a task that returns 10 asynchronously, then multiply by 2, then add 5, then print.

**Input**
```
(none)
```
**Output**
```
25
```

### 15. Deadlock Demonstration  `Hard`
Write a program where two threads lock two resources in opposite order and deadlock. Then fix it by enforcing a lock order.

**Input**
```
(none)
```
**Output**
```
Before fix: program hangs
After fix: Both threads completed
```

### 16. CountDownLatch  `Hard`
Start 3 worker threads. The main thread must wait until all three finish using `CountDownLatch`.

**Input**
```
Workers: 3
```
**Output**
```
Worker 1 done
Worker 2 done
Worker 3 done
All workers finished
```
