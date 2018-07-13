Another big performance killer is large result sets.  Returning too many results at once leads to excessive memory usage, and poor performance.
The main way to deal with this is through limiting the maximum number of results returned, and then providing an easy way to get the next "page"
of results.  No one wants to look at a list of 5,000 of something anyway.

Corma provides an easy way to paginate through a PagedQuery object.  Pass a select query builder into the pagedQuery method in your repository, and return the PagedQuery instead of an array of results.

```php

class MyObjectRepository extends ObjectRepository 
{
    public function fetchSomething(int $pageSize = 100): PagedQuery
    {
        $qb = $this->queryHelper->buildSelectQuery($this->getTableName(), 'main.*',
                ['myColumn'=>'value'],  //where criteria
                ['name'=>'ASC']);
        return $this->pagedQuery($qb, $pageSize);
    }
}

```

And then to use it, use it as a iterator or call PagedQuery::getResults($page) with the page number to get an array of your objects.

```php

/** @var MyObjectRepository $repository */
$repository = $orm->getRepository(MyObject::class);
$pagedQuery = $repository->fetchSomething();

//use results directly in foreach
foreach($pagedQuery as $objects) {
    //do something with each page of results
}

//or you can retrieve a specific page (1 is the first page)
$objects = $pagedQuery->getResults(1);

```
