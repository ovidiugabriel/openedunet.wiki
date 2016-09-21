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

### In Haxe code

While using Haxe, it is not possible to import PHP native namespaces. For this reason you can use BareboneMVC dispatcher to load desired class and also create an alias for it.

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
        var k = new Klass();
    }
}

```