1. Clone this repo.

2. Copy huge files: **data/KB/facts.txt**, **data/KB/Types_Tree.txt** and **data/Table/table_sqlite.sql**.

3. Generate fuzzy matching results: **goto src/cpp/misc**, use **fastjoin** to join **../../../data/KB/Entities.txt** and **../../../data/Table/wwt_value**.

4. Use **src/cpp/misc/genTable.cpp** to generate sqlite scripts for KB models and the **fuzzy_match** model.

5. Set up Django server according to the django tips wiki page. Populate the database with **table_sqlite.sql**, **fuzzy_sqlite.sql**, **entity_sqlite.sql**, **type_sqlite.sql** and **concept_sqlite.sql**.

6. In summary, steps taken to initialize the database:
    * rm wenbo
    * rm display/migrations/0001_initial.py
    * python manage.py makemigrations
    * delete the django_migration model in the new 0001_initial.py file.
    * python manage.py migrate
    * run initdb.sh