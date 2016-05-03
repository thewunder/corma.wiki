Saving and deleting objects in Corma is very easy.  Create your object via create(), set  call the save() or saveAll() methods on the ObjectMapper to insert or update your objects, call delete() or deleteAll() to delete objects.  Unlike Doctrine ORM, everything is executed immediately, there is no flush method.

```php
$object = $orm->create(YourDataObject::class);
//Call setters...
$orm->save($object);  //insert
//Call more setters...
$orm->save($object);  //update

//Call more setters on $object...
$objects = [$object];
$newObject = $orm->create(YourDataObject::class);
//call setters on $newObject..
$objects[] = $newObject;

$orm->saveAll($objects); //1 update 1 insert
$orm->deleteAll($objects);
```

## Saving Associated Entities

Corma's save() and saveAll() repository methods do not save any associations, so you must override save() in order to save associated entities.
Use saveWith() to wrap saving in a transaction, and use the RelationshipSaver to save each relationship.

```php
class YourDataObjectRepository extend ObjectRepository 
{
   public function save(DataObjectInterface $object)
   {
      $this->saveWith($object, function(array $objects){
            $saver = $this->objectMapper->getRelationShipSaver();
            $saver->saveMany($objects, OtherObject::class);
            $saver->saveManyToMany($objects, SomeOtherObject::class, 'link_table');
      });
   }
}
``` 