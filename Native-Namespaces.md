```php
// a call to native namespace import function offered by Barebone MVC
ns_import('test.anamespace.Klass');

// Now the class is imported and we can use it based on its full namespace
$k = new \test\anamespace\Klass();
$k->p();
```