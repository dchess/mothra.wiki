This is an attempt to document how this was built, step by step, as a way for those new with web development in python to see an example of one way to built apps. Keep in mind there are many ways to structure apps and processes you can follow. This is just the way I do it. 

# Creating an app

## The repo

The first thing I do is create an empty repo in github and make sure to add a README and a .gitignore with the default python ignore rules. If I know how I'm going to be using the code, I will also add the LICENSE at that time. 

Then locally, I run `git clone` with the github url for the repo.

## Python dependencies

I always use pipenv for dependency and environment management, so the first thing I will do is use it to install the dependencies I will need. In addition to [Django](https://www.djangoproject.com/), I want to include [Django REST Framework](https://www.django-rest-framework.org/). I will want to have some easy functionality for filtering my API calls as well, so I will install [django-filter](https://django-filter.readthedocs.io/en/master/). Lastly, I know I'm going to want a more robust database than the default sqlite, so I also install the [Postgres](https://pypi.org/project/psycopg2/) adapter. 

```bash
$ pipenv install django djangorestframework django-filter psycopg2-binary
```

