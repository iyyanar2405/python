# Phase 3: Backend Development with Flask 🌐

Welcome to the world of web development with Flask! This phase will teach you how to build robust, scalable backend applications and REST APIs using Python's most popular micro-framework.

## 📚 Learning Objectives

By the end of this phase, you will:
- ✅ Master Flask fundamentals and routing
- ✅ Build complete REST APIs with CRUD operations
- ✅ Implement authentication and authorization
- ✅ Work with databases using SQLAlchemy
- ✅ Handle file uploads and static content
- ✅ Deploy Flask applications to production

## 📖 Curriculum Overview

### Week 1-2: Flask Fundamentals
1. **Flask Setup & Hello World** (Day 1-2)
2. **Routing & URL Building** (Day 3-5)
3. **Templates with Jinja2** (Day 6-8)
4. **Request Handling & Forms** (Day 9-12)
5. **Sessions & Cookies** (Day 13-14)

### Week 3-4: Building REST APIs
1. **RESTful Design Principles** (Day 15-17)
2. **JSON APIs & Serialization** (Day 18-20)
3. **HTTP Methods & Status Codes** (Day 21-23)
4. **Error Handling & Validation** (Day 24-26)
5. **API Documentation** (Day 27-28)

### Week 5-6: Advanced Features
1. **Authentication & JWT** (Day 29-32)
2. **Database Integration** (Day 33-36)
3. **File Uploads & Processing** (Day 37-39)
4. **Background Tasks** (Day 40-42)

### Week 7-8: Production & Deployment
1. **Configuration Management** (Day 43-45)
2. **Logging & Monitoring** (Day 46-48)
3. **Testing Flask Applications** (Day 49-52)
4. **Deployment Strategies** (Day 53-56)

---

## 🚀 Chapter 1: Flask Fundamentals

### 1.1 Installation and Setup

```bash
# Create virtual environment
python -m venv flask_env
flask_env\Scripts\activate  # Windows
# source flask_env/bin/activate  # macOS/Linux

# Install Flask and dependencies
pip install Flask Flask-SQLAlchemy Flask-JWT-Extended Flask-CORS
pip install python-dotenv requests pytest

# Create requirements.txt
pip freeze > requirements.txt
```

### 1.2 Your First Flask Application

Create `app.py`:

```python
from flask import Flask, request, jsonify, render_template
import os

# Create Flask application
app = Flask(__name__)

# Configuration
app.config['SECRET_KEY'] = 'your-secret-key-change-in-production'
app.config['DEBUG'] = True

@app.route('/')
def home():
    """Home page"""
    return render_template('index.html', title='Welcome to Flask')

@app.route('/api/hello')
def api_hello():
    """Simple API endpoint"""
    return jsonify({
        'message': 'Hello, World!',
        'status': 'success'
    })

@app.route('/api/user/<int:user_id>')
def get_user(user_id):
    """Get user by ID"""
    return jsonify({
        'user_id': user_id,
        'name': f'User {user_id}',
        'status': 'active'
    })

@app.route('/api/users', methods=['GET', 'POST'])
def handle_users():
    """Handle users - GET to list, POST to create"""
    if request.method == 'GET':
        return jsonify({
            'users': [
                {'id': 1, 'name': 'Alice', 'email': 'alice@example.com'},
                {'id': 2, 'name': 'Bob', 'email': 'bob@example.com'}
            ]
        })
    
    elif request.method == 'POST':
        data = request.get_json()
        return jsonify({
            'message': 'User created successfully',
            'user': data
        }), 201

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

Create `templates/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ title }}</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        .api-link { color: #007bff; text-decoration: none; }
        .api-link:hover { text-decoration: underline; }
    </style>
</head>
<body>
    <h1>{{ title }}</h1>
    <p>Your Flask application is running successfully!</p>
    
    <h2>Available API Endpoints:</h2>
    <ul>
        <li><a href="/api/hello" class="api-link">/api/hello</a> - Simple greeting</li>
        <li><a href="/api/user/1" class="api-link">/api/user/1</a> - Get user by ID</li>
        <li><a href="/api/users" class="api-link">/api/users</a> - List users</li>
    </ul>
</body>
</html>
```

### 1.3 Advanced Routing

```python
from flask import Flask, request, jsonify, abort
from werkzeug.routing import ValidationError
import re

app = Flask(__name__)

# Custom URL converter
class EmailConverter:
    """Custom converter for email validation"""
    regex = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    
    def to_python(self, value):
        if re.match(self.regex, value):
            return value
        raise ValidationError()
    
    def to_url(self, value):
        return value

app.url_map.converters['email'] = EmailConverter

# Route with multiple HTTP methods
@app.route('/api/items/<int:item_id>', methods=['GET', 'PUT', 'DELETE'])
def handle_item(item_id):
    """Handle individual item operations"""
    if request.method == 'GET':
        return jsonify({'id': item_id, 'name': f'Item {item_id}'})
    
    elif request.method == 'PUT':
        data = request.get_json()
        return jsonify({'message': 'Item updated', 'data': data})
    
    elif request.method == 'DELETE':
        return jsonify({'message': 'Item deleted'}), 204

# Route with custom converter
@app.route('/api/user/email/<email:user_email>')
def get_user_by_email(user_email):
    """Get user by email"""
    return jsonify({
        'email': user_email,
        'message': 'User found'
    })

# Route with query parameters
@app.route('/api/search')
def search():
    """Search with query parameters"""
    query = request.args.get('q', '')
    page = request.args.get('page', 1, type=int)
    per_page = request.args.get('per_page', 10, type=int)
    
    if not query:
        abort(400, 'Query parameter "q" is required')
    
    return jsonify({
        'query': query,
        'page': page,
        'per_page': per_page,
        'results': [f'Result {i}' for i in range(1, 6)]
    })

# Error handlers
@app.errorhandler(404)
def not_found(error):
    """Handle 404 errors"""
    return jsonify({'error': 'Resource not found'}), 404

@app.errorhandler(400)
def bad_request(error):
    """Handle 400 errors"""
    return jsonify({'error': str(error.description)}), 400
```

### 1.4 Request Handling and Validation

```python
from flask import Flask, request, jsonify
from functools import wraps
import json

app = Flask(__name__)

def validate_json(*expected_fields):
    """Decorator to validate JSON request data"""
    def decorator(f):
        @wraps(f)
        def decorated_function(*args, **kwargs):
            if not request.is_json:
                return jsonify({'error': 'Request must be JSON'}), 400
            
            data = request.get_json()
            if not data:
                return jsonify({'error': 'Invalid JSON'}), 400
            
            missing_fields = [field for field in expected_fields if field not in data]
            if missing_fields:
                return jsonify({
                    'error': f'Missing required fields: {", ".join(missing_fields)}'
                }), 400
            
            return f(*args, **kwargs)
        return decorated_function
    return decorator

@app.route('/api/login', methods=['POST'])
@validate_json('email', 'password')
def login():
    """User login endpoint"""
    data = request.get_json()
    email = data['email']
    password = data['password']
    
    # Simple validation (in real app, use proper authentication)
    if '@' not in email:
        return jsonify({'error': 'Invalid email format'}), 400
    
    if len(password) < 6:
        return jsonify({'error': 'Password must be at least 6 characters'}), 400
    
    return jsonify({
        'message': 'Login successful',
        'user': {'email': email, 'id': 1}
    })

@app.route('/api/upload', methods=['POST'])
def upload_file():
    """Handle file upload"""
    if 'file' not in request.files:
        return jsonify({'error': 'No file provided'}), 400
    
    file = request.files['file']
    if file.filename == '':
        return jsonify({'error': 'No file selected'}), 400
    
    # Validate file type
    allowed_extensions = {'txt', 'pdf', 'png', 'jpg', 'jpeg', 'gif'}
    if not ('.' in file.filename and 
            file.filename.rsplit('.', 1)[1].lower() in allowed_extensions):
        return jsonify({'error': 'File type not allowed'}), 400
    
    # In real app, save file to disk or cloud storage
    filename = file.filename
    return jsonify({
        'message': 'File uploaded successfully',
        'filename': filename,
        'size': len(file.read())
    })

@app.route('/api/data', methods=['POST'])
def process_data():
    """Process different types of request data"""
    content_type = request.content_type
    
    if content_type == 'application/json':
        data = request.get_json()
        return jsonify({'received': data, 'type': 'JSON'})
    
    elif content_type == 'application/x-www-form-urlencoded':
        data = request.form.to_dict()
        return jsonify({'received': data, 'type': 'Form'})
    
    elif content_type.startswith('multipart/form-data'):
        data = {
            'form_data': request.form.to_dict(),
            'files': list(request.files.keys())
        }
        return jsonify({'received': data, 'type': 'Multipart'})
    
    else:
        return jsonify({'error': 'Unsupported content type'}), 400
```

---

## 🔌 Chapter 2: Building REST APIs

### 2.1 RESTful API Design

```python
from flask import Flask, request, jsonify
from datetime import datetime
import uuid

app = Flask(__name__)

# In-memory storage (use database in production)
tasks = {}

class Task:
    """Task model"""
    def __init__(self, title, description=None, priority='medium'):
        self.id = str(uuid.uuid4())
        self.title = title
        self.description = description
        self.priority = priority
        self.completed = False
        self.created_at = datetime.utcnow().isoformat()
        self.updated_at = self.created_at
    
    def to_dict(self):
        return {
            'id': self.id,
            'title': self.title,
            'description': self.description,
            'priority': self.priority,
            'completed': self.completed,
            'created_at': self.created_at,
            'updated_at': self.updated_at
        }
    
    def update(self, **kwargs):
        for key, value in kwargs.items():
            if hasattr(self, key):
                setattr(self, key, value)
        self.updated_at = datetime.utcnow().isoformat()

# GET /api/tasks - List all tasks
@app.route('/api/tasks', methods=['GET'])
def get_tasks():
    """Get all tasks with optional filtering"""
    completed = request.args.get('completed')
    priority = request.args.get('priority')
    
    filtered_tasks = list(tasks.values())
    
    # Apply filters
    if completed is not None:
        is_completed = completed.lower() == 'true'
        filtered_tasks = [t for t in filtered_tasks if t.completed == is_completed]
    
    if priority:
        filtered_tasks = [t for t in filtered_tasks if t.priority == priority]
    
    return jsonify({
        'tasks': [task.to_dict() for task in filtered_tasks],
        'count': len(filtered_tasks)
    })

# POST /api/tasks - Create new task
@app.route('/api/tasks', methods=['POST'])
def create_task():
    """Create a new task"""
    if not request.is_json:
        return jsonify({'error': 'Request must be JSON'}), 400
    
    data = request.get_json()
    
    # Validate required fields
    if not data.get('title'):
        return jsonify({'error': 'Title is required'}), 400
    
    # Validate priority
    valid_priorities = ['low', 'medium', 'high']
    priority = data.get('priority', 'medium')
    if priority not in valid_priorities:
        return jsonify({'error': f'Priority must be one of: {valid_priorities}'}), 400
    
    # Create task
    task = Task(
        title=data['title'],
        description=data.get('description'),
        priority=priority
    )
    
    tasks[task.id] = task
    
    return jsonify({
        'message': 'Task created successfully',
        'task': task.to_dict()
    }), 201

# GET /api/tasks/<task_id> - Get specific task
@app.route('/api/tasks/<task_id>', methods=['GET'])
def get_task(task_id):
    """Get a specific task by ID"""
    if task_id not in tasks:
        return jsonify({'error': 'Task not found'}), 404
    
    return jsonify({'task': tasks[task_id].to_dict()})

# PUT /api/tasks/<task_id> - Update specific task
@app.route('/api/tasks/<task_id>', methods=['PUT'])
def update_task(task_id):
    """Update a specific task"""
    if task_id not in tasks:
        return jsonify({'error': 'Task not found'}), 404
    
    if not request.is_json:
        return jsonify({'error': 'Request must be JSON'}), 400
    
    data = request.get_json()
    task = tasks[task_id]
    
    # Update allowed fields
    allowed_fields = ['title', 'description', 'priority', 'completed']
    updates = {k: v for k, v in data.items() if k in allowed_fields}
    
    # Validate priority if provided
    if 'priority' in updates:
        valid_priorities = ['low', 'medium', 'high']
        if updates['priority'] not in valid_priorities:
            return jsonify({'error': f'Priority must be one of: {valid_priorities}'}), 400
    
    # Apply updates
    task.update(**updates)
    
    return jsonify({
        'message': 'Task updated successfully',
        'task': task.to_dict()
    })

# DELETE /api/tasks/<task_id> - Delete specific task
@app.route('/api/tasks/<task_id>', methods=['DELETE'])
def delete_task(task_id):
    """Delete a specific task"""
    if task_id not in tasks:
        return jsonify({'error': 'Task not found'}), 404
    
    deleted_task = tasks.pop(task_id)
    
    return jsonify({
        'message': 'Task deleted successfully',
        'task': deleted_task.to_dict()
    })

# PATCH /api/tasks/<task_id>/complete - Mark task as complete
@app.route('/api/tasks/<task_id>/complete', methods=['PATCH'])
def complete_task(task_id):
    """Mark a task as completed"""
    if task_id not in tasks:
        return jsonify({'error': 'Task not found'}), 404
    
    task = tasks[task_id]
    task.update(completed=True)
    
    return jsonify({
        'message': 'Task marked as completed',
        'task': task.to_dict()
    })
```

### 2.2 API Middleware and Cross-Cutting Concerns

```python
from flask import Flask, request, jsonify, g
from flask_cors import CORS
import time
import logging
from functools import wraps

app = Flask(__name__)
CORS(app)  # Enable CORS for all routes

# Configure logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Middleware for request timing
@app.before_request
def before_request():
    """Before each request"""
    g.start_time = time.time()
    
    # Log request details
    logger.info(f"{request.method} {request.url} - {request.remote_addr}")

@app.after_request
def after_request(response):
    """After each request"""
    if hasattr(g, 'start_time'):
        duration = time.time() - g.start_time
        response.headers['X-Response-Time'] = f"{duration:.3f}s"
        logger.info(f"Response: {response.status_code} - Duration: {duration:.3f}s")
    
    return response

# Rate limiting decorator
def rate_limit(max_requests=10, window=60):
    """Simple rate limiting decorator"""
    from collections import defaultdict
    import time
    
    requests = defaultdict(list)
    
    def decorator(f):
        @wraps(f)
        def decorated_function(*args, **kwargs):
            client_ip = request.remote_addr
            current_time = time.time()
            
            # Clean old requests
            requests[client_ip] = [
                req_time for req_time in requests[client_ip] 
                if current_time - req_time < window
            ]
            
            # Check rate limit
            if len(requests[client_ip]) >= max_requests:
                return jsonify({
                    'error': 'Rate limit exceeded',
                    'retry_after': window
                }), 429
            
            # Add current request
            requests[client_ip].append(current_time)
            
            return f(*args, **kwargs)
        return decorated_function
    return decorator

# Authentication decorator
def require_auth(f):
    """Simple authentication decorator"""
    @wraps(f)
    def decorated_function(*args, **kwargs):
        auth_header = request.headers.get('Authorization')
        
        if not auth_header:
            return jsonify({'error': 'Authorization header missing'}), 401
        
        try:
            auth_type, token = auth_header.split(' ', 1)
            if auth_type.lower() != 'bearer':
                raise ValueError('Invalid auth type')
            
            # Simple token validation (use JWT in production)
            if token != 'valid-token-123':
                return jsonify({'error': 'Invalid token'}), 401
            
            # Store user info in g for use in the route
            g.user = {'id': 1, 'email': 'user@example.com'}
            
        except ValueError:
            return jsonify({'error': 'Invalid authorization header format'}), 401
        
        return f(*args, **kwargs)
    return decorated_function

# Protected route example
@app.route('/api/protected', methods=['GET'])
@require_auth
@rate_limit(max_requests=5, window=60)
def protected_route():
    """Protected route requiring authentication"""
    return jsonify({
        'message': 'Access granted to protected resource',
        'user': g.user
    })

# Health check endpoint
@app.route('/api/health', methods=['GET'])
def health_check():
    """Health check endpoint"""
    return jsonify({
        'status': 'healthy',
        'timestamp': time.time(),
        'version': '1.0.0'
    })
```

### 2.3 Error Handling and Validation

```python
from flask import Flask, request, jsonify
from marshmallow import Schema, fields, validate, ValidationError
from werkzeug.exceptions import BadRequest

app = Flask(__name__)

# Marshmallow schemas for validation
class TaskSchema(Schema):
    """Schema for task validation"""
    title = fields.Str(required=True, validate=validate.Length(min=1, max=100))
    description = fields.Str(validate=validate.Length(max=500))
    priority = fields.Str(validate=validate.OneOf(['low', 'medium', 'high']))
    completed = fields.Bool()

class UserSchema(Schema):
    """Schema for user validation"""
    name = fields.Str(required=True, validate=validate.Length(min=1, max=50))
    email = fields.Email(required=True)
    age = fields.Int(validate=validate.Range(min=1, max=120))
    password = fields.Str(required=True, validate=validate.Length(min=6))

# Custom exception classes
class ValidationException(Exception):
    """Custom validation exception"""
    def __init__(self, message, errors=None):
        self.message = message
        self.errors = errors or {}

class BusinessLogicException(Exception):
    """Custom business logic exception"""
    def __init__(self, message, code=None):
        self.message = message
        self.code = code

# Global error handlers
@app.errorhandler(ValidationError)
def handle_validation_error(e):
    """Handle Marshmallow validation errors"""
    return jsonify({
        'error': 'Validation failed',
        'details': e.messages
    }), 400

@app.errorhandler(ValidationException)
def handle_custom_validation_error(e):
    """Handle custom validation errors"""
    return jsonify({
        'error': e.message,
        'details': e.errors
    }), 400

@app.errorhandler(BusinessLogicException)
def handle_business_logic_error(e):
    """Handle business logic errors"""
    return jsonify({
        'error': e.message,
        'code': e.code
    }), 422

@app.errorhandler(500)
def handle_internal_error(e):
    """Handle internal server errors"""
    logger.error(f"Internal server error: {str(e)}")
    return jsonify({
        'error': 'Internal server error',
        'message': 'An unexpected error occurred'
    }), 500

# Validation helper function
def validate_json(schema_class):
    """Decorator for JSON validation using Marshmallow"""
    def decorator(f):
        @wraps(f)
        def decorated_function(*args, **kwargs):
            try:
                schema = schema_class()
                data = schema.load(request.get_json() or {})
                request.validated_data = data
                return f(*args, **kwargs)
            except ValidationError as e:
                raise e
        return decorated_function
    return decorator

# Routes with validation
@app.route('/api/tasks', methods=['POST'])
@validate_json(TaskSchema)
def create_task_validated():
    """Create task with validation"""
    data = request.validated_data
    
    # Business logic validation
    if data.get('priority') == 'high' and not data.get('description'):
        raise BusinessLogicException(
            "High priority tasks must have a description",
            code="MISSING_DESCRIPTION"
        )
    
    # Create task logic here...
    return jsonify({
        'message': 'Task created successfully',
        'data': data
    }), 201

@app.route('/api/users', methods=['POST'])
@validate_json(UserSchema)
def create_user_validated():
    """Create user with validation"""
    data = request.validated_data
    
    # Check if user already exists (business logic)
    existing_emails = ['admin@example.com', 'test@example.com']
    if data['email'] in existing_emails:
        raise BusinessLogicException(
            "User with this email already exists",
            code="EMAIL_EXISTS"
        )
    
    return jsonify({
        'message': 'User created successfully',
        'user': {
            'name': data['name'],
            'email': data['email'],
            'age': data.get('age')
        }
    }), 201

# Custom validation endpoint
@app.route('/api/validate-email', methods=['POST'])
def validate_email_endpoint():
    """Custom email validation endpoint"""
    data = request.get_json()
    
    if not data or 'email' not in data:
        raise ValidationException("Email is required", {'email': ['Missing data for required field.']})
    
    email = data['email']
    
    # Custom email validation logic
    if '@' not in email:
        raise ValidationException("Invalid email format")
    
    domain = email.split('@')[1]
    blocked_domains = ['spam.com', 'fake.com']
    
    if domain in blocked_domains:
        raise BusinessLogicException(
            f"Email domain {domain} is not allowed",
            code="BLOCKED_DOMAIN"
        )
    
    return jsonify({
        'message': 'Email is valid',
        'email': email
    })
```

---

## 🔐 Chapter 3: Authentication and Authorization

### 3.1 JWT Authentication

```python
from flask import Flask, request, jsonify, g
from flask_jwt_extended import JWTManager, create_access_token, jwt_required, get_jwt_identity
import bcrypt
from datetime import timedelta

app = Flask(__name__)

# JWT Configuration
app.config['JWT_SECRET_KEY'] = 'your-jwt-secret-key-change-in-production'
app.config['JWT_ACCESS_TOKEN_EXPIRES'] = timedelta(hours=1)
jwt = JWTManager(app)

# In-memory user storage (use database in production)
users = {
    1: {
        'id': 1,
        'email': 'admin@example.com',
        'password_hash': bcrypt.hashpw('admin123'.encode('utf-8'), bcrypt.gensalt()),
        'role': 'admin',
        'is_active': True
    },
    2: {
        'id': 2,
        'email': 'user@example.com',
        'password_hash': bcrypt.hashpw('user123'.encode('utf-8'), bcrypt.gensalt()),
        'role': 'user',
        'is_active': True
    }
}

def find_user_by_email(email):
    """Find user by email"""
    for user in users.values():
        if user['email'] == email:
            return user
    return None

def verify_password(password, password_hash):
    """Verify password against hash"""
    return bcrypt.checkpw(password.encode('utf-8'), password_hash)

@app.route('/api/auth/login', methods=['POST'])
def login():
    """User login endpoint"""
    if not request.is_json:
        return jsonify({'error': 'Request must be JSON'}), 400
    
    data = request.get_json()
    email = data.get('email')
    password = data.get('password')
    
    if not email or not password:
        return jsonify({'error': 'Email and password are required'}), 400
    
    user = find_user_by_email(email)
    if not user or not verify_password(password, user['password_hash']):
        return jsonify({'error': 'Invalid credentials'}), 401
    
    if not user['is_active']:
        return jsonify({'error': 'Account is deactivated'}), 401
    
    # Create access token with user info
    additional_claims = {
        'role': user['role'],
        'email': user['email']
    }
    access_token = create_access_token(
        identity=user['id'],
        additional_claims=additional_claims
    )
    
    return jsonify({
        'access_token': access_token,
        'user': {
            'id': user['id'],
            'email': user['email'],
            'role': user['role']
        }
    })

@app.route('/api/auth/register', methods=['POST'])
def register():
    """User registration endpoint"""
    if not request.is_json:
        return jsonify({'error': 'Request must be JSON'}), 400
    
    data = request.get_json()
    email = data.get('email')
    password = data.get('password')
    
    if not email or not password:
        return jsonify({'error': 'Email and password are required'}), 400
    
    if len(password) < 6:
        return jsonify({'error': 'Password must be at least 6 characters'}), 400
    
    if find_user_by_email(email):
        return jsonify({'error': 'User already exists'}), 409
    
    # Create new user
    user_id = max(users.keys()) + 1 if users else 1
    password_hash = bcrypt.hashpw(password.encode('utf-8'), bcrypt.gensalt())
    
    users[user_id] = {
        'id': user_id,
        'email': email,
        'password_hash': password_hash,
        'role': 'user',
        'is_active': True
    }
    
    return jsonify({
        'message': 'User registered successfully',
        'user': {
            'id': user_id,
            'email': email,
            'role': 'user'
        }
    }), 201

@app.route('/api/auth/profile', methods=['GET'])
@jwt_required()
def get_profile():
    """Get current user profile"""
    user_id = get_jwt_identity()
    user = users.get(user_id)
    
    if not user:
        return jsonify({'error': 'User not found'}), 404
    
    return jsonify({
        'user': {
            'id': user['id'],
            'email': user['email'],
            'role': user['role'],
            'is_active': user['is_active']
        }
    })

# Role-based authorization decorator
def require_role(required_role):
    """Decorator to require specific role"""
    def decorator(f):
        @wraps(f)
        @jwt_required()
        def decorated_function(*args, **kwargs):
            from flask_jwt_extended import get_jwt
            
            claims = get_jwt()
            user_role = claims.get('role')
            
            if user_role != required_role and user_role != 'admin':
                return jsonify({'error': 'Insufficient permissions'}), 403
            
            return f(*args, **kwargs)
        return decorated_function
    return decorator

@app.route('/api/admin/users', methods=['GET'])
@require_role('admin')
def admin_get_users():
    """Admin endpoint to get all users"""
    return jsonify({
        'users': [
            {
                'id': user['id'],
                'email': user['email'],
                'role': user['role'],
                'is_active': user['is_active']
            }
            for user in users.values()
        ]
    })

@app.route('/api/admin/users/<int:user_id>/deactivate', methods=['PATCH'])
@require_role('admin')
def admin_deactivate_user(user_id):
    """Admin endpoint to deactivate user"""
    if user_id not in users:
        return jsonify({'error': 'User not found'}), 404
    
    users[user_id]['is_active'] = False
    
    return jsonify({
        'message': 'User deactivated successfully',
        'user_id': user_id
    })

# JWT error handlers
@jwt.expired_token_loader
def expired_token_callback(jwt_header, jwt_payload):
    return jsonify({'error': 'Token has expired'}), 401

@jwt.invalid_token_loader
def invalid_token_callback(error):
    return jsonify({'error': 'Invalid token'}), 401

@jwt.unauthorized_loader
def missing_token_callback(error):
    return jsonify({'error': 'Authorization token is required'}), 401
```

### 3.2 Session-Based Authentication

```python
from flask import Flask, request, jsonify, session
from functools import wraps
import os
from datetime import timedelta

app = Flask(__name__)

# Session configuration
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', 'your-secret-key')
app.config['SESSION_TYPE'] = 'filesystem'
app.config['PERMANENT_SESSION_LIFETIME'] = timedelta(minutes=30)

def login_required(f):
    """Decorator for routes that require login"""
    @wraps(f)
    def decorated_function(*args, **kwargs):
        if 'user_id' not in session:
            return jsonify({'error': 'Login required'}), 401
        return f(*args, **kwargs)
    return decorated_function

@app.route('/api/session/login', methods=['POST'])
def session_login():
    """Session-based login"""
    data = request.get_json()
    email = data.get('email')
    password = data.get('password')
    
    # Validate credentials (simplified)
    user = find_user_by_email(email)
    if user and verify_password(password, user['password_hash']):
        session['user_id'] = user['id']
        session['user_email'] = user['email']
        session['user_role'] = user['role']
        session.permanent = True
        
        return jsonify({
            'message': 'Login successful',
            'user': {
                'id': user['id'],
                'email': user['email'],
                'role': user['role']
            }
        })
    
    return jsonify({'error': 'Invalid credentials'}), 401

@app.route('/api/session/logout', methods=['POST'])
@login_required
def session_logout():
    """Session-based logout"""
    session.clear()
    return jsonify({'message': 'Logout successful'})

@app.route('/api/session/profile', methods=['GET'])
@login_required
def session_profile():
    """Get profile using session"""
    return jsonify({
        'user': {
            'id': session['user_id'],
            'email': session['user_email'],
            'role': session['user_role']
        }
    })
```

---

## 🗄️ Chapter 4: Database Integration with SQLAlchemy

### 4.1 SQLAlchemy Setup and Models

```python
from flask import Flask, request, jsonify
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate
from datetime import datetime
import os

app = Flask(__name__)

# Database configuration
basedir = os.path.abspath(os.path.dirname(__file__))
app.config['SQLALCHEMY_DATABASE_URI'] = os.environ.get('DATABASE_URL') or \
    'sqlite:///' + os.path.join(basedir, 'app.db')
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db = SQLAlchemy(app)
migrate = Migrate(app, db)

# User model
class User(db.Model):
    __tablename__ = 'users'
    
    id = db.Column(db.Integer, primary_key=True)
    email = db.Column(db.String(120), unique=True, nullable=False, index=True)
    password_hash = db.Column(db.String(255), nullable=False)
    first_name = db.Column(db.String(50), nullable=False)
    last_name = db.Column(db.String(50), nullable=False)
    is_active = db.Column(db.Boolean, default=True)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    updated_at = db.Column(db.DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    posts = db.relationship('Post', backref='author', lazy='dynamic', cascade='all, delete-orphan')
    
    def to_dict(self):
        return {
            'id': self.id,
            'email': self.email,
            'first_name': self.first_name,
            'last_name': self.last_name,
            'full_name': f"{self.first_name} {self.last_name}",
            'is_active': self.is_active,
            'created_at': self.created_at.isoformat(),
            'post_count': self.posts.count()
        }
    
    def __repr__(self):
        return f'<User {self.email}>'

# Post model
class Post(db.Model):
    __tablename__ = 'posts'
    
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(200), nullable=False)
    content = db.Column(db.Text, nullable=False)
    published = db.Column(db.Boolean, default=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    updated_at = db.Column(db.DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Foreign key
    user_id = db.Column(db.Integer, db.ForeignKey('users.id'), nullable=False)
    
    # Relationships
    comments = db.relationship('Comment', backref='post', lazy='dynamic', cascade='all, delete-orphan')
    tags = db.relationship('Tag', secondary='post_tags', backref=db.backref('posts', lazy='dynamic'))
    
    def to_dict(self, include_author=True, include_comments=False):
        result = {
            'id': self.id,
            'title': self.title,
            'content': self.content,
            'published': self.published,
            'created_at': self.created_at.isoformat(),
            'updated_at': self.updated_at.isoformat(),
            'comment_count': self.comments.count(),
            'tags': [tag.name for tag in self.tags]
        }
        
        if include_author:
            result['author'] = {
                'id': self.author.id,
                'name': f"{self.author.first_name} {self.author.last_name}",
                'email': self.author.email
            }
        
        if include_comments:
            result['comments'] = [comment.to_dict() for comment in self.comments]
        
        return result
    
    def __repr__(self):
        return f'<Post {self.title}>'

# Comment model
class Comment(db.Model):
    __tablename__ = 'comments'
    
    id = db.Column(db.Integer, primary_key=True)
    content = db.Column(db.Text, nullable=False)
    author_name = db.Column(db.String(100), nullable=False)
    author_email = db.Column(db.String(120), nullable=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    
    # Foreign key
    post_id = db.Column(db.Integer, db.ForeignKey('posts.id'), nullable=False)
    
    def to_dict(self):
        return {
            'id': self.id,
            'content': self.content,
            'author_name': self.author_name,
            'author_email': self.author_email,
            'created_at': self.created_at.isoformat(),
            'post_id': self.post_id
        }

# Tag model
class Tag(db.Model):
    __tablename__ = 'tags'
    
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(50), unique=True, nullable=False)
    created_at = db.Column(db.DateTime, default=datetime.utcnow)
    
    def to_dict(self):
        return {
            'id': self.id,
            'name': self.name,
            'post_count': self.posts.count(),
            'created_at': self.created_at.isoformat()
        }

# Many-to-many association table
post_tags = db.Table('post_tags',
    db.Column('post_id', db.Integer, db.ForeignKey('posts.id'), primary_key=True),
    db.Column('tag_id', db.Integer, db.ForeignKey('tags.id'), primary_key=True)
)

# Create tables
@app.before_first_request
def create_tables():
    db.create_all()
```

### 4.2 CRUD Operations

```python
# User CRUD operations
@app.route('/api/users', methods=['POST'])
def create_user():
    """Create a new user"""
    data = request.get_json()
    
    # Validate required fields
    required_fields = ['email', 'password', 'first_name', 'last_name']
    for field in required_fields:
        if not data.get(field):
            return jsonify({'error': f'{field} is required'}), 400
    
    # Check if user exists
    if User.query.filter_by(email=data['email']).first():
        return jsonify({'error': 'User already exists'}), 409
    
    # Hash password
    password_hash = bcrypt.hashpw(data['password'].encode('utf-8'), bcrypt.gensalt())
    
    # Create user
    user = User(
        email=data['email'],
        password_hash=password_hash,
        first_name=data['first_name'],
        last_name=data['last_name']
    )
    
    try:
        db.session.add(user)
        db.session.commit()
        return jsonify({
            'message': 'User created successfully',
            'user': user.to_dict()
        }), 201
    except Exception as e:
        db.session.rollback()
        return jsonify({'error': 'Failed to create user'}), 500

@app.route('/api/users', methods=['GET'])
def get_users():
    """Get all users with pagination"""
    page = request.args.get('page', 1, type=int)
    per_page = request.args.get('per_page', 10, type=int)
    search = request.args.get('search', '')
    
    # Build query
    query = User.query
    
    if search:
        query = query.filter(
            db.or_(
                User.first_name.contains(search),
                User.last_name.contains(search),
                User.email.contains(search)
            )
        )
    
    # Paginate
    pagination = query.paginate(
        page=page, 
        per_page=per_page, 
        error_out=False
    )
    
    return jsonify({
        'users': [user.to_dict() for user in pagination.items],
        'pagination': {
            'page': page,
            'per_page': per_page,
            'total': pagination.total,
            'pages': pagination.pages,
            'has_next': pagination.has_next,
            'has_prev': pagination.has_prev
        }
    })

@app.route('/api/users/<int:user_id>', methods=['GET'])
def get_user(user_id):
    """Get a specific user"""
    user = User.query.get_or_404(user_id)
    return jsonify({'user': user.to_dict()})

@app.route('/api/users/<int:user_id>', methods=['PUT'])
def update_user(user_id):
    """Update a user"""
    user = User.query.get_or_404(user_id)
    data = request.get_json()
    
    # Update allowed fields
    allowed_fields = ['first_name', 'last_name', 'is_active']
    for field in allowed_fields:
        if field in data:
            setattr(user, field, data[field])
    
    try:
        db.session.commit()
        return jsonify({
            'message': 'User updated successfully',
            'user': user.to_dict()
        })
    except Exception as e:
        db.session.rollback()
        return jsonify({'error': 'Failed to update user'}), 500

@app.route('/api/users/<int:user_id>', methods=['DELETE'])
def delete_user(user_id):
    """Delete a user"""
    user = User.query.get_or_404(user_id)
    
    try:
        db.session.delete(user)
        db.session.commit()
        return jsonify({'message': 'User deleted successfully'})
    except Exception as e:
        db.session.rollback()
        return jsonify({'error': 'Failed to delete user'}), 500

# Post CRUD operations
@app.route('/api/posts', methods=['POST'])
@jwt_required()
def create_post():
    """Create a new post"""
    user_id = get_jwt_identity()
    data = request.get_json()
    
    # Validate required fields
    if not data.get('title') or not data.get('content'):
        return jsonify({'error': 'Title and content are required'}), 400
    
    # Create post
    post = Post(
        title=data['title'],
        content=data['content'],
        published=data.get('published', False),
        user_id=user_id
    )
    
    # Handle tags
    if 'tags' in data:
        for tag_name in data['tags']:
            tag = Tag.query.filter_by(name=tag_name).first()
            if not tag:
                tag = Tag(name=tag_name)
                db.session.add(tag)
            post.tags.append(tag)
    
    try:
        db.session.add(post)
        db.session.commit()
        return jsonify({
            'message': 'Post created successfully',
            'post': post.to_dict()
        }), 201
    except Exception as e:
        db.session.rollback()
        return jsonify({'error': 'Failed to create post'}), 500

@app.route('/api/posts', methods=['GET'])
def get_posts():
    """Get all posts with filtering and pagination"""
    page = request.args.get('page', 1, type=int)
    per_page = request.args.get('per_page', 10, type=int)
    published_only = request.args.get('published', 'true').lower() == 'true'
    tag = request.args.get('tag')
    author_id = request.args.get('author_id', type=int)
    
    # Build query
    query = Post.query
    
    if published_only:
        query = query.filter(Post.published == True)
    
    if tag:
        query = query.join(Post.tags).filter(Tag.name == tag)
    
    if author_id:
        query = query.filter(Post.user_id == author_id)
    
    # Order by created_at descending
    query = query.order_by(Post.created_at.desc())
    
    # Paginate
    pagination = query.paginate(
        page=page,
        per_page=per_page,
        error_out=False
    )
    
    return jsonify({
        'posts': [post.to_dict() for post in pagination.items],
        'pagination': {
            'page': page,
            'per_page': per_page,
            'total': pagination.total,
            'pages': pagination.pages,
            'has_next': pagination.has_next,
            'has_prev': pagination.has_prev
        }
    })

@app.route('/api/posts/<int:post_id>/comments', methods=['POST'])
def add_comment(post_id):
    """Add a comment to a post"""
    post = Post.query.get_or_404(post_id)
    data = request.get_json()
    
    # Validate required fields
    required_fields = ['content', 'author_name', 'author_email']
    for field in required_fields:
        if not data.get(field):
            return jsonify({'error': f'{field} is required'}), 400
    
    # Create comment
    comment = Comment(
        content=data['content'],
        author_name=data['author_name'],
        author_email=data['author_email'],
        post_id=post_id
    )
    
    try:
        db.session.add(comment)
        db.session.commit()
        return jsonify({
            'message': 'Comment added successfully',
            'comment': comment.to_dict()
        }), 201
    except Exception as e:
        db.session.rollback()
        return jsonify({'error': 'Failed to add comment'}), 500
```

---

## 🎯 Complete Example: Blog API

Let's put everything together in a complete blog API:

```python
from flask import Flask, request, jsonify
from flask_sqlalchemy import SQLAlchemy
from flask_jwt_extended import JWTManager, create_access_token, jwt_required, get_jwt_identity
from flask_cors import CORS
from marshmallow import Schema, fields, validate
import bcrypt
import os
from datetime import datetime, timedelta

# Initialize Flask app
app = Flask(__name__)

# Configuration
app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY', 'dev-secret-key')
app.config['SQLALCHEMY_DATABASE_URI'] = os.environ.get('DATABASE_URL', 'sqlite:///blog.db')
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
app.config['JWT_SECRET_KEY'] = os.environ.get('JWT_SECRET_KEY', 'jwt-secret')
app.config['JWT_ACCESS_TOKEN_EXPIRES'] = timedelta(hours=1)

# Initialize extensions
db = SQLAlchemy(app)
jwt = JWTManager(app)
CORS(app)

# Import all models and routes
from models import User, Post, Comment, Tag
from auth import auth_bp
from posts import posts_bp
from users import users_bp

# Register blueprints
app.register_blueprint(auth_bp, url_prefix='/api/auth')
app.register_blueprint(posts_bp, url_prefix='/api/posts')
app.register_blueprint(users_bp, url_prefix='/api/users')

@app.route('/api/health')
def health_check():
    """Health check endpoint"""
    return jsonify({
        'status': 'healthy',
        'timestamp': datetime.utcnow().isoformat(),
        'version': '1.0.0'
    })

if __name__ == '__main__':
    with app.app_context():
        db.create_all()
    
    app.run(debug=True)
```

This comprehensive Flask tutorial covers all essential aspects of building production-ready web applications. You now have the knowledge to create robust APIs, handle authentication, work with databases, and implement best practices for error handling and validation.

---

## 🎯 Next Steps

Ready to advance further? Continue with:
- **[Database Design & SQLAlchemy](../04-databases/README.md)**
- **[Frontend Integration](../05-frontend-integration/README.md)**
- **[Testing Flask Applications](../07-testing/README.md)**

**Practice Projects:**
1. Build a complete REST API for a library system
2. Create a social media backend with user authentication
3. Develop an e-commerce API with product catalog and orders

Keep building and practicing - you're well on your way to becoming a full-stack Python developer! 🚀