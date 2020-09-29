Saving and deleting objects in Corma is very easy.  Create your object via create(), call setters to set data, and call the save() or saveAll() methods on the ObjectMapper to insert or update your objects, call delete() or deleteAll() to delete objects.  Unlike Doctrine ORM, everything is executed immediately, there is no flush method.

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

By default Corma's save() and saveAll() repository methods do not save any associations. To save related entities, extend saveRelationships on your object's repository, and return a closure using RelationshipSaver that will be used in save and saveAll to efficiently and safely persist child objects to the database.

```php
class YourDataObjectRepository extend ObjectRepository 
{
   protected function saveRelationships(): ?\Closure
   {
      return function(array $objects) {
            $saver = $this->objectMapper->getRelationShipSaver();
            $saver->saveOne($objects, MyObject::class);  //One-to-one relationship
            $saver->saveMany($objects, OtherObject::class); //One-to-many relationship
            $saver->saveManyToMany($objects, SomeOtherObject::class, 'link_table');
      });
   }
}
```

The behavior specified in your repository can be overridden when calling save or saveAll.

```php
$object = $orm->create(YourDataObject::class);
$object->setOtherObject($otherObject);

//only save OtherObject changes
$orm->save($objects, function(array $objects) {
    $saver = $this->objectMapper->getRelationShipSaver();
    $saver->saveMany($objects, OtherObject::class); //One-to-many relationship
});

//Or don't save any relationships
$orm->save($objects, null);

```

## Unit Of Work

Outside of your repositories you can easily wrap code in a transaction using a unit of work.

```php
class YourClass
{
    public function yourFunction()
    {
        //Create / retrieve some data objects...
        
        //functional style
        $this->corma->unitOfWork()->executeTransaction(function() use($object1, $object2) {
            $this->corma->save($object1);
            $object2->setObjectId($object1->getId());
            $this->corma->save($object2);
        });
        
        //doctrine style
        $unitOfWork = $this->corma->unitOfWork();
        
        $unitOfWork->save($object1);
        $unitOfWork->save($object2);
        $unitOfWork->delete($object3);
        $unitOfWork->flush(); //actually does the saves and delete in a transaction
    }
}
```