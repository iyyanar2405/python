# Phase 1: Python Fundamentals 🐍

Welcome to the foundation of your Python full-stack journey! This phase will establish a solid understanding of Python programming concepts that you'll use throughout your career.

## 📚 Learning Objectives

By the end of this phase, you will:
- ✅ Master Python syntax and core concepts
- ✅ Understand data structures and algorithms
- ✅ Implement object-oriented programming
- ✅ Handle files, exceptions, and modules
- ✅ Write clean, readable, and maintainable code

## 📖 Curriculum Overview

### Week 1-2: Python Basics
1. **Setup & Environment** (Day 1-2)
2. **Variables & Data Types** (Day 3-4)
3. **Operators & Expressions** (Day 5-6)
4. **Control Flow** (Day 7-10)
5. **Functions** (Day 11-14)

### Week 3-4: Data Structures
1. **Lists & Tuples** (Day 15-17)
2. **Dictionaries & Sets** (Day 18-20)
3. **Strings & String Methods** (Day 21-23)
4. **List Comprehensions** (Day 24-26)
5. **Iterators & Generators** (Day 27-28)

### Week 5-6: Advanced Concepts
1. **Object-Oriented Programming** (Day 29-35)
2. **File Handling** (Day 36-38)
3. **Error Handling & Exceptions** (Day 39-41)
4. **Modules & Packages** (Day 42-42)

---

## 🚀 Chapter 1: Python Setup & Environment

### 1.1 Installing Python

**Download Python 3.9+ from [python.org](https://python.org)**

```bash
# Verify installation
python --version
# Should output: Python 3.9.x or higher

# Check pip (package installer)
pip --version
```

### 1.2 Setting Up Your Development Environment

**Option 1: VS Code (Recommended)**
```bash
# Install Python extension
# Install Code Runner extension
```

**Option 2: PyCharm Community Edition**
- Download from JetBrains website
- Configure Python interpreter

### 1.3 Virtual Environments

```bash
# Create virtual environment
python -m venv myproject_env

# Activate (Windows)
myproject_env\Scripts\activate

# Activate (macOS/Linux)
source myproject_env/bin/activate

# Install packages
pip install requests flask pandas

# Deactivate
deactivate
```

### 1.4 Your First Python Program

Create `hello_world.py`:

```python
#!/usr/bin/env python3
"""
My First Python Program
Author: Your Name
Date: Today's Date
"""

def main():
    """Main function to run the program"""
    print("Hello, World!")
    print("Welcome to Python Full-Stack Development!")
    
    # Get user input
    name = input("What's your name? ")
    print(f"Nice to meet you, {name}!")
    
    # Simple calculation
    year = 2024
    age = int(input("What's your age? "))
    birth_year = year - age
    print(f"You were born around {birth_year}")

if __name__ == "__main__":
    main()
```

**Run the program:**
```bash
python hello_world.py
```

---

## 📊 Chapter 2: Variables & Data Types

### 2.1 Variables and Assignment

```python
# Variable assignment
name = "Alice"
age = 25
height = 5.6
is_student = True

# Multiple assignment
x, y, z = 1, 2, 3

# Swapping variables
a, b = 10, 20
a, b = b, a  # Now a=20, b=10

print(f"Name: {name}, Age: {age}, Height: {height}")
```

### 2.2 Data Types

```python
# Numeric types
integer_num = 42
float_num = 3.14159
complex_num = 3 + 4j

# String type
single_quote = 'Hello'
double_quote = "World"
triple_quote = """This is a
multi-line string"""

# Boolean type
is_true = True
is_false = False

# None type
empty_value = None

# Check type
print(type(integer_num))  # <class 'int'>
print(type(float_num))    # <class 'float'>
print(isinstance(age, int))  # True
```

### 2.3 Type Conversion

```python
# String to number
str_num = "123"
int_num = int(str_num)      # 123
float_num = float(str_num)  # 123.0

# Number to string
num = 456
str_num = str(num)  # "456"

# Boolean conversion
print(bool(1))      # True
print(bool(0))      # False
print(bool(""))     # False
print(bool("text")) # True

# Safe conversion with error handling
def safe_int_convert(value):
    try:
        return int(value)
    except ValueError:
        return None

result = safe_int_convert("abc")  # Returns None
```

### 2.4 String Formatting

```python
name = "Bob"
age = 30
salary = 75000.50

# f-strings (Python 3.6+) - Recommended
message = f"Hi {name}, you are {age} years old and earn ${salary:.2f}"

# format() method
message = "Hi {}, you are {} years old".format(name, age)

# % formatting (older style)
message = "Hi %s, you are %d years old" % (name, age)

print(message)
```

---

## 🔄 Chapter 3: Control Flow

### 3.1 Conditional Statements

```python
# Basic if-else
temperature = 25

if temperature > 30:
    print("It's hot!")
elif temperature > 20:
    print("It's warm")
elif temperature > 10:
    print("It's cool")
else:
    print("It's cold!")

# Ternary operator
status = "adult" if age >= 18 else "minor"

# Multiple conditions
if age >= 18 and age < 65:
    print("Working age")

if temperature < 0 or temperature > 40:
    print("Extreme weather")
```

### 3.2 Loops

**For Loops:**
```python
# Iterate over a range
for i in range(5):
    print(f"Count: {i}")

# Iterate over a list
fruits = ["apple", "banana", "orange"]
for fruit in fruits:
    print(f"I like {fruit}")

# Enumerate for index and value
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# Iterate over dictionary
person = {"name": "Alice", "age": 25, "city": "New York"}
for key, value in person.items():
    print(f"{key}: {value}")
```

**While Loops:**
```python
# Basic while loop
count = 0
while count < 5:
    print(f"Count: {count}")
    count += 1

# While with else
num = 10
while num > 0:
    if num == 5:
        break
    print(num)
    num -= 1
else:
    print("Loop completed normally")
```

**Loop Control:**
```python
# break and continue
for i in range(10):
    if i == 3:
        continue  # Skip 3
    if i == 7:
        break     # Stop at 7
    print(i)

# Nested loops with labels (using functions)
def find_number():
    for i in range(3):
        for j in range(3):
            if i == 1 and j == 1:
                return f"Found at {i}, {j}"
            print(f"Checking {i}, {j}")
    return "Not found"
```

---

## 🔧 Chapter 4: Functions

### 4.1 Function Basics

```python
# Simple function
def greet():
    print("Hello, World!")

# Function with parameters
def greet_person(name):
    print(f"Hello, {name}!")

# Function with return value
def add_numbers(a, b):
    return a + b

# Function with default parameters
def greet_with_title(name, title="Mr."):
    return f"Hello, {title} {name}"

# Call functions
greet()
greet_person("Alice")
result = add_numbers(5, 3)
greeting = greet_with_title("Smith", "Dr.")
```

### 4.2 Advanced Function Features

```python
# Variable arguments (*args)
def sum_all(*args):
    return sum(args)

print(sum_all(1, 2, 3, 4, 5))  # 15

# Keyword arguments (**kwargs)
def create_profile(**kwargs):
    profile = {}
    for key, value in kwargs.items():
        profile[key] = value
    return profile

user = create_profile(name="Alice", age=25, city="NYC")

# Combined parameters
def complex_function(required, default="default", *args, **kwargs):
    print(f"Required: {required}")
    print(f"Default: {default}")
    print(f"Args: {args}")
    print(f"Kwargs: {kwargs}")

complex_function("test", "custom", 1, 2, 3, key1="value1", key2="value2")
```

### 4.3 Lambda Functions

```python
# Basic lambda
square = lambda x: x ** 2
print(square(5))  # 25

# Lambda with multiple parameters
add = lambda x, y: x + y
print(add(3, 4))  # 7

# Using lambda with built-in functions
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))

print(f"Squared: {squared}")  # [1, 4, 9, 16, 25]
print(f"Evens: {evens}")      # [2, 4]
```

### 4.4 Scope and Closures

```python
# Global vs Local scope
global_var = "I'm global"

def outer_function():
    outer_var = "I'm in outer function"
    
    def inner_function():
        inner_var = "I'm in inner function"
        print(f"Inner can access: {global_var}")
        print(f"Inner can access: {outer_var}")
        print(f"Inner variable: {inner_var}")
    
    inner_function()
    # print(inner_var)  # This would cause an error

# Closures
def create_multiplier(n):
    def multiplier(x):
        return x * n
    return multiplier

double = create_multiplier(2)
triple = create_multiplier(3)

print(double(5))  # 10
print(triple(5))  # 15
```

---

## 📝 Practical Exercises

### Exercise 1: Calculator Program
```python
def calculator():
    """A simple calculator program"""
    
    def add(x, y):
        return x + y
    
    def subtract(x, y):
        return x - y
    
    def multiply(x, y):
        return x * y
    
    def divide(x, y):
        if y == 0:
            return "Error: Division by zero"
        return x / y
    
    operations = {
        '+': add,
        '-': subtract,
        '*': multiply,
        '/': divide
    }
    
    print("Simple Calculator")
    print("Available operations: +, -, *, /")
    
    while True:
        try:
            num1 = float(input("Enter first number: "))
            operation = input("Enter operation (+, -, *, /) or 'quit' to exit: ")
            
            if operation.lower() == 'quit':
                break
            
            if operation not in operations:
                print("Invalid operation")
                continue
            
            num2 = float(input("Enter second number: "))
            result = operations[operation](num1, num2)
            
            print(f"Result: {num1} {operation} {num2} = {result}")
            
        except ValueError:
            print("Please enter valid numbers")
        except KeyboardInterrupt:
            print("\nGoodbye!")
            break

# Run the calculator
if __name__ == "__main__":
    calculator()
```

### Exercise 2: Number Guessing Game
```python
import random

def guessing_game():
    """Number guessing game with difficulty levels"""
    
    def get_difficulty():
        """Get difficulty level from user"""
        levels = {
            '1': (1, 10, 3),      # Easy: 1-10, 3 attempts
            '2': (1, 50, 5),      # Medium: 1-50, 5 attempts
            '3': (1, 100, 7)      # Hard: 1-100, 7 attempts
        }
        
        print("Choose difficulty:")
        print("1. Easy (1-10, 3 attempts)")
        print("2. Medium (1-50, 5 attempts)")
        print("3. Hard (1-100, 7 attempts)")
        
        choice = input("Enter choice (1-3): ")
        return levels.get(choice, levels['1'])
    
    min_num, max_num, max_attempts = get_difficulty()
    secret_number = random.randint(min_num, max_num)
    attempts = 0
    
    print(f"I'm thinking of a number between {min_num} and {max_num}")
    print(f"You have {max_attempts} attempts to guess it!")
    
    while attempts < max_attempts:
        try:
            guess = int(input(f"Attempt {attempts + 1}: Enter your guess: "))
            attempts += 1
            
            if guess == secret_number:
                print(f"Congratulations! You guessed it in {attempts} attempts!")
                return True
            elif guess < secret_number:
                print("Too low!")
            else:
                print("Too high!")
                
            if attempts < max_attempts:
                print(f"You have {max_attempts - attempts} attempts left")
        
        except ValueError:
            print("Please enter a valid number")
            attempts -= 1  # Don't count invalid input as an attempt
    
    print(f"Sorry! The number was {secret_number}. Better luck next time!")
    return False

# Play multiple rounds
def play_multiple_rounds():
    """Play multiple rounds of the guessing game"""
    wins = 0
    games = 0
    
    while True:
        games += 1
        print(f"\n--- Game {games} ---")
        
        if guessing_game():
            wins += 1
        
        play_again = input("\nPlay again? (y/n): ").lower()
        if play_again != 'y':
            break
    
    print(f"\nGame Statistics:")
    print(f"Games played: {games}")
    print(f"Games won: {wins}")
    print(f"Win rate: {wins/games*100:.1f}%")

if __name__ == "__main__":
    play_multiple_rounds()
```

---

## 🏆 Mini-Project: Personal Finance Tracker

Let's build a simple personal finance tracker to practice everything we've learned:

```python
import json
from datetime import datetime

class FinanceTracker:
    """A simple personal finance tracker"""
    
    def __init__(self, filename="finances.json"):
        self.filename = filename
        self.transactions = self.load_data()
    
    def load_data(self):
        """Load transactions from file"""
        try:
            with open(self.filename, 'r') as file:
                return json.load(file)
        except FileNotFoundError:
            return []
    
    def save_data(self):
        """Save transactions to file"""
        with open(self.filename, 'w') as file:
            json.dump(self.transactions, file, indent=2)
    
    def add_transaction(self, amount, category, description, transaction_type):
        """Add a new transaction"""
        transaction = {
            'id': len(self.transactions) + 1,
            'date': datetime.now().strftime('%Y-%m-%d %H:%M:%S'),
            'amount': float(amount),
            'category': category,
            'description': description,
            'type': transaction_type  # 'income' or 'expense'
        }
        
        self.transactions.append(transaction)
        self.save_data()
        print(f"Transaction added successfully!")
    
    def get_balance(self):
        """Calculate current balance"""
        balance = 0
        for transaction in self.transactions:
            if transaction['type'] == 'income':
                balance += transaction['amount']
            else:
                balance -= transaction['amount']
        return balance
    
    def get_transactions_by_category(self, category=None):
        """Get transactions filtered by category"""
        if category is None:
            return self.transactions
        
        return [t for t in self.transactions if t['category'].lower() == category.lower()]
    
    def get_monthly_summary(self, year, month):
        """Get summary for a specific month"""
        monthly_transactions = []
        total_income = 0
        total_expenses = 0
        
        for transaction in self.transactions:
            date_obj = datetime.strptime(transaction['date'], '%Y-%m-%d %H:%M:%S')
            if date_obj.year == year and date_obj.month == month:
                monthly_transactions.append(transaction)
                
                if transaction['type'] == 'income':
                    total_income += transaction['amount']
                else:
                    total_expenses += transaction['amount']
        
        return {
            'transactions': monthly_transactions,
            'total_income': total_income,
            'total_expenses': total_expenses,
            'net': total_income - total_expenses
        }
    
    def display_transactions(self, transactions=None):
        """Display transactions in a formatted way"""
        if transactions is None:
            transactions = self.transactions
        
        if not transactions:
            print("No transactions found.")
            return
        
        print(f"{'ID':<3} {'Date':<19} {'Type':<7} {'Amount':<10} {'Category':<15} {'Description':<30}")
        print("-" * 90)
        
        for transaction in transactions:
            amount_str = f"${transaction['amount']:.2f}"
            print(f"{transaction['id']:<3} {transaction['date']:<19} "
                  f"{transaction['type']:<7} {amount_str:<10} "
                  f"{transaction['category']:<15} {transaction['description']:<30}")

def main():
    """Main function to run the finance tracker"""
    tracker = FinanceTracker()
    
    while True:
        print("\n" + "="*50)
        print("Personal Finance Tracker")
        print("="*50)
        print("1. Add Income")
        print("2. Add Expense")
        print("3. View All Transactions")
        print("4. View Balance")
        print("5. View by Category")
        print("6. Monthly Summary")
        print("7. Quit")
        
        choice = input("\nEnter your choice (1-7): ")
        
        if choice == '1':
            amount = float(input("Enter income amount: $"))
            category = input("Enter category (salary, freelance, investment, etc.): ")
            description = input("Enter description: ")
            tracker.add_transaction(amount, category, description, 'income')
        
        elif choice == '2':
            amount = float(input("Enter expense amount: $"))
            category = input("Enter category (food, transport, entertainment, etc.): ")
            description = input("Enter description: ")
            tracker.add_transaction(amount, category, description, 'expense')
        
        elif choice == '3':
            print("\nAll Transactions:")
            tracker.display_transactions()
        
        elif choice == '4':
            balance = tracker.get_balance()
            print(f"\nCurrent Balance: ${balance:.2f}")
        
        elif choice == '5':
            category = input("Enter category to filter by: ")
            transactions = tracker.get_transactions_by_category(category)
            print(f"\nTransactions in category '{category}':")
            tracker.display_transactions(transactions)
        
        elif choice == '6':
            year = int(input("Enter year (YYYY): "))
            month = int(input("Enter month (1-12): "))
            summary = tracker.get_monthly_summary(year, month)
            
            print(f"\nMonthly Summary for {month}/{year}:")
            print(f"Total Income: ${summary['total_income']:.2f}")
            print(f"Total Expenses: ${summary['total_expenses']:.2f}")
            print(f"Net Amount: ${summary['net']:.2f}")
            
            if summary['transactions']:
                print(f"\nTransactions ({len(summary['transactions'])}):")
                tracker.display_transactions(summary['transactions'])
        
        elif choice == '7':
            print("Thank you for using Personal Finance Tracker!")
            break
        
        else:
            print("Invalid choice. Please try again.")

if __name__ == "__main__":
    main()
```

---

## 📚 Additional Resources

### Practice Problems
1. **FizzBuzz Challenge**: Print numbers 1-100, but replace multiples of 3 with "Fizz", multiples of 5 with "Buzz", and multiples of both with "FizzBuzz"
2. **Password Generator**: Create a program that generates secure passwords with customizable length and character sets
3. **Text Analyzer**: Build a program that analyzes text for word count, character count, and most frequent words

### Recommended Reading
- [Python Official Tutorial](https://docs.python.org/3/tutorial/)
- [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/)
- [Python Tricks by Dan Bader](https://realpython.com/python-tricks/)

### Next Steps
Once you've mastered these fundamentals, you're ready to move to:
- **Phase 2**: [Web Development Foundations](../02-web-foundations/README.md)
- **Object-Oriented Programming**: [Advanced OOP Concepts](./oop.md)
- **File Handling**: [Working with Files](./file-handling.md)

---

## 🎯 Assessment Checklist

Before moving to the next phase, ensure you can:

- [ ] Write Python programs with proper syntax
- [ ] Use all basic data types (int, float, string, bool)
- [ ] Implement control flow (if/else, loops)
- [ ] Create and use functions with different parameter types
- [ ] Handle user input and output
- [ ] Debug simple programs
- [ ] Understand variable scope
- [ ] Use Python's built-in functions (len, type, range, etc.)

**Estimated Time**: 4-6 weeks (10-15 hours per week)

Ready for the next challenge? Let's dive into [Object-Oriented Programming](./oop.md)!