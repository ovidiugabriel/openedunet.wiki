###### ns_import ( )

```erlang
ns_import/1(string name)
ns_import/2(string name, callable fn)
```

On php 5.3 or later:

This is _optional_. You don't have to use php's native namespaces if you don't want to.

```php
// a call to native namespace import function offered by Barebone MVC
ns_import('test.anamespace.Klass');

// Now the class is imported and we can use it based on its full namespace
$k = new \test\anamespace\Klass();
```
**(W)**: You cannot use the **use** keyword when using **ns_import()**.

In all versions (also before php 5.3):

```php
ns_import('test.anamespace.Klass', 'from_test_anamespace_import_Klass');
// This delegates the declaration of Klass class to the func:
// from_test_anamespace_import_Klass()

$k = new Klass();
```

However **import()** is recommended to be used instead of **ns_import()**. That is because Barebone MVC offers _everything you need to use non-native namespaces_. 

**(W)**: Using **ns_import/2** may cause a name collision.
