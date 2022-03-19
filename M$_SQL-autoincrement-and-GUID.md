### Auto-increment

An autoincrement field is specified as

```sql
fieldname int IDENTITY NOT NULL
```

To reset the increment counter:
```sql
DBCC CHECKIDENT ('tablename', RESEED, 0);
```

### RowGuid

```sql
-- rowguid uniqueidentifier ROWGUIDCOL  NOT NULL,
rowguid uniqueidentifier DEFAULT newid() NOT NULL,
CONSTRAINT constraintname PRIMARY KEY (rowguid)
```