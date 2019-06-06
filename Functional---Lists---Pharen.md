## for_each

Example:
```clojure
(def arrayvar [1 2 3 4 5])

(for-each arrayvar (lambda (i v)
	(printf "[%s] => %s\n" (-> i (iteration)) v) ) )
```
