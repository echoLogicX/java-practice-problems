# 16 · File Handling

Use a file called `data.txt` in the working directory unless stated otherwise.

### 1. Write to a File  `Easy`
Write the lines "Hello" and "Java" into `data.txt` using `FileWriter`.

**Input**
```
(none)
```
**Output**
```
File written successfully
```

### 2. Read a File  `Easy`
Read `data.txt` and print each line using `BufferedReader`.

**Input**
```
data.txt contains:
Hello
Java
```
**Output**
```
Hello
Java
```

### 3. Append to a File  `Easy`
Append the line "Welcome" without erasing existing content.

**Input**
```
data.txt contains: Hello
```
**Output**
```
data.txt now contains:
Hello
Welcome
```

### 4. Check if a File Exists  `Easy`
Use the `File` class to print whether a file exists, its size and whether it is readable.

**Input**
```
data.txt ("Hello\nJava\n" with a trailing newline)
```
**Output**
```
Exists: true
Size: 11 bytes
Readable: true
```

### 5. Count Lines, Words and Characters  `Medium`
Count characters including the newline between lines (no trailing newline).

**Input**
```
data.txt contains:
Java is fun
Practice daily
```
**Output**
```
Lines: 2
Words: 5
Characters: 26
```

### 6. Copy a File  `Medium`
Copy `source.txt` to `copy.txt`.

**Input**
```
source.txt contains: Copy me
```
**Output**
```
File copied successfully
copy.txt contains: Copy me
```

### 7. Read with `Scanner`  `Easy`
Read integers from `numbers.txt` using `Scanner` and print their sum.

**Input**
```
numbers.txt contains: 10 20 30
```
**Output**
```
Sum: 60
```

### 8. Reverse the Lines of a File  `Medium`
Read all lines and write them in reverse order to `reversed.txt`.

**Input**
```
data.txt contains:
one
two
three
```
**Output**
```
reversed.txt contains:
three
two
one
```

### 9. Word Frequency from a File  `Medium`
**Input**
```
data.txt contains: to be or not to be
```
**Output**
```
to = 2
be = 2
or = 1
not = 1
```

### 10. Java NIO `Files` API  `Medium`
Use `Files.readAllLines` and `Files.write` to read `data.txt` and write the upper-case version into `upper.txt`.

**Input**
```
data.txt contains: hello java
```
**Output**
```
upper.txt contains: HELLO JAVA
```

### 11. Object Serialization  `Hard`
Create a `Student` class implementing `Serializable`. Write an object to a file and read it back. Make one field `transient` and show that it is not restored.

**Input**
```
Student(name = "Asha", id = 101, password = "secret")
```
**Output**
```
Name: Asha
ID: 101
Password: null
```

### 12. List Files in a Directory  `Medium`
Recursively list all `.txt` files inside a folder.

**Input**
```
docs/
 ├─ a.txt
 ├─ b.java
 └─ notes/
     └─ c.txt
```
**Output**
```
docs/a.txt
docs/notes/c.txt
```

### 13. CSV Reader  `Hard`
Read a CSV file of `name,marks` and print the name of the student with the highest marks and the class average.

**Input**
```
students.csv contains:
Asha,90
Ravi,75
Meena,85
```
**Output**
```
Topper: Asha
Average: 83.33
```
