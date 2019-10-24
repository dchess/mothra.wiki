# Creating our app model

## Database migrations
Now that we've got our environment configured and ready for development, it's time to [migrate our database](https://docs.djangoproject.com/en/2.2/topics/migrations/). Even a brand new Django app has a bunch of built in migrations. That's one of the main appeals of using Django for web development. It's a batteries included web framework. Meaning it handles things like the [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping) (object relational model), [authentication](https://docs.djangoproject.com/en/2.2/topics/auth/), [user management](https://docs.djangoproject.com/en/2.2/topics/auth/default/), and [permissions](https://docs.djangoproject.com/en/2.2/topics/auth/default/#permissions-and-authorization). It also comes with a full admin backend with record change history. 

Spin the docker network back up and then we'll issue a command to our running container directly to migrate the database schema for those built in admin models.

```bash
$ docker-compose up -d
$ docker-compose exec web python manage.py migrate
```

If you want to see how this has changed the database, you can connect to it with your [favorite database IDE](https://www.jetbrains.com/datagrip/) or just use good old `psql` from the command line.

```bash
$ docker-compose exec db psql -U mothra_admin -d mothra
```

It should look like this:

```bash
psql (11.4 (Debian 11.4-1.pgdg90+1))
Type "help" for help.

mothra=> 
```

You can then issue [commands](https://www.postgresql.org/docs/11/app-psql.html) directly to it. Try running `\d` to list all the database tables the migration created. Following by `\q` to quit. You should see the following:

```bash
                          List of relations
 Schema |               Name                |   Type   |    Owner     
--------+-----------------------------------+----------+--------------
 public | auth_group                        | table    | mothra_admin
 public | auth_group_id_seq                 | sequence | mothra_admin
 public | auth_group_permissions            | table    | mothra_admin
 public | auth_group_permissions_id_seq     | sequence | mothra_admin
 public | auth_permission                   | table    | mothra_admin
 public | auth_permission_id_seq            | sequence | mothra_admin
 public | auth_user                         | table    | mothra_admin
 public | auth_user_groups                  | table    | mothra_admin
 public | auth_user_groups_id_seq           | sequence | mothra_admin
 public | auth_user_id_seq                  | sequence | mothra_admin
 public | auth_user_user_permissions        | table    | mothra_admin
 public | auth_user_user_permissions_id_seq | sequence | mothra_admin
 public | django_admin_log                  | table    | mothra_admin
 public | django_admin_log_id_seq           | sequence | mothra_admin
 public | django_content_type               | table    | mothra_admin
 public | django_content_type_id_seq        | sequence | mothra_admin
 public | django_migrations                 | table    | mothra_admin
 public | django_migrations_id_seq          | sequence | mothra_admin
 public | django_session                    | table    | mothra_admin
(19 rows)
```

## Creating a Superuser
You could query any of them by passing a SQL command like `SELECT * FROM auth_user;` but at this point there will be no data to examine. 

Let's fix that by creating a superuser to administer our app with. 

```bash
$ docker-compose exec web python manage.py createsuperuser
```

You will be prompted to enter a username, email, and password for your user. Once created you can now log in to the Django admin site at `http://localhost/admin`.

After logging in you should see:

[[images/django_admin.png]]
