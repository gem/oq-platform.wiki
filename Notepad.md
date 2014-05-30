## Production TODO

* Install and configure Postfix
* ```local_settings.py```:

```python
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'localhost'
EMAIL_PORT = 25

DEFAULT_FROM_EMAIL = 'info@em.ail'
THEME_ACCOUNT_CONTACT_EMAIL = 'info@em.ail'
```