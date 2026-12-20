# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program
class Student:
    # Constructor
    def __init__(self, name):
        self.name = name
        print("Constructor called: Student object created for", self.name)

    # Method to display details
    def display(self):
        print("Welcome,", self.name + "!")

    # Destructor
    def __del__(self):
        print("Destructor called: Student object for", self.name, "destroyed")


# Create an object and use it
s = Student("Priya")
s.display()

# Explicitly delete the object to trigger the destructor
del s

print("End of program")

## 🧪 Output
<img width="726" height="237" alt="image" src="https://github.com/user-attachments/assets/0b38ff99-4ba8-4a23-9219-fd5fcba81ba1" />

## Result
the program was successfully
