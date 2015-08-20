On PHP 5.3 or later:

**Note**: This is _optional_. You don't have to use PHP's native namespaces if you don't want to.

```php
// a call to native namespace import function offered by Barebone MVC
ns_import('test.anamespace.Klass');

// Now the class is imported and we can use it based on its full namespace
$k = new \test\anamespace\Klass();
```
WARNING: You cannot use the `use` keyword when using `ns_import()`.

In earlier versions:

```php
ns_import('test.anamespace.Klass');
// This will call from_test_anamespace_import_Klass()

$k = new Klass();
```