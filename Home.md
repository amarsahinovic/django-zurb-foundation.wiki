# Installation
```
pip install django-zurb-foundation
```
Add foundation to your INSTALLED_APPS.

If you want to test if foundation works, include in ```urls.py```:
```
url(r'^foundation/', include('foundation.urls')),
```