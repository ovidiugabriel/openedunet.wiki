In plain vanilla PHP you usually have the following:

Let definition of **test.anamespace.Klass** be in file **test/anamespace/Klass.php**:
```php
// file: test/anamespace/Klass.php
namespace test\anamespace;

class Klass {
    public function __construct() {
    }
}

```

To make use of **test.anamespace.Klass** we are usually taking the following approach:

```php
require_once __DIR__ . '/test/anamespace/Klass.php';

use \test\anamespace\Klass;

$k = new Klass();
```

### In Haxe code

While using Haxe, it is not possible to import PHP native namespaces. For this reason you can use BareboneMVC dispatcher to load desired class and also create an alias for it. (By default BareboneMVC is using Haxe namespace loading mechanics).

```haxe
// ClassLoader.hx
extern class ClassLoader {
    public function new();
    static public function _import(name : String, ?callback : Dynamic) : Void;
    static public function createInstance(name : String) : Dynamic;
}
```

```haxe
// Klass.hx
package test.anamespace;

extern class Klass {
    public function new();
}
```

Here the class **test.anamespace.Klass** is loaded using a static initialization block. The external symbol `test.anamespace.Klass` is declared at compile time using Haxe `import` keyword. The PHP class is loaded at runtime using `ClassLoader._import()` and an alias `Klass` is created using the anonymous function given as the second parameter. Now `Klass` is available in the main() method and any other methods.

```haxe
import test.anamespace.Klass;

class Main {
    private static var loader : ClassLoader = {
        ClassLoader._import('test.anamespace.Klass', function() {
            if (!untyped __php__('class_exists("Klass")')) {
                // Create Klass as an alias for test.anamespace.Klass
                untyped __php__('class Klass extends test\\anamespace\\Klass {}');
            }
        });
        new ClassLoader(); // assign a value to the "loader" static member
    };

    static public function main() {
        var k = new Klass();
    }
}

```