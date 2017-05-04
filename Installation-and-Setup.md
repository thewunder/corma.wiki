## Install via Composer
Via the command line:

    composer.phar require thewunder/corma ~3.0

Or add the following to the require section your composer.json:

    "thewunder/corma": "~3.0"
    
For PHP version > 5.5 < 7.1 use Corma version ~2.0 

## Create the Corma ObjectMapper

```php
$db = DriverManager::getConnection(...); //see Doctrine DBAL docs
$cache = new ArrayCache();  //see Doctrine Cache docs for different cache types
$additionaDependencies = [$myDIContainer];
$orm = ObjectMapper::withDefaults($db, $cache, $eventDispatcher, $additionalDependencies);
```

Now add your model objects to YourNamespace\Dataobjects and your repositories to YourNamespace\Dataobjects\Repository and you are ready to go!
