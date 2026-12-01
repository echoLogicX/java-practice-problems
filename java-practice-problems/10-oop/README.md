# 10 · Object-Oriented Programming

For these problems the "input" is what your `main` method creates or calls.

### 1. Student Class  `Easy`
Create a `Student` class with `name`, `rollNo` and `marks`. Add a `display()` method.

**Input**
```
Student("Asha", 101, 88.5)
```
**Output**
```
Name: Asha
Roll No: 101
Marks: 88.5
```

### 2. Constructor Overloading  `Easy`
Create a `Rectangle` class with a no-arg constructor (default 1×1), a single-arg constructor (square) and a two-arg constructor. Print the area for each.

**Input**
```
new Rectangle()
new Rectangle(4)
new Rectangle(3, 5)
```
**Output**
```
1
16
15
```

### 3. Bank Account  `Easy`
Create `BankAccount` with `deposit`, `withdraw` and `getBalance`. Reject a withdrawal larger than the balance.

**Input**
```
Opening balance: 1000
deposit(500)
withdraw(2000)
withdraw(300)
```
**Output**
```
Balance: 1500
Insufficient balance
Balance: 1200
```

### 4. Static Counter  `Easy`
Use a `static` variable to count how many objects of a class have been created.

**Input**
```
new Counter(); new Counter(); new Counter();
```
**Output**
```
Objects created: 3
```

### 5. Encapsulation with Validation  `Easy`
Create a `Person` class with a private `age`. The setter must reject negative values or values above 120.

**Input**
```
setAge(25)
setAge(-5)
```
**Output**
```
Age set to 25
Invalid age
```

### 6. Single Inheritance  `Easy`
Create `Animal` with `eat()`. Create `Dog extends Animal` with `bark()`. Call both on a `Dog` object.

**Input**
```
new Dog()
```
**Output**
```
This animal eats food
The dog barks
```

### 7. Multilevel Inheritance  `Easy`
Create `Vehicle → Car → ElectricCar`, each adding one method. Call all three methods using an `ElectricCar` object.

**Input**
```
new ElectricCar()
```
**Output**
```
Vehicle moves
Car has 4 wheels
Electric car runs on battery
```

### 8. Method Overriding  `Easy`
Create `Shape` with `area()`. Override it in `Circle` and `Square`. Call them through `Shape` references.

**Input**
```
Shape s1 = new Circle(1); Shape s2 = new Square(4);
```
**Output**
```
3.14
16.0
```

### 9. `super` and `this`  `Medium`
Create a parent and child class where both have a field called `name`. Print both values from the child using `super` and `this`.

**Input**
```
Parent.name = "Parent", Child.name = "Child"
```
**Output**
```
Child name: Child
Parent name: Parent
```

### 10. Abstract Class  `Medium`
Create an abstract `Employee` with an abstract `calculateSalary()`. Implement it in `FullTimeEmployee` (monthly pay) and `PartTimeEmployee` (hours × rate).

**Input**
```
FullTimeEmployee(50000)
PartTimeEmployee(80, 200)
```
**Output**
```
Full-time salary: 50000
Part-time salary: 16000
```

### 11. Interface  `Medium`
Create an interface `Payment` with `pay(double amount)`. Implement it as `CreditCard`, `UPI` and `NetBanking`.

**Input**
```
pay(1500)  // on each implementation
```
**Output**
```
Paid 1500.0 using Credit Card
Paid 1500.0 using UPI
Paid 1500.0 using Net Banking
```

### 12. Runtime Polymorphism  `Medium`
Store `Dog`, `Cat` and `Cow` objects in an `Animal[]` array and call `sound()` on each in a loop.

**Input**
```
Animal[] a = {new Dog(), new Cat(), new Cow()};
```
**Output**
```
Woof
Meow
Moo
```

### 13. Multiple Interfaces  `Medium`
Create interfaces `Flyable` and `Swimmable`. Create `Duck` implementing both.

**Input**
```
new Duck()
```
**Output**
```
Duck is flying
Duck is swimming
```

### 14. Inner Class  `Medium`
Create an `Outer` class with a private field and an `Inner` class that prints it.

**Input**
```
Outer.secret = 42
```
**Output**
```
Secret from inner class: 42
```

### 15. Singleton  `Medium`
Create a `Singleton` class where only one instance can ever exist. Show that two references point to the same object.

**Input**
```
Singleton a = Singleton.getInstance();
Singleton b = Singleton.getInstance();
```
**Output**
```
Same instance: true
```

### 16. `toString`, `equals` and `hashCode`  `Medium`
Create a `Point(x, y)` class. Override `toString`, `equals` and `hashCode`. Show that two equal points are treated as one inside a `HashSet`.

**Input**
```
Point(1, 2), Point(1, 2), Point(3, 4)
```
**Output**
```
Set size: 2
[(1, 2), (3, 4)]
```

### 17. Enum with Fields  `Medium`
Create an enum `Day` with a boolean `weekend` field. Print all days that are weekends.

**Input**
```
(none)
```
**Output**
```
SATURDAY
SUNDAY
```

### 18. Immutable Class  `Medium`
Create an immutable `Address` class (final class, final fields, no setters). Show that a "change" creates a new object.

**Input**
```
Address("Chennai"), then withCity("Mumbai")
```
**Output**
```
Original: Chennai
Updated: Mumbai
```

### 19. Library Management Mini Project  `Hard`
Create `Book`, `Member` and `Library` classes. Support adding books, issuing a book to a member (only if available) and returning a book.

**Input**
```
addBook("Java Basics")
issue("Java Basics", "Asha")
issue("Java Basics", "Ravi")
returnBook("Java Basics")
```
**Output**
```
Book added: Java Basics
Issued to Asha
Book already issued
Book returned
```

### 20. Shape Hierarchy with Sorting  `Hard`
Create an abstract `Shape` with `area()`. Implement `Circle`, `Rectangle`, `Triangle`. Put several in a list and sort them by area using `Comparable`.

**Input**
```
Circle(1), Rectangle(2, 3), Triangle(2, 3)   // Triangle(base, height)
```
**Output**
```
Triangle: 3.0
Circle: 3.14
Rectangle: 6.0
```
