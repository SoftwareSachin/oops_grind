# 🎯 Complete OOP Guide — Java, C++, Python — Zero to Master

> **The ultimate Object-Oriented Programming sheet — none to advanced.**
> Every concept explained in **Java**, **C++**, and **Python** side-by-side. From the four pillars to SOLID, design patterns, UML, and modern features.

---

## 📑 Table of Contents

**PART 1 — FOUNDATIONS (1–10)**
1. What is OOP? Why It Exists
2. Procedural vs OOP — A Comparison
3. The Four Pillars of OOP
4. Class vs Object
5. Classes Across Languages — Syntax Side-by-Side
6. Objects in Memory
7. References, Pointers, and Identity
8. `this` / `self` Keyword
9. Constructors & Destructors
10. Garbage Collection vs Manual Memory

**PART 2 — ENCAPSULATION (11–18)**
11. What is Encapsulation?
12. Access Modifiers (public/private/protected)
13. Getters & Setters
14. Read-Only & Immutable Objects
15. Properties — Java vs C++ vs Python
16. Encapsulation in Java
17. Encapsulation in C++
18. Encapsulation in Python (The "We're All Adults" Approach)

**PART 3 — INHERITANCE (19–30)**
19. What is Inheritance?
20. Single Inheritance
21. Multilevel Inheritance
22. Hierarchical Inheritance
23. Multiple Inheritance (C++ & Python)
24. Diamond Problem & Solutions
25. `super` / `super()` — Calling Parent
26. Method Overriding
27. Inheritance vs Composition (When to Use)
28. Final / Sealed Classes (Java/C#) vs C++ Equivalents
29. The Liskov Substitution Principle (Preview)
30. Practical Inheritance Patterns

**PART 4 — POLYMORPHISM (31–40)**
31. What is Polymorphism?
32. Compile-Time Polymorphism — Overloading
33. Runtime Polymorphism — Overriding
34. Virtual Functions (C++) & Method Tables
35. Method Overloading in Java vs C++ vs Python
36. Operator Overloading
37. Function Overloading vs Templates/Generics
38. Static vs Dynamic Dispatch
39. Covariant Return Types
40. The `instanceof` / `isinstance` / `typeid` Operator

**PART 5 — ABSTRACTION (41–48)**
41. What is Abstraction?
42. Abstract Classes (Java/C++/Python)
43. Interfaces (Java)
44. Pure Virtual Functions (C++)
45. ABCs (Abstract Base Classes — Python)
46. Default Methods in Interfaces
47. Multiple Interface Implementation
48. Abstract Class vs Interface — When to Use

**PART 6 — ADVANCED OOP (49–62)**
49. Static Members & Static Methods
50. Nested / Inner Classes
51. Anonymous Classes
52. Lambdas & Functional Interfaces
53. Records / Data Classes / POD types
54. Sealed Classes & Pattern Matching
55. Enums (with behavior!)
56. Generics / Templates / TypeVars
57. Reflection / RTTI / Introspection
58. Object Cloning (deep vs shallow)
59. `equals` / `hashCode` / `==` / `is`
60. `toString` / `__str__` / `operator<<`
61. Iterators & Iterable Protocol
62. Comparable / Comparator / `__lt__`

**PART 7 — SOLID PRINCIPLES (63–68)**
63. S — Single Responsibility Principle
64. O — Open/Closed Principle
65. L — Liskov Substitution Principle
66. I — Interface Segregation Principle
67. D — Dependency Inversion Principle
68. SOLID Together — Practical Example

**PART 8 — DESIGN PATTERNS (69–88)**
69. What Are Design Patterns?
70. Creational — Singleton
71. Creational — Factory Method
72. Creational — Abstract Factory
73. Creational — Builder
74. Creational — Prototype
75. Structural — Adapter
76. Structural — Decorator
77. Structural — Facade
78. Structural — Proxy
79. Structural — Composite
80. Structural — Bridge
81. Structural — Flyweight
82. Behavioral — Strategy
83. Behavioral — Observer
84. Behavioral — Command
85. Behavioral — Iterator
86. Behavioral — Template Method
87. Behavioral — State
88. Behavioral — Chain of Responsibility / Visitor / Mediator / Memento

**PART 9 — UML & DESIGN (89–94)**
89. UML Class Diagrams
90. Association, Aggregation, Composition
91. Sequence Diagrams
92. Use Case & State Diagrams
93. Object-Oriented Design Steps
94. Common Anti-Patterns

**PART 10 — INTERVIEW PREP & PRACTICAL (95–100)**
95. Common Interview Questions
96. Design Real-World Systems (Parking Lot, Library, ATM, Chess)
97. Java-Specific OOP Features
98. C++-Specific OOP Features
99. Python-Specific OOP Features
100. Final Roadmap & Resources

---

## ⚡ The Big Picture

```
                  ┌─────────────────────────┐
                  │  OBJECT-ORIENTED        │
                  │   PROGRAMMING           │
                  └─────────────────────────┘
                              │
       ┌──────────────────────┼──────────────────────┐
       │                      │                      │
   ┌───┴───┐             ┌────┴────┐             ┌───┴───┐
   │ FOUR  │             │  SOLID  │             │DESIGN │
   │PILLARS│             │PRINCIPLES│            │PATTERNS│
   └───────┘             └─────────┘             └───────┘
   │                     │                       │
   ├ Encapsulation       ├ Single Responsibility ├ Creational
   ├ Inheritance         ├ Open/Closed           ├ Structural
   ├ Polymorphism        ├ Liskov Substitution   └ Behavioral
   └ Abstraction         ├ Interface Segregation
                         └ Dependency Inversion
```

---

## 🎯 Quick Comparison — Java vs C++ vs Python

| Feature | Java | C++ | Python |
|---------|------|-----|--------|
| Multiple inheritance | Interfaces only | ✅ Yes | ✅ Yes (MRO) |
| Pointers | No (references) | ✅ Yes | No (references) |
| Memory mgmt | GC | Manual / smart ptrs | GC |
| Operator overload | ❌ | ✅ | ✅ |
| Function overload | ✅ | ✅ | Single-dispatch (no) |
| Generics | Type erasure | Templates (compile-time) | Duck typing / typing module |
| `final` / `sealed` | `final` | `final` (C++11) | None (convention) |
| Abstract method | `abstract` | Pure virtual `= 0` | `abc.abstractmethod` |
| Interface | `interface` | ABC + pure virtual | `abc.ABC` or duck typing |
| `this` | `this` | `this` | `self` (explicit param) |
| Default visibility | package-private | private | public (convention) |
| Access modifiers | public/private/protected/package | public/private/protected | `_` / `__` (convention) |

---

# 1️⃣ FOUNDATIONS

---

## 1. What is OOP? Why It Exists

**Object-Oriented Programming** = a paradigm where you model your program as a collection of **objects** that have **state** (data) and **behavior** (methods).

**Why OOP exists:**
- Manage complexity in large programs
- Match real-world thinking — "a car has wheels, an engine, can drive"
- Reuse code (inheritance, composition)
- Hide implementation details (encapsulation)
- Replace components without breaking others (polymorphism)

**Created in:** Simula 67 (1967), popularized by Smalltalk (1970s), mainstream via C++ (1985) and Java (1995).

---

## 2. Procedural vs OOP

### Procedural

```python
# Procedural — data and functions are separate
employees = [{"name": "Alice", "salary": 50000}, ...]

def give_raise(employee, amount):
    employee["salary"] += amount

def print_employee(employee):
    print(f"{employee['name']}: ${employee['salary']}")
```

### OOP

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    def give_raise(self, amount):
        self.salary += amount

    def __str__(self):
        return f"{self.name}: ${self.salary}"

# Data and behavior are bundled
emp = Employee("Alice", 50000)
emp.give_raise(5000)
print(emp)
```

**OOP wins when:**
- Complex domains with many interacting entities
- Code that grows over time
- Need to swap implementations (polymorphism)

**Procedural wins when:**
- Simple scripts
- Performance-critical (sometimes)
- Pipelines of transformations (functional fits better)

---

## 3. The Four Pillars of OOP

```
┌──────────────────────────────────────────────────────┐
│  1. ENCAPSULATION                                    │
│     Bundle data + behavior; hide internal state      │
├──────────────────────────────────────────────────────┤
│  2. INHERITANCE                                      │
│     Derive new classes from existing ones            │
├──────────────────────────────────────────────────────┤
│  3. POLYMORPHISM                                     │
│     "Many forms" — same interface, different impls   │
├──────────────────────────────────────────────────────┤
│  4. ABSTRACTION                                      │
│     Hide complexity; expose only essential features  │
└──────────────────────────────────────────────────────┘
```

**Mnemonic:** **E**very **I**nterview **P**robes **A**ll (Encapsulation, Inheritance, Polymorphism, Abstraction).

---

## 4. Class vs Object

**Class** = a blueprint / template / type. Describes what objects of that kind have and can do.

**Object** = an instance of a class. Has actual values.

```python
# Class (blueprint)
class Dog:
    def __init__(self, name, breed):
        self.name = name
        self.breed = breed

    def bark(self):
        print(f"{self.name} says Woof!")

# Objects (instances)
rex = Dog("Rex", "Husky")          # one object
buddy = Dog("Buddy", "Lab")        # another object
rex.bark()                          # "Rex says Woof!"
buddy.bark()                        # "Buddy says Woof!"
```

> **Analogy:** Class = the architect's blueprint for a house. Objects = the actual houses built from it.

---

## 5. Classes Across Languages — Syntax Side-by-Side

### Java

```java
public class Dog {
    private String name;
    private String breed;

    public Dog(String name, String breed) {
        this.name = name;
        this.breed = breed;
    }

    public void bark() {
        System.out.println(name + " says Woof!");
    }

    public String getName() { return name; }
}

// Usage
Dog rex = new Dog("Rex", "Husky");
rex.bark();
```

### C++

```cpp
#include <iostream>
#include <string>
using namespace std;

class Dog {
private:
    string name;
    string breed;

public:
    Dog(const string& name, const string& breed)
        : name(name), breed(breed) {}

    void bark() const {
        cout << name << " says Woof!" << endl;
    }

    string getName() const { return name; }
};

// Usage
int main() {
    Dog rex("Rex", "Husky");        // stack
    rex.bark();

    Dog* buddy = new Dog("Buddy", "Lab");  // heap
    buddy->bark();
    delete buddy;
}
```

### Python

```python
class Dog:
    def __init__(self, name, breed):
        self.name = name
        self.breed = breed

    def bark(self):
        print(f"{self.name} says Woof!")

# Usage
rex = Dog("Rex", "Husky")
rex.bark()
```

> **Key differences:**
> - Java/C++ have explicit access modifiers per member; Python uses naming convention
> - C++ allows stack OR heap allocation; Java is always heap (refs); Python is always heap
> - Python's `self` is explicit; Java's `this` and C++'s `this` are implicit

---

## 6. Objects in Memory

### Java

```
Stack                Heap
┌─────────┐      ┌─────────────────┐
│ rex ────┼─────►│ Dog object       │
└─────────┘      │  name = "Rex"    │
                 │  breed = "Husky" │
                 └─────────────────┘
```

`rex` is a **reference** (like a pointer) pointing to the actual object on the heap.

### C++

```cpp
Dog rex("Rex", "Husky");           // entire object on stack
Dog* buddy = new Dog("Buddy", "Lab");  // pointer on stack, object on heap
```

```
Stack                              Heap
┌─────────────────┐             ┌─────────────────┐
│ rex (full obj)  │             │ Dog object      │
│   name="Rex"    │       ┌────►│   name="Buddy"  │
│   breed="Husky" │       │     │   breed="Lab"   │
├─────────────────┤       │     └─────────────────┘
│ buddy (pointer) ├───────┘
└─────────────────┘
```

### Python

Everything is a reference to a heap object.

```python
rex = Dog("Rex", "Husky")
# 'rex' is a name bound to an object in memory
```

---

## 7. References, Pointers, and Identity

### Aliasing

```java
Dog a = new Dog("Rex", "Husky");
Dog b = a;                       // both point to SAME object
b.setName("Buddy");
System.out.println(a.getName()); // "Buddy" — surprised?
```

```python
a = Dog("Rex", "Husky")
b = a
b.name = "Buddy"
print(a.name)                    # "Buddy"
```

```cpp
Dog a("Rex", "Husky");
Dog b = a;                       // COPY (different object!)
b.setName("Buddy");
cout << a.getName();             // "Rex" — different!

Dog& c = a;                      // reference (alias)
c.setName("Charlie");
cout << a.getName();             // "Charlie"
```

> **C++ defaults to value semantics; Java/Python default to reference semantics for objects.**

### Identity vs Equality

```java
Dog a = new Dog("Rex", "Husky");
Dog b = new Dog("Rex", "Husky");
a == b                           // false — different objects
a.equals(b)                      // depends on equals() impl
```

```python
a = Dog("Rex", "Husky")
b = Dog("Rex", "Husky")
a is b                            # False (identity)
a == b                            # depends on __eq__ (defaults to identity)
```

```cpp
Dog a("Rex", "Husky"), b("Rex", "Husky");
&a == &b                         // false — different addresses
a == b                           // depends on operator==
```

---

## 8. `this` / `self` Keyword

Refers to the current object inside an instance method.

```java
public class Counter {
    private int count;

    public void increment() {
        this.count++;            // 'this' optional; common in Java
    }

    public Counter setCount(int count) {
        this.count = count;
        return this;             // method chaining
    }
}
```

```cpp
class Counter {
    int count;
public:
    void increment() {
        this->count++;           // 'this' is a pointer
        // or: (*this).count++;
    }
};
```

```python
class Counter:
    def __init__(self):
        self.count = 0

    def increment(self):
        self.count += 1          # 'self' is REQUIRED first parameter
```

> **Python's `self` is explicit.** You ALWAYS write it as the first parameter, and `obj.method()` is desugared to `Class.method(obj)`.

---

## 9. Constructors & Destructors

### Java

```java
public class Point {
    private int x, y;

    public Point() {                       // default constructor
        this(0, 0);
    }
    public Point(int x, int y) {           // overloaded
        this.x = x;
        this.y = y;
    }

    // Java has NO destructor. Use try-with-resources or close() pattern.
    // (finalize() exists but is deprecated)
}
```

### C++

```cpp
class Point {
    int x, y;
public:
    Point() : x(0), y(0) {}                // default ctor
    Point(int x, int y) : x(x), y(y) {}    // param ctor
    Point(const Point& other)              // copy ctor
        : x(other.x), y(other.y) {}
    Point(Point&& other) noexcept          // move ctor (C++11)
        : x(other.x), y(other.y) {}

    ~Point() {                              // destructor — called on cleanup
        // free resources
    }
};

// Stack: ctor + dtor called automatically
{
    Point p(1, 2);
}                                           // destructor here

// Heap: must call delete
Point* p = new Point(1, 2);
delete p;                                   // destructor called
```

### Python

```python
class Point:
    def __init__(self, x=0, y=0):           # constructor
        self.x = x
        self.y = y

    def __del__(self):                       # destructor — called by GC
        print(f"Point({self.x},{self.y}) destroyed")

# __del__ is rarely needed in Python — use context managers instead
```

### Constructor types in C++ (the famous five)

```cpp
class T {
public:
    T();                       // 1. Default
    T(const T& other);         // 2. Copy
    T(T&& other) noexcept;     // 3. Move (C++11)
    T& operator=(const T&);    // 4. Copy assignment
    T& operator=(T&&) noexcept; // 5. Move assignment
    ~T();                      // Destructor
};
```

**Rule of Three / Five / Zero:**
- If you define one of (destructor, copy ctor, copy assign), define all three
- If you define move ctor/assign, define all five
- **Best**: design so the compiler-generated defaults work — Rule of Zero

---

## 10. Garbage Collection vs Manual Memory

| Language | Memory Management |
|----------|-------------------|
| **Java** | GC — tracing collector (generational) |
| **Python** | GC — reference counting + cycle detector |
| **C++** | Manual + smart pointers (RAII) |

### Java GC

You never `delete` or `free`. Just stop referencing:

```java
Dog d = new Dog("Rex", "Husky");
d = null;                       // object becomes garbage; GC frees later
```

GC pauses can be a perf concern; modern collectors (ZGC, Shenandoah) are very low-pause.

### Python GC

Reference counting + cycle detector. Objects freed immediately when refcount hits 0.

```python
import sys
a = []
sys.getrefcount(a)              # check refcount (note: +1 from this call itself)
```

### C++ — RAII + Smart Pointers

```cpp
#include <memory>

// unique_ptr — sole owner, cheap, auto-deletes
std::unique_ptr<Dog> rex = std::make_unique<Dog>("Rex", "Husky");
// no need to delete — destructor of unique_ptr deletes when it goes out of scope

// shared_ptr — reference-counted
std::shared_ptr<Dog> a = std::make_shared<Dog>("Rex", "Husky");
std::shared_ptr<Dog> b = a;     // refcount=2
// auto-freed when last shared_ptr is destroyed

// weak_ptr — non-owning observer (prevents cycles)
std::weak_ptr<Dog> w = a;
if (auto sp = w.lock()) { /* still alive */ }
```

> **Modern C++ rule:** Avoid raw `new`/`delete`. Use `make_unique` / `make_shared`. RAII does the rest.

---

# 2️⃣ ENCAPSULATION

---

## 11. What is Encapsulation?

**Encapsulation = bundling data + the methods operating on that data within one unit, and restricting outside access.**

**Two goals:**
1. **Data hiding** — internal state is protected from arbitrary mutation
2. **Cohesion** — related data and behavior live together

```python
# BAD — exposed state, anyone can corrupt
class BankAccount:
    def __init__(self):
        self.balance = 0          # public!

acc = BankAccount()
acc.balance = -1_000_000          # nothing stops this!

# GOOD — encapsulated
class BankAccount:
    def __init__(self):
        self.__balance = 0        # private (name-mangled)

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Must be positive")
        self.__balance += amount

    def get_balance(self):
        return self.__balance
```

---

## 12. Access Modifiers

| Modifier | Java | C++ | Python |
|----------|------|-----|--------|
| **public** | `public` | `public:` | (default) |
| **private** | `private` | `private:` | `__name` (mangled) |
| **protected** | `protected` | `protected:` | `_name` (convention) |
| **package** | (default) | none | none |

### Java

```java
public class Account {
    public String accountId;        // anyone
    protected String owner;         // package + subclasses
    String type;                    // package-private (default)
    private double balance;         // this class only
}
```

### C++

```cpp
class Account {
public:
    string accountId;               // anyone
protected:
    string owner;                   // this + subclasses
private:                            // default for class
    double balance;                 // this class only
};

// struct is the same but defaults to public
struct Point { int x, y; };         // x, y are public
```

### Python

**Python has NO real access control.** Just naming conventions:

```python
class Account:
    def __init__(self):
        self.account_id = "ABC"     # public
        self._owner = "Alice"       # "protected" by convention
        self.__balance = 0          # "private" — name-mangled to _Account__balance

acc = Account()
print(acc.account_id)               # OK
print(acc._owner)                   # works but considered "internal"
print(acc.__balance)                # AttributeError!
print(acc._Account__balance)        # works! Python is "we're all adults here"
```

---

## 13. Getters & Setters

### Java — verbose pattern

```java
public class Person {
    private String name;

    public String getName() { return name; }
    public void setName(String name) {
        if (name == null || name.isEmpty()) throw new IllegalArgumentException();
        this.name = name;
    }
}

Person p = new Person();
p.setName("Alice");
System.out.println(p.getName());
```

### C++

```cpp
class Person {
    string name;
public:
    string getName() const { return name; }
    void setName(const string& n) {
        if (n.empty()) throw runtime_error("empty");
        name = n;
    }
};
```

### Python — properties

```python
class Person:
    def __init__(self):
        self._name = None

    @property
    def name(self):
        return self._name

    @name.setter
    def name(self, value):
        if not value:
            raise ValueError("name cannot be empty")
        self._name = value

p = Person()
p.name = "Alice"                    # calls the setter
print(p.name)                        # calls the getter — looks like field access!
```

> **Python's `@property` is the cleanest way** — looks like attribute access, but you can add validation.

---

## 14. Read-Only & Immutable Objects

### Java — `final` fields

```java
public final class Point {          // 'final' class — can't subclass
    private final int x;            // 'final' field — set once
    private final int y;

    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
    public int getX() { return x; }
    public int getY() { return y; }
    // no setters — immutable!
}
```

### Java — Records (Java 14+)

```java
public record Point(int x, int y) {}    // immutable + equals/hashCode/toString auto

Point p = new Point(1, 2);
p.x();                                   // accessor methods
```

### C++ — `const` everywhere

```cpp
class Point {
    const int x_, y_;
public:
    Point(int x, int y) : x_(x), y_(y) {}
    int x() const { return x_; }
    int y() const { return y_; }
};
```

### Python — `frozen` dataclass

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Point:
    x: int
    y: int

p = Point(1, 2)
# p.x = 5    # FrozenInstanceError!
```

---

## 15. Properties — Java vs C++ vs Python

```python
# PYTHON — clean
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        return self._radius

    @radius.setter
    def radius(self, value):
        if value < 0:
            raise ValueError("negative")
        self._radius = value

    @property
    def area(self):
        return 3.14159 * self._radius ** 2     # computed property

c = Circle(5)
c.radius = 10
print(c.area)
```

```java
// JAVA — manual getters/setters
public class Circle {
    private double radius;
    public double getRadius() { return radius; }
    public void setRadius(double r) {
        if (r < 0) throw new IllegalArgumentException();
        this.radius = r;
    }
    public double getArea() { return Math.PI * radius * radius; }
}
```

```cpp
// C++ — no real properties; use getters/setters
class Circle {
    double radius_;
public:
    double radius() const { return radius_; }
    void setRadius(double r) {
        if (r < 0) throw runtime_error("negative");
        radius_ = r;
    }
    double area() const { return 3.14159 * radius_ * radius_; }
};
```

---

## 16. Encapsulation in Java

**Conventions:**
- All fields `private`
- Expose via `public` getters/setters
- Class as a whole `public`
- Use `final` for immutability

**Tools:**
- IDE auto-generates getters/setters
- **Lombok** library — `@Getter @Setter @Data` annotations remove boilerplate

```java
@Data
public class User {
    private Long id;
    private String name;
}
// Equivalent to having getters, setters, equals, hashCode, toString
```

---

## 17. Encapsulation in C++

**Conventions:**
- Use `class` (private default) over `struct` (public default) for encapsulated types
- Mark methods `const` if they don't modify
- Use `private:` for data, `public:` for interface
- Use **PIMPL** idiom to hide implementation from headers

```cpp
// PIMPL — Pointer to IMPLementation
// header.h
class Widget {
    class Impl;                          // forward declaration
    std::unique_ptr<Impl> impl_;
public:
    Widget();
    ~Widget();
    void doSomething();
};
// widget.cpp
class Widget::Impl {
    // private internals here — not in the header
};
```

---

## 18. Encapsulation in Python — "We're All Adults Here"

Python doesn't enforce visibility. The convention is:

- `name` — public
- `_name` — internal, use at your own risk
- `__name` — "really private" (name-mangled, harder to access)
- `__name__` — magic / dunder (don't use for your own attrs)

```python
class Bank:
    def __init__(self):
        self.public = "see me"
        self._protected = "use carefully"
        self.__private = "really don't touch"

b = Bank()
b.public                         # OK
b._protected                     # works (linter may warn)
b.__private                      # AttributeError
b._Bank__private                 # works! Name-mangled but accessible
```

> **Philosophy:** trust developers to follow conventions. Speed up development. No JVM/compiler enforcing access — but pylint, mypy, IDE can warn.

---

# 3️⃣ INHERITANCE

---

## 19. What is Inheritance?

**Inheritance = a class derives from another, getting its members + adding/overriding.**

```python
class Animal:                            # base / parent / superclass
    def __init__(self, name):
        self.name = name
    def eat(self):
        print(f"{self.name} eats")

class Dog(Animal):                       # derived / child / subclass
    def bark(self):
        print(f"{self.name} barks")

rex = Dog("Rex")
rex.eat()                                # inherited from Animal
rex.bark()                               # defined in Dog
```

**Inheritance establishes "is-a" relationship.** A Dog **is an** Animal.

---

## 20. Single Inheritance

```
   Animal
     │
     ▼
    Dog
```

### Java

```java
class Animal {
    String name;
    public void eat() { System.out.println(name + " eats"); }
}

class Dog extends Animal {
    public void bark() { System.out.println(name + " barks"); }
}

Dog rex = new Dog();
rex.name = "Rex";
rex.eat();    // Rex eats
rex.bark();   // Rex barks
```

### C++

```cpp
class Animal {
public:
    string name;
    void eat() { cout << name << " eats" << endl; }
};

class Dog : public Animal {              // 'public' inheritance — usual
public:
    void bark() { cout << name << " barks" << endl; }
};

Dog rex; rex.name = "Rex";
rex.eat();
rex.bark();
```

> **C++ inheritance modes:**
> - `public` — base's public stays public (normal case)
> - `protected` — base's public becomes protected
> - `private` — base's public becomes private (rare; "implemented in terms of")

### Python

```python
class Animal:
    def __init__(self, name):
        self.name = name
    def eat(self):
        print(f"{self.name} eats")

class Dog(Animal):
    def bark(self):
        print(f"{self.name} barks")

rex = Dog("Rex")                          # Animal's __init__ used
rex.eat()
rex.bark()
```

---

## 21. Multilevel Inheritance

```
  Animal
    │
    ▼
  Mammal
    │
    ▼
   Dog
```

```python
class Animal:
    def eat(self): print("eating")

class Mammal(Animal):
    def breathe(self): print("breathing")

class Dog(Mammal):
    def bark(self): print("barking")

d = Dog()
d.eat(); d.breathe(); d.bark()
```

Same syntax in Java (`class Dog extends Mammal`) and C++ (`class Dog : public Mammal`).

---

## 22. Hierarchical Inheritance

```
        Animal
       /  |  \
     Dog Cat Cow
```

Multiple subclasses share one base.

```python
class Animal:
    def eat(self): print("eating")

class Dog(Animal): pass
class Cat(Animal): pass
class Cow(Animal): pass
```

---

## 23. Multiple Inheritance (C++ & Python)

**A class with multiple direct parents.**

```
  Flyable     Swimmable
       \      /
        Duck
```

### C++

```cpp
class Flyable {
public:
    virtual void fly() { cout << "flying\n"; }
};

class Swimmable {
public:
    virtual void swim() { cout << "swimming\n"; }
};

class Duck : public Flyable, public Swimmable {  // multiple inheritance
};

Duck d;
d.fly();
d.swim();
```

### Python

```python
class Flyable:
    def fly(self): print("flying")

class Swimmable:
    def swim(self): print("swimming")

class Duck(Flyable, Swimmable):
    pass

d = Duck()
d.fly(); d.swim()
```

### Java

**No multiple inheritance of classes.** Only **interfaces**:

```java
interface Flyable { void fly(); }
interface Swimmable { void swim(); }

class Duck implements Flyable, Swimmable {
    public void fly() { System.out.println("flying"); }
    public void swim() { System.out.println("swimming"); }
}
```

> **Why Java forbids it:** to avoid the **diamond problem** (next section). Java's solution = interfaces (no state to conflict).

---

## 24. Diamond Problem & Solutions

```
       A
      / \
     B   C
      \ /
       D
```

If A defines `method()`, and B and C both override it, what does D inherit?

### C++ — Virtual Inheritance

```cpp
class A {
public: virtual void greet() { cout << "A\n"; }
};

class B : virtual public A {           // virtual!
public: void greet() override { cout << "B\n"; }
};

class C : virtual public A {           // virtual!
public: void greet() override { cout << "C\n"; }
};

class D : public B, public C {
public:
    void greet() override { cout << "D\n"; }   // must override to disambiguate
};
```

Without `virtual`, D would have TWO copies of A — ambiguous.

### Python — MRO (Method Resolution Order)

Python uses **C3 linearization** algorithm:

```python
class A:
    def greet(self): print("A")

class B(A):
    def greet(self): print("B")

class C(A):
    def greet(self): print("C")

class D(B, C):
    pass

D().greet()                            # "B" — MRO: D, B, C, A
print(D.__mro__)
# (<class 'D'>, <class 'B'>, <class 'C'>, <class 'A'>, <class 'object'>)
```

Order of parents in the class declaration matters!

### Java — Interfaces (no state)

Since interfaces have no state, no diamond problem with state. If two interfaces have the same method:

```java
interface A { default void greet() { System.out.println("A"); } }
interface B { default void greet() { System.out.println("B"); } }

class C implements A, B {
    public void greet() {              // must override to disambiguate
        A.super.greet();               // explicit choice
    }
}
```

---

## 25. `super` / `super()` — Calling Parent

### Java

```java
class Animal {
    String name;
    public Animal(String name) { this.name = name; }
    public void greet() { System.out.println("Hi from " + name); }
}

class Dog extends Animal {
    String breed;
    public Dog(String name, String breed) {
        super(name);                   // MUST be first line; calls Animal(String)
        this.breed = breed;
    }

    @Override
    public void greet() {
        super.greet();                 // call parent's greet
        System.out.println("Woof!");
    }
}
```

### C++

```cpp
class Dog : public Animal {
public:
    Dog(const string& name, const string& breed)
        : Animal(name), breed(breed) {}   // call base in init list

    void greet() override {
        Animal::greet();                  // explicit scope
        cout << "Woof!\n";
    }
};
```

### Python

```python
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)           # call parent's __init__
        self.breed = breed

    def greet(self):
        super().greet()
        print("Woof!")
```

> **Python 3's `super()` is magical** — figures out the right parent in MRO automatically.

---

## 26. Method Overriding

**Subclass provides a new implementation of a method already defined in the parent.**

```python
class Shape:
    def area(self): return 0

class Circle(Shape):
    def __init__(self, r): self.r = r
    def area(self): return 3.14 * self.r ** 2

class Square(Shape):
    def __init__(self, s): self.s = s
    def area(self): return self.s ** 2

shapes = [Circle(5), Square(4)]
for s in shapes:
    print(s.area())                   # different impl based on actual type
```

### Java — `@Override` annotation

```java
class Shape {
    public double area() { return 0; }
}

class Circle extends Shape {
    double r;
    @Override
    public double area() { return Math.PI * r * r; }
}
```

`@Override` is optional but recommended — compiler catches typos.

### C++ — `virtual` and `override`

```cpp
class Shape {
public:
    virtual double area() const { return 0; }   // MUST be virtual for dynamic dispatch
    virtual ~Shape() = default;                 // virtual destructor!
};

class Circle : public Shape {
    double r;
public:
    Circle(double r) : r(r) {}
    double area() const override {              // 'override' optional but recommended
        return 3.14 * r * r;
    }
};
```

> **Critical C++ gotchas:**
> 1. If you forget `virtual`, the call is statically dispatched (uses base class version!)
> 2. ALWAYS make base class destructor `virtual` if you'll inherit from it (otherwise deleting via base pointer leaks)

---

## 27. Inheritance vs Composition

**Composition** = a class HAS an instance of another class.
**Inheritance** = a class IS A specialized version of another class.

```python
# Inheritance — Car IS-A Vehicle
class Vehicle:
    def start(self): print("starting")

class Car(Vehicle):
    def drive(self): print("driving")

# Composition — Car HAS-A Engine
class Engine:
    def start(self): print("engine running")

class Car:
    def __init__(self):
        self.engine = Engine()         # composition

    def start(self):
        self.engine.start()
```

**"Favor composition over inheritance"** — Gang of Four mantra.

| When to use Inheritance | When to use Composition |
|------------------------|------------------------|
| True IS-A relationship | HAS-A relationship |
| Behavior is shared and stable | Multiple behaviors / swappable |
| Subclass adds/refines (rarely changes) base | More flexibility needed |
| LSP holds (next section) | When you might need to swap parts at runtime |

**Inheritance traps:**
- Tightly couples child to parent
- "Fragile base class" — changes to parent break children
- Hard to swap implementation
- Encourages deep, hard-to-maintain hierarchies

---

## 28. Final / Sealed Classes

### Java

```java
public final class Money {           // can't be subclassed
    private final long cents;
    // ...
}

// Or:
public class Animal {
    public final void breathe() {     // can't be overridden
        // ...
    }
}
```

### Java 17+ — Sealed Classes

```java
public sealed class Shape permits Circle, Square, Triangle {}
public final class Circle extends Shape {}
public final class Square extends Shape {}
public final class Triangle extends Shape {}
// Only these three can extend Shape
```

### C++ — `final` (C++11)

```cpp
class Money final {                  // can't be inherited
    // ...
};

class Base {
public:
    virtual void f() final;          // can't be overridden
};
```

### Python — No `final` natively

Convention or use `typing.final`:

```python
from typing import final

@final
class Money:
    pass

# This is just a hint for type checkers — runtime allows subclassing
```

---

## 29. The Liskov Substitution Principle (Preview)

**Subclasses should be substitutable for their base class without breaking the program.**

```python
class Bird:
    def fly(self): pass

class Sparrow(Bird):
    def fly(self): print("flying")

class Penguin(Bird):
    def fly(self):
        raise NotImplementedError("Penguins can't fly!")   # ❌ violates LSP
```

If you write `bird.fly()` expecting it to work, a `Penguin` breaks it.

**Fix:** restructure hierarchy. `Bird` shouldn't promise `fly()`. Have `FlyingBird` and `FlightlessBird`.

Covered in detail under SOLID.

---

## 30. Practical Inheritance Patterns

**Use cases:**
- **GUI frameworks** — `JButton extends AbstractButton extends JComponent`
- **Exception hierarchies** — `IOException extends Exception`
- **Collections** — `ArrayList implements List extends Collection`
- **Domain modeling** — `Cat extends Animal`

**Anti-patterns:**
- **Using inheritance for code reuse** (when there's no IS-A) — use composition instead
- **Deep hierarchies** (more than 2-3 levels) — hard to follow
- **Inheriting just to override and remove behavior** — LSP violation

---

# 4️⃣ POLYMORPHISM

---

## 31. What is Polymorphism?

**"Many forms"** — the same interface (method name) can have different behaviors based on type or arguments.

**Two main types:**
- **Compile-time** (static) — overloading
- **Runtime** (dynamic) — overriding

```python
class Animal:
    def speak(self): pass

class Dog(Animal):
    def speak(self): print("Woof")

class Cat(Animal):
    def speak(self): print("Meow")

for animal in [Dog(), Cat()]:
    animal.speak()                  # different output — polymorphism!
```

---

## 32. Compile-Time Polymorphism — Overloading

**Same method name, different parameter lists.**

### Java

```java
public class Calculator {
    public int add(int a, int b) { return a + b; }
    public double add(double a, double b) { return a + b; }
    public int add(int a, int b, int c) { return a + b + c; }
}

Calculator c = new Calculator();
c.add(1, 2);              // calls (int, int)
c.add(1.5, 2.5);          // calls (double, double)
c.add(1, 2, 3);           // calls (int, int, int)
```

### C++

```cpp
class Calculator {
public:
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
    int add(int a, int b, int c) { return a + b + c; }
};
```

### Python — NO method overloading!

```python
class Calculator:
    def add(self, a, b):
        return a + b
    def add(self, a, b, c):           # OVERWRITES the previous
        return a + b + c

Calculator().add(1, 2)                # TypeError — only 3-arg version exists
```

**Python workarounds:**

```python
# 1. Default arguments
def add(self, a, b, c=0):
    return a + b + c

# 2. *args / **kwargs
def add(self, *args):
    return sum(args)

# 3. functools.singledispatch (type-based)
from functools import singledispatchmethod

class Calc:
    @singledispatchmethod
    def add(self, a, b): raise NotImplementedError

    @add.register(int)
    def _(self, a: int, b: int): return a + b + 0

    @add.register(str)
    def _(self, a: str, b: str): return a + " " + b
```

---

## 33. Runtime Polymorphism — Overriding

**Already covered in #26.** Key point: the actual method called is determined by the **runtime type** of the object, not the declared type.

```java
Shape s = new Circle();              // declared: Shape, actual: Circle
s.area();                            // calls Circle.area() — runtime dispatch
```

---

## 34. Virtual Functions & Method Tables (vtables)

**In C++, runtime polymorphism requires `virtual` keyword.** Each class with virtual methods has a **vtable** — array of function pointers. Each object has a pointer to its class's vtable.

```cpp
class Shape {
public:
    virtual double area() const = 0;       // pure virtual
    virtual ~Shape() = default;
};

class Circle : public Shape {
    double r;
public:
    Circle(double r) : r(r) {}
    double area() const override { return 3.14 * r * r; }
};

Shape* s = new Circle(5);
s->area();                                  // vtable lookup → calls Circle::area
```

**Memory layout (conceptual):**
```
Circle instance:           Circle vtable:
┌─────────────┐            ┌─────────────┐
│ vptr ───────┼───────────►│ area_ptr ───┼──► Circle::area
├─────────────┤            └─────────────┘
│ r           │
└─────────────┘
```

**Java and Python** — all instance methods are virtual by default (with a few exceptions like `static`/`final`/`private` in Java).

---

## 35. Method Overloading Across Languages — Summary

| Feature | Java | C++ | Python |
|---------|------|-----|--------|
| Overload by # params | ✅ | ✅ | ❌ |
| Overload by param type | ✅ | ✅ | ❌ |
| Overload by return type | ❌ | ❌ | ❌ |
| Default arguments | ❌ | ✅ | ✅ |
| `*args` / variadic | `String... args` | `...` (preprocess) / variadic templates | `*args, **kwargs` |
| `singledispatch` | No | No | ✅ (functools) |

---

## 36. Operator Overloading

### C++ — full support

```cpp
class Vector {
    double x, y;
public:
    Vector(double x, double y) : x(x), y(y) {}

    Vector operator+(const Vector& o) const { return {x + o.x, y + o.y}; }
    Vector operator-(const Vector& o) const { return {x - o.x, y - o.y}; }
    Vector operator*(double s) const { return {x * s, y * s}; }
    bool operator==(const Vector& o) const { return x == o.x && y == o.y; }

    friend ostream& operator<<(ostream& os, const Vector& v) {
        return os << "(" << v.x << ", " << v.y << ")";
    }
};

Vector a(1, 2), b(3, 4);
Vector c = a + b;                  // calls operator+
cout << c;                          // (4, 6)
```

### Python — dunder methods

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __add__(self, other): return Vector(self.x + other.x, self.y + other.y)
    def __sub__(self, other): return Vector(self.x - other.x, self.y - other.y)
    def __mul__(self, scalar): return Vector(self.x * scalar, self.y * scalar)
    def __eq__(self, other): return self.x == other.x and self.y == other.y
    def __repr__(self): return f"Vector({self.x}, {self.y})"

a = Vector(1, 2)
b = Vector(3, 4)
c = a + b                           # calls __add__
print(c)                            # Vector(4, 6)
```

**Common Python dunders:**

| Dunder | Operator |
|--------|----------|
| `__add__`, `__sub__`, `__mul__`, `__truediv__`, `__mod__` | `+ - * / %` |
| `__eq__`, `__ne__`, `__lt__`, `__le__`, `__gt__`, `__ge__` | `== != < <= > >=` |
| `__len__` | `len(x)` |
| `__getitem__`, `__setitem__` | `x[i]`, `x[i] = ...` |
| `__contains__` | `in` |
| `__iter__`, `__next__` | iteration |
| `__call__` | `x(...)` makes object callable |
| `__str__`, `__repr__` | `print(x)`, repl display |
| `__enter__`, `__exit__` | `with` statement |

### Java — NO operator overloading

Except `+` for String concatenation (built-in only). Methods like `add()`, `equals()`, `compareTo()` are used instead.

---

## 37. Function Overloading vs Templates/Generics

```cpp
// C++ template — same code, many types
template<typename T>
T max(T a, T b) { return a > b ? a : b; }

max(3, 5);                          // int
max(3.14, 2.71);                    // double
max(string("a"), string("b"));      // string
```

```java
// Java generic
public static <T extends Comparable<T>> T max(T a, T b) {
    return a.compareTo(b) > 0 ? a : b;
}
```

```python
# Python duck-typed — works for anything that supports >
def max_(a, b):
    return a if a > b else b
```

**Java/C++ generics are compile-time** (type-checked). **Python is fully runtime** (duck typed).

---

## 38. Static vs Dynamic Dispatch

| Term | When method resolved |
|------|---------------------|
| **Static / Early binding** | At compile time |
| **Dynamic / Late binding** | At runtime |

**C++:**
- Non-virtual → static
- Virtual → dynamic (vtable)

**Java:**
- All instance methods → dynamic (except `private`/`static`/`final`)
- `static` methods → static dispatch

**Python:**
- Everything → dynamic (resolved at call time via attribute lookup)

```python
# Python — even dunders are dynamic
class A:
    def hello(self): print("A")

a = A()
a.hello()                            # "A"

# Monkey-patch! Replace method at runtime
A.hello = lambda self: print("B")
a.hello()                            # "B" — fully dynamic
```

---

## 39. Covariant Return Types

**A subclass can override a method with a more specific return type.**

### Java

```java
class Animal {
    public Animal reproduce() { return new Animal(); }
}

class Dog extends Animal {
    @Override
    public Dog reproduce() { return new Dog(); }    // OK — Dog is-an Animal
}
```

### C++

```cpp
class Animal {
public:
    virtual Animal* reproduce() { return new Animal(); }
};

class Dog : public Animal {
public:
    Dog* reproduce() override { return new Dog(); }
};
```

Python doesn't enforce return types at runtime, so this is a non-issue.

---

## 40. `instanceof` / `isinstance` / `typeid`

### Java

```java
if (animal instanceof Dog) {
    Dog d = (Dog) animal;
    d.bark();
}

// Java 16+ pattern matching
if (animal instanceof Dog d) {
    d.bark();                              // 'd' usable directly
}
```

### Python

```python
if isinstance(animal, Dog):
    animal.bark()

# Check multiple
isinstance(x, (int, float))
issubclass(Dog, Animal)
```

### C++

```cpp
// dynamic_cast — returns nullptr if cast fails
if (Dog* d = dynamic_cast<Dog*>(animal)) {
    d->bark();
}

// typeid
#include <typeinfo>
if (typeid(*animal) == typeid(Dog)) { ... }
```

> **Heavy use of `instanceof`/`isinstance` is a code smell.** It usually means you should use polymorphism (override a method) instead of branching by type.

---

# 5️⃣ ABSTRACTION

---

## 41. What is Abstraction?

**Abstraction = hiding complex implementation details, exposing only essential features.**

Two related concepts:
1. **Data abstraction** — encapsulation hides data internals
2. **Behavioral abstraction** — interfaces hide implementation

**Real-world example:** when you drive a car, you don't need to know about combustion, gear ratios, ignition timing. You see steering wheel, pedals, gear shift — abstractions.

---

## 42. Abstract Classes

**A class that cannot be instantiated; meant to be inherited from. May contain abstract methods.**

### Java

```java
public abstract class Shape {
    private String color;

    public Shape(String color) { this.color = color; }

    public abstract double area();           // abstract — no body
    public abstract double perimeter();

    public String describe() {                // concrete
        return String.format("%s shape with area %.2f", color, area());
    }
}

class Circle extends Shape {
    double r;
    public Circle(String c, double r) { super(c); this.r = r; }
    public double area() { return Math.PI * r * r; }
    public double perimeter() { return 2 * Math.PI * r; }
}

// Shape s = new Shape("red");        // ERROR — can't instantiate abstract
Shape s = new Circle("red", 5);       // OK
```

### C++ — pure virtual

```cpp
class Shape {
protected:
    string color;
public:
    Shape(const string& c) : color(c) {}
    virtual ~Shape() = default;

    virtual double area() const = 0;     // pure virtual makes class abstract
    virtual double perimeter() const = 0;

    string describe() const {
        return color + " shape";
    }
};

class Circle : public Shape {
    double r;
public:
    Circle(const string& c, double r) : Shape(c), r(r) {}
    double area() const override { return 3.14 * r * r; }
    double perimeter() const override { return 2 * 3.14 * r; }
};

// Shape s("red");                       // ERROR — can't instantiate
Shape* s = new Circle("red", 5);         // OK
```

### Python — `abc` module

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    def __init__(self, color):
        self.color = color

    @abstractmethod
    def area(self): pass

    @abstractmethod
    def perimeter(self): pass

    def describe(self):                  # concrete method
        return f"{self.color} shape with area {self.area():.2f}"

class Circle(Shape):
    def __init__(self, color, r):
        super().__init__(color)
        self.r = r
    def area(self): return 3.14 * self.r ** 2
    def perimeter(self): return 2 * 3.14 * self.r

# Shape("red")                            # TypeError — abstract
Circle("red", 5)                          # OK
```

---

## 43. Interfaces (Java)

**An interface is a fully abstract contract.** Pre-Java 8: no method bodies. Java 8+: default + static methods.

```java
public interface Drawable {
    void draw();                          // implicitly public + abstract
    int getColor();
}

public interface Resizable {
    void resize(double factor);
}

public class Circle implements Drawable, Resizable {  // multiple interfaces
    @Override
    public void draw() { System.out.println("Drawing"); }

    @Override
    public int getColor() { return 0xFF0000; }

    @Override
    public void resize(double f) { /* ... */ }
}
```

**Java 8+ default methods:**

```java
public interface Drawable {
    void draw();

    default void drawTwice() {            // has body!
        draw();
        draw();
    }
}
```

**Java 8+ static methods:**

```java
public interface Calculator {
    static int sum(int a, int b) { return a + b; }
}

int x = Calculator.sum(1, 2);
```

---

## 44. Pure Virtual Functions (C++)

C++ doesn't have a separate `interface` keyword. **An "interface" is a class with only pure virtual functions.**

```cpp
class Drawable {                          // de facto interface
public:
    virtual ~Drawable() = default;
    virtual void draw() const = 0;
    virtual int getColor() const = 0;
};

class Resizable {
public:
    virtual ~Resizable() = default;
    virtual void resize(double f) = 0;
};

class Circle : public Drawable, public Resizable {
public:
    void draw() const override { cout << "Drawing\n"; }
    int getColor() const override { return 0xFF0000; }
    void resize(double f) override { /* ... */ }
};
```

---

## 45. ABCs in Python

```python
from abc import ABC, abstractmethod

class Drawable(ABC):
    @abstractmethod
    def draw(self): pass

    @abstractmethod
    def color(self): pass

class Resizable(ABC):
    @abstractmethod
    def resize(self, factor): pass

class Circle(Drawable, Resizable):
    def draw(self): print("Drawing")
    def color(self): return 0xFF0000
    def resize(self, f): pass
```

**Alternative: Protocols (Python 3.8+)** — structural typing, no inheritance needed.

```python
from typing import Protocol

class Drawable(Protocol):
    def draw(self) -> None: ...

class Circle:                            # NO inheritance
    def draw(self): print("Drawing")

def render(d: Drawable):                 # accepts anything with .draw()
    d.draw()

render(Circle())                          # works! Duck typing with type hints
```

> **Duck typing**: "If it walks like a duck and quacks like a duck, it's a duck."

---

## 46. Default Methods in Interfaces

Java 8+ allows interfaces to have default implementations. This solves "interface evolution" — adding methods without breaking existing implementers.

```java
public interface Vehicle {
    void start();

    default void honk() {                 // default impl
        System.out.println("Beep!");
    }
}

class Car implements Vehicle {
    public void start() { /* ... */ }
    // honk() inherited
}

class FancyCar implements Vehicle {
    public void start() { /* ... */ }
    public void honk() { System.out.println("Beep beep!"); }  // override
}
```

---

## 47. Multiple Interface Implementation

```java
interface Swimmer { void swim(); }
interface Flyer { void fly(); }
interface Runner { void run(); }

class Duck implements Swimmer, Flyer, Runner {
    public void swim() {}
    public void fly() {}
    public void run() {}
}
```

> **Java limitation:** multiple INHERITANCE of state is not allowed. But multiple INTERFACES are fine because they have no state.

---

## 48. Abstract Class vs Interface

| Aspect | Abstract Class | Interface (Java) |
|--------|----------------|------------------|
| Instance fields | ✅ | ❌ (only constants) |
| Constructor | ✅ | ❌ |
| Multiple inheritance | Single only | Multiple OK |
| Method bodies | ✅ | Default methods (Java 8+) only |
| Access modifiers | Any | All members implicitly public |
| Use case | "IS-A" + shared state/code | "CAN-DO" capability |

**Rule of thumb:**
- **Abstract class** when you want shared state or partial implementation
- **Interface** when you want a contract or capability (Swimmable, Comparable)
- **Often combine both** — Interface defines API, Abstract class provides skeleton

---

# 6️⃣ ADVANCED OOP

---

## 49. Static Members & Static Methods

**Belong to the class, not instances.**

### Java

```java
public class Counter {
    private static int count = 0;               // shared across all instances
    private int id;

    public Counter() {
        id = ++count;
    }

    public static int getCount() {              // can call without instance
        return count;
    }

    public static void reset() {
        count = 0;
    }
}

new Counter(); new Counter();
Counter.getCount();                              // 2 — call on class
```

### C++

```cpp
class Counter {
    static int count;                            // declaration
    int id;
public:
    Counter() { id = ++count; }
    static int getCount() { return count; }
};

int Counter::count = 0;                          // definition (in .cpp)
```

### Python

```python
class Counter:
    count = 0                                    # class variable (shared)

    def __init__(self):
        Counter.count += 1
        self.id = Counter.count

    @staticmethod
    def get_count():
        return Counter.count

    @classmethod
    def reset(cls):
        cls.count = 0
```

**`@staticmethod` vs `@classmethod`:**
- `@staticmethod` — utility function in class namespace; no `self` or `cls`
- `@classmethod` — receives `cls` (the class); useful for alternative constructors

```python
class Date:
    def __init__(self, y, m, d):
        self.y, self.m, self.d = y, m, d

    @classmethod
    def from_string(cls, s):                     # alternative constructor!
        y, m, d = map(int, s.split('-'))
        return cls(y, m, d)

Date.from_string("2026-05-07")
```

---

## 50. Nested / Inner Classes

### Java

```java
public class Outer {
    private int x = 10;

    // Static nested class — like a top-level class scoped inside
    public static class StaticNested {
        public void info() { System.out.println("nested"); }
    }

    // Inner class — has implicit reference to outer instance
    public class Inner {
        public void useX() { System.out.println(x); }  // can access outer's x
    }
}

Outer.StaticNested sn = new Outer.StaticNested();
Outer.Inner in = new Outer().new Inner();
```

### C++

```cpp
class Outer {
public:
    class Inner {                                // simpler — just scoped
        // no implicit access to Outer's data
    };
};

Outer::Inner in;
```

### Python

```python
class Outer:
    class Inner:
        def info(self): print("nested")

Outer.Inner().info()
```

---

## 51. Anonymous Classes

### Java

```java
Button btn = new Button();
btn.addActionListener(new ActionListener() {     // anonymous inner class
    @Override
    public void actionPerformed(ActionEvent e) {
        System.out.println("Clicked!");
    }
});
```

Mostly replaced by **lambdas** since Java 8.

### Python — no special syntax, just use lambdas or inline classes

```python
btn.set_handler(lambda e: print("Clicked!"))
```

---

## 52. Lambdas & Functional Interfaces

### Java 8+

```java
// Functional interface = interface with single abstract method (SAM)
@FunctionalInterface
interface Predicate<T> { boolean test(T t); }

Predicate<Integer> isEven = n -> n % 2 == 0;
isEven.test(4);                                  // true

// Common functional interfaces (java.util.function)
Function<Integer, String> f = i -> "value: " + i;
Consumer<String> c = System.out::println;
Supplier<Date> s = Date::new;
Runnable r = () -> System.out.println("run");
Comparator<String> cmp = (a, b) -> a.length() - b.length();
```

### C++ — lambdas (C++11)

```cpp
auto isEven = [](int n) { return n % 2 == 0; };
isEven(4);                                        // true

// Capture by reference / value
int x = 10;
auto fn = [&x](int n) { return n + x; };          // by reference
auto fn = [x](int n) { return n + x; };           // by value
auto fn = [=](int n) { return n + x; };           // all by value
auto fn = [&](int n) { return n + x; };           // all by reference
```

### Python — lambdas

```python
is_even = lambda n: n % 2 == 0

# More flexible: regular functions
def is_even(n): return n % 2 == 0

# Use with map, filter, etc.
list(filter(lambda x: x > 0, [-1, 0, 1, 2]))
list(map(lambda x: x ** 2, range(5)))
```

> **Python lambdas are limited** to single expressions. For multi-statement, use `def`.

---

## 53. Records / Data Classes / POD

**Lightweight immutable data carriers.** Auto-generated equality, hash, toString.

### Java — Records (Java 14+)

```java
public record Point(int x, int y) {}

Point p = new Point(1, 2);
p.x();                                           // accessor
p.toString();                                    // "Point[x=1, y=2]"
p.equals(new Point(1, 2));                       // true
```

### C++ — aggregates / structs

```cpp
struct Point { int x, y; };                      // POD

Point p{1, 2};                                   // aggregate init
auto [x, y] = p;                                 // structured bindings (C++17)
```

For full record-like:

```cpp
#include <tuple>
struct Point {
    int x, y;
    auto operator<=>(const Point&) const = default;   // C++20 spaceship
};
```

### Python — `@dataclass`

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p = Point(1, 2)
print(p)                                          # Point(x=1, y=2)
p == Point(1, 2)                                  # True

@dataclass(frozen=True, order=True, slots=True)
class Pt:
    x: int
    y: int
```

---

## 54. Sealed Classes & Pattern Matching

### Java 17+ Sealed

```java
public sealed interface Shape permits Circle, Square, Triangle {}
public record Circle(double r) implements Shape {}
public record Square(double s) implements Shape {}
public record Triangle(double a, double b, double c) implements Shape {}

double area(Shape s) {
    return switch (s) {
        case Circle c   -> Math.PI * c.r() * c.r();
        case Square sq  -> sq.s() * sq.s();
        case Triangle t -> /* Heron's formula */ 0;
        // No `default` needed — sealed + exhaustive!
    };
}
```

### Python 3.10+ Match Statement

```python
match shape:
    case Circle(r):
        return 3.14 * r * r
    case Square(s):
        return s * s
    case Triangle(a, b, c):
        return ...
    case _:
        raise ValueError("unknown")
```

### C++ — `std::variant` + visit

```cpp
#include <variant>
using Shape = std::variant<Circle, Square, Triangle>;

double area(const Shape& s) {
    return std::visit([](auto&& v) -> double {
        using T = std::decay_t<decltype(v)>;
        if constexpr (std::is_same_v<T, Circle>) return 3.14 * v.r * v.r;
        if constexpr (std::is_same_v<T, Square>) return v.s * v.s;
        return 0;
    }, s);
}
```

---

## 55. Enums (With Behavior!)

### Java — Powerful enums

```java
public enum Operation {
    PLUS("+") {
        public int apply(int a, int b) { return a + b; }
    },
    MINUS("-") {
        public int apply(int a, int b) { return a - b; }
    };

    private final String symbol;
    Operation(String s) { this.symbol = s; }
    public String symbol() { return symbol; }
    public abstract int apply(int a, int b);
}

Operation.PLUS.apply(2, 3);                       // 5
```

### Python

```python
from enum import Enum, auto

class Status(Enum):
    PENDING = "pending"
    ACTIVE = "active"
    CLOSED = "closed"

    def describe(self):
        return f"Status is {self.value}"

Status.ACTIVE.describe()

# Or auto values
class Color(Enum):
    RED = auto()
    GREEN = auto()
    BLUE = auto()
```

### C++ — `enum class` (scoped, type-safe — C++11)

```cpp
enum class Color { Red, Green, Blue };

Color c = Color::Red;
// int x = c;                            // ERROR — no implicit conversion
int x = static_cast<int>(c);
```

---

## 56. Generics / Templates / TypeVars

### Java — Generics (type erasure)

```java
public class Box<T> {
    private T value;
    public Box(T v) { value = v; }
    public T get() { return value; }
}

Box<String> b1 = new Box<>("hello");
Box<Integer> b2 = new Box<>(42);

// Bounded type parameter
public <T extends Comparable<T>> T max(T a, T b) {
    return a.compareTo(b) > 0 ? a : b;
}
```

> **Type erasure**: at runtime, `Box<String>` and `Box<Integer>` are both just `Box`. Generic info is removed (with caveats).

### C++ — Templates (compile-time monomorphization)

```cpp
template<typename T>
class Box {
    T value;
public:
    Box(T v) : value(v) {}
    T get() const { return value; }
};

Box<int> b(42);
Box<string> b2("hello");
```

Compiler generates separate code for each instantiation.

### Python — Type hints + TypeVar

```python
from typing import TypeVar, Generic

T = TypeVar('T')

class Box(Generic[T]):
    def __init__(self, value: T):
        self.value = value
    def get(self) -> T:
        return self.value

b: Box[int] = Box(42)
```

> Python type hints are **runtime-permissive** — they're for documentation and static analysis (mypy), not enforcement.

---

## 57. Reflection / RTTI / Introspection

### Java — Reflection

```java
Class<?> cls = Class.forName("com.example.User");
Object obj = cls.getDeclaredConstructor().newInstance();

for (Method m : cls.getDeclaredMethods()) {
    System.out.println(m.getName());
}

Field nameField = cls.getDeclaredField("name");
nameField.setAccessible(true);                  // bypass private
nameField.set(obj, "Alice");
```

### C++ — RTTI (limited)

```cpp
#include <typeinfo>
Shape* s = new Circle();
cout << typeid(*s).name();                      // implementation-defined
```

C++ doesn't have full reflection (until C++26 maybe). Libraries simulate it.

### Python — built-in introspection

```python
obj = User()
type(obj)                                        # User
dir(obj)                                         # all attributes
vars(obj)                                        # instance __dict__
hasattr(obj, 'name')
getattr(obj, 'name', 'default')
setattr(obj, 'name', 'Alice')
callable(obj.method)

import inspect
inspect.getmembers(obj)
inspect.signature(obj.method)
```

---

## 58. Object Cloning (Deep vs Shallow)

**Shallow copy** — copies object, but nested refs still point to same nested objects.
**Deep copy** — recursively copies everything.

### Java

```java
public class Person implements Cloneable {
    private String name;
    private List<String> hobbies;

    @Override
    public Person clone() throws CloneNotSupportedException {
        Person p = (Person) super.clone();      // shallow!
        // Deep copy:
        p.hobbies = new ArrayList<>(this.hobbies);
        return p;
    }
}
```

### C++ — copy ctor

```cpp
class Person {
    string name;
    vector<string> hobbies;
public:
    Person(const Person& o) : name(o.name), hobbies(o.hobbies) {}
    // vector copy ctor is deep by default — strings copied!
};
```

### Python — `copy` module

```python
import copy

a = {"name": "Alice", "hobbies": ["coding", "music"]}
b = copy.copy(a)                                # shallow
c = copy.deepcopy(a)                            # deep

b["hobbies"].append("X")
print(a)                                         # also has "X" — shallow!
```

---

## 59. `equals` / `hashCode` / `==` / `is`

### Java

```java
public class User {
    private final long id;
    private final String email;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof User u)) return false;
        return id == u.id && Objects.equals(email, u.email);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, email);
    }
}
```

> **Critical contract:** if `a.equals(b)` then `a.hashCode() == b.hashCode()`. Violating this breaks HashMap/HashSet!

### Python

```python
class User:
    def __init__(self, id_, email):
        self.id = id_
        self.email = email

    def __eq__(self, other):
        if not isinstance(other, User): return NotImplemented
        return self.id == other.id and self.email == other.email

    def __hash__(self):
        return hash((self.id, self.email))      # must use immutable parts
```

`a is b` — identity (same object in memory).
`a == b` — equality (calls `__eq__`).

### C++

```cpp
class User {
    long id;
    string email;
public:
    bool operator==(const User& o) const {
        return id == o.id && email == o.email;
    }
};

// For unordered_map keys, need std::hash specialization
namespace std {
    template<> struct hash<User> {
        size_t operator()(const User& u) const {
            return hash<long>()(u.id) ^ hash<string>()(u.email);
        }
    };
}
```

---

## 60. `toString` / `__str__` / `operator<<`

### Java

```java
@Override
public String toString() {
    return String.format("User{id=%d, email='%s'}", id, email);
}
```

### Python

```python
def __repr__(self):                              # developer-facing
    return f"User(id={self.id!r}, email={self.email!r})"

def __str__(self):                                # user-facing
    return f"{self.email}"

# __repr__ is fallback for __str__
```

### C++

```cpp
friend ostream& operator<<(ostream& os, const User& u) {
    return os << "User{id=" << u.id << ", email='" << u.email << "'}";
}

cout << user;                                    // calls operator<<
```

---

## 61. Iterators & Iterable Protocol

### Java

```java
public class Range implements Iterable<Integer> {
    private final int start, end;
    public Range(int s, int e) { start = s; end = e; }

    @Override
    public Iterator<Integer> iterator() {
        return new Iterator<>() {
            int cur = start;
            public boolean hasNext() { return cur < end; }
            public Integer next() { return cur++; }
        };
    }
}

for (int i : new Range(1, 5)) System.out.println(i);
```

### Python

```python
class Range:
    def __init__(self, start, end):
        self.start, self.end = start, end

    def __iter__(self):
        return RangeIter(self.start, self.end)

class RangeIter:
    def __init__(self, cur, end):
        self.cur, self.end = cur, end

    def __next__(self):
        if self.cur >= self.end:
            raise StopIteration
        v = self.cur
        self.cur += 1
        return v

for i in Range(1, 5): print(i)

# Or more idiomatic — generator:
def range_(start, end):
    while start < end:
        yield start
        start += 1
```

### C++ — STL-style iterators

```cpp
class Range {
    int start_, end_;
public:
    Range(int s, int e) : start_(s), end_(e) {}

    class iterator {
        int cur;
    public:
        iterator(int c) : cur(c) {}
        int operator*() const { return cur; }
        iterator& operator++() { ++cur; return *this; }
        bool operator!=(const iterator& o) const { return cur != o.cur; }
    };

    iterator begin() const { return iterator(start_); }
    iterator end() const { return iterator(end_); }
};

for (int i : Range(1, 5)) cout << i << ' ';
```

---

## 62. Comparable / Comparator / `__lt__`

### Java

```java
public class Person implements Comparable<Person> {
    private final int age;

    @Override
    public int compareTo(Person o) {
        return Integer.compare(this.age, o.age);     // < 0, 0, > 0
    }
}

// External comparator
Comparator<Person> byName = (a, b) -> a.name.compareTo(b.name);
Comparator<Person> byAgeDesc = Comparator.comparingInt(Person::getAge).reversed();
```

### Python

```python
from functools import total_ordering

@total_ordering
class Person:
    def __init__(self, name, age):
        self.name, self.age = name, age

    def __eq__(self, other): return self.age == other.age
    def __lt__(self, other): return self.age < other.age
    # @total_ordering fills in the rest

sorted(people)                                   # uses __lt__
sorted(people, key=lambda p: p.name)             # external key
sorted(people, key=lambda p: p.age, reverse=True)
```

### C++

```cpp
class Person {
    int age;
public:
    auto operator<=>(const Person&) const = default;   // C++20 spaceship
    // OR define operator<, ==, etc. manually
};

sort(people.begin(), people.end());                       // uses <
sort(people.begin(), people.end(),
     [](auto& a, auto& b) { return a.name < b.name; });   // custom
```

---

# 7️⃣ SOLID PRINCIPLES

**Five principles for good OO design**, coined by Robert C. Martin (Uncle Bob).

---

## 63. S — Single Responsibility Principle

**A class should have ONE reason to change.**

### ❌ Bad

```python
class User:
    def __init__(self, name, email):
        self.name = name; self.email = email

    def save_to_db(self): ...                    # persistence
    def send_email(self, msg): ...               # email
    def render_html(self): ...                   # presentation
    # 3 reasons to change!
```

### ✅ Good

```python
class User:
    def __init__(self, name, email):
        self.name, self.email = name, email

class UserRepository:
    def save(self, user): ...                    # persistence

class EmailService:
    def send(self, to, msg): ...                 # email

class UserRenderer:
    def to_html(self, user): ...                 # presentation
```

**Benefits:** smaller classes, easier testing, swap implementations.

---

## 64. O — Open/Closed Principle

**Open for extension, closed for modification.** Add new behavior without changing existing code.

### ❌ Bad

```python
class AreaCalculator:
    def area(self, shape):
        if isinstance(shape, Circle):
            return 3.14 * shape.r ** 2
        elif isinstance(shape, Square):
            return shape.s ** 2
        # Adding Triangle requires modifying this method!
```

### ✅ Good

```python
class Shape(ABC):
    @abstractmethod
    def area(self): pass

class Circle(Shape):
    def __init__(self, r): self.r = r
    def area(self): return 3.14 * self.r ** 2

class Square(Shape):
    def __init__(self, s): self.s = s
    def area(self): return self.s ** 2

# Add Triangle without changing existing code:
class Triangle(Shape):
    def __init__(self, b, h): self.b, self.h = b, h
    def area(self): return 0.5 * self.b * self.h

def total_area(shapes):
    return sum(s.area() for s in shapes)
```

---

## 65. L — Liskov Substitution Principle

**Subtypes must be substitutable for their base types.**

### ❌ Bad — classic Rectangle/Square trap

```python
class Rectangle:
    def __init__(self, w, h): self.w, self.h = w, h
    def set_width(self, w): self.w = w
    def set_height(self, h): self.h = h
    def area(self): return self.w * self.h

class Square(Rectangle):                          # Square IS-A Rectangle?
    def set_width(self, w):
        self.w = self.h = w                       # SURPRISE!
    def set_height(self, h):
        self.w = self.h = h

def test(rect: Rectangle):
    rect.set_width(5)
    rect.set_height(4)
    assert rect.area() == 20                      # Fails for Square (= 16)!
```

### ✅ Fix: don't model Square as Rectangle if behavior differs.

```python
class Shape(ABC):
    @abstractmethod
    def area(self): pass

class Rectangle(Shape):
    def __init__(self, w, h): self.w, self.h = w, h
    def area(self): return self.w * self.h

class Square(Shape):
    def __init__(self, s): self.s = s
    def area(self): return self.s ** 2
```

---

## 66. I — Interface Segregation Principle

**Clients shouldn't depend on methods they don't use.** Many small, focused interfaces > one fat one.

### ❌ Bad

```python
class Worker(ABC):
    @abstractmethod
    def work(self): pass
    @abstractmethod
    def eat(self): pass
    @abstractmethod
    def sleep(self): pass

class Robot(Worker):
    def work(self): ...
    def eat(self): raise NotImplementedError       # Robots don't eat
    def sleep(self): raise NotImplementedError
```

### ✅ Good — segregate interfaces

```python
class Workable(ABC):
    @abstractmethod
    def work(self): pass

class Eatable(ABC):
    @abstractmethod
    def eat(self): pass

class Sleepable(ABC):
    @abstractmethod
    def sleep(self): pass

class Human(Workable, Eatable, Sleepable): ...
class Robot(Workable): ...
```

---

## 67. D — Dependency Inversion Principle

**Depend on abstractions, not concretions.** High-level modules shouldn't import low-level ones directly.

### ❌ Bad

```python
class MySQLDatabase:
    def save(self, data): ...

class UserService:
    def __init__(self):
        self.db = MySQLDatabase()                 # tight coupling!
    def create_user(self, u):
        self.db.save(u)
```

Switching to Postgres = changing `UserService`. Hard to test.

### ✅ Good

```python
class Database(ABC):
    @abstractmethod
    def save(self, data): pass

class MySQLDatabase(Database):
    def save(self, data): ...

class PostgresDatabase(Database):
    def save(self, data): ...

class UserService:
    def __init__(self, db: Database):              # depend on abstraction
        self.db = db
    def create_user(self, u):
        self.db.save(u)

# Choose impl at startup:
service = UserService(MySQLDatabase())
service = UserService(PostgresDatabase())          # easy swap!
service = UserService(MockDatabase())              # easy test!
```

**This pattern is called Dependency Injection.** Used by Spring, ASP.NET Core, etc.

---

## 68. SOLID Together — Practical Example

```python
from abc import ABC, abstractmethod

# I: small interfaces
class Logger(ABC):
    @abstractmethod
    def log(self, msg): pass

class NotificationSender(ABC):
    @abstractmethod
    def send(self, to, msg): pass

# Concrete implementations
class FileLogger(Logger):
    def log(self, msg): open("log.txt", "a").write(msg + "\n")

class EmailSender(NotificationSender):
    def send(self, to, msg): print(f"Email to {to}: {msg}")

class SmsSender(NotificationSender):
    def send(self, to, msg): print(f"SMS to {to}: {msg}")

# S: one responsibility — order processing
class OrderService:
    def __init__(self, logger: Logger, notifier: NotificationSender):
        self.logger = logger
        self.notifier = notifier

    def place_order(self, customer, items):
        # process the order
        self.logger.log(f"Order placed for {customer}")
        self.notifier.send(customer, f"Order confirmation for {items}")

# D: depend on abstractions; can swap freely
svc = OrderService(FileLogger(), EmailSender())
# or:
svc = OrderService(FileLogger(), SmsSender())

# O: add CloudLogger later without changing OrderService
class CloudLogger(Logger):
    def log(self, msg): print(f"Cloud: {msg}")

# L: any Logger/NotificationSender works
```

---

# 8️⃣ DESIGN PATTERNS

---

## 69. What Are Design Patterns?

**Reusable solutions to common design problems.** Cataloged by the **Gang of Four** (GoF) in 1994.

**Three categories:**
- **Creational** (5) — object creation
- **Structural** (7) — class composition
- **Behavioral** (11) — object interaction

> **Don't shoehorn patterns.** Use them when the problem fits — not for style.

---

## 70. Creational — Singleton

**Ensure a class has only ONE instance, with global access.**

### Java

```java
public class Database {
    private static Database instance;
    private Database() {}                          // private ctor

    public static Database getInstance() {
        if (instance == null) {
            instance = new Database();
        }
        return instance;
    }
}

// Thread-safe version
public class Database {
    private static volatile Database instance;
    private Database() {}

    public static Database getInstance() {
        if (instance == null) {
            synchronized (Database.class) {
                if (instance == null) {
                    instance = new Database();
                }
            }
        }
        return instance;
    }
}

// Best: enum singleton (thread-safe, serialization-safe)
public enum Database {
    INSTANCE;
    public void query() { /* ... */ }
}
Database.INSTANCE.query();
```

### Python

```python
class Database:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

a = Database()
b = Database()
print(a is b)                                    # True

# Alternative: module-level "singleton"
# my_singleton.py
class _Database: ...
db = _Database()    # imported as `from my_singleton import db`
```

### C++

```cpp
class Database {
public:
    static Database& getInstance() {
        static Database instance;                 // C++11 thread-safe!
        return instance;
    }
    Database(const Database&) = delete;
    Database& operator=(const Database&) = delete;
private:
    Database() {}
};

Database& db = Database::getInstance();
```

> **Singleton is often called an anti-pattern** — global state, hard to test. Use DI instead when possible.

---

## 71. Creational — Factory Method

**Define an interface for creating objects, but let subclasses decide which class to instantiate.**

```python
from abc import ABC, abstractmethod

class Animal(ABC):
    @abstractmethod
    def speak(self): pass

class Dog(Animal):
    def speak(self): print("Woof!")

class Cat(Animal):
    def speak(self): print("Meow!")

# Factory method
class AnimalFactory:
    @staticmethod
    def create(kind: str) -> Animal:
        if kind == "dog": return Dog()
        if kind == "cat": return Cat()
        raise ValueError(f"Unknown: {kind}")

a = AnimalFactory.create("dog")
a.speak()
```

---

## 72. Creational — Abstract Factory

**Family of related factories.** "Factory of factories."

```python
class Button(ABC):
    @abstractmethod
    def render(self): pass

class WinButton(Button):
    def render(self): print("Windows button")

class MacButton(Button):
    def render(self): print("Mac button")

class Checkbox(ABC):
    @abstractmethod
    def render(self): pass

class WinCheckbox(Checkbox):
    def render(self): print("Windows checkbox")

class MacCheckbox(Checkbox):
    def render(self): print("Mac checkbox")

class GUIFactory(ABC):
    @abstractmethod
    def create_button(self) -> Button: pass
    @abstractmethod
    def create_checkbox(self) -> Checkbox: pass

class WinFactory(GUIFactory):
    def create_button(self): return WinButton()
    def create_checkbox(self): return WinCheckbox()

class MacFactory(GUIFactory):
    def create_button(self): return MacButton()
    def create_checkbox(self): return MacCheckbox()

# Client code uses abstract factory:
def build_ui(factory: GUIFactory):
    b = factory.create_button(); b.render()
    c = factory.create_checkbox(); c.render()

build_ui(WinFactory())
build_ui(MacFactory())
```

---

## 73. Creational — Builder

**Construct complex objects step-by-step.** Useful for objects with many optional params.

### Java

```java
public class Pizza {
    private final String size;
    private final List<String> toppings;
    private final boolean extraCheese;

    private Pizza(Builder b) {
        size = b.size;
        toppings = b.toppings;
        extraCheese = b.extraCheese;
    }

    public static class Builder {
        private String size = "medium";
        private List<String> toppings = new ArrayList<>();
        private boolean extraCheese = false;

        public Builder size(String s) { this.size = s; return this; }
        public Builder addTopping(String t) { toppings.add(t); return this; }
        public Builder extraCheese() { this.extraCheese = true; return this; }
        public Pizza build() { return new Pizza(this); }
    }
}

Pizza p = new Pizza.Builder()
    .size("large")
    .addTopping("mushroom")
    .addTopping("pepperoni")
    .extraCheese()
    .build();
```

### Python — much cleaner with kwargs / dataclasses

```python
@dataclass
class Pizza:
    size: str = "medium"
    toppings: list = field(default_factory=list)
    extra_cheese: bool = False

p = Pizza(size="large", toppings=["mushroom", "pepperoni"], extra_cheese=True)
```

---

## 74. Creational — Prototype

**Clone existing objects rather than building from scratch.** Useful when construction is expensive.

```python
import copy

class Shape:
    def __init__(self, color="red"):
        self.color = color

    def clone(self):
        return copy.deepcopy(self)

original = Shape("blue")
copy_ = original.clone()
```

---

## 75. Structural — Adapter

**Adapt the interface of one class to another.** "Wrap an incompatible API."

```python
# Existing legacy class
class OldPrinter:
    def print_text(self, text):
        print(f"OLD: {text}")

# Modern interface we want to use
class Printer(ABC):
    @abstractmethod
    def print(self, msg): pass

# Adapter
class OldPrinterAdapter(Printer):
    def __init__(self, old):
        self.old = old

    def print(self, msg):
        self.old.print_text(msg)                  # delegate

p: Printer = OldPrinterAdapter(OldPrinter())
p.print("hello")
```

---

## 76. Structural — Decorator

**Add behavior to objects dynamically without modifying their class.**

### Python

```python
class Coffee:
    def cost(self): return 5
    def description(self): return "Coffee"

class CoffeeDecorator(Coffee):
    def __init__(self, coffee): self._coffee = coffee

class Milk(CoffeeDecorator):
    def cost(self): return self._coffee.cost() + 1
    def description(self): return self._coffee.description() + " + Milk"

class Sugar(CoffeeDecorator):
    def cost(self): return self._coffee.cost() + 0.5
    def description(self): return self._coffee.description() + " + Sugar"

c = Sugar(Milk(Coffee()))
print(c.description(), c.cost())                  # Coffee + Milk + Sugar 6.5
```

### Python — function decorators

```python
def timing(func):
    def wrapper(*args, **kwargs):
        import time
        start = time.time()
        result = func(*args, **kwargs)
        print(f"{func.__name__} took {time.time()-start}s")
        return result
    return wrapper

@timing
def slow():
    import time; time.sleep(1)
```

---

## 77. Structural — Facade

**Provide a simple interface to a complex subsystem.**

```python
# Complex subsystems
class CPU:
    def freeze(self): pass
    def jump(self, addr): pass
    def execute(self): pass

class Memory:
    def load(self, addr, data): pass

class HardDrive:
    def read(self, sector, size): return b"..."

# Facade — simplifies usage
class ComputerFacade:
    def __init__(self):
        self.cpu = CPU()
        self.memory = Memory()
        self.hd = HardDrive()

    def start(self):
        self.cpu.freeze()
        boot_data = self.hd.read(0, 1024)
        self.memory.load(0x0, boot_data)
        self.cpu.jump(0x0)
        self.cpu.execute()

ComputerFacade().start()                          # one call, hides complexity
```

---

## 78. Structural — Proxy

**A placeholder that controls access to another object.** Used for lazy loading, access control, caching.

```python
class Image:
    def __init__(self, path):
        self.path = path
        self._load()
    def _load(self):
        print(f"Loading {self.path}")             # expensive
    def display(self):
        print(f"Showing {self.path}")

class ImageProxy:
    def __init__(self, path):
        self.path = path
        self._real = None                          # lazy

    def display(self):
        if self._real is None:
            self._real = Image(self.path)         # load on first use
        self._real.display()

p = ImageProxy("big.jpg")
# image not loaded yet
p.display()                                       # now it loads
p.display()                                       # cached
```

---

## 79. Structural — Composite

**Treat individual objects and compositions uniformly.** "A tree of objects."

```python
class Component(ABC):
    @abstractmethod
    def render(self, indent=0): pass

class Leaf(Component):
    def __init__(self, name): self.name = name
    def render(self, indent=0): print("  " * indent + self.name)

class Composite(Component):
    def __init__(self, name):
        self.name = name
        self.children = []

    def add(self, c): self.children.append(c)

    def render(self, indent=0):
        print("  " * indent + self.name)
        for c in self.children:
            c.render(indent + 1)

root = Composite("root")
root.add(Leaf("a"))
sub = Composite("sub")
sub.add(Leaf("b"))
sub.add(Leaf("c"))
root.add(sub)
root.render()
# root
#   a
#   sub
#     b
#     c
```

---

## 80. Structural — Bridge

**Decouple abstraction from implementation.** Avoid Cartesian product of classes.

```python
# Implementation hierarchy
class Renderer(ABC):
    @abstractmethod
    def render(self, shape): pass

class SVGRenderer(Renderer):
    def render(self, shape): print(f"SVG: {shape}")

class CanvasRenderer(Renderer):
    def render(self, shape): print(f"Canvas: {shape}")

# Abstraction hierarchy
class Shape(ABC):
    def __init__(self, renderer): self.renderer = renderer
    @abstractmethod
    def draw(self): pass

class Circle(Shape):
    def draw(self): self.renderer.render("circle")

class Square(Shape):
    def draw(self): self.renderer.render("square")

Circle(SVGRenderer()).draw()
Square(CanvasRenderer()).draw()
# Without Bridge: SvgCircle, SvgSquare, CanvasCircle, CanvasSquare (M×N classes)
# With Bridge: M shapes + N renderers (M+N classes)
```

---

## 81. Structural — Flyweight

**Share many fine-grained objects to save memory.** "Intrinsic" state shared; "extrinsic" passed per use.

```python
class CharacterStyle:                             # flyweight — shared
    def __init__(self, font, size):
        self.font, self.size = font, size

class CharStyleFactory:
    _styles = {}
    @classmethod
    def get(cls, font, size):
        key = (font, size)
        if key not in cls._styles:
            cls._styles[key] = CharacterStyle(font, size)
        return cls._styles[key]

# 1 million chars but only 5 distinct styles → 5 objects, not 1M.
```

---

## 82. Behavioral — Strategy

**Encapsulate algorithms; make them interchangeable.**

```python
class SortStrategy(ABC):
    @abstractmethod
    def sort(self, data): pass

class BubbleSort(SortStrategy):
    def sort(self, data): print("bubble"); return sorted(data)

class QuickSort(SortStrategy):
    def sort(self, data): print("quick"); return sorted(data)

class Sorter:
    def __init__(self, strategy: SortStrategy):
        self.strategy = strategy
    def sort(self, data):
        return self.strategy.sort(data)

Sorter(BubbleSort()).sort([3,1,2])
Sorter(QuickSort()).sort([3,1,2])
```

Strategies are commonly **just functions** in Python:

```python
def bubble(data): return sorted(data)
def quick(data): return sorted(data)

class Sorter:
    def __init__(self, sort_fn):
        self.sort_fn = sort_fn
    def sort(self, data):
        return self.sort_fn(data)

Sorter(bubble).sort([3,1,2])
```

---

## 83. Behavioral — Observer

**One-to-many notification.** Subject notifies observers when state changes.

```python
class Subject:
    def __init__(self):
        self._observers = []
    def attach(self, obs): self._observers.append(obs)
    def detach(self, obs): self._observers.remove(obs)
    def notify(self, event):
        for o in self._observers: o.update(event)

class Observer(ABC):
    @abstractmethod
    def update(self, event): pass

class EmailNotifier(Observer):
    def update(self, event): print(f"Email: {event}")

class LogObserver(Observer):
    def update(self, event): print(f"Log: {event}")

class NewsAgency(Subject):
    def publish(self, headline):
        self.notify(headline)

agency = NewsAgency()
agency.attach(EmailNotifier())
agency.attach(LogObserver())
agency.publish("Breaking news!")
# Email: Breaking news!
# Log: Breaking news!
```

---

## 84. Behavioral — Command

**Encapsulate a request as an object.** Useful for undo, queueing, logging.

```python
class Command(ABC):
    @abstractmethod
    def execute(self): pass
    @abstractmethod
    def undo(self): pass

class Light:
    def on(self): print("on")
    def off(self): print("off")

class TurnOn(Command):
    def __init__(self, light): self.light = light
    def execute(self): self.light.on()
    def undo(self): self.light.off()

class TurnOff(Command):
    def __init__(self, light): self.light = light
    def execute(self): self.light.off()
    def undo(self): self.light.on()

class RemoteControl:
    def __init__(self):
        self.history = []
    def submit(self, cmd):
        cmd.execute()
        self.history.append(cmd)
    def undo_last(self):
        if self.history:
            self.history.pop().undo()

light = Light()
remote = RemoteControl()
remote.submit(TurnOn(light))                      # on
remote.submit(TurnOff(light))                     # off
remote.undo_last()                                # on
```

---

## 85. Behavioral — Iterator

**Already covered in #61.** Provide sequential access without exposing internals.

---

## 86. Behavioral — Template Method

**Define algorithm skeleton in base class; subclasses fill in steps.**

```python
class DataProcessor(ABC):
    def process(self):                            # template method
        self.read()
        data = self.transform()
        self.write(data)

    @abstractmethod
    def read(self): pass

    @abstractmethod
    def transform(self): pass

    @abstractmethod
    def write(self, data): pass

class CSVProcessor(DataProcessor):
    def read(self): print("Reading CSV")
    def transform(self): print("Transforming"); return "data"
    def write(self, data): print(f"Writing {data}")

CSVProcessor().process()
```

---

## 87. Behavioral — State

**Object's behavior changes when its state changes.**

```python
class State(ABC):
    @abstractmethod
    def handle(self, ctx): pass

class StartState(State):
    def handle(self, ctx):
        print("starting...")
        ctx.set_state(RunningState())

class RunningState(State):
    def handle(self, ctx):
        print("running...")
        ctx.set_state(StoppedState())

class StoppedState(State):
    def handle(self, ctx):
        print("stopped")

class Context:
    def __init__(self):
        self._state = StartState()
    def set_state(self, s): self._state = s
    def request(self): self._state.handle(self)

ctx = Context()
ctx.request()                                    # starting
ctx.request()                                    # running
ctx.request()                                    # stopped
```

---

## 88. Other Behavioral Patterns

### Chain of Responsibility

```python
class Handler(ABC):
    def __init__(self, next_=None):
        self.next = next_
    @abstractmethod
    def handle(self, request): pass

class AuthHandler(Handler):
    def handle(self, r):
        if not r.get("user"): return "no user"
        return self.next.handle(r) if self.next else "ok"

class ValidationHandler(Handler):
    def handle(self, r):
        if not r.get("data"): return "no data"
        return self.next.handle(r) if self.next else "ok"

chain = AuthHandler(ValidationHandler())
chain.handle({"user": "Alice", "data": "x"})     # "ok"
```

### Visitor

```python
class Visitor(ABC):
    @abstractmethod
    def visit_circle(self, c): pass
    @abstractmethod
    def visit_square(self, s): pass

class AreaVisitor(Visitor):
    def visit_circle(self, c): return 3.14 * c.r ** 2
    def visit_square(self, s): return s.side ** 2

class Shape(ABC):
    @abstractmethod
    def accept(self, v): pass

class Circle(Shape):
    def __init__(self, r): self.r = r
    def accept(self, v): return v.visit_circle(self)

class Square(Shape):
    def __init__(self, side): self.side = side
    def accept(self, v): return v.visit_square(self)

AreaVisitor().visit_circle(Circle(5))
```

### Mediator
Centralizes communication between components (e.g., GUI dialog mediating button + textbox interactions).

### Memento
Captures and restores object state ("save game").

---

# 9️⃣ UML & DESIGN

---

## 89. UML Class Diagrams

```
   ┌─────────────────────┐
   │      Animal         │       ← class name
   ├─────────────────────┤
   │ - name: String      │       ← attributes (- private, + public, # protected)
   │ - age: int          │
   ├─────────────────────┤
   │ + eat(): void       │       ← methods
   │ + speak(): String   │       (italics = abstract)
   └──────────▲──────────┘
              │ (inheritance)
   ┌──────────┴──────────┐
   │       Dog           │
   ├─────────────────────┤
   │ - breed: String     │
   ├─────────────────────┤
   │ + bark(): void      │
   │ + speak(): String   │       (override)
   └─────────────────────┘
```

**Relationships:**

| Symbol | Meaning |
|--------|---------|
| ───────► | dependency (uses) |
| ─────▷ | inheritance (extends/implements) |
| ◇────── | aggregation (has-a, weak; owner can outlive) |
| ◆────── | composition (has-a, strong; part dies with whole) |
| ─────── | association (knows about) |

**Multiplicities:**
- `1` — exactly one
- `0..1` — zero or one
- `1..*` — one or more
- `*` — many

---

## 90. Association, Aggregation, Composition

### Association

```python
class Teacher:
    def __init__(self, name): self.name = name

class Student:
    def __init__(self, name): self.name = name

# Just references each other — independent lifetimes
t = Teacher("A"); s = Student("B")
```

### Aggregation (HAS-A, weak)

```
Department  ◇───── Employee
```

Department has Employees, but Employees can exist without the Department.

```python
class Department:
    def __init__(self, employees):
        self.employees = employees                # external list passed in
```

### Composition (HAS-A, strong)

```
House  ◆───── Room
```

House contains Rooms; rooms can't exist without the house.

```python
class House:
    def __init__(self):
        self.rooms = [Room("kitchen"), Room("bedroom")]   # created internally
```

Difference is **lifetime ownership** — composition implies "part dies with whole."

---

## 91. Sequence Diagrams

Show interactions over time.

```
User       Browser    Server     Database
 │            │          │           │
 │── click ──►│          │           │
 │            │── GET ───►│           │
 │            │          │── query ──►│
 │            │          │◄── data ───│
 │            │◄── HTML ──│           │
 │◄── render ─│          │           │
```

Useful for designing API flows, debugging.

---

## 92. Use Case & State Diagrams

**Use case:** what users can do (actors + use cases).

**State diagram:** finite states + transitions.

```
       login
new ─────────► active
                │
                │ logout
                ▼
            inactive
                │ delete
                ▼
            terminated
```

---

## 93. Object-Oriented Design Steps

1. **Identify nouns** in requirements → candidate classes
2. **Identify verbs** → methods
3. **Identify adjectives** → attributes
4. **Identify relationships** — inheritance? composition? association?
5. **Apply SOLID** principles
6. **Apply design patterns** where they fit
7. **Iterate** — refactor as you learn more

---

## 94. Common Anti-Patterns

| Anti-pattern | Description | Better |
|--------------|-------------|--------|
| **God Object** | One class doing everything | Split by SRP |
| **Spaghetti** | Tangled control flow | Refactor; design before code |
| **Lava Flow** | Code no one understands but kept "just in case" | Delete with tests |
| **Premature Optimization** | Optimize before measuring | Profile first |
| **Magic Numbers** | Hardcoded constants | Named constants/enums |
| **Anemic Domain Model** | Classes are just data, all logic elsewhere | Put behavior with data |
| **Stringly Typed** | Using strings instead of types | Enums, classes |
| **Singleton everywhere** | Global state | DI |
| **Inheritance for code reuse** | Used IS-A when isn't | Composition |
| **Yo-yo Problem** | Hierarchy so deep you bounce up/down | Flatten; prefer composition |

---

# 🔟 INTERVIEW PREP & PRACTICAL

---

## 95. Common Interview Questions

> **Q: Explain OOP's four pillars.**
> A: **Encapsulation** (bundle data + methods, hide internals). **Inheritance** (derive class from another). **Polymorphism** (same interface, different impls). **Abstraction** (hide complexity, expose essentials).

> **Q: Class vs Object?**
> A: Class is a blueprint/template. Object is an instance created from a class with actual values.

> **Q: Method overloading vs overriding?**
> A: Overloading = same name, different parameters (compile-time, in same class). Overriding = subclass redefines parent's method (runtime, between parent and child).

> **Q: Abstract class vs Interface?**
> A: Abstract class can have state + partial impl; one parent only; "IS-A" relationship. Interface = pure contract; multiple implementations; "CAN-DO" capability. Use abstract when sharing code, interface for capability.

> **Q: What's the diamond problem?**
> A: When class D inherits from B and C, both inheriting from A — ambiguity about which A's method/field D inherits. C++ solves with virtual inheritance; Java avoids by forbidding multiple class inheritance (interfaces only); Python uses MRO (C3 linearization).

> **Q: Inheritance vs composition?**
> A: Inheritance = IS-A (tight coupling, harder to change). Composition = HAS-A (loose coupling, more flexible). Favor composition over inheritance.

> **Q: What is polymorphism's benefit?**
> A: Write code against abstractions; swap implementations without changes. Enables Open/Closed Principle.

> **Q: Encapsulation — why?**
> A: Hide internal state, enforce invariants, allow changing implementation without breaking clients.

> **Q: What is the SOLID acronym?**
> A: **S**ingle Responsibility, **O**pen/Closed, **L**iskov Substitution, **I**nterface Segregation, **D**ependency Inversion. Guidelines for maintainable OO design.

> **Q: What's a virtual function in C++?**
> A: A function in a base class declared `virtual` that derived classes can override. At runtime, the correct override is selected via the vtable.

> **Q: Why is base class destructor virtual in C++?**
> A: If you delete a derived object via a base pointer and the destructor isn't virtual, only the base destructor runs → derived members leak.

> **Q: What is operator overloading?**
> A: Defining behavior of operators (+, -, ==, etc.) for user-defined types. C++ supports it broadly; Python via dunder methods (`__add__`, `__eq__`); Java doesn't.

> **Q: Composition vs Aggregation?**
> A: Both are HAS-A. Composition = strong ownership (part dies with whole). Aggregation = weak (part can outlive whole).

> **Q: How does Python implement private members?**
> A: Convention only. `_x` = "internal" by convention. `__x` = name-mangled to `_ClassName__x` (harder but not impossible to access). No true enforcement.

> **Q: What is the Liskov Substitution Principle?**
> A: Subtypes must be substitutable for their base types without altering correctness. Famous: Square is NOT-A Rectangle if Rectangle allows independent width/height setters.

> **Q: Static method vs Class method vs Instance method (Python)?**
> A: Instance method — `self`. Class method — `cls`, decorated `@classmethod`, often used for alt constructors. Static method — no auto-arg, decorated `@staticmethod`, just a function in class namespace.

> **Q: Why is Singleton often considered an anti-pattern?**
> A: Global state, hard to test (can't replace easily), hidden dependencies, threading issues. Prefer dependency injection.

> **Q: Tell me a design pattern you've used.**
> A: Pick ONE you actually understand. Common picks: Factory (creating different DB clients), Observer (event system), Strategy (different sorting algorithms), Decorator (Python `@` decorators).

> **Q: What's duck typing?**
> A: "If it walks like a duck and quacks like a duck, it's a duck." Python doesn't check types; cares whether the object supports the operations used. Enables flexible polymorphism without inheritance.

> **Q: What's the difference between `==` and `equals()` in Java?**
> A: `==` checks reference equality (same object). `equals()` checks logical equality (defined by class).

> **Q: How does Python differ from Java in OOP?**
> A: Python: dynamic typing, duck typing, no real access control, multiple inheritance with MRO, properties via decorators, less ceremony. Java: static typing, strict access control, single inheritance + interfaces, more verbose, faster runtime.

---

## 96. Design Real-World Systems

### Parking Lot

```python
from enum import Enum
from abc import ABC, abstractmethod
from datetime import datetime

class VehicleType(Enum):
    CAR = "car"
    BIKE = "bike"
    TRUCK = "truck"

class Vehicle:
    def __init__(self, plate: str, vtype: VehicleType):
        self.plate = plate
        self.type = vtype

class ParkingSpot:
    def __init__(self, id_, spot_type: VehicleType):
        self.id = id_
        self.type = spot_type
        self.vehicle = None

    def is_free(self): return self.vehicle is None
    def park(self, v: Vehicle): self.vehicle = v
    def leave(self): v = self.vehicle; self.vehicle = None; return v

class ParkingLot:
    def __init__(self, spots: list[ParkingSpot]):
        self.spots = spots
        self.tickets = {}                         # plate → (spot, time)

    def park(self, v: Vehicle):
        for s in self.spots:
            if s.type == v.type and s.is_free():
                s.park(v)
                self.tickets[v.plate] = (s, datetime.now())
                return s
        raise Exception("No spots")

    def leave(self, plate: str) -> float:
        spot, time_in = self.tickets.pop(plate)
        spot.leave()
        duration = (datetime.now() - time_in).total_seconds() / 3600
        return duration * 10                       # $10/hour
```

### Other classic exercises (sketches)
- **Library system**: `Book`, `Member`, `Loan`, `Library` (manages issuing/returning)
- **ATM**: `Account`, `Card`, `ATM` (auth, balance check, withdraw, deposit)
- **Chess**: `Piece` (abstract), `King`/`Queen`/etc. (with `move()`), `Board`, `Game`
- **Snake & Ladder**: `Player`, `Board`, `Dice`, `Snake`, `Ladder`, `Game`
- **Tic-Tac-Toe**: `Board`, `Player`, `Game`, `Position`
- **Elevator**: `Elevator`, `Request`, `ElevatorSystem` (scheduling algorithm)
- **Vending machine**: state pattern! `Idle`, `HasMoney`, `Dispensing`, `Sold` states
- **Hotel booking**: `Room`, `Booking`, `Guest`, `Hotel`

---

## 97. Java-Specific OOP Features

- **Records** (Java 14+) — immutable data classes
- **Sealed classes** (Java 17+) — bounded hierarchies
- **Pattern matching** in `switch` and `instanceof`
- **Default methods** in interfaces (Java 8+)
- **`@Override`, `@Deprecated`, `@FunctionalInterface`** annotations
- **Inner classes** — non-static (has reference to outer) vs nested static
- **Anonymous classes** — for SAM interfaces (mostly replaced by lambdas)
- **`final`** keyword — final class (no subclass), final method (no override), final variable (set once)
- **Strong reflection** — `Class<?>`, `Method`, `Field`
- **Generics with bounds** — `<T extends Comparable<T>>`, `? super`, `? extends`
- **Enums with methods** — full-blown classes
- **JavaBeans convention** — `getX()`, `setX()`, no-arg constructor

---

## 98. C++-Specific OOP Features

- **Multiple inheritance** — direct, but watch the diamond
- **Virtual inheritance** — for shared base in MI
- **`virtual`/`override`/`final`** keywords
- **Pure virtual** (`= 0`) — defines an abstract method/class
- **Templates** — compile-time generics
- **`const` everywhere** — methods, params, return values
- **`mutable`** — bypass `const` for caching
- **`friend`** — give another class access to privates
- **Rule of Three/Five/Zero** for resource management
- **RAII** + smart pointers (`unique_ptr`, `shared_ptr`, `weak_ptr`)
- **Operator overloading** (very flexible)
- **`explicit`** constructors — prevent implicit conversions
- **Copy ctor, move ctor, copy assign, move assign**
- **Multiple dispatch** via templates + concepts (C++20)
- **`std::variant`** for tagged unions (sealed-class-like)

---

## 99. Python-Specific OOP Features

- **Duck typing** — only the operations matter, not the type
- **`@property`** for getters/setters
- **`@staticmethod`, `@classmethod`** decorators
- **Dunder methods** (`__init__`, `__str__`, `__eq__`, `__add__`, ...)
- **Multiple inheritance** with C3 linearization (`super()` works correctly)
- **`@dataclass`** for boilerplate-free data classes (Python 3.7+)
- **`@dataclass(frozen=True, slots=True)`** — immutable, memory-efficient
- **Metaclasses** (`type`) — advanced, classes that create classes
- **Protocols** (`typing.Protocol`) — structural typing without inheritance
- **`__slots__`** — restrict allowed attrs, save memory
- **Mixins** — small classes that add behavior via MI
- **Monkey patching** — replace methods at runtime (powerful, dangerous)
- **`functools.singledispatch`** — pseudo-method-overloading
- **No real encapsulation** — convention-based

---

## 100. Final Roadmap & Resources

### Roadmap

| Phase | Goal | Time |
|-------|------|------|
| 1 | Basics: class, object, constructor, this/self | 1 week |
| 2 | Encapsulation: access modifiers, getters/setters | 1 week |
| 3 | Inheritance: single, multiple, super, override | 1-2 weeks |
| 4 | Polymorphism: overloading, overriding, dynamic dispatch | 1 week |
| 5 | Abstraction: abstract class, interface | 1 week |
| 6 | Advanced: generics, lambdas, records, reflection | 1-2 weeks |
| 7 | SOLID principles — practice on real code | 1 week |
| 8 | Design patterns — implement 8-10 patterns | 2 weeks |
| 9 | UML — diagram a system you've worked on | 1 week |
| 10 | Design exercises — Parking Lot, ATM, Library | 1 week |
| 11 | Pick one language, master its advanced OOP | ongoing |
| 12 | Build something real — refactor with SOLID + patterns | ongoing |

### Books

- **Head First Design Patterns** — best intro to patterns
- **Design Patterns: Elements of Reusable OO Software** — Gang of Four (the classic)
- **Effective Java** — Joshua Bloch (Java idioms)
- **Effective C++ / Modern Effective C++** — Scott Meyers
- **Fluent Python** — Luciano Ramalho (Python deep dive)
- **Clean Code** — Robert Martin
- **Refactoring** — Martin Fowler

### Online

- **refactoring.guru** — best free patterns site
- **sourcemaking.com** — design patterns + anti-patterns
- **Real Python** — Python OOP articles
- **Java Tutorials (Oracle)** — official
- **cppreference.com** — C++ reference

### Practice

- Pick a domain (library, online store, social network) — design from scratch
- Refactor procedural code into OO — feel the difference
- Solve **LeetCode Design problems** (Design Twitter, LRU Cache, etc.)
- Read **open-source OO codebases** — Spring, Django, Boost
- **Build a small framework** — web router, state machine, etc.

---

# 💪 OOP MASTER MINDSET

> **Final advice for going from zero to mastery:**
>
> 1. **OOP is a tool, not a religion.** Sometimes functional or procedural fits better.
> 2. **Inheritance is overused.** Favor composition.
> 3. **Encapsulation matters most.** Hide what changes; expose only stable interfaces.
> 4. **SOLID is a compass, not a law.** Apply where it pays; don't over-engineer.
> 5. **Design patterns are vocabulary.** Knowing them helps communicate, not solve problems automatically.
> 6. **Polymorphism is the killer feature.** When you can `for x in items: x.do()` and each does the right thing — you're using OOP well.
> 7. **Learn one language deeply** — Java, C++, or Python. Differences inform you about what's essential.
> 8. **Read others' code.** Open source OO codebases teach more than books.
> 9. **Refactor mercilessly.** Initial design is rarely the final design.
> 10. **Diagrams before code.** Even rough UML on paper clarifies thinking.
> 11. **OOP shines in large codebases** with many developers over years.
> 12. **The hardest skill is knowing what NOT to abstract.** YAGNI — You Ain't Gonna Need It.
>
> **Master OOP and you can model anything — businesses, games, machines, the world.**
> **Now go design something.** 🎯🚀
