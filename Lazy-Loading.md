Corma doesn't automatically do any lazy loading.  This is by design, the main performance killer of most ORM libraries is lazy loading.  Implementing lazy loading however is not hard.  First inject the ObjectManager as a dependency into your data objects in your repository.

And in your data object:

```php
class MyObject extends DataObject 
{

protected ?AssociatedObject $associatedObject = null;
protected ?int $associatedObjectId = null;

public function __construct(private ObjectMapper $orm)
{
}


public function getAssociatedObject(): AssociatedObject
{
    if ($this->associatedObject) {
        return $this->associatedObject;
    }

    return this->associatedObject = $this->orm->find(AssociatedObject::class, $this->associatedObjectId);
}
//...
```

Loading a many-to-one relationship would be similar, using findBy() instead of find().

```php

/**
* @return AssociatedObject[]
*/
public function getAssociatedObjects(): array
{
    if (is_array($this->associatedObjects)) {
        return $this->associatedObjects;
    }

    return this->associatedObjects = $this->orm->findBy(AssociatedObject::class, ['myObjectId'=>$this->id]);
}
```
