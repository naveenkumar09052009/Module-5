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
~~~
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        if b == 0:
            return "Error: Division by zero is not allowed"
        return a / b


# Input
num1 = float(input("Enter the first number: "))
num2 = float(input("Enter the second number: "))

# Process
d = Derived()
sum_result = d.Summation(num1, num2)
sub_result = d.Subtraction(num1, num2)
div_result = d.Division(num1, num2)

# Output
print("\n--- Arithmetic Results ---")
print(f"Addition   : {sum_result}")
print(f"Subtraction: {sub_result}")
print(f"Division   : {div_result}")
~~~
## Output Example
<img width="337" height="216" alt="Screenshot 2026-12-18 205928" src="https://github.com/user-attachments/assets/f4c85eeb-d9e2-4ba4-ab45-901374697cdd" />

## result
Thus the given program was completed successfully.


