This is an attempt to document how this was built, step by step, as a way for those new to web development in python to see an example of one way to built apps. Keep in mind there are many ways to structure apps and processes you can follow. This is just the way I do it. 

Each step in the tutorial links to the commit in the repo history where that code was pushed. 

# Creating an app

## The repo

The first thing I do is create an empty repo in github and make sure to add a README and a .gitignore with the default python ignore rules. If I know how I'm going to be using the code, I will also add the LICENSE at that time. 

Then locally, I run `git clone` with the github url for the repo. Before I go any further, I create a feature branch in my local repo with the intention of keeping the master branch free of any commits that haven't been merged by any method other than an approved pull request. To that end, I will also create a branch protection rule in github to require pull requests before merging and that all pull requests require at least one approver. 

## [Python dependencies](https://github.com/dchess/mothra/commit/13195aee1a4c9e267c9279c0756c47d3564dd5eb)

I use [pipenv](https://pipenv-fork.readthedocs.io/en/latest/) for dependency and environment management, so the first thing I will do is use it to install the dependencies I will need. In addition to [Django](https://www.djangoproject.com/), I want to include [Django REST Framework](https://www.django-rest-framework.org/). I will want to have some easy functionality for filtering my API calls as well, so I will install [django-filter](https://django-filter.readthedocs.io/en/master/). Lastly, I know I'm going to want a more robust database than the default sqlite, so I also install the [Postgres](https://pypi.org/project/psycopg2/) adapter. 

```bash
$ pipenv install django djangorestframework django-filter psycopg2-binary
```

## Creating the project

Django has a command line tool called django-admin than can generate a blank project to get you started. You can do this manually if you want it configured differently or even use something more advanced like [cookiecutter](https://cookiecutter-django.readthedocs.io/en/latest/). The latter tends to bit more than I need so I borrow concepts from it's architecture but don't use it as is. The former also requires writing some boilerplate from scratch, so I tend to just use the django-admin and then make a few quick tweaks. 

```bash
$ cd mothra/
$ django-admin startproject mothra .
```

### The tweaks

I like the root of the repo to be the same as the project so I will usually move everything up a level and then rename the project folder itself to config because it mostly contains the project settings, wsgi server config, and the main url router. 