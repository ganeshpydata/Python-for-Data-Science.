# SPPU FE Semester 2: Python Notes (Units 1–5)

> **Syllabus note:** These notes use a common first-year Python-programming sequence and the 2024 pattern you specified. SPPU unit titles and course codes can vary by program or syllabus revision; compare the headings with your official syllabus before using this as an exact unit-by-unit match.

## How to use these notes

- Read each concept, then type and run the code yourself.
- Trace code by hand for exam questions: write variable values after each statement.
- Draw flowcharts using standard symbols: oval (start/end), parallelogram (input/output), rectangle (process), diamond (decision), arrows (flow).
- Try the practice questions at the end of each unit without looking at the solution.

---

# Unit 1 — Problem solving and Python fundamentals

## 1.1 Problem-solving steps

1. Understand the problem and identify inputs and expected outputs.
2. Design an algorithm: finite, ordered, unambiguous steps.
3. Represent it as pseudocode or a flowchart.
4. Write the Python program.
5. Test normal, boundary, and invalid inputs.
6. Fix errors and document the solution.

### General program flowchart

```mermaid
flowchart TD
    A([Start]) --> B[/Read input/]
    B --> C[Process input]
    C --> D[/Display result/]
    D --> E([End])
```

## 1.2 Python basics

Python is a high-level, general-purpose language. Python programs are commonly run by an interpreter. Indentation defines blocks, so use consistent indentation (normally four spaces).

```python
print("Hello, Python!")

# A comment starts with # and is ignored by Python.
name = "Mira"
age = 18
print(name, age)
```

Run a script from a terminal with:

```bash
python3 program.py
```

## 1.3 Variables and basic data types

A variable is a name referring to a value. Python is dynamically typed: the type belongs to the value, and a name can later refer to a value of another type.

```python
student_name = "Mira"     # str: text
semester = 2              # int: whole number
percentage = 83.5         # float: decimal number
is_enrolled = True        # bool: True or False
nothing_here = None       # NoneType: absence of a value

print(type(student_name))
```

Names are case-sensitive. Use descriptive `snake_case` names. A name cannot start with a digit or be a Python keyword.

## 1.4 Input, output, and conversion

`input()` always returns text (`str`). Convert it when numeric calculation is needed.

```python
name = input("Enter your name: ")
marks = float(input("Enter marks: "))
print(f"{name} scored {marks:.1f} marks")
```

Common conversions: `int(value)`, `float(value)`, and `str(value)`. Invalid conversions raise `ValueError`.

## 1.5 Operators and expressions

| Category | Operators | Example |
|---|---|---|
| Arithmetic | `+ - * / // % **` | `17 // 5` is `3`; `17 % 5` is `2` |
| Comparison | `== != < <= > >=` | `age >= 18` |
| Logical | `and or not` | `age >= 18 and has_id` |
| Assignment | `= += -= *=` | `count += 1` |
| Membership | `in`, `not in` | `"a" in "cat"` |
| Identity | `is`, `is not` | `value is None` |

`/` performs true division; `//` performs floor division; `%` gives the remainder; `**` raises a power. Use `==` to compare values, not `is` (except identity checks such as `value is None`).

## 1.6 Example: area of a circle

```python
import math

radius = float(input("Radius: "))
if radius < 0:
    print("Radius cannot be negative")
else:
    area = math.pi * radius ** 2
    print(f"Area = {area:.2f}")
```

## 1.7 Errors to recognize

- **Syntax error:** invalid Python grammar, such as a missing colon.
- **Runtime error/exception:** program starts but fails, such as dividing by zero.
- **Logical error:** program runs but produces the wrong answer.

### Practice

1. Read two numbers and print their sum, product, and average.
2. Convert a temperature in Celsius to Fahrenheit.
3. Read a number of seconds and display minutes and remaining seconds.

---

# Unit 2 — Decisions, loops, and control flow

## 2.1 Conditional statements

```python
marks = float(input("Marks: "))

if marks < 0 or marks > 100:
    print("Marks must be between 0 and 100")
elif marks >= 75:
    print("Distinction")
elif marks >= 40:
    print("Pass")
else:
    print("Fail")
```

Python checks conditions from top to bottom and runs the first matching branch. A condition evaluates to `True` or `False`.

### Decision flowchart

```mermaid
flowchart TD
    A([Start]) --> B[/Read marks/]
    B --> C{marks >= 40?}
    C -- Yes --> D[/Print Pass/]
    C -- No --> E[/Print Fail/]
    D --> F([End])
    E --> F
```

## 2.2 `for` loop and `range`

Use `for` to iterate over a sequence or a known range of values. `range(start, stop, step)` excludes `stop`.

```python
for number in range(1, 6):
    print(number)

for index, letter in enumerate("cat", start=1):
    print(index, letter)
```

## 2.3 `while` loop

Use `while` when repetition depends on a condition. Ensure the loop condition eventually becomes false.

```python
total = 0
number = int(input("Enter a number (0 to stop): "))

while number != 0:
    total += number
    number = int(input("Enter a number (0 to stop): "))

print("Total:", total)
```

### Loop flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Initialize counter]
    B --> C{Condition true?}
    C -- Yes --> D[Run loop body]
    D --> E[Update counter]
    E --> C
    C -- No --> F([End])
```

## 2.4 `break`, `continue`, and `pass`

- `break` exits the nearest loop.
- `continue` skips to the next iteration.
- `pass` is a placeholder statement that does nothing.

```python
for number in range(1, 10):
    if number == 7:
        break
    if number % 2 == 0:
        continue
    print(number)  # Prints 1, 3, 5
```

## 2.5 Example: prime-number check

A prime number is greater than 1 and has no positive divisors other than 1 and itself.

```python
number = int(input("Enter an integer: "))

if number < 2:
    print("Not prime")
else:
    is_prime = True
    for divisor in range(2, int(number ** 0.5) + 1):
        if number % divisor == 0:
            is_prime = False
            break
    print("Prime" if is_prime else "Not prime")
```

Checking divisors only up to the square root is sufficient: if `number` has a factor larger than its square root, it also has a paired factor smaller than it.

## 2.6 Nested loops: multiplication table

```python
for row in range(1, 4):
    for column in range(1, 4):
        print(row * column, end="\t")
    print()
```

### Practice

1. Print all even numbers from 1 through `n`.
2. Calculate the factorial of a non-negative integer using a loop.
3. Keep asking for a password until the user enters the correct one; cap attempts at three.

---

# Unit 3 — Strings and collection data types

## 3.1 Strings

Strings are immutable sequences of Unicode characters. Indexing starts at `0`; negative indexing counts from the end.

```python
text = "Python"
print(text[0])       # P
print(text[-1])      # n
print(text[1:4])     # yth (end index is excluded)
print(text.lower())
print(text.replace("Py", "My"))
print("thon" in text)
```

Useful methods include `.strip()`, `.split()`, `.join()`, `.find()`, `.lower()`, and `.upper()`. Since strings are immutable, methods return new strings rather than changing the original.

## 3.2 Lists

Lists are ordered and mutable. They can contain values of different types, though a consistent type is usually easier to work with.

```python
marks = [72, 81, 65]
marks.append(90)
marks[0] = 75
print(marks[1:3])
print(sum(marks) / len(marks))
```

Common operations: `append`, `extend`, `insert`, `remove`, `pop`, `sort`, `len`, `min`, and `max`.

### List comprehension

```python
squares = [number ** 2 for number in range(1, 6)]
even_squares = [number ** 2 for number in range(1, 11) if number % 2 == 0]
```

## 3.3 Tuples

Tuples are ordered and immutable. They are useful for fixed records or values that should not be changed.

```python
point = (4, 7)
x, y = point  # Unpacking
print(x, y)
```

A one-item tuple needs a comma: `one_item = (5,)`.

## 3.4 Sets

Sets contain unique values and are useful for membership tests and set operations. They do not provide positional indexing.

```python
python_students = {"Asha", "Ravi", "Mira"}
new_students = {"Mira", "Dev"}

print(python_students | new_students)  # Union
print(python_students & new_students)  # Intersection
print(python_students - new_students)  # Difference
```

## 3.5 Dictionaries

Dictionaries map unique keys to values. They are useful for records and lookups.

```python
student = {"name": "Mira", "marks": 83}
student["semester"] = 2
student["marks"] += 2

for key, value in student.items():
    print(key, value)

print(student.get("email", "No email recorded"))
```

Use `.get(key, default)` when a key may not exist. Direct indexing (`student["missing"]`) raises `KeyError`.

## 3.6 Example: count word frequencies

```python
text = input("Enter a sentence: ").lower()
frequencies = {}

for word in text.split():
    word = word.strip(".,!?;:")
    if word:
        frequencies[word] = frequencies.get(word, 0) + 1

for word, count in sorted(frequencies.items()):
    print(f"{word}: {count}")
```

### Practice

1. Find the largest and smallest values in a list without using `max()` or `min()`.
2. Remove duplicates from a list while preserving the original order.
3. Count vowels in a string using a dictionary.

---

# Unit 4 — Functions, modules, and reusable code

## 4.1 Define and call a function

Functions package reusable behavior. Parameters are inputs; `return` sends a result back to the caller.

```python
def rectangle_area(length, width):
    """Return the area of a rectangle."""
    if length < 0 or width < 0:
        raise ValueError("Dimensions cannot be negative")
    return length * width


area = rectangle_area(5, 3)
print(area)
```

If a function has no explicit `return`, it returns `None`.

## 4.2 Parameters and arguments

```python
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

print(greet("Mira"))
print(greet(name="Ravi", greeting="Welcome"))
```

Avoid mutable default arguments such as `def add_item(item, items=[]):`. The same list would be reused across calls. Use `None` instead:

```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

## 4.3 Scope

A variable created inside a function is local to that function. Prefer passing values into functions and returning results instead of changing global variables.

```python
def add_tax(price, rate):
    tax = price * rate  # Local variable
    return price + tax
```

## 4.4 Recursion

Recursion is when a function calls itself. It needs a base case to stop and a recursive case that moves toward it.

```python
def factorial(number):
    if number < 0:
        raise ValueError("Factorial is undefined for negative integers")
    if number in (0, 1):  # Base case
        return 1
    return number * factorial(number - 1)

print(factorial(5))  # 120
```

For large inputs, an iterative solution avoids Python's recursion-depth limit.

## 4.5 Modules

A module is a Python file or library that provides reusable code.

```python
import math
from pathlib import Path

print(math.sqrt(81))
print(Path("notes.txt").suffix)
```

Keep reusable functions in a separate file, for example `calculations.py`, then import them with `from calculations import rectangle_area`.

Use the standard entry-point pattern so a file can be imported without automatically running its main program:

```python
def main():
    print("Program starts here")


if __name__ == "__main__":
    main()
```

## 4.6 Basic type hints

Type hints document expected types and help editor tools; Python does not automatically enforce them at runtime.

```python
def average(values: list[float]) -> float:
    if not values:
        raise ValueError("At least one value is required")
    return sum(values) / len(values)
```

### Practice

1. Write a function that returns whether a number is even.
2. Write a function that accepts a list of marks and returns the average.
3. Split a calculator into functions for addition, subtraction, multiplication, and division.

---

# Unit 5 — Files, exceptions, and object-oriented programming

> Confirm whether OOP is included in your official Unit 5; some syllabus revisions place it in a different unit.

## 5.1 File handling

Use `with open(...)` so Python closes the file automatically, even if an error occurs.

```python
from pathlib import Path

file_path = Path("message.txt")

# Write text (overwrites the file if it already exists).
with file_path.open("w", encoding="utf-8") as file:
    file.write("Python file handling\n")
    file.write("Second line\n")

# Read all text.
with file_path.open("r", encoding="utf-8") as file:
    contents = file.read()
    print(contents)
```

Common modes: `"r"` read, `"w"` write/overwrite, `"a"` append, and `"x"` create only if absent.

## 5.2 CSV files

Use Python's `csv` module rather than manually splitting lines; CSV fields may contain commas or quotes.

```python
import csv

with open("marks.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.writer(file)
    writer.writerow(["name", "marks"])
    writer.writerow(["Mira", 83])

with open("marks.csv", newline="", encoding="utf-8") as file:
    for row in csv.DictReader(file):
        print(row["name"], int(row["marks"]))
```

## 5.3 Exceptions

Handle exceptions you can reasonably recover from. Avoid a bare `except:` because it can hide programming errors.

```python
try:
    number = int(input("Enter an integer: "))
    result = 100 / number
except ValueError:
    print("Please enter a whole number")
except ZeroDivisionError:
    print("The number cannot be zero")
else:
    print("Result:", result)
finally:
    print("Finished")
```

- `try`: code that may fail.
- `except`: handle a specific error.
- `else`: runs if no exception occurred.
- `finally`: runs whether or not an exception occurred.
- `raise`: signal an error when input violates a rule.

### File-processing flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Open input file]
    B --> C{File opened?}
    C -- No --> D[Handle file error]
    C -- Yes --> E[Read and validate rows]
    E --> F[Transform data]
    F --> G[Write output]
    D --> H[Close resources]
    G --> H
    H --> I([End])
```

## 5.4 Classes and objects

A class defines a type of object. An object stores state (attributes) and behavior (methods). `__init__` initializes a new object; `self` refers to that object.

```python
class Student:
    def __init__(self, name, marks):
        if not 0 <= marks <= 100:
            raise ValueError("Marks must be between 0 and 100")
        self.name = name
        self.marks = marks

    def result(self):
        return "Pass" if self.marks >= 40 else "Fail"


student = Student("Mira", 83)
print(student.name, student.result())
```

### Inheritance

Inheritance lets a child class reuse or extend a parent class.

```python
class Person:
    def __init__(self, name):
        self.name = name


class TeachingAssistant(Person):
    def __init__(self, name, subject):
        super().__init__(name)
        self.subject = subject


assistant = TeachingAssistant("Ravi", "Python")
print(assistant.name, assistant.subject)
```

Prefer simple composition or functions when inheritance does not clearly represent an “is-a” relationship.

## 5.5 Mini-project: student marks report

This program reads a CSV, validates marks, calculates grades, and writes a report CSV.

Input `students.csv`:

```csv
name,marks
Mira,83
Ravi,67
Asha,91
```

Program:

```python
import csv


def grade_for(marks):
    if not 0 <= marks <= 100:
        raise ValueError("Marks must be between 0 and 100")
    if marks >= 75:
        return "Distinction"
    if marks >= 40:
        return "Pass"
    return "Fail"


def main():
    report_rows = []

    with open("students.csv", newline="", encoding="utf-8") as source:
        for line_number, row in enumerate(csv.DictReader(source), start=2):
            try:
                marks = float(row["marks"])
                report_rows.append({
                    "name": row["name"].strip(),
                    "marks": marks,
                    "grade": grade_for(marks),
                })
            except (KeyError, ValueError) as error:
                print(f"Skipping line {line_number}: {error}")

    with open("report.csv", "w", newline="", encoding="utf-8") as output:
        fields = ["name", "marks", "grade"]
        writer = csv.DictWriter(output, fieldnames=fields)
        writer.writeheader()
        writer.writerows(report_rows)

    print(f"Wrote {len(report_rows)} student records to report.csv")


if __name__ == "__main__":
    main()
```

This mini-project combines functions, conditionals, CSV file handling, validation, exceptions, and output generation.

### Practice

1. Read a text file and count its lines, words, and characters.
2. Save contact details to a CSV and search by name.
3. Create a `BankAccount` class with deposit and withdrawal methods; reject negative deposits and withdrawals larger than the balance.

---

# Quick revision sheet

| Topic | Remember |
|---|---|
| Indentation | It defines Python code blocks; use consistent four-space indentation. |
| `input()` | Returns a string; convert it before numeric calculations. |
| `=` vs `==` | Assignment vs equality comparison. |
| `range(a, b)` | Includes `a`, excludes `b`. |
| List vs tuple | Lists are mutable; tuples are immutable. |
| Set | Unique values; useful for membership and set operations. |
| Dictionary | Key-value mapping; use `.get()` for optional keys. |
| Function | Use parameters and return values to make reusable code. |
| File handling | Use `with open(...)` to close resources reliably. |
| Exceptions | Catch specific expected exceptions; do not silently hide errors. |
| Class/object | A class defines a type; an object is an instance of it. |

# Exam preparation checklist

- Be able to trace a short program and predict its output.
- Practice writing algorithms and drawing flowcharts before coding.
- Know boundary cases: zero, negative values, empty strings, and empty lists.
- Explain the difference between syntax, runtime, and logical errors.
- For each program, state its input, process, and output.
- Test code with at least one normal case and one edge case.
