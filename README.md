# 🐍 Python Functions — Professional Practice

A structured Python learning project focused on understanding and applying **functions** in Python.

This project was created as part of my Python learning journey to strengthen my understanding of reusable code, function parameters, return statements, type hints, documentation, string formatting, and basic error handling.

The goal is not only to make the code work, but also to learn how to write **clean, readable, reusable, maintainable, and professional Python code**.

---

## 📌 Project Overview

Functions are one of the most important concepts in Python and programming in general.

A function is a reusable block of code designed to perform a specific task. Instead of repeatedly writing the same instructions, we can place them inside a function and call that function whenever we need it.

This project demonstrates several fundamental function concepts through multiple examples.

The project currently contains examples for:

* 🎂 Birthday message generation
* 🧾 Invoice generation
* ➕ Addition
* ➖ Subtraction
* ✖️ Multiplication
* ➗ Division
* 👤 Full-name generation
* 🛡️ Basic error handling
* 📝 Function documentation
* 🔤 String formatting
* 🧹 Input cleanup
* 💡 Type hints

---

# 🎯 Learning Objectives

The main purpose of this project is to develop a strong foundation in Python functions.

By completing this project, I practiced:

* Creating functions with `def`
* Calling functions
* Passing arguments
* Using parameters
* Returning values
* Using multiple parameters
* Using type hints
* Writing docstrings
* Formatting strings with f-strings
* Performing mathematical operations
* Handling invalid operations
* Reusing functions
* Organizing code into logical sections
* Writing readable Python code

---

# 🧠 What Is a Function?

A function is a reusable block of code that performs a particular task.

A basic Python function looks like this:

```python
def function_name():
    # Code goes here
    pass
```

The function can then be called using:

```python
function_name()
```

Functions make programs easier to understand and maintain because they allow large programs to be divided into smaller, manageable pieces.

---

# 🧩 Function Parameters

Functions can accept information through parameters.

For example:

```python
def happy_birthday(name, age):
    print(f"Happy Birthday, {name}!")
    print(f"You are {age} years old!")
```

The function can then be called with different values:

```python
happy_birthday("Raheel", 14)
happy_birthday("Asad", 35)
```

The same function can therefore be reused for multiple people.

---

# 🎂 Example 1 — Birthday Function

The first example demonstrates how a function can accept multiple parameters.

```python
def happy_birthday(name: str, age: int) -> None:
    print(f"Happy Birthday, {name}!")
    print(f"You are {age} years old!")
```

This function receives:

* `name` → the person's name
* `age` → the person's age

It then generates a personalized birthday message.

Example:

```python
happy_birthday("Raheel", 14)
```

---

# 🧾 Example 2 — Invoice Function

The project also contains an invoice display function.

```python
def display_invoice(username, amount, due_date):
    ...
```

This function demonstrates how multiple pieces of information can be passed into a single function.

It accepts:

* Customer name
* Invoice amount
* Payment due date

The amount is formatted to two decimal places:

```python
f"£{amount:.2f}"
```

For example:

```text
£42.50
```

This is useful when displaying prices and financial values.

---

# 🔄 Example 3 — Return Statements

Another important concept demonstrated in this project is the `return` statement.

A return statement sends a result from a function back to the code that called it.

For example:

```python
def add(x, y):
    return x + y
```

We can store the result:

```python
result = add(10, 20)
```

Now:

```text
result = 30
```

The project demonstrates four basic mathematical functions:

### Addition

```python
def add(x, y):
    return x + y
```

### Subtraction

```python
def subtract(x, y):
    return x - y
```

### Multiplication

```python
def multiply(x, y):
    return x * y
```

### Division

```python
def divide(x, y):
    return x / y
```

These examples demonstrate how functions can perform calculations and return their results.

---

# 🛡️ Error Handling

The division function contains basic protection against division by zero.

```python
def divide(x, y):
    if y == 0:
        raise ValueError("Cannot divide by zero.")

    return x / y
```

Mathematically, division by zero is undefined.

Therefore, instead of allowing the program to perform an invalid operation, the function raises a `ValueError`.

This is an early introduction to **defensive programming** and error handling.

---

# 👤 Example 4 — Name Generator

The project also demonstrates how functions can process strings.

```python
def create_name(first_name, last_name):
    first = first_name.strip().capitalize()
    last = last_name.strip().capitalize()

    return f"{first} {last}"
```

This function:

1. Removes unnecessary spaces with `.strip()`
2. Capitalizes the names with `.capitalize()`
3. Combines the names into a full name
4. Returns the final result

For example:

```python
create_name("leonor", "ortiz")
```

produces:

```text
Leonor Ortiz
```

---

# 📝 Type Hints

This project also introduces Python type hints.

Example:

```python
def add(x: float, y: float) -> float:
    return x + y
```

Here:

```text
x: float
y: float
```

indicate that the function expects numerical values.

And:

```text
-> float
```

indicates that the function is expected to return a floating-point number.

Type hints improve code readability and allow development tools such as **Pylance** to provide better code analysis.

---

# 📚 Docstrings

The functions in this project use docstrings to document their purpose.

Example:

```python
def add(x: float, y: float) -> float:
    """Return the sum of two numbers."""
    return x + y
```

Docstrings make it easier for other developers—and my future self—to understand what a function is designed to do.

---

# 🧹 String Cleanup

The name generator uses:

```python
.strip()
```

to remove unnecessary whitespace.

For example:

```python
name = "   Raheel   "
```

can become:

```text
Raheel
```

after using:

```python
name.strip()
```

This is a small but useful example of input cleaning.

---

# 🛠️ Technologies Used

| Technology            | Purpose                             |
| --------------------- | ----------------------------------- |
| 🐍 Python             | Main programming language           |
| 💻 Visual Studio Code | Development environment             |
| 🔎 Pylance            | Python language analysis            |
| 🌐 GitHub             | Version control and project hosting |
| 🔀 Git                | Source-code version control         |

---

# 📂 Project Structure

The project currently has a simple structure:

```text
python-functions-practice/
│
├── Functions_in_Python.py
└── README.md
```

### `Functions_in_Python.py`

Contains all function examples and demonstrations.

### `README.md`

Contains documentation about the project, concepts learned, and implementation details.

---

# ▶️ How to Run

## 1. Install Python

Make sure Python is installed on your computer.

Check your installation with:

```bash
python --version
```

or:

```bash
py --version
```

---

## 2. Clone the Repository

Clone this repository to your computer:

```bash
git clone https://github.com/YOUR-USERNAME/python-functions-practice.git
```

Replace `YOUR-USERNAME` with your GitHub username.

---

## 3. Open the Project

Navigate into the project:

```bash
cd python-functions-practice
```

Then open it in Visual Studio Code:

```bash
code .
```

---

## 4. Run the Program

Run:

```bash
python Functions_in_Python.py
```

On Windows, you can also use:

```bash
py Functions_in_Python.py
```

---

# 💻 Example Output

The program produces output similar to:

```text
🎂 Happy Birthday, Leonor!
🎉 You are 21 years old!
🥳 Happy Birthday to you!

🎂 Happy Birthday, Raheel!
🎉 You are 14 years old!
🥳 Happy Birthday to you!

🎂 Happy Birthday, Asad!
🎉 You are 35 years old!
🥳 Happy Birthday to you!

========================================
              INVOICE
========================================
Customer : Leonor
Amount   : £42.50
Due Date : 01/01/2026
========================================

MATHEMATICAL OPERATIONS
------------------------------
Addition       : 3
Subtraction    : -1
Multiplication : 2
Division       : 0.50

NAME GENERATOR
------------------------------
Full Name: Leonor Ortiz
```

---

# 📈 Skills Practiced

This project helped strengthen the following Python skills:

### 🟢 Beginner

* Variables
* Functions
* Parameters
* Arguments
* Strings
* Integers
* Floats
* Print statements
* F-strings

### 🟡 Developing

* Return statements
* Type hints
* Docstrings
* String methods
* Error handling
* Code organization
* Reusable functions

### 🔵 Professional Habits

* Descriptive naming
* Code documentation
* Clean formatting
* Separation of responsibilities
* Readability
* Maintainability
* Git version control
* GitHub project documentation

---

# 🚀 Future Improvements

This project will continue to evolve as my Python skills improve.

Possible future additions include:

* [ ] Add user input
* [ ] Add a menu-driven interface
* [ ] Add more mathematical operations
* [ ] Add exponentiation
* [ ] Add modulus
* [ ] Add percentage calculations
* [ ] Add advanced error handling
* [ ] Add automated tests
* [ ] Add unit testing with `pytest`
* [ ] Separate functions into modules
* [ ] Add a calculator application
* [ ] Add logging
* [ ] Improve project architecture
* [ ] Add CI testing with GitHub Actions

---

# 🎓 What I Learned

The biggest lesson from this project is that **functions allow programmers to build reusable and organized software**.

Instead of writing the same code repeatedly, I can create a function once and reuse it whenever necessary.

For example:

```python
happy_birthday("Raheel", 14)
happy_birthday("Asad", 35)
```

The same function handles both situations.

This concept becomes increasingly important as programs become larger and more complex.

---

# 🔥 My Python Learning Journey

This project is part of my broader Python learning journey.

I am building projects progressively—from simple beginner exercises toward more advanced applications.

My long-term learning path includes:

```text
Python Fundamentals
        ↓
Functions
        ↓
Data Structures
        ↓
Object-Oriented Programming
        ↓
File Handling
        ↓
Modules & Packages
        ↓
APIs
        ↓
Databases
        ↓
Automation
        ↓
Cybersecurity
        ↓
Artificial Intelligence
        ↓
Advanced Software Engineering
```

The goal is to understand the fundamentals deeply rather than simply copy code.

---

# 👨‍💻 Author

**Muhammad Raheel Babar**

Student • Python Developer in Training • Future Software Engineer

I am currently developing my programming skills through hands-on projects and continuous practice.

My interests include:

* 🐍 Python
* 💻 Software Engineering
* 🔐 Cybersecurity
* 🤖 Artificial Intelligence
* 🧠 Machine Learning
* 🌐 Web Development
* 🚀 Technology & Entrepreneurship

---

# 📜 License

This project is currently intended primarily as an educational and learning project.

A formal open-source license may be added in a future version.

---

# ⭐ Acknowledgements

This project was created as part of my ongoing Python programming practice.

Special thanks to the educators, developers, documentation authors, and open-source community whose resources make learning programming accessible to everyone.

---

## ⭐ If You Found This Project Useful

If this repository helps you understand Python functions, feel free to:

⭐ Star the repository
🍴 Fork the project
💡 Explore the code
🚀 Build your own version

---

**Built with Python 🐍 | Learning today, building tomorrow. 🚀**

```
```
