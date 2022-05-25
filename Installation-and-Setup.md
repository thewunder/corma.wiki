## Install via Composer
Via the command line:

    composer.phar require thewunder/corma ~4.0

Or add the following to the require section your composer.json:

    "thewunder/corma": "~4.0"
    
For PHP version < 8.0 use Corma version ~3.0 

## Create the Corma ObjectMapper

```php
$db = DriverManager::getConnection(...); //see Doctrine DBAL docs
$cache = new Psr16Cache(new ArrayAdapter());  //accepts any PSR-16 Cache implementation
$eventDispatcher = new EventDispatcher(); //accepts any PSR-11 compatible event dispatcher
$orm = ObjectMapper::withDefaults($db, $container, $cache, $eventDispatcher); //requires any PSR-11 DI container
```

Now add your model objects to YourNamespace\Dataobjects and your repositories to YourNamespace\Dataobjects\Repository and you are ready to go!
