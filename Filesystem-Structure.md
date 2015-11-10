```
 ├───application                                 ; main applications folder
 │   └───CdCollection                            ; application called "CdCollection"
 │       ├───models                              ;
 │       │   └───CdCollection                    ;
 │       ├───modules
 │       │   └───CdCollection
 │       └───templates
 │           └───CdCollection
 ├───bbmvc                                       ; this shall be a private folder
 │   ├───config
 │   ├───includes
 │   │   ├───classes
 │   │   │   ├───domain
 │   │   │   ├───html
 │   │   │   ├───play
 │   │   │   │   └───mvc
 │   │   │   │       ├───http
 │   │   │   │       └───results
 │   │   │   └───sql
 │   │   ├───haxe
 │   │   │   └───net
 │   │   │       └───smarty
 │   │   │           └───internal
 │   │   ├───libraries
 │   │   │   └───libhaxephp
 │   │   │       └───php
 │   │   └───smarty_extended
 │   ├───sql
 │   │   └───tables
 │   ├───tests
 │   └───tools
 │       └───installer
```

```
├───application
|   <appname>/config
│   ├───development
│   ├───production
│   ├───staging
│   └───test
|----application/<appname>/logs
|----application/<appname>/cache
|----application/<appname>/helpers
├───application/<appname>/modules        
│   ├───controllers -- a collection of controllers
│   ├───models      -- a collection of models
└───application/<appname>/templates
│   └───presenters  -- a collection of presenters
│   └───views  -- a collection of presenters

├───includes       -- contains dispatcher internal logic (to be moved to classes)
│   ├───classes    -- classes that belong to the framework
│   └───libraries  -- packages provided by bundled 3rd party libraries
|   +---helpers
config.php         -- to be renamed to "config.profile.php"
index.php          -- the entry point
style.css          -- to be removed (it belongs to a public_html) folder
```