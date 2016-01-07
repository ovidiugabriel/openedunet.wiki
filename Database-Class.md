###### Database::getInstance( )

```php
Database getInstance( [array config[, string config_name]] ) [static] 
```

This is equivalent with calling `Database::factory()` with `driver = "mysqli"`

###### Database::factory( )

```php
Database factory( string driver[, array config[, string config_name]] ) [static]
```

**config** contains the following:
* **hostname** -
* **database** -
* **username** -
* **password** -