###### Database::getInstance( )

```php
Database getInstance( [string config_name [, array config]] ) [static] 
```

This is equivalent with calling `Database::factory()` with `driver = "mysqli"`

###### Database::factory( )

```php
[static]
Database factory( string driver [, string instance_name [, array config]] )
```

**driver** is one of the following:
* **mysqli** - native MySQLi support 
* **mssql_odbc** - Transact SQL support over ODBC

**instance_name** - the name of this instance that is created and used; default name is `default`, but you can use another name even if **config** is not specified. In this case another instance will be created using the default configuration.

**config** contains the following:
* **hostname** -
* **database** -
* **username** -
* **password** -

If **config** is not specified, then default global configuration is used.