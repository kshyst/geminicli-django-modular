# Application Security Standards

This document outlines the security requirements for the Django project. These measurements are primarily intended for **Production** environments.

## 1. Network & Transport Security
Always enforce HTTPS to prevent man-in-the-middle (MITM) attacks.

### settings/production.py
```python
SECURE_SSL_REDIRECT = True
# Required if using a proxy/load balancer (Cloudflare, Nginx, AWS, etc.)
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")

# HTTP Strict Transport Security (HSTS)
SECURE_HSTS_SECONDS = 31536000  # 1 year
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
```

## 2. Cookie & Session Security
Protect cookies from interception and cross-site scripting (XSS).

### settings/production.py
```python
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_HTTPONLY = True
SESSION_COOKIE_HTTPONLY = True
SECURE_REFERRER_POLICY = "strict-origin-when-cross-origin"
```

## 3. Frame & XSS Protection
Prevent Clickjacking and unauthorized script execution.

### settings/production.py
```python
X_FRAME_OPTIONS = "DENY"

# Content Security Policy (Requires django-csp)
# MIDDLEWARE += ["csp.middleware.CSPMiddleware"]
CSP_DEFAULT_SRC = ("'self'",)
CSP_SCRIPT_SRC = ("'self'", "cdnjs.cloudflare.com")
CSP_STYLE_SRC = ("'self'", "fonts.googleapis.com")
```

## 4. Environment & Access Control
- **DEBUG**: Always set `DEBUG = False` in production.
- **ALLOWED_HOSTS**: Explicitly list your production domains.
- **Admin Panel**: Obfuscate the admin URL in `urls.py`.
  ```python
  path("secure-backend-admin/", admin.site.urls), # Avoid /admin/
  ```

## 5. Database Safety
- **SQL Injection**: Always use the Django ORM. Avoid raw SQL queries.
- **Standard**: `User.objects.filter(username=username).first()` is safe.

## Summary Checklist for Production
- [ ] `DEBUG = False`
- [ ] `SECURE_SSL_REDIRECT = True`
- [ ] Cookies set to `SECURE` and `HTTPONLY`
- [ ] `X_FRAME_OPTIONS = "DENY"`
- [ ] Custom Admin URL implemented
- [ ] HSTS enabled
