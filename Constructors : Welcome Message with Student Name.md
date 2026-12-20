# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program
class Student:
    # Default constructor (takes no arguments other than self)
    def __init__(self):
        self.name = ""

    # Method to read the name from the user
    def get_name(self):
        self.name = input("Enter student name: ")

    # Method to display the welcome message
    def display_welcome(self):
        print("Welcome,", self.name + "!")


# Create an object and use it
s = Student()
s.get_name()
s.display_welcome()

## Output
<img width="582" height="248" alt="image" src="https://github.com/user-attachments/assets/740be306-2fd4-4d5c-920c-acd071b10499" />

## Result
the program was successfully
