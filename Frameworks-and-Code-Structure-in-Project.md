This wiki describes the source code structure of doccano, which let the developer understand doccano quickly. 

Doccano is a web application based on `Django` and `Django REST Framework` for the backend. As for the front side, it makes use of `Django template` for HTML, `Bulma` for CSS, and `Vue` for JS.

```
├── app # Django project
│   ├── __init__.py
│   ├── app
│   │   ├── __init__.py
│   │   ├── __pycache__
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── classifier
│   ├── db.sqlite3 # DB
│   ├── manage.py
│   ├── server # core app
│   │   ├── __init__.py
│   │   ├── __pycache__
│   │   ├── admin.py
│   │   ├── api.py
│   │   ├── apps.py
│   │   ├── forms.py
│   │   ├── management
│   │   ├── migrations # migrations project
│   │   ├── models.py # model structure
│   │   ├── package-lock.json
│   │   ├── package.json
│   │   ├── permissions.py
│   │   ├── serializers.py
│   │   ├── static # css, js with Vue
│   │   ├── templates # html with Django template and Vue
│   │   ├── templatetags
│   │   ├── tests # test case
│   │   ├── urls.py
│   │   ├── utils.py
│   │   ├── views.py
│   │   └── webpack.config.js # webpack configuration
```



