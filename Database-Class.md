###### Database::getInstance( )

```php
Database getInstance( [string config_name [, array config]] ) [static] 
```

This is equivalent with calling `Database::factory()` with `driver = "mysqli"`

###### Database::factory( )

```php
Database factory( string driver [, string config_name [, array config]] ) [static]
```

**config** contains the following:
* **hostname** -
* **database** -
* **username** -
* **password** -