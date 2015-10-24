```haxe
extern class NativeArray implements ArrayAccess<Dynamic> {
}

extern class NativeString implements ArrayAccess<String> {
}
```

To write a Kohana style controller in HaXe:

```haxe
package controller;

import kohana.Controller;

class Welcome extends Controller {
    public function action_index(): Void {
        this.response.body("hello, world!");
    }
}

```

Usually you do this in PHP:

```php
class controller_Welcome extends Controller {
    public function action_index() {
        $this->response->body('hello, world!');
    }
}
```