OOPs Concepts in Python – Complete Explanation with Examples
OOP stands for Object-Oriented Programming.

It is a programming approach in which we organize code using classes and objects.

OOP helps us:
- Reuse code.
- Maintain code easily.
- Reduce code duplication.
- Improve security.
- Organize large applications.
Python supports four major OOP concepts:
1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction
Let's understand each concept with simple Python programs and real-time examples.
1. Class and Object
Before learning the four OOP concepts, understand classes and objects.
What is a Class?
A class is a blueprint or template for creating objects.

Example: A Car is a class. It defines properties such as color, brand and speed.
What is an Object?
An object is an instance of a class.

Example: BMW, Audi and Tata are individual car objects.
Python Program
class Car:    
    def __init__(self, brand, color):        
        self.brand = brand       
        self.color = color    
    def display(self):        
        print("Brand:", self.brand)        
        print("Color:", self.color)
# Creating 
objects
car1 = Car("BMW", "Black")
car2 = Car("Audi", "White")car1.display()car2.display()
Output:
Brand: BMW
Color: Black
Brand: Audi
Color: White
Important terms
- class: Defines a class.
- object: Instance of a class.
- __init__(): Constructor method. It initializes object attributes.
- self: Refers to the current object.
- method: A function defined inside a class.
2. Encapsulation
What is Encapsulation?
Encapsulation is the process of wrapping data (variables) and methods into a single unit called a class.

It also helps control access to data.

Real-time example: Bank Account

Imagine you have a bank account. You can deposit and withdraw money, but you should not directly change your account balance without following the bank's rules.
Python Program
class BankAccount:    
    def __init__(self, balance):        
        self.__balance = balance    
    def deposit(self, amount):        
        self.__balance += amount        
        print("Deposited:", amount)    
    def get_balance(self):        
        return self.__balanceaccount = BankAccount(5000)account.deposit(2000)print("Balance:", account.get_balance())
Output:
Deposited: 2000
Balance: 7000
Explanation
- __balance is a private-style attribute.
- deposit() updates the balance.
- get_balance() retrieves the balance.
- We access the balance through methods rather than directly.
Interview Answer:

Encapsulation is the process of binding data and methods into a single unit and restricting direct access to data. In Python, we can achieve it using public, protected and private-style attributes.
3. Inheritance
What is Inheritance?
Inheritance is a concept where one class acquires the properties and methods of another class.

It helps us reuse existing code.

Real-time example:

Consider an organization.
- Parent class: Employee
- Child class: Developer
A developer is an employee, so the Developer class can inherit the Employee class properties.
Python Program
class Employee:
    def employee_details(self):
      print("Employee name: Ashok")
      print("Employee ID: 101")
class Developer(Employee):
    def developer_role(self):
      print("Role: Python Developer")
obj = Developer()obj.employee_details()obj.developer_role()
Output:
Employee name: Ashok
Employee ID: 101
Role: Python Developer
Types of Inheritance
Python supports five types of inheritance.

1. Single Inheritance

One child class inherits from one parent class.
class Parent:    
    def display(self):        
        print("Parent class")
class Child(Parent):    
    passobj = Child()obj.display()
2. Multiple Inheritance

One child class inherits from multiple parent classes.
class Father:    
    def father(self):        
        print("Father class")
class Mother:    
    def mother(self):        
        print("Mother class")
class Child(Father, Mother):    
    passobj = Child()obj.father()obj.mother()
3. Multilevel Inheritance

A class inherits from another child class.
class Grandfather:    
    def show1(self):        
        print("Grandfather")
class Father(Grandfather):    
    def show2(self):        
        print("Father")
class Son(Father):    
   def show3(self):        
       print("Son")obj = Son()obj.show1()obj.show2()obj.show3()
4. Hierarchical Inheritance

Multiple child classes inherit from one parent class.
class Parent:    
    def display(self):        
        print("Parent class")
class Son(Parent):    
    passclass Daughter(Parent):    
    passs = Son()d = Daughter()s.display()d.display()
5. Hybrid Inheritance

A combination of two or more types of inheritance.
class A:    
    def show(self):        
    print("Class A")
class B(A):    
    passclass C(A):    
    passclass D(B, C):    
    passobj = D()obj.show()
Interview Answer:

Inheritance is a mechanism in which one class acquires the properties and methods of another class. It improves code reusability and reduces duplication.
4. Polymorphism
What is Polymorphism?
Polymorphism means one name, many forms.

The same method or operation can behave differently depending on the object.

Real-time example:

Consider a person:
- At home, the person behaves as a family member.
- At the office, the person behaves as an employee.
- At college, the person behaves as a student.
The same person has different roles.
Python Program
class Dog:
    def sound(self):
       print("Dog barks")
class Cat:
    def sound(self):
       print("Cat meows")
class Cow:
    def sound(self):
       print("Cow moos")for animal in [Dog(), Cat(), Cow()]:    animal.sound()
Output:
Dog barks
Cat meows
Cow moos
The same method sound() produces different outputs depending on the object.
Types of Polymorphism
1. Method Overriding

When a child class provides its own implementation of a method already defined in the parent class.
class Parent:    
    def display(self):        
        print("Parent method")
class Child(Parent):    
    def display(self):        
        print("Child method")obj = Child()obj.display()
Output:
Child method
2. Method Overloading

Method overloading means defining multiple methods with the same name but different parameters.

Python does not support traditional method overloading directly. However, we can achieve similar behavior using default arguments.
class Calculator:    
    def add(self, a, b=0, c=0):       
        return a + b + cobj = Calculator()print(obj.add(10, 20))print(obj.add(10, 20, 30))
Output:
30
60
Interview Answer:

Polymorphism means one name with multiple forms. In Python, we can achieve polymorphism through method overriding, duck typing and operator overloading.
5. Abstraction
What is Abstraction?
Abstraction means hiding implementation details and showing only essential features to the user.

Real-time example: ATM Machine

When you withdraw money:
1. Insert your ATM card.
2. Enter your PIN.
3. Enter the amount.
4. Receive money.
You don't need to know the internal banking operations.
Python Program
Python provides the abc module to implement abstraction.
from abc import ABC, abstractmethodclass Vehicle(ABC):    @abstractmethod    def start(self):        passclass Car(Vehicle):    def start(self):        print("Car starts with a key")class Bike(Vehicle):    def start(self):        print("Bike starts with a button")car = Car()bike = Bike()car.start()bike.start()
Output:
Car starts with a key
Bike starts with a button
Explanation
- ABC is the Abstract Base Class.
- @abstractmethod defines an abstract method.
- The child class must implement the abstract method.
- We cannot directly create an object of an abstract class.
Interview Answer:

Abstraction is the process of hiding implementation details and showing only essential functionality. In Python, we achieve abstraction using abstract classes and abstract methods from the abc module.
6. Difference Between All Four OOP Concepts
Concept	Meaning	Real-time example
Encapsulation	Binding data and methods	Bank Account
Inheritance	Reusing parent class properties	Employee
Polymorphism	One name, many forms	Animal sounds
Abstraction	Hiding implementation details	ATM
7. Important Python OOP Interview Questions
These are commonly asked in fresher interviews.

Q1. What is OOP?

OOP stands for Object-Oriented Programming. It is a programming approach based on classes and objects.

Q2. What is the difference between a class and an object?

A class is a blueprint, whereas an object is an instance of a class.

Q3. What is a constructor in Python?

A constructor is a special method used to initialize an object. In Python, we commonly use __init__().

Q4. What is self in Python?

self refers to the current instance of a class. It is used to access instance variables and methods.

Q5. What is the difference between method overloading and overriding?
- Overloading: Similar method name with different parameters.
- Overriding: A child class redefines a parent class method.
Q6. Does Python support multiple inheritance?

Yes. Python supports multiple inheritance, where one child class inherits from multiple parent classes.

Q7. What is the difference between abstraction and encapsulation?
- Abstraction hides implementation details.
- Encapsulation bundles data and methods together and controls access to data.
8. Practice Programs for Your Interview
Try writing these programs yourself:
1. Create a Student class with name, roll number and marks.
2. Create a BankAccount class with deposit and withdrawal methods.
3. Demonstrate single inheritance using Employee and Manager.
4. Demonstrate method overriding using Parent and Child.
5. Create a Calculator class using default arguments.
6. Implement abstraction using an abstract Shape class.
My suggestion for your Python interview
Learn these concepts in this order:
1. Class and Object
2. Constructor (__init__)
3. self keyword
4. Encapsulation
5. Inheritance and its five types
6. Polymorphism
7. Method Overloading and Overriding
8. Abstraction
Important: Don't just memorize definitions. Practice explaining each concept with a small program. Interviewers often ask you to write code after asking the definition.

We can also conduct a Python OOP mock interview, where I'll ask one question at a time and evaluate your answers like a technical interviewer.
