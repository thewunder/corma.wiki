Corma requires you to provide a PSR-11 compatible dependency injection container to instantiate both your data objects and their repositories. The full class name of your data object or repository must resolve to a new instance of the class, if it does not it will attempt to instantiate your data objects without dependencies and your repository class with the same "default" dependencies of ObjectRepository. 

```php
$orm = ObjectMapper::withDefaults($db, $myContainer, $cache, $dispatcher);
```
