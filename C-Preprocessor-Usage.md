We are using the C preprocessor (CPP for short) to process JavaScript files. 

The command used is:

```
gcc -E -P -xc filename.jsi > filename.js
```

Here it is an example:

Let's say we have a file called **debug_test.jsi**
```
#include "debug_config.jsi"

#if DEBUG
    console.log('Debug is on');
#endif
```

And configuration file is **debug_config.jsi**
```
#define DEBUG  0
```
Running the preprocessor we will have an empty **debug_config.js**

I would not recommend C preprocessor for CoffeeScript or PHP, since in those languages the hash symbol is used for comments and escaping it will just complicate the code.
