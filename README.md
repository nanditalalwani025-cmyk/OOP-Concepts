# Object-Oriented Programming (OOPs) in Python

A beginner-friendly guide to Object-Oriented Programming concepts in Python, with definitions, examples and key differences.

## 1. What is OOP?

Object-Oriented Programming (OOP) is a programming paradigm where we organise code using **classes and objects**.

It helps us:
- Reuse code.
- Organise complex programs.
- Protect data.
- Make code modular and maintainable.

The four main pillars of OOP are:
1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction

---

## 2. What is a Class?

A **class is a blueprint or template** used to create objects.

It defines:
- Attributes (variables/data).
- Methods (functions defined inside a class).

Example:

```python
class Student:
    college = "ABC College"  # Class variable

    def __init__(self, name, age):
        self.name = name    # Instance variable
        self.age = age      # Instance variable

    def display(self):
        print(self.name, self.age)
```

Here:
- `Student` is the class.
- `name` and `age` are instance variables.
- `college` is a class variable.
- `display()` is a method.
- `__init__()` is the constructor.

## 3. What is an Object?

An object is an **instance of a class**.

It represents an actual entity created using the class blueprint.

```python
s1 = Student("Rahul", 22)
s2 = Student("Priya", 24)

s1.display()
s2.display()
```

Here:
- `s1` and `s2` are objects.
- Both belong to the Student class.
- Each object has its own instance variables.

## 4. What is a Constructor?

A constructor is a special method used to initialise an object's attributes when an object is created.

In Python, `__init__()` is commonly called the constructor, although technically it is an initialisation method. `__new__()` is responsible for creating the object.

Example:

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

emp1 = Employee("Amit", 50000)
```

When `emp1` is created, `__init__()` automatically initialises its attributes.

### Types of constructors (common classification)

1. Default/no-argument constructor: Takes no explicit arguments other than `self`.
2. Parameterised constructor: Takes additional arguments to initialise attributes.

---

## 5. Instance Variables vs Class Variables

### Instance Variables

- Belong to individual objects.
- Each object can have different values.
- Usually declared using `self`.

### Class Variables

- Belong to the class.
- Shared across instances unless an instance overrides the attribute.
- Declared directly inside the class, outside methods.

Example:

```python
class Employee:
    company = "Accenture"  # Class variable

    def __init__(self, name, salary):
        self.name = name       # Instance variable
        self.salary = salary   # Instance variable

e1 = Employee("Rahul", 50000)
e2 = Employee("Priya", 60000)

print(e1.company)
print(e2.company)
```

Both objects share the class variable `company`.

### Class diagram

```text
          CLASS: Employee
      ------------------------
      Class Variable:
          company
      ------------------------
      Instance Variables:
          name
          salary
      ------------------------
      Methods:
          display()
      ------------------------
             |
       -------------
       |           |
      e1           e2
   ---------    ---------
   Rahul        Priya
   50000        60000
```

---

## 6. Difference Between Functions and Methods

| Function | Method |
|---|---|
| Defined independently | Defined inside a class |
| Called directly by its name | Usually called through an object or class |
| Does not automatically receive `self` | Instance method automatically receives `self` |
| Can exist without a class | Associated with a class or its objects |

Example:

```python
# Function
def add(a, b):
    return a + b

print(add(10, 20))


# Method
class Calculator:
    def add(self, a, b):
        return a + b

c1 = Calculator()
print(c1.add(10, 20))
```

**Important:** Methods can call other methods of the same class. It is not true that only an object can access class methods or that one method cannot access another method.

---

## 7. What is self?

`self` refers to the current object (instance) of the class.

It is used to:
- Access instance variables.
- Access other instance methods.
- Distinguish attributes belonging to different objects.

Example:

```python
class Student:
    def __init__(self, name):
        self.name = name

    def display(self):
        print(self.name)

s1 = Student("Rahul")
s1.display()
```

When we write:

```python
s1.display()
```

Python internally passes the object as the first argument:

```python
Student.display(s1)
```

`self` is a convention, not a Python keyword.

---

## 8. Types of Methods in Python

### 1. Instance Method

- Works with individual object data.
- Takes `self` as the first parameter.
- Can access instance and class attributes.

```python
class Student:
    def display(self):
        print("Instance method")
```

### 2. Class Method

- Works with class-level data.
- Takes `cls` as the first parameter.
- Uses the `@classmethod` decorator.
- Can be called using the class or an instance.

```python
class Student:
    college = "ABC"

    @classmethod
    def change_college(cls, name):
        cls.college = name

Student.change_college("XYZ")
```

### 3. Static Method

- Does not automatically receive `self` or `cls`.
- Used for utility functions logically related to a class.
- Uses the `@staticmethod` decorator.

```python
class Calculator:
    @staticmethod
    def add(a, b):
        return a + b

print(Calculator.add(10, 20))
```

---

## 9. Encapsulation

Encapsulation means **bundling data and methods together inside a class and controlling access to that data**.

It helps protect data from unintended modification.

Python has three commonly discussed access conventions:

| Access type | Naming | Meaning |
|---|---|---|
| Public | `name` | Accessible from anywhere |
| Protected | `_name` | Intended for internal use and subclasses |
| Private | `__name` | Name-mangled to discourage direct external access |

Example:

```python
class Employee:
    def __init__(self):
        self.name = "Rahul"       # Public
        self._salary = 50000      # Protected convention
        self.__password = "1234"  # Private convention
```

**Important:** Python does not enforce strict private or protected access like some other languages. Double underscore triggers name mangling.

### Getter and Setter Methods

Getter: Used to retrieve an attribute's value.

Setter: Used to update an attribute's value, often with validation.

```python
class Employee:
    def __init__(self, salary):
        self.__salary = salary

    def get_salary(self):
        return self.__salary

    def set_salary(self, salary):
        if salary > 0:
            self.__salary = salary
        else:
            print("Invalid salary")

e1 = Employee(50000)

print(e1.get_salary())

e1.set_salary(60000)
```

Python also provides the `@property` decorator to implement getters and setters in a more Pythonic way.

---

## 10. Naming Conventions in Python

| Convention | Example | Usage |
|---|---|---|
| snake_case | `student_name` | Variables and functions |
| PascalCase | `StudentDetails` | Class names |
| camelCase | `studentName` | Sometimes used for variables |
| UPPER_SNAKE_CASE | `MAX_LIMIT` | Constants |
| Leading underscore | `_salary` | Internal/protected convention |
| Double underscore | `__password` | Name mangling |
| Dunder | `__init__` | Special Python methods |

Python's recommended style is PEP 8.

---

## 11. Class Relationships

Classes can be related to each other in different ways.

### 1. IS-A Relationship (Inheritance)

One class is a type of another class.

Example:

A Car IS-A Vehicle.

```python
class Vehicle:
    def start(self):
        print("Vehicle started")

class Car(Vehicle):
    pass
```

Car inherits the properties and methods of Vehicle.

### 2. HAS-A Relationship (Composition/Aggregation)

One class contains or uses an object of another class.

Example:

A Car HAS-A Engine.

There are two commonly discussed forms:

**Aggregation**

- Weak relationship.
- One object uses another object.
- Both objects can exist independently.

```python
class Department:
    def __init__(self, teacher):
        self.teacher = teacher

class Teacher:
    def __init__(self, name):
        self.name = name

t1 = Teacher("Rahul")
d1 = Department(t1)
```

The Teacher can exist independently of the Department.

**Composition**

- Strong ownership relationship.
- The contained object is conceptually owned by the parent.
- Its lifecycle is usually tied to the parent.

Example: A House has Rooms.

```python
class Room:
    pass

class House:
    def __init__(self):
        self.room = Room()
```

Note: Python does not enforce aggregation or composition automatically. These describe the design relationship.

---

## 12. Inheritance

Inheritance allows one class (child/subclass) to acquire attributes and methods from another class (parent/superclass).

Benefits:
- Code reusability.
- Less duplication.
- Easier maintenance.

Example:

```python
class Animal:
    def eat(self):
        print("Animal is eating")

class Dog(Animal):
    def bark(self):
        print("Dog is barking")

d1 = Dog()

d1.eat()
d1.bark()
```

Dog inherits the `eat()` method from Animal.

### Are private members inherited?

Private attributes are not completely excluded from inheritance.

They are technically present through inheritance, but Python's name mangling makes them difficult to access directly from a subclass using the original attribute name.

---

## 13. Types of Inheritance

### 1. Single Inheritance

One child inherits from one parent.

```text
    A
    |
    B
```

### 2. Multiple Inheritance

One child inherits from multiple parents.

```text
  A     B
   \   /
     C
```

```python
class A:
    def method_a(self):
        print("A")

class B:
    def method_b(self):
        print("B")

class C(A, B):
    pass
```

### 3. Multilevel Inheritance

A class inherits from a child class, creating multiple levels.

```text
    A
    |
    B
    |
    C
```

### 4. Hierarchical Inheritance

Multiple child classes inherit from the same parent.

```text
       A
      / \
     B   C
```

### 5. Hybrid Inheritance

Combination of two or more types of inheritance.

---

## 14. Polymorphism

Polymorphism means **one interface, multiple forms**.

The same method or operation can behave differently depending on the object or input.

Example:

```python
class Dog:
    def sound(self):
        print("Bark")

class Cat:
    def sound(self):
        print("Meow")

for animal in [Dog(), Cat()]:
    animal.sound()
```

Output:

```text
Bark
Meow
```

Both classes have the same method name, but the behaviour differs.

---

## 15. Method Overriding

Method overriding happens when a child class provides its own implementation of a method already defined in its parent class.

Example:

```python
class Animal:
    def sound(self):
        print("Animal makes a sound")

class Dog(Animal):
    def sound(self):
        print("Dog barks")

d1 = Dog()
d1.sound()
```

Output:

```text
Dog barks
```

The child class overrides the parent method.

---

## 16. Method Overloading

Method overloading means defining multiple methods with the same name but different parameter lists.

Languages such as Java support traditional method overloading.

**Python does not support traditional method overloading directly.**

Instead, we can achieve similar behaviour using default arguments or `*args`.

Example:

```python
class Calculator:
    def add(self, a, b=0, c=0):
        return a + b + c

c1 = Calculator()

print(c1.add(10, 20))
print(c1.add(10, 20, 30))
```

Output:

```text
30
60
```

The same method handles different numbers of arguments.

---

## 17. Operator Overloading

Operator overloading allows operators such as `+`, `-`, `*` to work with user-defined objects.

Python implements this using special methods (dunder methods).

Example:

```python
class Number:
    def __init__(self, value):
        self.value = value

    def __add__(self, other):
        return self.value + other.value

n1 = Number(10)
n2 = Number(20)

print(n1 + n2)
```

Output:

```text
30
```

Here, `+` internally calls the `__add__()` method.

Other examples:

| Operator | Special method |
|---|---|
| `+` | `__add__()` |
| `-` | `__sub__()` |
| `*` | `__mul__()` |
| `/` | `__truediv__()` |
| `==` | `__eq__()` |
| `<` | `__lt__()` |
| `>` | `__gt__()` |

---

## 18. super() Keyword

`super()` is used to access methods or constructors of a parent class from a child class.

It is commonly used to call the parent constructor.

Example:

```python
class Employee:
    def __init__(self, name):
        self.name = name

class Manager(Employee):
    def __init__(self, name, department):
        super().__init__(name)
        self.department = department

m1 = Manager("Rahul", "Analytics")

print(m1.name)
print(m1.department)
```

Output:

```text
Rahul
Analytics
```

Here, `super().__init__(name)` calls the parent class constructor.

**Important:** `super()` follows Python's Method Resolution Order (MRO), especially important in multiple inheritance.

---

## 19. Important OOP Interview Differences

| Concept | Key difference |
|---|---|
| Class vs Object | Blueprint vs instance |
| Instance vs Class Variable | Object-specific vs shared class-level data |
| Function vs Method | Independent function vs class-associated function |
| Instance vs Class Method | Uses `self` vs uses `cls` |
| Class vs Static Method | Receives class reference vs no automatic reference |
| Inheritance vs Composition | IS-A vs HAS-A |
| Aggregation vs Composition | Independent lifecycle vs strong ownership |
| Overriding vs Overloading | Redefining inherited method vs same name with different signatures |
| Encapsulation vs Abstraction | Data access control vs hiding implementation complexity |

---

## 20. Quick Revision: Four Pillars of OOP

| Pillar | Meaning | Example |
|---|---|---|
| Encapsulation | Bundling data and methods and controlling access | Private salary with getter/setter |
| Inheritance | Reusing parent class functionality | Dog inherits Animal |
| Polymorphism | Same interface, different behaviour | Dog and Cat have different sound() |
| Abstraction | Hiding implementation details and exposing essential functionality | Abstract payment method |

---

## 21. Practice Questions

Use these questions to test your understanding:

1. What is the difference between a class and an object?
2. What is the purpose of `__init__()`?
3. What is the difference between class and instance variables?
4. What is `self`?
5. Can a class method be called without creating an object?
6. What is the difference between instance, class and static methods?
7. What is encapsulation?
8. What are getters and setters?
9. What is the difference between aggregation and composition?
10. Explain IS-A and HAS-A relationships.
11. What are the five types of inheritance?
12. What is polymorphism?
13. What is method overriding?
14. Does Python support traditional method overloading?
15. What is operator overloading?
16. What is the purpose of `super()`?
17. What is Method Resolution Order (MRO)?
18. Are private attributes completely inaccessible in Python?

---

**Learning objective:** Understand how Python classes and objects work, how data and behaviour are organised, and how OOP concepts help build reusable and maintainable applications.
