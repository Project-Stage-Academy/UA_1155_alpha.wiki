1. Initial all migrations: `python manage.py makemigrations`
2. Apply all migration to database: `python manage.py migrate`
3. Add data to a table Industries: `python manage.py loaddata startups/industries.json`
4. Run the server: `python manage.py runserver`

**Industries which we have in table Industries:**
* Technology
* Finance
* Health Care
* Education
* Economics