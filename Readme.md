# 🧠 JAVA OOP COMPLETE EXAM STUDY README

**By:** NGENZI Blaise\
**Focus:** From Object Creation → Constructors → Inheritance → Access
Modifiers

------------------------------------------------------------------------

## 1️⃣ OBJECT CREATION

Objects are **instances of a class** created using the `new` keyword.

``` java
Student s1 = new Student(); // Creates a Student object
```

------------------------------------------------------------------------

## 2️⃣ CONSTRUCTORS IN JAVA

Constructors are **special methods** used to **initialize objects** when
they are created.

### 🧩 Key Points:

-   Have the **same name** as the class.\
-   **No return type.**\
-   **Automatically called** when you create an object.\
-   Used to **set initial values** for object attributes.

------------------------------------------------------------------------

### ✅ Example 1: Default Constructor

``` java
class Student {
    String name;
    int age;

    Student() {
        name = "Unknown";
        age = 0;
    }

    void display() {
        System.out.println("Name: " + name + ", Age: " + age);
    }
}
```

------------------------------------------------------------------------

### ✅ Example 2: Parameterized Constructor

``` java
class Student {
    String name;
    int age;

    Student(String n, int a) {
        name = n;
        age = a;
    }
}
```

------------------------------------------------------------------------

### ✅ Example 3: Copy Constructor

``` java
class Student {
    String name;
    int age;

    Student(Student s) {
        name = s.name;
        age = s.age;
    }
}
```

------------------------------------------------------------------------

## 3️⃣ CONSTRUCTOR OVERLOADING

Having **multiple constructors** in one class with **different
parameters**.

``` java
class Student {
    String name;
    int age;

    Student() { name = "Unknown"; age = 0; }
    Student(String n) { name = n; age = 18; }
    Student(String n, int a) { name = n; age = a; }
}
```

📘 **Purpose:** Flexibility --- allows creating objects in different
ways.

------------------------------------------------------------------------

## 4️⃣ CONSTRUCTOR CHAINING

When one constructor calls another constructor --- either in the **same
class** using `this()` or **in the parent class** using `super()`.

### 🔹 Example 1: Same Class (`this()`)

``` java
class Student {
    String name; int age; String course;

    Student() { this("Unknown", 0, "Not Assigned"); }
    Student(String n, int a) { this(n, a, "Computer Science"); }
    Student(String n, int a, String c) {
        name = n; age = a; course = c;
    }
}
```

------------------------------------------------------------------------

### 🔹 Example 2: Parent--Child (`super()`)

``` java
class Person {
    Person() { System.out.println("Parent constructor"); }
}
class Student extends Person {
    Student() { super(); System.out.println("Child constructor"); }
}
```

📘 **Rule:**\
`super()` or `this()` must be the **first statement** in the
constructor.

------------------------------------------------------------------------

## 🧠 CONSTRUCTOR CALL RULES

  -----------------------------------------------------------------------
  **Situation**            **What Happens**            **Notes**
  ------------------------ --------------------------- ------------------
  Parent has **no-arg**,   Parent() called             Compiler adds
  Child has **no-arg**     automatically, then Child() `super()`
                                                       implicitly

  Parent has               If `super(...)` not written If `super(args)`
  **parameterized +        → no-arg parent constructor written → specific
  no-arg**                 runs                        parameterized
                                                       constructor runs

  Parent has **only        Compilation error if no     Must call parent
  parameterized            `super(...)` in child       constructor
  constructor**            constructor                 explicitly

  **Multiple               Which parent constructor    `super(...)` must
  constructors**           runs depends on             be the **first
  (overloaded)             `super(...)` usage          statement**

  **Order of execution**   Always **parent             Applies in any
                           constructor** executes      inheritance chain
                           before **child              
                           constructor**               
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 5️⃣ INHERITANCE

**Definition:**\
Inheritance allows one class (child) to **acquire properties and
methods** of another class (parent).

### 🔹 Syntax:

``` java
class Child extends Parent {
    // Child class body
}
```

### 🔹 Example:

``` java
class Person {
    String name;
    void show() { System.out.println("Name: " + name); }
}

class Student extends Person {
    int age;
    void display() {
        System.out.println("Age: " + age);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s = new Student();
        s.name = "Blaise";
        s.age = 21;
        s.show();
        s.display();
    }
}
```

📘 **Output:**

    Name: Blaise
    Age: 21

### 🔹 Why Inheritance?

✅ Code reusability\
✅ Improves readability\
✅ Enables **method overriding** (polymorphism)\
✅ Core concept for frameworks like **Spring** and **Hibernate**

### 🔹 Types of Inheritance in Java

  Type               Example               Description
  ------------------ --------------------- ----------------------------
  **Single**         `class B extends A`   One class inherits another
  **Multilevel**     `A → B → C`           Chain of inheritance
  **Hierarchical**   `A → B`, `A → C`      One parent, many children

📘 *Java doesn't support multiple inheritance (to avoid ambiguity).*

------------------------------------------------------------------------

## 6️⃣ METHOD OVERRIDING (Dynamic Polymorphism)

If a child class defines the same method as the parent, it **overrides**
the parent's version.

``` java
class Animal {
    void sound() { System.out.println("Animal makes sound"); }
}
class Dog extends Animal {
    void sound() { System.out.println("Dog barks"); }
}
public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.sound(); // Output: Dog barks
    }
}
```

------------------------------------------------------------------------

## 7️⃣ SUPER KEYWORD

`super` is used to: 1. Call the **parent class constructor** 2. Access
**parent class variables or methods** hidden by the child

``` java
class Parent {
    String name = "Parent";
}
class Child extends Parent {
    String name = "Child";
    void show() {
        System.out.println(super.name); // accesses parent variable
    }
}
```

------------------------------------------------------------------------

## 8️⃣ ACCESS MODIFIERS

  -------------------------------------------------------------------------------
  Modifier        Same Class  Same Package  Subclass (Other Package) Everywhere
  --------------- ----------- ------------- ------------------------ ------------
  **public**      ✅          ✅            ✅                       ✅

  **protected**   ✅          ✅            ✅                       ❌

  **default**     ✅          ✅            ❌                       ❌

  **private**     ✅          ❌            ❌                       ❌
  -------------------------------------------------------------------------------

### Examples

**Public**

``` java
public class A { public void show() { } }
```

**Private**

``` java
class A { private int x; }
```

**Protected**

``` java
class A { protected void display() { } }
```

**Default**

``` java
class A { void message() { } }
```

------------------------------------------------------------------------

## 🧠 FINAL QUICK SUMMARY

  ---------------------------------------------------------------------------------------
  Concept             Keyword           Meaning                  Example
  ------------------- ----------------- ------------------------ ------------------------
  **Object**          `new`             Creates instance         `new Student()`

  **Constructor**     `ClassName()`     Initializes object       `Student()`

  **Overloading**     same name, diff   `Student(String, int)`   
                      parameters                                 

  **Chaining**        `this()` /        Calls another            `super(name)`
                      `super()`         constructor              

  **Inheritance**     `extends`         Parent-child relation    `class B extends A`

  **Encapsulation**   `private`,        Data hiding              `getName()`
                      getters/setters                            

  **Polymorphism**    `overloading`,    Many forms               `void sound()`
                      `overriding`                               

  **Abstraction**     `abstract`,       Hide details             `abstract void draw()`
                      `interface`                                

  **Access Control**  `public`,         Visibility               --
                      `protected`,                               
                      `private`,                                 
                      `default`                                  
  ---------------------------------------------------------------------------------------

------------------------------------------------------------------------

> 💡 **Tip:** Always start with class definition, add constructors, then
> show object creation, and finally explain inheritance and access
> modifiers for a full OOP answer!
