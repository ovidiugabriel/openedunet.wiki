To fix this issue replace

```sql
SELECT Message FROM table;
```

with

```sql
SELECT SUBSTRING(Message, 0, 65535) AS Message FROM table;
```