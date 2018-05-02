Digitalis is the database layer for Foxglove.  The aim is to provide a unifying abstraction layer atop existing database APIs, which will form that basis for an ORM.

```
[                   ORM                   ]
[   [Table]  [Table] ... [query] [query]  ]


[     Database Abstraction Layer (DAL)    ]


[                 Driver                  ]

```

The Driver puts the same interface on all the various database libraries, and returns rows of data in response to queries.  Intial drivers need to be

  * MySQL / MariaDB
  * Sqlite
  * PostgreSQL
  * Oracle
  * SQL Server

The DAL manages a pool of database connections and translating ORM queries back into ORM objects. A query can be in explicit SQL, in which case only a set of rows is available, or as an ORM query.  In the latter case the result set can be a series of rows, a simple object or an ORM object (the default).  When a database result set is translated to an object, we get back the fully structured object ie repeated data are condensed to a single object, child rows appear in an array etc.  There is also the option to get back all the data at once in an array, or one row / outer object at a time. Options for this include callbacks, promises and  generator that allows the result set to be iterated.

The ORM is essentially a query builder.

In the ORM we have a set of objects, one for each table.  In the table is the set of fields in the database.  The fields are accessed through properties and contain eg their type as well as their value, and if they are nullable.  We also have a set of relations, defined in the table that contains a reference to another table. If we attach a version number to a field we can do eg automatic upgrades to the underlying data structure.

When querying for data, we start with the primary table and call its select method with a set of fields.  These can be on the table or on related tables. eg

```Javascript
mytable.select(mytable.name, mytable.lastUpdateUser.name, mytable.orders.orderlines.product)
```

We can specify all the fields in a table or subtable. What's best? `mytable["*"]` or `mytable.all()` or simply `mytable` ?

We don't want to create deep objects all the time so eg lastUpdateUser in the example above is created on demand using a generic getter in a proxy.  See [StackOverflow](https://stackoverflow.com/a/40714458/5784558)

```Javascript
class ExtendableProxy {
    constructor() {
        return new Proxy(this, {
            set: (object, key, value, proxy) => {
                object[key] = value;
                console.log('PROXY SET');
                return true;
            }
        });
    }
}

class ChildProxyClass extends ExtendableProxy {}

let myProxy = new ChildProxyClass();

// Should set myProxy.a to 3 and print 'PROXY SET' to the console:
myProxy.a = 3;
```

The presence of the subtable fields in the field set, together with the relation information embedded in the objects, should enable us to generate the select statement including all from and join clauses.  Left joins are generated when the field can be nullable.  Thereafter we add where, orderby, groupby and having clauses by using additional functions.  We still need to work out exactly how to do complicated Where clauses to get the ANDs and ORs sorted out properly.  At some point we also need a solution for scalar functions.

This returns a query object.

Query objects can be used in the place of tables to form sub queries and can be combined with eg Union clauses.

When a query is executed, the DAL uses the field and table structure within it to create "on change of" processing that enables us to build the object structure, whether simple JS objects or full blown ORM objects.  For the latter to work the ORM objects need to be registered with the DAL.

Within the SQL generated from the query we need to use aliases for fields and tables. Using quotes or backticks we should be able to include dots in the name, so we alias `mytable.lastUpdateUser.name` to

```SQL
mytable_lastUpdateUser.name as "mytable.lastUpdateUser.name" ...
FROM mytable 
JOIN(user as "mytable_lastUpdateUser" on ....)
```

This is rather longwinded so on the query we should have a flag to say whether to use meaningful aliases or just the next available letter, keeping a lookup table of letter to ORM object for this query.  The dotted syntax of the field alias allows us to find & create the correct object for the data by splitting the fieldname on the dots. Alternatively, we should be able to use the list of fields to work out how to decode the result set rather than rely on metadata coming back from the query.

Transactions could be managed in two ways.  One is to build a transaction object of a set of statements that is then executed through the DAL in one apparent function call (whether the SQL is sent to the DB as a multiline statement or one statement at a time on the same connnection).  Alternatively, the developer could create a transaction object through the DAL through which they then execute the various statements; the transaction object takes care of ensuring that all the statements execute on the same connection.

We want to create a package for DAL and ORM; we then need seperate packages for each driver to remove unnecessary dependencies. We should then be able to create a "digitalis_all" package that pulls down the core and all drivers. Pulling down a driver will also pull down the core.