This document describes the basics of the data model used in Cantiga. The data are stored in an ordinary, relational database accessed by Doctrine DBAL library, which is a layer over standard PDO module available in PHP.

While we use an ORM concept to some extent, we do not use Doctrine ORM or any general-purpose library. The entities are mostly used for editing and working with forms, while the presentation relies on fetching the raw data from the database. The approach is still evolving, as we are experimenting with new concepts and gaining more experience with our own domain. Right now we started moving towards bounded domains and ensuring that each module has its own self-contained entities, independent from one another, and tied only with events.

# Entities and repositories

An entity represents a single thing that can be edited, represented by an object of certain class. It can be an user, project or group within this project. The entity offers methods for accessing the data and modifying its state. Except possible references to other entities, there are no references to the framework services. If some method requires to operate on some service, the service is injected as a method argument. The solution with services injected directly into entities was tested by us at the very beginning and turned out to be hard to maintain in longer time.

A repository is a service class that contains code for managing a set of entities from certain perspective. We use the repository to convert a database row into the entity, and to persist it back to the database. The repository has an access to the framework services, such as database connections, transaction system, event dispatcher and all the changes shall be done in the context of a repository.

It is allowed to have multiple repositories for the same entity. To avoid code duplication, the piece of code that operates directly on the given entity (i.e. the one that performs the actual INSERT query) is a part of the entity, whereas the repository code adds the transaction support, event distribution etc. Technically it looks like this:

* `MyEntity::fetchXYZ()` - static methods for fetching a single entity according to certain criteria,
* `$entity->insert()` - methods for persisting the concrete entity,

Common features of those methods:

* the first argument is an instance of `Doctrine\DBAL\Connection`,
* assumption that the transaction is active,
* in certain circumstances they can use some lightweight services, such as translator or time formatter, but they generally do not deal with sending events to the system,
* methods `fetchXYZ()` return **FALSE** in case of missing row.

To sum up, the entity must provide a code for communicating with the database, whereas the repository is responsible for binding it with the rest of the application.

# Detailed look at an entity

Each entity should implement `IdentifiableInterface` which adds the `getId()` method, and contain a static method `fromArray($array, $prefix = '')` that converts an array into object. In the simplest form, they look like this:

    class MyEntity implements IdentifiableInterface
    {
        private $id;
 
        public static function fromArray($array, $prefix = '')
        {
            $item = new MyEntity;
            DataMappers::fromArray($item, $array, $prefix);
            return $item;
        }

        public function getId()
        {
            return $this->id;
        }

        public function setId($id)
        {
            DataMappers::noOverwritingId($this->id);
            $this->id = $id;
            return $this;
        }
    }

The `DataMappers` class offers several useful primitives for working with entities, such as the generic `fromArray()` method that uses the reflection to populate the object from an array. If the array contains data from multiple rows of different types, we can build two different entities from the it, if the array keys contain an additional prefix. By passing this prefix as a second argument to `fromArray()`, we can filter out only the keys of one row, and i.e. distinguish their identifiers (`foo_id` will go to `Foo` entity, `bar_id` will go to `Bar` entity). 

Another group of useful interfaces are `InsertableEntityInterface`, `EditableEntityInterface` and `RemovableEntityInterface`. They add the following methods: `insert()`, `update()` and `remove()`. Here we implement the persistence operations, using the database connection passed as the first and only argument:

    public function insert(Connection $conn)
    {
        $conn->insert(
            FooTables::MY_ENTITY_TBL,
            DataMappers::pick($this, ['name', 'type'])
        );
        return $this->id = $conn->lastInsertId();
    }

Explanation:

* `FooTables::MY_ENTITY_TBL` - table names are stored as constants in a special class in the root namespace of the bundle,
* `DataMappers::pick` - the reverse of `fromArray()`, serializes the specified fields of the object to the array.

The `pick()` method supports relations. In the database, the relation is always represented by `fooId` column that is a foreign key to another table. In the entity, we can create `$foo` field with `getFoo()` and `setFoo()` methods. We can create a static method `getRelationships()` that returns the names of all the fields that should be treated as relations:

    public static function getRelationships()
    {
        return ['project', 'category', 'entity'];
    }

If `pick()` method encounters a getter that is mapped to the relation specified above, it assumes that its value is an object that implements `IdentifiableInterface` and uses `getId()` method to extract its ID. The proper column name is generated by appending the *Id* suffix.

# Repository structure

TBW

# QueryBuilder

TBW

# Supplementary interfaces

TBW