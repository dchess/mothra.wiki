# Rinse and Repeat

In the previous chapter, we saw how to create a model, turn it into a database migration, and test our model validations. We'll use this pattern for the remaining models in the accounts app.

## [Location](https://github.com/dchess/mothra/commit/264f7179d167ee36ca46e11d176f1f26b4bf104f)

Locations will represent the states that an organization operates in. This will help orgs identify partners operating in similar locations since many states have different compliance regulations. 

```python
class Location(models.Model):
    name = models.CharField(max_length=25)

    def __str__(self):
        return self.name

    class Meta:
        ordering = ("name",)
``` 

This will be a multi-select option in the account profile when setting up an organization. This will allow orgs to select multiple-states (especially important for charter orgs operating across states). One additional field could also be handy, which is the state's postal code abbreviation. So we'll add that as well.

```python
class Location(models.Model):
    name = models.CharField(max_length=25)
    abbreviation = models.CharField(max_length=2)

    def __str__(self):
        return self.name

    class Meta:
        ordering = ("name",)
```

Now, let's spin up the docker containers and make our migrations.

```bash
$ docker-compose up -d
$ docker-compose exec web python manage.py makemigrations
```

We should get a new migration file `0002_location.py` which we can apply to the database by running:

```bash
$ docker-compose exec web python manage.py migrate
```

And you should see:

```bash
Operations to perform:
  Apply all migrations: accounts, admin, auth, contenttypes, sessions
Running migrations:
  Applying accounts.0002_location... OK
```

## [Location Tests](https://github.com/dchess/mothra/commit/05c6a5ac7c03e3e5245d2a6855abb4dc9ea09476)

We've made this model quite simple and a few basic tests will suffice.

```python
from accounts.models import Location

@pytest.fixture
def location():
    return Location.objects.create(abbreviation="CA", name="California")


def test_location_name_max_length(location):
    with pytest.raises(ValidationError):
        location.name = "x" * 26
        location.full_clean()


def test_location_abbreviation_max_length(location):
    with pytest.raises(ValidationError):
        location.abbreviation = "x" * 3
        location.full_clean()


def test_location_name_is_required():
    with pytest.raises(ValidationError):
        location = Location.objects.create(abbreviation="CA")
        location.full_clean()


def test_location_abbreviation_is_required():
    with pytest.raises(ValidationError):
        location = Location.objects.create(name="California")
        location.full_clean()
```

To confirm these work, run:

```bash
$ docker-compose exec web pytest
```

## [Org Type](https://github.com/dchess/mothra/commit/e6c1bed228623043f7a876e70f20050d4e1befa8)

The last look up value we need to define before creating our organization model is the type. This will capture whether an organization is a charter or public district or some other kind of external entity.

One thing to keep in mind here are [python keywords](https://docs.python.org/3/library/functions.html). As nice as it would be to be able to call `organization.type` the `type()` function in python would make this confusing and potentially cause errors. So, redundancy aside, we will define this as `OrgType` instead. 

```python
class OrgType(models.Model):
    name = models.CharField(max_length=50)

    def __str__(self):
        return self.name

    class Meta:
        ordering = ("name",)
```

Then create the migration:

```bash
$ docker-compose exec web python manage.py makeigrations
$ docker-compose exec web python manage.py migrate
```

```bash
Operations to perform:
  Apply all migrations: accounts, admin, auth, contenttypes, sessions
Running migrations:
  Applying accounts.0003_orgtype... OK
```

## [Org Type Tests](https://github.com/dchess/mothra/commit/ec19d975077011c7fa1993d979f51585784d4df1)

Add two more tests for org type:

```python
from accounts.models import OrgType


@pytest.fixture
def org_type():
    return OrgType.objects.create(name="charter management organization")


def test_org_type_max_length(org_type):
    with pytest.raises(ValidationError):
        org_type.name = "x" * 51
        org_type.full_clean()


def test_org_type_name_is_required():
    with pytest.raises(ValidationError):
        org_type = OrgType.objects.create(name="")
        org_type.full_clean()
```

And confirm they pass:

```bash
$ docker-compose exec web pytest
```

We should now see:

```bash
================================= test session starts ==================================
platform linux -- Python 3.7.3, pytest-5.2.1, py-1.8.0, pluggy-0.13.0
Django settings: config.settings (from ini file)
rootdir: /code, inifile: pytest.ini
plugins: django-3.6.0
collected 14 items                                                                     

accounts/tests.py ..............                                                 [100%]

================================== 14 passed in 1.57s ==================================
```

Notice that this is running all our tests, not just the new ones. This allows us to keep adding more coverage and confirming that none of the new additions breaks any of the previous code. This isn't an issue yet, but it can become one as the codebase grows.