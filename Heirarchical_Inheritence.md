# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
class Person:
    def get_details(self):
        self.name = input("Enter name: ")
        self.age = input("Enter age: ")

class Employee(Person):
    def display(self):
        print("\nEmployee Details")
        print("Name:", self.name)
        print("Age:", self.age)

class Patient(Person):
    def display(self):
        print("\nPatient Details")
        print("Name:", self.name)
        print("Age:", self.age)

e = Employee()
print("Enter Employee Details")
e.get_details()
e.display()

p = Patient()
print("\nEnter Patient Details")
p.get_details()
p.display()
## Sample Output
<img width="326" height="495" alt="image" src="https://github.com/user-attachments/assets/5e87e2c3-b4b2-4b77-898a-4688346b6381" />
result 
the program was successfully
