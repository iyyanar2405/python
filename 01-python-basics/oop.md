# Object-Oriented Programming in Python 🏗️

Object-Oriented Programming (OOP) is a programming paradigm that organizes code into classes and objects. This approach makes code more modular, reusable, and easier to maintain.

## 📚 Learning Objectives

By the end of this section, you will:
- ✅ Understand the four pillars of OOP: Encapsulation, Inheritance, Polymorphism, and Abstraction
- ✅ Create classes and objects in Python
- ✅ Implement inheritance hierarchies
- ✅ Use special methods (dunder methods)
- ✅ Apply design patterns and best practices

---

## 🏛️ The Four Pillars of OOP

### 1. Encapsulation
**Definition**: Bundling data and methods that operate on that data within a single unit (class)

### 2. Inheritance
**Definition**: Creating new classes based on existing classes, inheriting their attributes and methods

### 3. Polymorphism
**Definition**: The ability of different objects to respond to the same method call in different ways

### 4. Abstraction
**Definition**: Hiding complex implementation details while exposing only necessary functionality

---

## 🏗️ Chapter 1: Classes and Objects

### 1.1 Basic Class Definition

```python
class Person:
    """A simple Person class"""
    
    # Class attribute (shared by all instances)
    species = "Homo sapiens"
    
    def __init__(self, name, age, email):
        """Constructor method - called when creating new instance"""
        # Instance attributes (unique to each instance)
        self.name = name
        self.age = age
        self.email = email
        self.is_active = True
    
    def introduce(self):
        """Instance method to introduce the person"""
        return f"Hi, I'm {self.name} and I'm {self.age} years old."
    
    def celebrate_birthday(self):
        """Method to increment age"""
        self.age += 1
        return f"Happy birthday! {self.name} is now {self.age}."
    
    def deactivate(self):
        """Method to deactivate person"""
        self.is_active = False
        return f"{self.name} has been deactivated."

# Creating objects (instances)
person1 = Person("Alice", 25, "alice@email.com")
person2 = Person("Bob", 30, "bob@email.com")

# Using objects
print(person1.introduce())           # Hi, I'm Alice and I'm 25 years old.
print(person2.celebrate_birthday())  # Happy birthday! Bob is now 31.
print(Person.species)                # Homo sapiens
```

### 1.2 Class Methods and Static Methods

```python
class MathUtility:
    """A utility class for mathematical operations"""
    
    pi = 3.14159
    
    def __init__(self, name):
        self.name = name
    
    @classmethod
    def get_pi(cls):
        """Class method - works with the class itself"""
        return cls.pi
    
    @staticmethod
    def add(a, b):
        """Static method - doesn't need class or instance"""
        return a + b
    
    @staticmethod
    def calculate_circle_area(radius):
        """Calculate circle area using static method"""
        return MathUtility.pi * radius ** 2

# Using class and static methods
print(MathUtility.get_pi())              # 3.14159
print(MathUtility.add(5, 3))             # 8
print(MathUtility.calculate_circle_area(5))  # 78.53975

# Can also use with instances
math_util = MathUtility("MyMath")
print(math_util.add(10, 20))             # 30
```

### 1.3 Property Decorators

```python
class Temperature:
    """Temperature class with property validation"""
    
    def __init__(self, celsius=0):
        self._celsius = celsius
    
    @property
    def celsius(self):
        """Getter for celsius"""
        return self._celsius
    
    @celsius.setter
    def celsius(self, value):
        """Setter for celsius with validation"""
        if value < -273.15:
            raise ValueError("Temperature cannot be below absolute zero")
        self._celsius = value
    
    @property
    def fahrenheit(self):
        """Calculate and return fahrenheit"""
        return (self._celsius * 9/5) + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        """Set temperature using fahrenheit"""
        self.celsius = (value - 32) * 5/9
    
    @property
    def kelvin(self):
        """Calculate and return kelvin"""
        return self._celsius + 273.15

# Using properties
temp = Temperature(25)
print(f"Celsius: {temp.celsius}")       # 25
print(f"Fahrenheit: {temp.fahrenheit}") # 77.0
print(f"Kelvin: {temp.kelvin}")         # 298.15

# Setting through properties
temp.fahrenheit = 100
print(f"Celsius: {temp.celsius}")       # 37.77777777777778
```

---

## 🧬 Chapter 2: Inheritance

### 2.1 Basic Inheritance

```python
class Animal:
    """Base class for all animals"""
    
    def __init__(self, name, species):
        self.name = name
        self.species = species
        self.is_alive = True
    
    def breathe(self):
        return f"{self.name} is breathing."
    
    def move(self):
        return f"{self.name} is moving."
    
    def __str__(self):
        return f"{self.name} ({self.species})"

class Dog(Animal):
    """Dog class inheriting from Animal"""
    
    def __init__(self, name, breed):
        super().__init__(name, "Canis lupus")  # Call parent constructor
        self.breed = breed
        self.tricks = []
    
    def bark(self):
        return f"{self.name} says Woof!"
    
    def learn_trick(self, trick):
        self.tricks.append(trick)
        return f"{self.name} learned {trick}!"
    
    def move(self):  # Override parent method
        return f"{self.name} runs on four legs."

class Bird(Animal):
    """Bird class inheriting from Animal"""
    
    def __init__(self, name, can_fly=True):
        super().__init__(name, "Aves")
        self.can_fly = can_fly
    
    def move(self):  # Override parent method
        if self.can_fly:
            return f"{self.name} flies through the air."
        else:
            return f"{self.name} walks on the ground."
    
    def chirp(self):
        return f"{self.name} says Tweet!"

# Using inheritance
dog = Dog("Buddy", "Golden Retriever")
bird = Bird("Tweety")
penguin = Bird("Pingu", can_fly=False)

print(dog.breathe())        # Buddy is breathing.
print(dog.bark())           # Buddy says Woof!
print(dog.move())           # Buddy runs on four legs.
print(bird.move())          # Tweety flies through the air.
print(penguin.move())       # Pingu walks on the ground.

# Check inheritance
print(isinstance(dog, Animal))  # True
print(isinstance(dog, Dog))     # True
print(issubclass(Dog, Animal))  # True
```

### 2.2 Multiple Inheritance

```python
class Walker:
    """Mixin for walking behavior"""
    
    def walk(self):
        return "Walking on legs"

class Swimmer:
    """Mixin for swimming behavior"""
    
    def swim(self):
        return "Swimming in water"

class Flyer:
    """Mixin for flying behavior"""
    
    def fly(self):
        return "Flying in the air"

class Duck(Animal, Walker, Swimmer, Flyer):
    """Duck can walk, swim, and fly"""
    
    def __init__(self, name):
        super().__init__(name, "Duck")
    
    def quack(self):
        return f"{self.name} says Quack!"

class Penguin(Animal, Walker, Swimmer):
    """Penguin can walk and swim but not fly"""
    
    def __init__(self, name):
        super().__init__(name, "Penguin")
    
    def slide(self):
        return f"{self.name} slides on ice!"

# Using multiple inheritance
duck = Duck("Donald")
penguin = Penguin("Pingu")

print(duck.walk())      # Walking on legs
print(duck.swim())      # Swimming in water
print(duck.fly())       # Flying in the air
print(duck.quack())     # Donald says Quack!

print(penguin.walk())   # Walking on legs
print(penguin.swim())   # Swimming in water
print(penguin.slide())  # Pingu slides on ice!
# penguin.fly()         # This would cause an AttributeError
```

### 2.3 Abstract Base Classes

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    """Abstract base class for shapes"""
    
    def __init__(self, name):
        self.name = name
    
    @abstractmethod
    def calculate_area(self):
        """Abstract method - must be implemented by subclasses"""
        pass
    
    @abstractmethod
    def calculate_perimeter(self):
        """Abstract method - must be implemented by subclasses"""
        pass
    
    def describe(self):
        """Concrete method available to all subclasses"""
        area = self.calculate_area()
        perimeter = self.calculate_perimeter()
        return f"{self.name}: Area = {area:.2f}, Perimeter = {perimeter:.2f}"

class Rectangle(Shape):
    """Rectangle implementation of Shape"""
    
    def __init__(self, width, height):
        super().__init__("Rectangle")
        self.width = width
        self.height = height
    
    def calculate_area(self):
        return self.width * self.height
    
    def calculate_perimeter(self):
        return 2 * (self.width + self.height)

class Circle(Shape):
    """Circle implementation of Shape"""
    
    def __init__(self, radius):
        super().__init__("Circle")
        self.radius = radius
    
    def calculate_area(self):
        return 3.14159 * self.radius ** 2
    
    def calculate_perimeter(self):
        return 2 * 3.14159 * self.radius

# Using abstract classes
rectangle = Rectangle(5, 3)
circle = Circle(4)

print(rectangle.describe())  # Rectangle: Area = 15.00, Perimeter = 16.00
print(circle.describe())     # Circle: Area = 50.27, Perimeter = 25.13

# shape = Shape("Generic")  # This would raise TypeError
```

---

## 🔄 Chapter 3: Polymorphism

### 3.1 Method Overriding and Polymorphism

```python
class Vehicle:
    """Base vehicle class"""
    
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model
    
    def start(self):
        return "Vehicle is starting..."
    
    def stop(self):
        return "Vehicle is stopping..."
    
    def get_info(self):
        return f"{self.brand} {self.model}"

class Car(Vehicle):
    """Car class with specific implementations"""
    
    def __init__(self, brand, model, doors):
        super().__init__(brand, model)
        self.doors = doors
    
    def start(self):  # Polymorphic method
        return f"Car engine is starting with a roar!"
    
    def honk(self):
        return "Beep beep!"

class Motorcycle(Vehicle):
    """Motorcycle class with specific implementations"""
    
    def __init__(self, brand, model, engine_size):
        super().__init__(brand, model)
        self.engine_size = engine_size
    
    def start(self):  # Polymorphic method
        return f"Motorcycle engine revs up!"
    
    def wheelie(self):
        return "Doing a wheelie!"

class Bicycle(Vehicle):
    """Bicycle class with specific implementations"""
    
    def __init__(self, brand, model, gear_count):
        super().__init__(brand, model)
        self.gear_count = gear_count
    
    def start(self):  # Polymorphic method
        return f"Pedaling to start moving!"

# Demonstrate polymorphism
vehicles = [
    Car("Toyota", "Camry", 4),
    Motorcycle("Harley", "Davidson", 1200),
    Bicycle("Trek", "Mountain", 21)
]

# Same method call, different behavior
for vehicle in vehicles:
    print(f"{vehicle.get_info()}: {vehicle.start()}")

# Output:
# Toyota Camry: Car engine is starting with a roar!
# Harley Davidson: Motorcycle engine revs up!
# Trek Mountain: Pedaling to start moving!
```

### 3.2 Duck Typing

```python
class Dog:
    def speak(self):
        return "Woof!"

class Cat:
    def speak(self):
        return "Meow!"

class Duck:
    def speak(self):
        return "Quack!"

class Robot:
    def speak(self):
        return "Beep boop!"

def make_sound(animal):
    """Function that works with any object that has a speak() method"""
    return animal.speak()

# Duck typing in action - if it walks like a duck and quacks like a duck...
animals = [Dog(), Cat(), Duck(), Robot()]

for animal in animals:
    print(make_sound(animal))

# Output:
# Woof!
# Meow!
# Quack!
# Beep boop!
```

---

## 🎭 Chapter 4: Special Methods (Dunder Methods)

### 4.1 Common Special Methods

```python
class Book:
    """Book class demonstrating special methods"""
    
    def __init__(self, title, author, pages, price):
        self.title = title
        self.author = author
        self.pages = pages
        self.price = price
    
    def __str__(self):
        """String representation for users"""
        return f"{self.title} by {self.author}"
    
    def __repr__(self):
        """String representation for developers"""
        return f"Book('{self.title}', '{self.author}', {self.pages}, {self.price})"
    
    def __len__(self):
        """Return number of pages"""
        return self.pages
    
    def __eq__(self, other):
        """Check if two books are equal"""
        if isinstance(other, Book):
            return (self.title == other.title and 
                   self.author == other.author)
        return False
    
    def __lt__(self, other):
        """Less than comparison by price"""
        if isinstance(other, Book):
            return self.price < other.price
        return NotImplemented
    
    def __add__(self, other):
        """Add two books (combine pages)"""
        if isinstance(other, Book):
            combined_title = f"{self.title} & {other.title}"
            combined_author = f"{self.author}, {other.author}"
            combined_pages = self.pages + other.pages
            combined_price = self.price + other.price
            return Book(combined_title, combined_author, combined_pages, combined_price)
        return NotImplemented
    
    def __getitem__(self, key):
        """Make book subscriptable"""
        attributes = [self.title, self.author, self.pages, self.price]
        return attributes[key]
    
    def __contains__(self, item):
        """Check if item is in book title or author"""
        return item.lower() in self.title.lower() or item.lower() in self.author.lower()

# Using special methods
book1 = Book("Python Programming", "John Doe", 400, 29.99)
book2 = Book("Web Development", "Jane Smith", 350, 34.99)
book3 = Book("Python Programming", "John Doe", 400, 29.99)

print(str(book1))           # Python Programming by John Doe
print(repr(book1))          # Book('Python Programming', 'John Doe', 400, 29.99)
print(len(book1))           # 400
print(book1 == book3)       # True
print(book1 < book2)        # True (29.99 < 34.99)
print("Python" in book1)    # True
print(book1[0])             # Python Programming

combined = book1 + book2
print(combined.title)       # Python Programming & Web Development
```

### 4.2 Context Managers

```python
class FileManager:
    """Custom context manager for file operations"""
    
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode
        self.file = None
    
    def __enter__(self):
        """Enter the context manager"""
        print(f"Opening file: {self.filename}")
        self.file = open(self.filename, self.mode)
        return self.file
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        """Exit the context manager"""
        if self.file:
            print(f"Closing file: {self.filename}")
            self.file.close()
        
        if exc_type is not None:
            print(f"An exception occurred: {exc_val}")
        
        return False  # Don't suppress exceptions

# Using context manager
with FileManager("example.txt", "w") as f:
    f.write("Hello, World!")
    f.write("\nThis is a test file.")

# File is automatically closed after the with block
```

---

## 🏭 Chapter 5: Design Patterns

### 5.1 Singleton Pattern

```python
class DatabaseConnection:
    """Singleton pattern for database connection"""
    
    _instance = None
    _initialized = False
    
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
    
    def __init__(self):
        if not self._initialized:
            self.connection_string = "localhost:5432/mydb"
            self.is_connected = False
            self._initialized = True
    
    def connect(self):
        if not self.is_connected:
            print(f"Connecting to {self.connection_string}")
            self.is_connected = True
        else:
            print("Already connected")
    
    def disconnect(self):
        if self.is_connected:
            print("Disconnecting from database")
            self.is_connected = False
        else:
            print("Not connected")

# Test Singleton
db1 = DatabaseConnection()
db2 = DatabaseConnection()

print(db1 is db2)  # True - same instance
db1.connect()      # Connecting to localhost:5432/mydb
db2.connect()      # Already connected
```

### 5.2 Factory Pattern

```python
class Animal:
    """Base animal class"""
    
    def speak(self):
        pass

class Dog(Animal):
    def speak(self):
        return "Woof!"

class Cat(Animal):
    def speak(self):
        return "Meow!"

class Duck(Animal):
    def speak(self):
        return "Quack!"

class AnimalFactory:
    """Factory for creating animals"""
    
    @staticmethod
    def create_animal(animal_type):
        """Factory method to create animals"""
        animals = {
            'dog': Dog,
            'cat': Cat,
            'duck': Duck
        }
        
        animal_class = animals.get(animal_type.lower())
        if animal_class:
            return animal_class()
        else:
            raise ValueError(f"Unknown animal type: {animal_type}")

# Using factory pattern
factory = AnimalFactory()

dog = factory.create_animal('dog')
cat = factory.create_animal('cat')
duck = factory.create_animal('duck')

print(dog.speak())   # Woof!
print(cat.speak())   # Meow!
print(duck.speak())  # Quack!
```

### 5.3 Observer Pattern

```python
class Subject:
    """Subject (Observable) class"""
    
    def __init__(self):
        self._observers = []
        self._state = None
    
    def attach(self, observer):
        """Add an observer"""
        self._observers.append(observer)
    
    def detach(self, observer):
        """Remove an observer"""
        self._observers.remove(observer)
    
    def notify(self):
        """Notify all observers"""
        for observer in self._observers:
            observer.update(self)
    
    def set_state(self, state):
        """Set state and notify observers"""
        self._state = state
        self.notify()
    
    def get_state(self):
        """Get current state"""
        return self._state

class Observer:
    """Observer interface"""
    
    def update(self, subject):
        pass

class EmailObserver(Observer):
    """Email notification observer"""
    
    def __init__(self, email):
        self.email = email
    
    def update(self, subject):
        print(f"Email to {self.email}: State changed to {subject.get_state()}")

class SMSObserver(Observer):
    """SMS notification observer"""
    
    def __init__(self, phone):
        self.phone = phone
    
    def update(self, subject):
        print(f"SMS to {self.phone}: State changed to {subject.get_state()}")

# Using observer pattern
news_agency = Subject()

email_observer = EmailObserver("user@example.com")
sms_observer = SMSObserver("123-456-7890")

news_agency.attach(email_observer)
news_agency.attach(sms_observer)

news_agency.set_state("Breaking News: Python 4.0 Released!")

# Output:
# Email to user@example.com: State changed to Breaking News: Python 4.0 Released!
# SMS to 123-456-7890: State changed to Breaking News: Python 4.0 Released!
```

---

## 🛠️ Practical Project: Library Management System

Let's build a comprehensive library management system that demonstrates all OOP concepts:

```python
from datetime import datetime, timedelta
from abc import ABC, abstractmethod
import json

class LibraryItem(ABC):
    """Abstract base class for all library items"""
    
    def __init__(self, item_id, title, author, publication_year):
        self.item_id = item_id
        self.title = title
        self.author = author
        self.publication_year = publication_year
        self.is_available = True
        self.borrowed_by = None
        self.due_date = None
    
    @abstractmethod
    def get_item_type(self):
        """Return the type of library item"""
        pass
    
    @abstractmethod
    def get_loan_period(self):
        """Return loan period in days"""
        pass
    
    def borrow(self, member):
        """Borrow this item"""
        if not self.is_available:
            return False, "Item is not available"
        
        self.is_available = False
        self.borrowed_by = member
        self.due_date = datetime.now() + timedelta(days=self.get_loan_period())
        return True, f"Item borrowed successfully. Due date: {self.due_date.strftime('%Y-%m-%d')}"
    
    def return_item(self):
        """Return this item"""
        if self.is_available:
            return False, "Item is not borrowed"
        
        was_overdue = datetime.now() > self.due_date
        self.is_available = True
        self.borrowed_by = None
        self.due_date = None
        
        if was_overdue:
            return True, "Item returned successfully (was overdue)"
        else:
            return True, "Item returned successfully"
    
    def __str__(self):
        status = "Available" if self.is_available else f"Borrowed by {self.borrowed_by}"
        return f"{self.get_item_type()}: {self.title} by {self.author} ({self.publication_year}) - {status}"

class Book(LibraryItem):
    """Book class"""
    
    def __init__(self, item_id, title, author, publication_year, pages, isbn):
        super().__init__(item_id, title, author, publication_year)
        self.pages = pages
        self.isbn = isbn
    
    def get_item_type(self):
        return "Book"
    
    def get_loan_period(self):
        return 14  # 2 weeks

class DVD(LibraryItem):
    """DVD class"""
    
    def __init__(self, item_id, title, director, publication_year, duration, rating):
        super().__init__(item_id, title, director, publication_year)
        self.duration = duration
        self.rating = rating
    
    def get_item_type(self):
        return "DVD"
    
    def get_loan_period(self):
        return 7  # 1 week

class Magazine(LibraryItem):
    """Magazine class"""
    
    def __init__(self, item_id, title, publisher, publication_year, issue_number):
        super().__init__(item_id, title, publisher, publication_year)
        self.issue_number = issue_number
    
    def get_item_type(self):
        return "Magazine"
    
    def get_loan_period(self):
        return 3  # 3 days

class Member:
    """Library member class"""
    
    def __init__(self, member_id, name, email, phone):
        self.member_id = member_id
        self.name = name
        self.email = email
        self.phone = phone
        self.borrowed_items = []
        self.registration_date = datetime.now()
    
    def get_borrowed_count(self):
        """Get number of currently borrowed items"""
        return len(self.borrowed_items)
    
    def can_borrow(self, max_items=3):
        """Check if member can borrow more items"""
        return self.get_borrowed_count() < max_items
    
    def borrow_item(self, item):
        """Borrow an item"""
        if not self.can_borrow():
            return False, "Maximum borrowing limit reached"
        
        success, message = item.borrow(self.name)
        if success:
            self.borrowed_items.append(item.item_id)
        
        return success, message
    
    def return_item(self, item):
        """Return an item"""
        if item.item_id not in self.borrowed_items:
            return False, "Item not borrowed by this member"
        
        success, message = item.return_item()
        if success:
            self.borrowed_items.remove(item.item_id)
        
        return success, message
    
    def __str__(self):
        return f"Member: {self.name} (ID: {self.member_id}) - {self.get_borrowed_count()} items borrowed"

class Library:
    """Main library management class"""
    
    def __init__(self, name):
        self.name = name
        self.items = {}
        self.members = {}
        self.next_item_id = 1
        self.next_member_id = 1
    
    def add_item(self, item):
        """Add an item to the library"""
        self.items[item.item_id] = item
        return f"Added {item.get_item_type()}: {item.title}"
    
    def remove_item(self, item_id):
        """Remove an item from the library"""
        if item_id in self.items:
            item = self.items[item_id]
            if not item.is_available:
                return False, "Cannot remove borrowed item"
            
            del self.items[item_id]
            return True, "Item removed successfully"
        
        return False, "Item not found"
    
    def register_member(self, name, email, phone):
        """Register a new member"""
        member = Member(self.next_member_id, name, email, phone)
        self.members[self.next_member_id] = member
        self.next_member_id += 1
        return member
    
    def find_items(self, search_term):
        """Find items by title or author"""
        results = []
        search_term = search_term.lower()
        
        for item in self.items.values():
            if (search_term in item.title.lower() or 
                search_term in item.author.lower()):
                results.append(item)
        
        return results
    
    def get_overdue_items(self):
        """Get all overdue items"""
        overdue = []
        current_time = datetime.now()
        
        for item in self.items.values():
            if not item.is_available and item.due_date < current_time:
                overdue.append(item)
        
        return overdue
    
    def generate_report(self):
        """Generate library statistics report"""
        total_items = len(self.items)
        available_items = sum(1 for item in self.items.values() if item.is_available)
        borrowed_items = total_items - available_items
        total_members = len(self.members)
        overdue_items = len(self.get_overdue_items())
        
        report = f"""
Library Report for {self.name}
{'='*40}
Total Items: {total_items}
Available Items: {available_items}
Borrowed Items: {borrowed_items}
Total Members: {total_members}
Overdue Items: {overdue_items}

Items by Type:
"""
        
        item_types = {}
        for item in self.items.values():
            item_type = item.get_item_type()
            item_types[item_type] = item_types.get(item_type, 0) + 1
        
        for item_type, count in item_types.items():
            report += f"  {item_type}: {count}\n"
        
        return report
    
    def save_to_file(self, filename):
        """Save library data to JSON file"""
        data = {
            'name': self.name,
            'items': {},
            'members': {},
            'next_item_id': self.next_item_id,
            'next_member_id': self.next_member_id
        }
        
        # Serialize items
        for item_id, item in self.items.items():
            item_data = {
                'type': item.get_item_type(),
                'title': item.title,
                'author': item.author,
                'publication_year': item.publication_year,
                'is_available': item.is_available,
                'borrowed_by': item.borrowed_by,
                'due_date': item.due_date.isoformat() if item.due_date else None
            }
            
            if isinstance(item, Book):
                item_data.update({'pages': item.pages, 'isbn': item.isbn})
            elif isinstance(item, DVD):
                item_data.update({'duration': item.duration, 'rating': item.rating})
            elif isinstance(item, Magazine):
                item_data.update({'issue_number': item.issue_number})
            
            data['items'][str(item_id)] = item_data
        
        # Serialize members
        for member_id, member in self.members.items():
            data['members'][str(member_id)] = {
                'name': member.name,
                'email': member.email,
                'phone': member.phone,
                'borrowed_items': member.borrowed_items,
                'registration_date': member.registration_date.isoformat()
            }
        
        with open(filename, 'w') as f:
            json.dump(data, f, indent=2)
        
        return f"Library data saved to {filename}"

# Example usage and testing
def main():
    """Main function to demonstrate the library system"""
    
    # Create library
    library = Library("City Central Library")
    
    # Add items
    book1 = Book(1, "Python Programming", "John Doe", 2023, 400, "978-0123456789")
    book2 = Book(2, "Web Development", "Jane Smith", 2022, 350, "978-0987654321")
    dvd1 = DVD(3, "The Matrix", "Wachowski Sisters", 1999, 136, "R")
    magazine1 = Magazine(4, "Tech Today", "Tech Publications", 2024, 15)
    
    library.add_item(book1)
    library.add_item(book2)
    library.add_item(dvd1)
    library.add_item(magazine1)
    
    # Register members
    member1 = library.register_member("Alice Johnson", "alice@email.com", "123-456-7890")
    member2 = library.register_member("Bob Wilson", "bob@email.com", "098-765-4321")
    
    print("=== Library Management System Demo ===\n")
    
    # Demonstrate borrowing
    print("--- Borrowing Items ---")
    success, message = member1.borrow_item(book1)
    print(f"{member1.name} borrowing book: {message}")
    
    success, message = member2.borrow_item(dvd1)
    print(f"{member2.name} borrowing DVD: {message}")
    
    # Show library status
    print(f"\n--- Library Status ---")
    for item in library.items.values():
        print(item)
    
    print(f"\n--- Members ---")
    for member in library.members.values():
        print(member)
    
    # Generate report
    print(f"\n--- Library Report ---")
    print(library.generate_report())
    
    # Search functionality
    print("--- Search Results for 'Python' ---")
    results = library.find_items("Python")
    for item in results:
        print(item)
    
    # Return items
    print(f"\n--- Returning Items ---")
    success, message = member1.return_item(book1)
    print(f"{member1.name} returning book: {message}")
    
    # Final status
    print(f"\n--- Final Library Status ---")
    for item in library.items.values():
        print(item)

if __name__ == "__main__":
    main()
```

---

## 📚 Key Takeaways

### OOP Best Practices

1. **Single Responsibility Principle**: Each class should have one reason to change
2. **Open/Closed Principle**: Classes should be open for extension, closed for modification
3. **Liskov Substitution Principle**: Subclasses should be substitutable for their base classes
4. **Interface Segregation**: Don't force classes to depend on methods they don't use
5. **Dependency Inversion**: Depend on abstractions, not concretions

### When to Use OOP

✅ **Use OOP when:**
- Building complex applications with multiple related components
- You need to model real-world entities
- Code reusability is important
- Multiple developers are working on the same codebase

❌ **Avoid OOP when:**
- Building simple scripts or utilities
- Performance is critical and overhead matters
- The problem domain doesn't naturally map to objects

---

## 🎯 Practice Exercises

1. **Banking System**: Create classes for `Account`, `SavingsAccount`, `CheckingAccount`, and `Bank`
2. **Game Development**: Build a simple RPG with `Character`, `Player`, `Enemy`, `Weapon`, and `Game` classes
3. **E-commerce Platform**: Design `Product`, `Customer`, `Order`, `ShoppingCart`, and `Store` classes
4. **School Management**: Create `Student`, `Teacher`, `Course`, `Grade`, and `School` classes

---

## 🚀 Next Steps

Now that you've mastered OOP in Python, you're ready to:
- Learn about [File Handling and Error Management](./file-handling.md)
- Explore [Python Libraries and Modules](./libraries.md)
- Move to [Phase 2: Web Development Foundations](../02-web-foundations/README.md)

Keep practicing these concepts - they form the foundation of professional Python development!