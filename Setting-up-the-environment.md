1. Clone this repo

2. Copy huge files: **data/KB/facts.txt**, **data/KB/Types_Tree.txt** and **data/Table/table_sqlite.sql**.

3. Generate fuzzy matching results: **goto src/cpp/misc**, use **fastjoin** to join **../../../data/KB/Entities.txt** and **../../../data/Table/wwt_value**.

4. Set up Django server according to the django tips wiki page. Populate the database with **table_sqlite.sql** and **fuzzy_sqlite.sql**.