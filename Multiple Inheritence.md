# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
```python
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

calculator = Derived()

print("Addition:", calculator.Summation(a, b))
print("Subtraction:", calculator.Subtraction(a, b))

if b != 0:
    print("Division:", calculator.Division(a, b))
else:
    print("Division is not possible because the second number is zero.")
```
## Output Example
```
Enter first number: 12
Enter second number: 4
Addition: 16.0
Subtraction: 8.0
Division: 3.0
```
## Result
The Derived class inherits the addition and subtraction methods from two parent classes and adds a division method.
Successfully Created!
