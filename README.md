# Python OOP – Inheritance Example

## Overview

This project demonstrates the concept of **Inheritance in Python Object-Oriented Programming (OOP)**.

It shows how multiple child classes (`Dog` and `Cat`) can inherit methods and properties from a parent class (`Animal`) without writing the same code again.

## Source Code

```python
class Animal:
    def speak(self):
        print("Animal make sound")

class Dog(Animal):
    pass

class Cat(Animal):
    pass

d = Dog()
d.speak()
```

## Output

```text
Animal make sound
```

## Concepts Covered

- **Inheritance:** Allows one class to acquire the methods and properties of another class.
- **Parent Class:** `Animal` is the parent class that contains the `speak()` method.
- **Child Classes:** `Dog` and `Cat` inherit from the `Animal` class.
- **pass Statement:** Used when a class has no additional implementation of its own.
- **Code Reusability:** Child classes can use methods from the parent class without redefining them.
- **Object Creation:** An object of the `Dog` class is created using `Dog()`.

## How It Works

1. The `Animal` class is created with a method named `speak()`.
2. The `Dog` class inherits from `Animal`.
3. The `Cat` class also inherits from `Animal`.
4. Both child classes can access the `speak()` method from the parent class.
5. An object `d` is created from the `Dog` class.
6. Calling `d.speak()` executes the inherited method and prints the output.

## Inheritance Structure

```text
        Animal
        /    \
      Dog    Cat
```

## Requirements

- Python 3.x
- Any Python IDE or code editor (VS Code, PyCharm, IDLE, etc.)

## How to Run

1. Save the code in a file named `inheritance.py`.
2. Open a terminal in the project directory.
3. Execute the following command:

```bash
python inheritance.py
```

## Learning Objective

The objective of this program is to understand how inheritance works in Python, how child classes access parent class methods, and how inheritance helps improve code reusability.

## Author

**Pranay Jadhao**

GitHub: [PRANAY-1234567](https://github.com/PRANAY-1234567)
