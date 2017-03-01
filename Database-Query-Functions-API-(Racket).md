Source: https://docs.racket-lang.org/db/query-api.html

### query-exec

```
(query-exec connection stmt arg ...) → void?
  connection : connection?
  stmt : statement?
  arg : any/c
```

### query-rows

```
(query-rows	 	connection	 	 	 	 
 	 	stmt	 	 	 	 
 	 	arg ...	 	 	 	 
 	 [	#:group groupings	 	 	 	 
 	 	#:group-mode group-mode])	 	→	 	(listof vector?)
```