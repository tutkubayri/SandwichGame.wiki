<h1 align="center">DJANGO – PYTHON</h1>
<h2 align="center">Basics and Setup Environment</h2>

URL Mappers redirect HTTP requests to appropriate views. The URL mapper can also match particular patterns of strings or digits that appear in a URL and pass these to a view function as data. 
Templates are responsible for formatting the response.
Models are for management of database and queries.

```
urlpatterns = [
    path('admin/', admin.site.urls),
    path('book/<int:id>/', views.book_detail, name='book_detail'),
    path('catalog/', include('catalog.urls')),
    re_path(r'^([0-9]+)/$', views.best),
]
```

Each path() function either associates a URL pattern to a specific view, which will be displayed when the pattern is matched, or with another list of URL pattern testing code (in this second case, the pattern becomes the "base URL" for patterns defined in the target module).

To import a Django library, we can write it like this: from django.http import HttpResponse

Just write your model structure and other code, and Django handles communicating with the database.

```
filename: models.py
from django.db import models 

class Team(models.Model): 
    team_name = models.CharField(max_length=40) 

    TEAM_LEVELS = (
        ('U09', 'Under 09s'),
        ('U10', 'Under 10s'),
        ('U11', 'Under 11s'),
        ...  #list other team levels
    )
    team_level = models.CharField(max_length=3, choices=TEAM_LEVELS, default='U11')
```

```filename: views.py
from django.shortcuts import render
from .models import Team 
def index(request):
    list_teams = Team.objects.filter(team_level__exact="U09")
    context = {'youngest_teams': list_teams}
    return render(request, '/best/index.html', context)
```

```
filename: best/templates/best/index.html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Home page</title>
</head>
<body>
  {% if youngest_teams %}
    <ul>
      {% for team in youngest_teams %}
        <li>{{ team.team_name }}</li>
      {% endfor %}
    </ul>
  {% else %}
    <p>No teams are available.</p>
  {% endif %}
</body>
</html>
```

If you install Django into the default/global environment then you will only be able to target one version of Django on the computer.

Virtual Environment Setup: ```pip3 install virtualenvwrapper-win```

### _**Creating Virtual Environment**_

```
mkvirtualenv my_django_environment

Running virtualenv with interpreter /usr/bin/python3
...
virtualenvwrapper.user_scripts creating /home/ubuntu/.virtualenvs/t_env7/bin/get_env_details
(my_django_environment) ubuntu@ubuntu:~$
```

* deactivate — Exit out of the current Python virtual environment
* workon — List available virtual environments
* workon name_of_environment — Activate the specified Python virtual environment
* rmvirtualenv name_of_environment — Remove the specified environment.

### _**Create New Project**_

```
django-admin startproject locallibrary
cd locallibrary
```

wsgi.py is used to help your Django application communicate with the web server. You can treat this as boilerplate.

### _**Create Catalog Application**_

```python3 manage.py startapp catalog```


•	A migrations folder, used to store "migrations" — files that allow you to automatically update your database as you modify your models. 
•	__init__.py — an empty file created here so that Django/Python will recognise the folder as a Python Package and allow you to use its objects within other parts of the project.


To register to the catalog application, we need to add “’catalog’,” at the end of the INSTALLED_APPS list in the settings.py.

Django does not serve static files like CSS, JavaScript, and images by default, but it can be useful for the development web server to do so while you're creating your site. 


As we change our model definitions, Django tracks the changes and can create database migration scripts (in **/locallibrary/catalog/migrations/**) to automatically migrate the underlying data structure in the database to match the model.

```
python3 manage.py makemigrations
python3 manage.py migrate
```

**Resources**
* https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/development_environment
* https://help.github.com/en/github/writing-on-github/basic-writing-and-formatting-syntax#paragraphs