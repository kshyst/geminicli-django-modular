# Django Best Practices & Core Conventions

## 1. Model Inheritance
All models MUST inherit from `core.models.BaseModel`. This provides standard fields and behaviors.

```python
from core.models import BaseModel

class MyModel(BaseModel):
    # Your fields here
    pass
```

### Provided Fields
- `is_active`: BooleanField (default: True)
- `created_at`: DateTimeField (auto_now_add=True)
- `modified_at`: DateTimeField (auto_now=True)

## 2. Model Managers
`BaseModel` provides two managers:
- `objects`: Standard Django manager (returns all records, including inactive).
- `active_objects`: Custom manager that returns only records where `is_active=True`.

**Standard usage**: Always use `active_objects` for routine queries and API views. Use `objects` only when you explicitly need to include soft-deleted records.

## 3. View Architecture
- **ViewSet Preference**: Always prefer using `ViewSets` and `ModelViewSets` for views related to a model.
- **Fat Model, Thin View**: Follow the "Fat Model, Thin View" principle. Keep business logic inside models or specialized services instead of views to keep views clean and maintainable. Use model methods to encapsulate logic related to specific records.
- **Exceptions**: Use standard API views or function-based views ONLY if:
    - The user explicitly requests it.
    - You are implementing asynchronous logic/APIs (`async def`).

## 4. Validation Strategy
- **Serializers**: Always place complex or multi-field validation logic inside serializers.
- **Views**: Inject validation by calling `serializer.is_valid(raise_exception=True)` in the ViewSet. Do not handle validation logic directly in views.
- **Models**: Place field-level validation logic (e.g., regex, range checks) directly in model field definitions using the `validators` argument.
- **Custom Validators**: Define reusable or complex field validators in `validators/model_name.py`.

## 5. Handling File Paths
- **Portability**: Never hardcode absolute paths. Use Python to generate absolute path names dynamically to ensure the project is portable across different environments.
- **Implementation**: Prefer using `os.path` (or `pathlib.Path`) to build paths relative to the project root.

```python
import os
DIRNAME = os.path.dirname(__file__)
STATIC_ROOT = os.path.join(DIRNAME, 'static')
```

## 6. Model Choices
If `choices` is defined for a model field, use one of the following patterns:

### Option A: Class Attribute Mapping
Define each choice as an all-uppercase class attribute on the model.
```python
class MyModel(models.Model):
    DIRECTION_UP = "U"
    DIRECTION_DOWN = "D"
    DIRECTION_CHOICES = {
        DIRECTION_UP: "Up",
        DIRECTION_DOWN: "Down",
    }
```

### Option B: Enumeration Types (Preferred)
Use Django's `TextChoices` or `IntegerChoices`.
```python
class MyModel(models.Model):
    class Direction(models.TextChoices):
        UP = "U", "Up"
        DOWN = "D", "Down"
```

## 7. Efficient ORM Usage
Django ORM is powerful, but inefficient queries can slow down performance. Follow these practices to optimize your database access.

### 1. Avoid the N+1 Query Problem
Use `select_related` and `prefetch_related` to optimize queries involving related objects.

- **`select_related`**: Uses SQL JOINs to retrieve related data in a single query. Best for `ForeignKey` and `OneToOne` relationships.
  ```python
  # Optimized: Fetches book and author in a single query
  books = Book.objects.select_related('author').all()
  ```
- **`prefetch_related`**: Fetches related objects in separate queries and links them in Python. Best for `ManyToMany` and reverse `ForeignKey` relationships.
  ```python
  # Optimized: Efficient retrieval of ManyToMany categories
  books = Book.objects.prefetch_related('categories').all()
  ```

### 2. Limit Data Loading
When querying large models, avoid loading unnecessary fields to reduce memory usage and query time.

- **`only(*fields)`**: Loads ONLY the specified fields.
  ```python
  # Loads only name and email fields
  users = User.objects.only("name", "email")
  ```
- **`defer(*fields)`**: Loads all fields EXCEPT the specified ones (useful for skipping large BLOB/Text fields).
  ```python
  # Skips loading heavy profile_picture and bio fields
  users = User.objects.defer("profile_picture", "bio")
  ```

## 8. Custom User Model
When implementing a custom user model:
- Inherit from `django.contrib.auth.models.AbstractUser` or `AbstractBaseUser`.
- Set `AUTH_USER_MODEL` in your settings to point to your custom model.
- **YOLO Mode**: Always default to creating a custom User model to ensure long-term flexibility, even if the default model is initially used for admin authentication.

## 9. Middleware Best Practices
Use middleware for cross-cutting concerns (authentication, logging, security), but be judicious. Excessive or inefficient middleware can significantly degrade performance.

### Best Practices
- **Lightweight Logic**: Middleware executes on every request/response. Keep logic minimal.
- **Avoid Database Calls**: Never perform synchronous database queries inside middleware. If logging activity is required, use asynchronous tasks (e.g., Celery) or handle it within specific views.
- **Positioning**: Be mindful of order in `MIDDLEWARE` settings; for example, security middleware should generally run early.

### Implementation Example
A middleware to log request processing time:
```python
# myapp/middleware.py
import time

class LogExecutionTimeMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        start_time = time.time()
        response = self.get_response(request)
        execution_time = time.time() - start_time
        print(f"Request took {execution_time:.2f} seconds")
        return response
```

## 10. Modular Settings
As projects scale, a single `settings.py` can become bloated. Prefer splitting settings into a modular directory structure.

### Structure
Replace `settings.py` with a `settings/` directory:
```text
settings/
├── __init__.py
├── base.py          # Common settings for all environments
├── development.py   # Local development overrides
├── staging.py       # Staging environment overrides
└── production.py    # Live deployment overrides
```

### Implementation
1. Move common settings to `base.py`.
   ```python
   # settings/base.py
   from pathlib import Path
   import os

   BASE_DIR = Path(__file__).resolve().parent.parent
   SECRET_KEY = os.getenv("DJANGO_SECRET_KEY", "your-default-secret-key")
   INSTALLED_APPS = [
       "django.contrib.admin",
       "django.contrib.auth",
       "django.contrib.contenttypes",
       "django.contrib.sessions",
       "django.contrib.messages",
       "django.contrib.staticfiles",
       # ... other apps
   ]
   MIDDLEWARE = [
       "django.middleware.security.SecurityMiddleware",
       "django.contrib.sessions.middleware.SessionMiddleware",
       "django.middleware.common.CommonMiddleware",
       "django.middleware.csrf.CsrfViewMiddleware",
       "django.contrib.auth.middleware.AuthenticationMiddleware",
       "django.contrib.messages.middleware.MessageMiddleware",
       "django.middleware.clickjacking.XFrameOptionsMiddleware",
   ]
   TEMPLATES = [
       {
           "BACKEND": "django.template.backends.django.DjangoTemplates",
           "DIRS": [BASE_DIR / "templates"],
           "APP_DIRS": True,
           "OPTIONS": {"context_processors": ["django.template.context_processors.request", "django.contrib.auth.context_processors.auth", "django.contrib.messages.context_processors.messages"]},
       }
   ]
   STATIC_URL = "/static/"
   ```
2. In environment files (e.g., `development.py`), import everything from base:
   ```python
   # settings/development.py
   from .base import *

   DEBUG = True
   ALLOWED_HOSTS = ["localhost", "127.0.0.1"]
   DATABASES = {
       "default": {
           "ENGINE": "django.db.backends.sqlite3",
           "NAME": BASE_DIR / "db.sqlite3",
       }
   }
   EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
   ```

3. Configure production settings:
   ```python
   # settings/production.py
   from .base import *

   DEBUG = False
   ALLOWED_HOSTS = ["yourdomain.com"]
   DATABASES = {
       "default": {
           "ENGINE": "django.db.backends.postgresql",
           "NAME": os.getenv("DB_NAME"),
           "USER": os.getenv("DB_USER"),
           "PASSWORD": os.getenv("DB_PASSWORD"),
           "HOST": os.getenv("DB_HOST"),
           "PORT": os.getenv("DB_PORT", "5432"),
       }
   }
   EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
   EMAIL_HOST = os.getenv("EMAIL_HOST")
   EMAIL_PORT = os.getenv("EMAIL_PORT")
   EMAIL_USE_TLS = True
   EMAIL_HOST_USER = os.getenv("EMAIL_HOST_USER")
   EMAIL_HOST_PASSWORD = os.getenv("EMAIL_HOST_PASSWORD")
   ```

4. Update `manage.py`, `wsgi.py`, and `asgi.py` to point to the correct settings module via environment variables or hardcoded defaults:
   ```python
   # In .env
   DJANGO_SETTINGS_MODULE=myproject.settings.development # For local
   
   # In wsgi.py / asgi.py
   import os
   os.environ.setdefault("DJANGO_SETTINGS_MODULE", "myproject.settings.production")
   ```

## 9. Documentation
Always update the documentation in the `back_end/docs/` folder after any changes that would affect the project's documentation. Specifically:
- Update `MODELS.md` when adding, removing, or modifying models and their fields.
- Update `VIEWS.md` when adding, removing, or modifying views, ViewSets, or API endpoints.
- Ensure any new architectural patterns are reflected in the relevant documentation files.
