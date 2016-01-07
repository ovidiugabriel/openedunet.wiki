###### Database::getInstance( )

```php
static public function getInstance( array $config = null, $config_name = 'default' );
```

This is equivalent with calling `Database::factory()` with `$driver = 'mysqli'`

###### Database::factory( )

```php
static public function factory( $driver, array $config = array(), 
    $config_name = 'default' );
```