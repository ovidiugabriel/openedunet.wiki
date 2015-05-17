We are using the C preprocessor (CPP for short) to process JavaScript files. 

The command used is:

```
gcc -E -P -xc filename.in.js > filename.js
```

The GCC preprocessor can also be invoked using `cpp` command.

Here it is an example:

Let's say we have a file called **debug_test.in.js**
```
#include "debug_config.in.js"

#if DEBUG
    console.log('Debug is on');
#endif
```

And configuration file is **debug_config.in.js**
```
#define DEBUG  0
```
Running the preprocessor we will have an empty **debug_config.js**

I would not recommend C preprocessor for CoffeeScript or PHP, since in those languages the hash symbol is used for comments and escaping it will just complicate the code.

That being said I don't even recommend to use C preprocessor for C/C++ because it is an obsolete design and meanwhile, other languages provide a more scalable means to solve the same problems - for example: http://dlang.org/pretod.html . 

Of course, this doesn't mean that I recommend using M4 as an alternate preprocessor. By the way, the PHP itself it is a preprocessor, so there is no need to use another preprocessor with it. If you hear someone says PHP lacks a preprocessor, oh well, he is wrong: PHP it is a preprocessor acually - but it is ugly to preprocess JavaScripts with PHP.

Other languages (like [Haxe](http://haxe.org/manual/lf-condition-compilation.html) ) provides a preprocessor themselves so there is no need to add the C preprocessor at work.

For example, usage of CoffeeScript: https://www.playframework.com/documentation/2.3.x/AssetsCoffeeScript
