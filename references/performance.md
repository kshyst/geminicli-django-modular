# Performance Monitoring and Optimization

To maintain a fast and responsive Django application, you must actively monitor performance and identify bottlenecks.

## 1. Django Debug Toolbar (Development Only)

The **Django Debug Toolbar** is the primary tool for identifying inefficient SQL queries, middleware overhead, and template rendering times.

### Installation
```bash
pip install django-debug-toolbar
```

### Configuration (`settings/development.py`)
```python
INSTALLED_APPS += ["debug_toolbar"]
MIDDLEWARE = ["debug_toolbar.middleware.DebugToolbarMiddleware"] + MIDDLEWARE

# Required for the toolbar to appear
INTERNAL_IPS = [
    "127.0.0.1",
]
```

### URL Configuration (`_base/urls.py`)
Include the toolbar routes only when `DEBUG` is enabled:
```python
from django.conf import settings
from django.urls import include, path

if settings.DEBUG:
    import debug_toolbar
    urlpatterns = [
        path("__debug__/", include(debug_toolbar.urls)),
    ] + urlpatterns
```

## 2. Key Optimization Areas

### SQL Queries
- **Identify N+1 Problems**: Use the Debug Toolbar's "SQL" panel to find repeated queries.
- **Action**: Use `select_related()` and `prefetch_related()` as outlined in [best_practices.md](best_practices.md).

### Middleware
- **Identify Bottlenecks**: Use the "Timer" and "Middleware" panels.
- **Action**: Remove unnecessary middleware or move heavy logic to async tasks.

### Templates
- **Complexity**: Monitor rendering time in the "Templates" panel.
- **Action**: Use template caching or simplify logic-heavy templates.

## 3. Production Monitoring
In production, use APM (Application Performance Monitoring) tools such as:
- **Sentry**: For error tracking and performance profiling.
- **New Relic / Datadog**: For deep infrastructure and request monitoring.
- **Prometheus + Grafana**: For custom metrics and dashboarding.
