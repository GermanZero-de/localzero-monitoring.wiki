## Start the development server 

We roughly follow some of the project layout / config layout ideas of the Two Scoops of Django book (<https://www.feldroy.com/books/two-scoops-of-django-3-x>).

So the configuration lives in `config/settings/`. Most importantly that means when testing locally you want to do this:

```shell
# enter the poetry shell
poetry shell

# install css and javascript libraries
yarn install

# prepare the database
python manage.py migrate --settings=config.settings.local

# install example data
python manage.py loaddata --settings=config.settings.local e2e_tests/database/test_database.json
cp -r e2e_tests/database/test_database_uploads/. cpmonitor/images/uploads

# start the backend server
python manage.py runserver --settings=config.settings.local

# start the frontend devserver
cd frontend/
npm i
npm run dev

# start the frontend devserver for local 
npm run dev-local

python manage.py runserver --settings=config.settings.local
```

Whenever you have problems make sure that you have activated the virtual environment correctly. You may have to
deactivate it with `deactivate` and activate it with `source .venv/bin/activate` (Windows `.venv/bin/activate.bat`).

## Login to the admin site
The admin user for development is:

- user name: admin
- password: password

or create a new admin user with: 
```shell
python manage.py createsuperuser --settings=config.settings.local
```
(Windows: prepend `winpty`)