In plain vanilla PHP you usually have the following:

Let definition of **test.anamespace.Klass** be in file **test/anamespace/Klass.php**:
```php
<?php 

namespace test\anamespace;

class Klass {
}

```

To make use of **test.anamespace.Klass** we are usually taking the following approach:

```php
require_once __DIR__ . '/test/anamespace/Klass.php';

use \test\anamespace\Klass;

$k = new Klass();
```

### ns_import ( )

```php
void ns_import(string name [, callable fn])
```

On PHP 5.3 or later:

This is _optional_. You don't have to use PHP's native namespaces if you don't want to.

```php
// a call to native namespace import function offered by Barebone MVC
ns_import('test.anamespace.Klass');

// Now the class is imported and we can use it based on its full namespace
$k = new \test\anamespace\Klass();
```
**Important**: You cannot use the **use** keyword when using **ns_import()**.

In all versions (also before PHP 5.3):

```php
ns_import('test.anamespace.Klass', 'from_test_anamespace_import_Klass');
// This delegates the declaration of Klass class to the func:
// from_test_anamespace_import_Klass()

$k = new Klass();
```

However **import()** is recommended to be used instead of **ns_import()**. That is because Barebone MVC offers _everything you need to use non-native namespaces_. 

**Important**: Using **ns_import()** in PHP versions before 5.3 may cause a name collision.

### In Haxe code

```haxe
// ClassLoader.hx
extern class ClassLoader {
    static public function _import(name:String, ?callback:Dynamic):Void;
    static public function createInstance(name:String):Dynamic;
}
```

```haxe
// Klass.hx
package test.anamespace;

extern class Klass {
    public function new();
}
```

```haxe
import test.anamespace.Klass;

class Main {
    private static var loader = {
        ClassLoader._import('test.anamespace.Klass', function() {
            if (!untyped __php__('class_exists("Klass")')) {
                untyped __php__('class Klass extends test\\anamespace\\Klass {}');
            }
        });
        null;
    };

    static public function main() {
        // If you want to benefit from type checking and use Klass extern declaration      
        var k = new Klass();
    }
}

```