## Cache Implementation

Corma accepts any Cache that the PSR-16 simple cache interface.  If you don't provide a cache an in memory array based cache is used.  We recommend using Symfony cache with an external cache (i.e Redis or Memcache) and combining it with an array cache to provide the best performance for most use cases.  This is done in the Symfony caching classes via a ChainAdapter.

```php
$caches = [new ArrayAdapter()];
$redis = new \Redis();
$redis->connect($host);
$caches[] = new RedisAdapter($redis);
$chainCache = new ChainAdapter($caches);
$cache = new Psr16Cache($chainCache);
```

## Objects cached by id

The default repository implementation uses a identity map pattern to store objects by id once they are loaded by id.  This reduces both cache and database accesses.  This does not use the cache, just a ordinary php array.

## Using Cache

By default, Corma will only use the cache to store table metadata only.  The cache is injected into all your repositories, so you can use it to do your own caching.  In addition, we provide two base repository classes to make it easy to cache your objects and reduce the number of database queries.

### CachingObjectRepository

This class caches individual objects by id, by default for 24 hours.  The find() and findByIds() method both check cache before querying the database.

### AggressiveCachingObjectRepository

Repository that aggressively caches its results in a single cache entry.  The find(), findByIds(), and findAll() methods operate exclusively from cache once the cache is warm. This class is not meant for large tables as the entire table is loaded into cache.
