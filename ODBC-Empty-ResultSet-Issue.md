We found out that `odbc_fetch_array()` (tested with ODBC Driver 17 for SQL Server (msodbcsql17.dll)) returns an empty resultset when explcit **text** fields are used in the SELECT.

To fix this issue replace

```sql
SELECT Message FROM table;
```

with

```sql
SELECT SUBSTRING(Message, 0, 2147483647) AS Message FROM table;
```