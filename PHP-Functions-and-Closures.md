# Functions vs Closures

## Functions & methods

```php
function f() {
    var_dump(__FUNCTION__);
}

class C {
    public function f() {
        var_dump(__METHOD__);
    }
}

f();                 // string(1) "f"
call_user_func('f'); // string(1) "f"
$x = 'f'; $x();      // string(1) "f"
"f"();               // string(1) "f"

$c = new C();
$c->f();                   // string(4) "C::f"
$c->{"f"}();               // string(4) "C::f"
$x = "f"; $c->$x();        // string(4) "C::f"
call_user_func([$c, 'f']); // string(4) "C::f"
```

## Closures

```php
$g = function() {
    var_dump(__FUNCTION__ . "(g)");
    // 1) Will print "{closure}"
    // 2) Will allow accidental redefition !
};

class Ca {
    public $f;
    public function __construct() {
        $this->f = function() {
            var_dump(__METHOD__ . "(Ca::f)");
            // 1) It is not callable in the same style as $g was
            // 2) Will print "{closure}(g)"
            // 3) Will allow accidental redefition !
        };
    }
}

$g();                // string(12) "{closure}(g)"
call_user_func($g);  // string(12) "{closure}(g)"

$ca = new Ca();
call_user_func($ca->f);    // string(16) "{closure}(Ca::f)"
```