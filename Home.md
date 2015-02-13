Installation
```
pip install django-zurb-foundation
```
Add foundation to your INSTALLED_APPS.

If you want to test if foundation works, include foundation.urls in your urls.py and visit the path. You should see the Foundation test page.

Include in ```urls.py```:
```
url(r'^foundation/', include('foundation.urls')),
```