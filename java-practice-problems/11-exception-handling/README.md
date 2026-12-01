# 11 · Exception Handling

### 1. Divide by Zero  `Easy`
Read two integers and divide them. Catch the exception when the divisor is 0.

**Input**
```
10 0
```
**Output**
```
Cannot divide by zero
```

### 2. Array Index Out of Bounds  `Easy`
Create an array of size 5 and access the index given by the user. Catch the exception.

**Input**
```
10
```
**Output**
```
Invalid index: 10
```

### 3. Number Format Exception  `Easy`
Read a string and convert it to an `int`. Catch the exception if it is not a number.

**Input**
```
abc
```
**Output**
```
Invalid number: abc
```

### 4. Null Pointer Exception  `Easy`
Try calling `.length()` on a `null` string and handle the exception.

**Input**
```
String s = null;
```
**Output**
```
String is null
```

### 5. Multiple Catch Blocks  `Easy`
Inside one `try` block, perform division, array access and string-to-int conversion based on a menu choice. Use a separate `catch` for each exception type.

**Input**
```
Choice: 2
```
**Output**
```
ArrayIndexOutOfBoundsException caught
```

### 6. Multi-Catch  `Easy`
Rewrite the previous problem using a single multi-catch (`catch (A | B e)`).

**Input**
```
Choice: 1
```
**Output**
```
Arithmetic or array error: / by zero
```

### 7. `finally` Block  `Easy`
Show that `finally` runs whether or not an exception occurs.

**Input**
```
10 2
10 0
```
**Output**
```
Result: 5
Finally block executed
Cannot divide by zero
Finally block executed
```

### 8. `finally` with `return`  `Medium`
Write a method that returns a value from `try` and also has a `finally` that prints something. Predict what is printed and in what order.

**Input**
```
test()
```
**Output**
```
In finally
Returned: 1
```

### 9. Custom Checked Exception  `Medium`
Create `InvalidAgeException`. Throw it when age is below 18 in a voting-eligibility check.

**Input**
```
16
```
**Output**
```
InvalidAgeException: Not eligible to vote
```

### 10. Custom Unchecked Exception  `Medium`
Create `InsufficientFundsException extends RuntimeException`. Throw it when a withdrawal exceeds the balance.

**Input**
```
Balance: 500
Withdraw: 800
```
**Output**
```
InsufficientFundsException: Short by 300
```

### 11. `throw` vs `throws`  `Medium`
Write a method that declares `throws Exception`, and have `main` catch the exception it throws.

**Input**
```
checkMarks(-5)
```
**Output**
```
Caught: Marks cannot be negative
```

### 12. Nested try-catch  `Medium`
Use an inner `try-catch` for array access and an outer `try-catch` for division. Show which handler catches which error.

**Input**
```
Inner error, then outer error
```
**Output**
```
Inner caught: ArrayIndexOutOfBoundsException
Outer caught: ArithmeticException
```

### 13. try-with-resources  `Medium`
Create a class `MyResource implements AutoCloseable`. Use it in a try-with-resources block and show that `close()` is called automatically.

**Input**
```
(none)
```
**Output**
```
Resource opened
Using resource
Resource closed
```

### 14. Exception Chaining  `Hard`
Catch an `ArithmeticException` and rethrow it wrapped in a custom exception. Print the original cause.

**Input**
```
10 / 0
```
**Output**
```
Custom exception: Calculation failed
Cause: java.lang.ArithmeticException: / by zero
```

### 15. ATM Withdrawal Simulation  `Hard`
Build an ATM that supports a PIN check (max 3 attempts) and withdrawals. Use custom exceptions for wrong PIN, insufficient balance and invalid amount.

**Input**
```
PIN: 1111, 2222, 1234
Balance: 5000
Withdraw: 6000
```
**Output**
```
Wrong PIN. Attempts left: 2
Wrong PIN. Attempts left: 1
PIN accepted
Insufficient balance
```
