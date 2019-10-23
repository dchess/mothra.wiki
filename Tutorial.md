This is an attempt to document how this was built, step by step, as a way for those new to web development in python to see an example of one way to built apps. Keep in mind there are many ways to structure apps and processes you can follow. This is just the way I do it. 

Each step in the tutorial links to the commit in the repo history where that code was pushed. 

# Creating an app

## The repo

The first thing I do is create an empty repo in github and make sure to add a README and a .gitignore with the default python ignore rules. If I know how I'm going to be using the code, I will also add the LICENSE at that time. 

Then locally, I run `git clone` with the github url for the repo. Before I go any further, I create a feature branch in my local repo with the intention of keeping the master branch free of any commits that haven't been merged by any method other than an approved pull request. 

```bash
$ git checkout -b setup
```

To that end, I will also create a branch protection rule in github to require pull requests before merging and that all pull requests require at least one approver. 

## [Python dependencies](https://github.com/dchess/mothra/commit/13195aee1a4c9e267c9279c0756c47d3564dd5eb)

I use [pipenv](https://pipenv-fork.readthedocs.io/en/latest/) for dependency and environment management, so the first thing I will do is use it to install the dependencies I will need. In addition to [Django](https://www.djangoproject.com/), I want to include [Django REST Framework](https://www.django-rest-framework.org/). I will want to have some easy functionality for filtering my API calls as well, so I will install [django-filter](https://django-filter.readthedocs.io/en/master/). Lastly, I know I'm going to want a more robust database than the default sqlite, so I also install the [Postgres](https://pypi.org/project/psycopg2/) adapter. 

```bash
$ pipenv install django djangorestframework django-filter psycopg2-binary
```

## [Creating the project](https://github.com/dchess/mothra/commit/4f09f76fcae717866be02c08b2eaa57901ffd3e6)

Django has a command line tool called django-admin than can generate a blank project to get you started. You can do this manually if you want it configured differently or even use something more advanced like [cookiecutter](https://cookiecutter-django.readthedocs.io/en/latest/). The latter tends to bit more than I need so I borrow concepts from it's architecture but don't use it as is. The former also requires writing some boilerplate from scratch, so I tend to just use the django-admin and then make a few quick tweaks. 

```bash
$ cd mothra/
$ pipenv run django-admin startproject mothra .
```

Before I commit these changes, I will remove the secret key that Django creates in the settings.py file. I could change it later before deploying, but I find that if I do it immediately, I am less likely to accidentally expose anything and it saves me time having to regenerate my own secret key later. 

⚠️ I will also move that key to a `.env` file and modify the settings.py file to pull that key from the environment instead. 

At this point, I will do a quick [smoke test](https://en.wikipedia.org/wiki/Smoke_testing_(software)) to ensure everything worked by just running the django server and confirm the default homepage loads correctly. 

```bash
$ pipenv run python manage.py runserver
```

If it works, I will see the following message in the terminal:

```bash
Loading .env environment variables…
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).

You have 17 unapplied migration(s). Your project may not work properly until 
you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.

October 23, 2019 - 00:30:02
Django version 2.2.6, using settings 'mothra.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

And if I open a browser and go to localhost:8000, I should see the default Django page.

[[images/django_default_homepage.png]]

### [First tweak: change the project folder name](https://github.com/dchess/mothra/commit/7daf9ae8c30f91a0612f52042816ec31ff22c9a0)

I like to rename the project folder itself to config because it mostly contains the project settings, wsgi server config, and the main url router. I find it a little confusing when my repo is the projectname and there is also a folder with the same name inside it and anything that reduces my cognitive load gives me more mental bandwidth to dedicate to writing the code. 

This name change requires also making a few changes in settings.py, wsgi.py, and manage.py. Once again, a simple smoke test after those changes will prevent heart-ache later. 

```bash
$ pipenv run python manage.py runserver
```

## [Second Tweak: change the database](https://github.com/dchess/mothra/commit/96b0cae91e725849a33d04a3d40b2d96503871b9)

By default, Django uses sqlite as its database, but this will not stand up to a production deployment with data volumes of any substantial size (although to be fair some folks have been able to squeeze quite a bit of performance out of sqlite). Postgres plays really nicely with Django and has native support in Heroku which is where I intend to deploy this initially. 

Replace this section of settings.py:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": os.path.join(BASE_DIR, "db.sqlite3"),
    }
}
```

With this snippet (which will look for database credentials in the environment):

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.getenv("POSTGRES_DB"),
        "USER": os.getenv("POSTGRES_USER"),
        "PASSWORD": os.getenv("POSTGRES_PASSWORD"),
        "HOST": os.getenv("POSTGRES_HOST", "db"),
        "PORT": os.getenv("POSTGRES_PORT", 5432),
    }
}
```

This serves two purposes: (1) It makes sure I don't expose my database credentials in the repo by accidentally hard-coding them into my settings and (2) makes it easy to change them easily between local development and production deployment. 

At this point I think it's important to step back and get our Docker environment setup and working to handle our local database and web server.
