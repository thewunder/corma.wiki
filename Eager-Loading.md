Foreign relationships can be loaded onto an array of data objects via the load method on ObjectMapper. 
Below are the steps for loading each type of relationship.  On each relationship attribute there are optional parameters
to define the name of the needed link column(s) / getters.  If you fail to implement any of the required methods a 
MethodNotImplementedException will be thrown. All relationships can be loaded by calling the orm load method.

```php
$objects = $orm->findBy(MyObject::class, [...]);
$orm->load($objects, 'propertyToLoad', 'secondProperty'); 

//Or to load all relationships
$orm->load($objects, '*');
```

## One to One / Many to One
1. Loading Object must have a getter for the id of the foreign object.
2. Loading Object must have a setter for the foreign object.
3. Property must be typed with the foreign object class.
4. Must have the OneToOne relationship attribute

```php
class MyObject
{
   #[OneToOne()]
   private ?ForeignObject $foreignObject = null; 

   public function getForeignObjectId()
   //..

   public function setForeignObject(ForeignObject $object)
   //..
}
```

## One to Many
1. Foreign Object must have a getter for the id of the loading object.
2. Loading Object must have a setter for the foreign objects.
3. Property must have the OneToMany attribute, with the class being loaded.
4. Property must have an array type hint.

```php
class ForeignObject
{
   public function getMyObjectId()
   //..
}

class MyObject
{
   #[OneToMany(ForeignObject::class)]
   private ?array $foreignObjects = null;
    
   /**
   * @param ForeignObject[] $objects
   */
   public function setForeignObjects(array $object)
   //..
}
```

## Many to Many
1. Loading Object must have a setter for the foreign objects.
2. There must be a link table with myObjectId and foreignObjectId columns.
3. Property must have the ManyToMany attribute, with the class being loaded and name of the link table.
4. Property must have an array type hint.

```php
class MyObject
{
   #[ManyToMany(ForeignObject::class, 'my_foreign_links')]
   private ?array $foreignObjects = null;

   /**
   * @param ForeignObject[] $objects
   */
   public function setForeignObjects(array $object)
   //..
}
```


## Polymorphic
1. Loading object must have a setter for the polymorphic object.
2. Loading object must have a getter for the id and class columns.
3. Property must have the Polymorphic attribute.
4. All classes to be loaded must be in the same namespace as the loading class or be in the namespace provided to the attribute.

```php
class MyObject
{
   #[Polymorphic()]
   private ?BaseClass $polymorphic = null;
   
   private ?int $polymorphicId = null;
   private ?string $polymorphicClass = null;

   public function setPolymorphic(BaseClass $object)
   //...
   
   public function getPolymorphicId(): ?int
   //...
   
   public function getPolymorphicClass(): ?string
   //...
}
```



## Chaining Loads

But what if you need to load objects on the objects you just loaded?  These methods return the loaded objects, so you can chain load calls like the following example:

```php
$objects = $orm->findBy(MyObject::class, [...]);
$loadedForeignObjects = $orm->load($objects, 'foreignObject');
$loadedExampleObjects = $orm->load($loadedForeignObjects, 'exampleObjects');
$orm->load($loadedExampleObjects, 'anotherObject');
```
