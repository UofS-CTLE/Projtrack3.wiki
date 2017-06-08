## Database
When any changes are made to `models.py`, make sure that you run:
```
python manage.py makemigrations projtrack && python manage.py migrate
```
This will produce the necessary SQL and database schema to interface correctly with the application's database.