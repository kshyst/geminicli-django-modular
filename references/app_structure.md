# Django Modular App Structure

This document outlines the required directory structure and file naming conventions for Django apps in this project.

## Directory Layout

Each app must use a modular structure instead of single files:

```text
app_name/
├── admin/          # Admin configuration files
├── migrations/     # Django migrations
├── models/         # Database models
├── serializers/    # DRF serializers
├── validators/     # Custom field validators
├── views/          # ViewSets and API views
├── apps.py         # App configuration
├── urls.py         # URL routing
└── __init__.py
```

## Folder Requirements

### 1. Models (`models/`)
- **One Model Per File**: Each model class must be in its own file.
- **File Naming**: Use snake_case version of the model name (e.g., `student_profile.py` for `StudentProfile`).
- **Exports**: Import all models in `models/__init__.py`.

### 2. Serializers (`serializers/`)
- **One Serializer Per File**: Each serializer class must be in its own file.
- **File Naming**: Snake_case version of the class name **without** the `Serializer` suffix.
  - *Example*: `student.py` for `StudentSerializer`.
- **Exports**: Import all serializers in `serializers/__init__.py`.

### 3. Views (`views/`)
- **ViewSet Preference**: Always prefer `ModelViewSet` or `ViewSet` over function-based views.
- **One ViewSet Per File**: Each ViewSet class must be in its own file.
- **File Naming**: Snake_case version of the class name **without** the `ViewSet` or `View` suffix.
  - *Example*: `auth.py` for `AuthViewSet`.
- **Exports**: Import all views in `views/__init__.py`.

### 4. Admin (`admin/`)
- **Parity**: For every model file in `models/`, there must be a corresponding admin file in `admin/` with the exact same name.
- **Synchronization**: Always update the corresponding admin file whenever a model is modified to ensure fields and configurations are in sync.
- **Exports**: Import all admin classes in `admin/__init__.py`.

### 5. Validators (`validators/`)
- **Model-Based Naming**: Define custom validators in files named after the model they apply to.
  - *Example*: `validators/student.py` for validators used by the `Student` model.
- **Exports**: Import all validator functions/classes in `validators/__init__.py`.

## __init__.py Example

In each of the folders (`models`, `views`, `serializers`, `admin`), use `__init__.py` to export classes:

```python
# app_name/models/__init__.py
from .student import Student
from .course import Course
```
