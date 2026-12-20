# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
class Person:
    def get_name(self):
        self.name = input("Enter name: ")

class Age(Person):
    def get_age(self):
        self.age = input("Enter age: ")

class Location(Age):
    def get_location(self):
        self.location = input("Enter location: ")

    def display(self):
        print("\nPerson Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Location:", self.location)

p = Location()
p.get_name()
p.get_age()
p.get_location()
p.display()

## Sample Output
<img width="260" height="330" alt="image" src="https://github.com/user-attachments/assets/ae0c16c2-ca34-424b-865f-edb372ecb0fa" />

