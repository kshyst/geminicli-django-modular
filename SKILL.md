---
name: django-modular
description: Enforces modular Django app structure, file naming conventions, and best practices. Use this when creating or modifying Django apps, models, serializers, or views to ensure consistency with the project's specialized architecture.
---

# Django Modular Development

This skill ensures that all Django development follows the project's specific modular architecture and coding standards.

## Core Workflows

### 1. Creating a New App
When creating a new Django app, do not use the default `models.py`, `views.py`, etc. Instead, initialize the modular structure.
- **User Model Selection**: Always ask the user if they want to use the default Django `User` model or create a custom one separately.
    - **YOLO Mode**: Always create a new custom User model and use the default `User` model only for admin page access.
- **Detailed Structure**: See [references/app_structure.md](references/app_structure.md).

### 2. Adding a Model
- **Inheritance**: All models must inherit from `core.models.BaseModel`.
- **Managers**: Use `active_objects` for standard queries.
- **Admin**: Create or update a corresponding admin file in `admin/` to keep it in sync with the model.
- **File Paths**: Use dynamic absolute path generation in settings.
- **Modular Settings**: Prefer splitting `settings.py` into environment-specific files (base, dev, prod).
- **Static & Media Files**: Configure `STATIC_URL`, `MEDIA_URL`, and respective roots dynamically. See [references/static_and_media.md](references/static_and_media.md).
- **Security**: Implement production security measures (HTTPS, Secure Cookies, HSTS, CSP). See [references/security.md](references/security.md).
- **Performance**: Monitor and optimize using Django Debug Toolbar and efficient ORM queries. See [references/performance.md](references/performance.md).
- **Model Choices**: Use all-uppercase class attributes or `TextChoices`/`IntegerChoices`.
- **Coding Standards**: Use `black`, follow PEP 8, and use specific string formatting rules. See [references/coding_standards.md](references/coding_standards.md).
- **Best Practices**: See [references/best_practices.md](references/best_practices.md).

### 3. Implementing Serializers & Views
- **File Naming**: Strip `Serializer`, `ViewSet`, or `View` suffixes from filenames.
- **ViewSet Preference**: Always use `ViewSets` and `ModelViewSets` for model-related views unless asynchronous logic is required or the user specifies otherwise.
- **Validation**: Place logic in serializers and model fields, not views.
- **Naming Rules**: See [references/app_structure.md](references/app_structure.md).

### 4. Custom Validators
- **Storage**: Define in `validators/model_name.py`.
- **Usage**: Reference them in model field definitions.

### 5. Writing Tests
- **Assertions**: Use message-aware assertions (`assertRaisesMessage`).
- **Booleans**: Use `assertIs(..., True/False)`.
- **Style**: See [references/coding_standards.md](references/coding_standards.md).

## Quick Reference: File Naming

| Class Name | Correct Filename |
| :--- | :--- |
| `StudentSerializer` | `student.py` |
| `AuthViewSet` | `auth.py` |
| `StudentProfile` (Model) | `student_profile.py` |
| `TaskAdmin` | `task.py` |

## Documentation Updates
Always update the documentation in the `back_end/docs/` folder (and any other relevant `/docs` folders) after making changes that affect them. This includes:
- `back_end/docs/MODELS.md` for model changes.
- `back_end/docs/VIEWS.md` for API/view changes.
- `back_end/docs/DJANGO_APP_TEMPLATE.md` if the app structure standards evolve.
