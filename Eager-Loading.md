Foreign relationships can be loaded onto an array of data objects via a method calls on ObjectMapper.

## Many to One
1. Loading Object must have a getter for the id of the foreign object.
2. Loading Object must have a setter for the foreign object.
3. Call $objectMapper->loadOne($objects, ForeignObject::class)

```php
class MyObject extends DataObject
{
   public function getForeignObjectId()
   //..

   public function setForegnObject(ForeignObject $object)
   //..
}
```

Then in the code retrieving the objects:

```php
$objects = $orm->findBy(MyObject::class, [...]);
$orm->loadOne($objects, ForeignObject::class); 
```

## One to Many
1. Foreign Object must have a getter for the id of the loading object.
2. Loading Object must have a setter for the foreign objects.
3. Call $objectMapper->loadMany($objects, ForeignObject::class)

```php
class ForeignObject extends DataObject
{
   public function getMyObjectId()
   //..
}

class MyObject extends DataObject
{
   /**
   * @param ForeignObject[] $objects
   */
   public function setForegnObjects(array $object)
   //..
}
```

Then in the code retrieving the objects:

```php
$objects = $orm->findBy(MyObject::class, [...]);
$orm->loadMany($objects, ForeignObject::class); 
```