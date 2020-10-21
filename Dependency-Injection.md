## The Right Way
Corma allows you to provide a PSR-11 compatible dependency injection container to instantiate both your data objects and their repositories. The full class name of your date object or repository must resolve to a new instance of the class, if it does not it will attempt to instantiate your data objects without dependencies and your repository class with the same "default" dependencies of ObjectRepository. 

```php
$orm = ObjectMapper::withDefaults($db, $dispatcher, $cache, $annotationReader, [], $myContainer);
```


## The Old Way
The dependencies parameter of ObjectMapper::withDefaults() allows you to add additional dependencies to your Repositories. You can use this to pass your DI container into your repositories. This essentially makes all your repositories "Container Aware" and delegates the DI of the data object they deal with to the repository class.

```php
$orm = ObjectMapper::withDefaults($db, $dispatcher, $cache, $annotationReader, [$myContainer]);
```

Then in your repository class setting the $objectDependencies property will then inject all instances of your data objects with the configured dependencies.

```php
class MyRepository extends ObjectRepository {

public function __construct(Connection $db, ObjectMapper $objectMapper, CacheProvider $cache, EventDispatcherInterface $dispatcher, ContainerInteface $container) 
{
    parent::__construct($db, $dispatcher, $objectMapper, $cache);
    $this->objectDependencies = [$objectMapper, $container->get('myDependency')];
}
//...
```
