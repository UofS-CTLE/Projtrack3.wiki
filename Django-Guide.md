## Database
When any changes are made to `models.py`, make sure that you run:
```
python manage.py makemigrations projtrack && python manage.py migrate
```
This will produce the necessary SQL and database schema to interface correctly with the application's database.

Additionally, the `build.sh` script encapsulates these commands in a single
```
./build.sh all
```
command which will make all database migrations, run all unit tests, and create a new superuser.

The main documentation for Django is located at [Django Docs](https://docs.djangoproject.com/en/1.10/intro)
