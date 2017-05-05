1. Is Corma a full-featured ORM?

    Yes, It can efficiently load and persist an object graph with one-to-one, one-to-many, and many-to many relationships.

1. Is Corma really high-performance?

    Yes, see [My Benchmark](https://github.com/thewunder/corma-benchmark) comparing Corma to Doctrine ORM.

1. Why is Corma faster than Doctrine?

    Mostly because Corma uses an upsert to insert / update multiple rows at a time when saving.
