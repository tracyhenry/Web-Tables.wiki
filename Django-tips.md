#### Do not use manage.py syncdb (deprecated since Django 1.7)
Use `manage.py makemigrations` then `manage.py migrate` to track changes in model.py

#### Use manage.py shell to interact with the underlying database.

    # Import the Category model from the Rango application
    >>> from display.models import TableCells

    # Show all the current table cells
    >>> print TableCells.objects.all()
    [] # Returns an empty list (no table cell have been defined!)

    # Quit the Django shell.
    >>> quit()

#### The Screen Command
* `screen -dR name` : enter a new screen called name;

* `screen -list` : list all screens;

* `Ctrl A + D` : detach from current screen.

#### Steps took to make sqlite work from scratch.
1. Remove any old databases and migration files.

2. Call `python manage.py makemigrations` to generate a migration file. Then delete the `djangomigrations` model in there.

3. Call `python manage.py migrate` to create an empty database.

4. Call `sqlite3 dbname < table_sqlite.sql` to populate the database with initial data.

#### Properly format sqlite shell output
`.mode column` then `.headers on`