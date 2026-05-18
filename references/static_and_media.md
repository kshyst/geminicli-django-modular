# Handling Static and Media Files

Django provides specialized mechanisms for managing static files (assets like CSS/JS) and media files (user-uploaded content).

## 1. Static Files Configuration

### Settings (`settings/base.py`)
```python
import os

STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'
STATICFILES_DIRS = [BASE_DIR / 'static']
```

### Organization
Django looks for static files inside each app's `static/` folder. Use namespacing to avoid collisions.
```text
myapp/
└── static/
    └── myapp/
        ├── css/style.css
        ├── js/script.js
        └── images/logo.png
```

### Usage in Templates
```html
{% load static %}
<link rel="stylesheet" href="{% static 'myapp/css/style.css' %}">
<img src="{% static 'myapp/images/logo.png' %}" alt="Logo">
```

### Production & WhiteNoise
For production, collect files and use WhiteNoise if serving with Gunicorn.
```bash
python manage.py collectstatic
```

```python
# settings/production.py
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',
    # ...
]
```

## 2. Media Files (User Uploads)

### Settings (`settings/base.py`)
```python
MEDIA_URL = '/media/'
MEDIA_ROOT = BASE_DIR / 'media'
```

### Models
Use `upload_to` to organize files within `MEDIA_ROOT`.
```python
class Profile(models.Model):
    profile_pic = models.ImageField(upload_to='profile_pics/') # media/profile_pics/
```

### Views & Forms
Ensure `request.FILES` is passed to the form.
```python
def upload_profile(request):
    if request.method == 'POST':
        form = ProfileForm(request.POST, request.FILES)
        if form.is_valid():
            form.save()
```

### Templates
**Crucial**: You MUST include `enctype="multipart/form-data"` in the form tag.
```html
<form method="POST" enctype="multipart/form-data">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Upload</button>
</form>
```

### Serving in Development
Add to the main `urls.py`:
```python
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    # ...
] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

## 3. Production Considerations
- **Static**: Use a CDN or specialized server for static files.
- **Media**: **NEVER** store media files on the local filesystem in production. Use cloud storage (Amazon S3, Google Cloud Storage, etc.) with `django-storages`.
