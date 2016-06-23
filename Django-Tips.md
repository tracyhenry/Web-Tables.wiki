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
`screen -dR name` : enter a new screen called name;

`screen -list` : list all screens;

`Ctrl A + D` : detach from current screen.