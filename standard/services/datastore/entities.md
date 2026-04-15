<!--
 Copyright 2021 Google LLC

 Licensed under the Apache License, Version 2.0 (the "License");
 you may not use this file except in compliance with the License.
 You may obtain a copy of the License at

     https://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
-->

# Entities, properties, and keys

Not applicable to this runtime.

Data objects in Datastore are known as *entities*. An entity has one or more
named *properties*, each of which can have one or more values. Entities of the
same kind do not need to have the same properties, and an entity's values for a
given property do not all need to be of the same data type. (If necessary, an
application can establish and enforce such restrictions in its own data model.)

Datastore supports a variety of data types for property values. These include,
among others:

-   Integers
-   Floating-point numbers
-   Strings
-   Dates
-   Binary data

For a full list of types, see [Properties and value
types](#Properties_and_value_types).

Each entity in Datastore has a *key* that uniquely identifies it. The key
consists of the following components:

-   The *namespace* of the entity, which allows for [multitenancy](../multitenancy/index.md)
-   The [*kind*](#Kinds_and_identifiers) of the entity, which categorizes it for the purpose of Datastore queries
-   An [*identifier*](#Kinds_and_identifiers) for the individual entity, which can be either
    -   a *key name* string
    -   an integer *numeric ID*
-   An optional [*ancestor path*](#Ancestor_paths) locating the entity within the Datastore hierarchy

> **Caution:** Don't name a property "key." This name is reserved
> for a special property used to store the Model key. Though it may work
> locally, a property named "key" will prevent deployment to App Engine.

An application can fetch an individual entity from Datastore using the entity's
key, or it can retrieve one or more entities by issuing a [*query*](queries)
based on the entities' keys or property values.

The Java App Engine SDK includes a simple API, provided in the package
[`com.google.appengine.api.datastore`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore.html),
that supports the features of Datastore directly. All of the examples in this
document are based on this low-level API; you can choose to use it either
directly in your application or as a basis on which to build your own data
management layer.

The Go App Engine SDK includes [a
package](https://cloud.google.com/appengine/docs/standard/go/datastore/reference)
for representing Datastore entities as Go structs, and for storing and
retrieving them in Datastore.

Datastore itself does not enforce any restrictions on the structure of entities,
such as whether a given property has a value of a particular type; this task is
left to the application.

## Kinds and identifiers

Each Datastore entity is of a particular *kind,* which categorizes the entity
for the purpose of queries: for instance, a human resources application might
represent each employee at a company with an entity of kind `Employee`. In the
Java Datastore API, you specify an entity's kind when you create it, as an
argument to the
[`Entity()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Entity.html#com_google_appengine_api_datastore_Entity_Entity_java_lang_String_)
constructor. In the Go Datastore API, you specify an entity's kind when you
create a
[datastore.Key](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#Key).
All kind names that begin with two underscores (`__`) are reserved and may not
be used.

The following example creates an entity of kind `Employee`, populates its
property values, and saves it to Datastore:

[View `EntitiesTest.java` on GitHub (region:
kind_example)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

```go
import (
	"context"
	"time"

	"google.golang.org/appengine/v2"
	"google.golang.org/appengine/v2/datastore"
)

type Employee struct {
	FirstName          string
	LastName           string
	HireDate           time.Time
	AttendedHRTraining bool
}

func f(ctx context.Context) {
	// ...
	employee := &Employee{
		FirstName: "Antonio",
		LastName:  "Salieri",
		HireDate:  time.Now(),
	}
	employee.AttendedHRTraining = true

	key := datastore.NewIncompleteKey(ctx, "Employee", nil)
	if _, err := datastore.Put(ctx, key, employee); err != nil {
		// Handle err
	}
	// ...
}
```

The `Employee` type declares four fields for the data model: `FirstName`,
`LastName`, `HireDate`, and `AttendedHRTraining`.

In addition to a kind, each entity has an *identifier*, assigned when the entity
is created. Because it is part of the entity's key, the identifier is associated
permanently with the entity and cannot be changed. It can be assigned in either
of two ways:

* Your application can specify its own *key name* string for the entity.
* You can have Datastore automatically assign the entity an
    integer *numeric ID*.

To assign an entity a key name, provide the name as the second argument to the
constructor when you create the entity:

[View `EntitiesTest.java` on GitHub (region:
identifiers_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

To have Datastore assign a numeric ID automatically, omit this argument:

[View `EntitiesTest.java` on GitHub (region:
identifiers_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

To assign an entity a key name, provide a non-empty `stringID` argument to
[`datastore.NewKey`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#NewKey):

To have Datastore assign a numeric ID automatically, use an empty `stringID`
argument:

### Assigning identifiers

Datastore can be configured to generate auto IDs using [two different auto id
policies](../../reference/app-yaml.md#auto_policy_id):

-   The `default` policy generates a random sequence of unused IDs that are
    approximately uniformly distributed. Each ID can be up to 16 decimal digits
    long.
-   The `legacy` policy creates a sequence of non-consecutive smaller integer
    IDs.

If you want to display the entity IDs to the user, and/or depend upon their
order, the best thing to do is use manual allocation.

Note: Instead of using key name strings or generating numeric IDs automatically,
advanced applications may sometimes wish to assign their own numeric IDs
manually to the entities they create. Be aware, however, that there is nothing
to prevent Datastore from assigning one of your manual numeric IDs to another
entity. The only way to avoid such conflicts is to have your application obtain
a block of IDs with the methods
[`DatastoreService.allocateIds()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreService.html#com_google_appengine_api_datastore_DatastoreService_allocateIds_java_lang_String_long_)
or
[`AsyncDatastoreService.allocateIds()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/AsyncDatastoreService.html#com_google_appengine_api_datastore_AsyncDatastoreService_allocateIds_java_lang_String_long_)
[`datastore.AllocateIDs`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#AllocateIDs)
function. Datastore's automatic ID generator will keep track of IDs that have
been allocated with these methods this function and will avoid reusing them for
another entity, so you can safely use such IDs without conflict.

Datastore generates a random sequence of unused IDs that are approximately
uniformly distributed. Each ID can be up to 16 decimal digits long.

## Ancestor paths

Entities in Cloud Datastore form a hierarchically structured space similar to
the directory structure of a file system. When you create an entity, you can
optionally designate another entity as its *parent;* the new entity is a *child*
of the parent entity (note that unlike in a file system, the parent entity need
not actually exist). An entity without a parent is a <em>root entity.</em> The
association between an entity and its parent is permanent, and cannot be changed
once the entity is created. Cloud Datastore will never assign the same numeric
ID to two entities with the same parent, or to two root entities (those without
a parent).

An entity's parent, parent's parent, and so on recursively, are its *ancestors;*
its children, children's children, and so on, are its *descendants.* A root
entity and all of its descendants belong to the same *entity group.* The
sequence of entities beginning with a root entity and proceeding from parent to
child, leading to a given entity, constitute that entity's *ancestor path.* The
complete key identifying the entity consists of a sequence of kind-identifier
pairs specifying its ancestor path and terminating with those of the entity
itself:

```
[Person:GreatGrandpa, Person:Grandpa, Person:Dad, Person:Me]
```

For a root entity, the ancestor path is empty and the key consists solely of the
entity's own kind and identifier:

```
[Person:GreatGrandpa]
```

This concept is illustrated by the following diagram:
<img src="/datastore/img/entity-group.svg" alt="Shows relationship of root entity to child
entities in entity group" width=700>

To designate an entity's parent, provide the parent entity's key as an argument
to the
[`Entity()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Entity.html#com_google_appengine_api_datastore_Entity_Entity_java_lang_String_java_lang_String_com_google_appengine_api_datastore_Key_)
constructor when creating the child entity. You can get the key by calling the
parent entity's
[`getKey()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Entity.html#com_google_appengine_api_datastore_Entity_getKey__)
method:

[View `EntitiesTest.java` on GitHub (region:
parent_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

If the new entity also has a key name, provide the key name as the second
argument to the `Entity()` constructor and the key of the parent entity as the
third argument:

[View `EntitiesTest.java` on GitHub (region:
parent_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

To designate an entity's parent, use the `parent` argument to
[`datastore.NewKey`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#NewKey).
The value of this argument should be the parent entity's key.. The following
example creates an entity of kind `Address` and designates an `Employee` entity
as its parent:

## Transactions and entity groups

Every attempt to create, update, or delete an entity takes place in the context
of a [*transaction*](transactions.md). A single transaction can include any
number of such operations. To maintain the consistency of the data, the
transaction ensures that all of the operations it contains are applied to
Datastore as a unit or, if any of the operations fails, that none of them are
applied. Furthermore, all strongly- consistent reads (ancestor queries or gets)
performed within the same transaction observe a consistent snapshot of the data.

Note: If your application receives an error exception when attempting to commit
a transaction, it does not necessarily mean that the transaction has failed. It
is possible to receive a
[`DatastoreTimeoutException`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreTimeoutException.html)
or
[`DatastoreFailureException`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreFailureException.html)

an error even when a transaction has been committed and will eventually be
applied successfully. Whenever possible, structure your Datastore transactions
so that the end result will be unaffected if the same transaction is applied
more than once.

As mentioned above, an entity group is a set of entities connected through
ancestry to a common root element. The organization of data into entity groups
can limit what transactions can be performed:

-   All the data accessed by a transaction must be contained in at most 25
    entity groups.
-   If you want to use queries within a transaction, your data must be organized
    into entity groups in such a way that you can specify ancestor filters that
    will match the right data.
-   There is a write throughput limit of about one transaction per second within
    a single entity group. This limitation exists because
    Datastore performs masterless, synchronous replication of each
    entity group over a wide geographic area to provide high reliability and
    fault tolerance.

In many applications, it is acceptable to use eventual consistency (i.e. a
non-ancestor query spanning multiple entity groups, which may at times return
slightly stale data) when obtaining a broad view of unrelated data, and then to
use strong consistency (an ancestor query, or a `get` of a single entity) when
viewing or editing a single set of highly related data. In such applications, it
is usually a good approach to use a separate entity group for each set of highly
related data. For more information, see [Structuring for Strong
Consistency](structuring-for-strong-consistency.md).

Note: Avoid storing sensitive information in the entity group key. Entity group
keys may be retained after the entity group is deleted in order to provide fast
and reliable service across Datastore.

## Properties and value types

The data values associated with an entity consist of one or more *properties.*
Each property has a name and one or more values. A property can have values of
more than one type, and two entities can have values of different types for the
same property. Properties can be indexed or unindexed (queries that order or
filter on a property *P* will ignore entities where *P* is unindexed). An entity
can have at most 20,000 indexed properties.

Note: Properties with multiple values can be useful, for instance, when
performing queries with equality filters: an entity satisfies the query if any
of its values for a property matches the value specified in the filter. For more
details on multiple-valued properties, including issues you should be aware of,
see the [Datastore Queries](queries) page.

<a name="Value_type_sort_order"></a>The following value types are supported:

Value type                            | Java type(s)
| Sort order                                                     | Notes
------------------------------------- |
-----------------------------------------------------------------------------------------------------------------------------------------------------------------
| -------------------------------------------------------------- | ----- Integer
|
`short`<br>`int`<br>`long`<br>`java.lang.Short`<br>`java.lang.Integer`<br>`java.lang.Long`
| Numeric                                                        | Stored as
long integer, then converted to the field type<br><br>Out-of-range values
overflow Floating-point number                 |
`float`<br>`double`<br>`java.lang.Float`<br>`java.lang.Double`
| Numeric                                                        | 64-bit double
precision,<br>IEEE 754 Boolean                               |
`boolean`<br>`java.lang.Boolean`
| `false`<`true`                                                 | Text string
(short)                   | `java.lang.String`
| Unicode                                                        | Up to 1500
bytes<br><br>Values greater than 1500 bytes throw `IllegalArgumentException`
Text string (long)                    |
[`com.google.appengine.api.datastore.Text`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Text.html)
| None                                                           | Up to 1
megabyte<br><br>Not indexed Byte string (short)                   |
[`com.google.appengine.api.datastore.ShortBlob`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/ShortBlob.html)
| Byte order                                                     | Up to 1500
bytes<br><br>Values longer than 1500 bytes throw `IllegalArgumentException` Byte
string (long)                    |
[`com.google.appengine.api.datastore.Blob`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Blob.html)
| None                                                           | Up to 1
megabyte<br><br>Not indexed Date and time                         |
`java.util.Date`
| Chronological                                                  | Geographical
point                    |
[`com.google.appengine.api.datastore.GeoPt`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/GeoPt.html)
| By latitude,<br>then longitude                                 | Postal
address                        |
[`com.google.appengine.api.datastore.PostalAddress`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/PostalAddress.html)
| Unicode                                                        | Telephone
number                      |
[`com.google.appengine.api.datastore.PhoneNumber`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/PhoneNumber.html)
| Unicode                                                        | Email address
|
[`com.google.appengine.api.datastore.Email`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Email.html)
| Unicode                                                        | Google
Accounts user                  |
[`com.google.appengine.api.users.User`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/users/User.html)
| Email address<br>in Unicode order                              | Instant
messaging handle              |
[`com.google.appengine.api.datastore.IMHandle`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/IMHandle.html)
| Unicode                                                        | Link
|
[`com.google.appengine.api.datastore.Link`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Link.html)
| Unicode                                                        | Category
|
[`com.google.appengine.api.datastore.Category`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Category.html)
| Unicode                                                        | Rating
|
[`com.google.appengine.api.datastore.Rating`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Rating.html)
| Numeric                                                        | Datastore key
|
[`com.google.appengine.api.datastore.Key`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Key.html)<br>or
the referenced object (as a child) | By path elements<br>(kind,
identifier,<br>kind, identifier...) | Up to 1500 bytes<br><br>Values longer than
1500 bytes throw `IllegalArgumentException` Blobstore key
|
[`com.google.appengine.api.blobstore.BlobKey`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/blobstore/BlobKey.html)
| Byte order                                                     | [Embedded
entity](#Embedded_entities) |
[`com.google.appengine.api.datastore.EmbeddedEntity`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/EmbeddedEntity.html)
| None                                                           | Not indexed
Null                                  | `null`
| None                                                           |

Important: We strongly recommend that you avoid storing a `users.User` as a
property value, because this includes the email address along with the unique
ID. If a user changes their email address and you compare their old, stored
`user.User` to the new `user.User` value, they won't match. Instead, use the
`User` *user ID value* as the user's stable unique identifier.

Value type                     | Go type(s)
| Sort order                                                     | Notes
------------------------------ |
----------------------------------------------------------------------- |
-------------------------------------------------------------- | ----- Integer
| `int`<br>`int8`<br>`int16`<br>`int32`<br>`int64`                        |
Numeric                                                        | 64-bit integer,
signed Floating-point number          | `float32`<br>`float64`
| Numeric                                                        | 64-bit double
precision,<br>IEEE 754 Boolean                        | `bool`
| `false`<`true`                                                 | String
(short)                 | `string`
| Unicode<br>                                                    | Up to 1500
bytes. Values longer than 1500 bytes result in an error at runtime. String
(long)                  | `string` (with `noindex`)
| None                                                           | Up to 1
megabyte<br><br>Not indexed Byte slice (short)             |
`datastore.ByteString`                                                  | Byte
order                                                     | Up to 1500 bytes.
Values longer than 1500 bytes result in an error at runtime. Byte slice (long)
| `[]byte`                                                                | None
| Up to 1 megabyte<br><br>Not indexed Date and time                  |
`time.Time`                                                             |
Chronological                                                  | Geographical
point             |
[`appengine.GeoPoint`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest#google_golang_org_appengine_v2_GeoPoint)
| By latitude,<br>then longitude                                 | Datastore key
| [`*datastore.Key`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#Key) | By
path elements<br>(kind, identifier,<br>kind, identifier...) | Blobstore key
|
[`appengine.BlobKey`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest#google_golang_org_appengine_v2_BlobKey)
| Byte order                                                     |

You can also use a `struct` or `slice` to aggregate properties. See [the
Datastore
reference](https://cloud.google.com/appengine/docs/standard/go/datastore/reference)
for more details.

For text strings and unencoded binary data (byte strings), Datastore supports
two value types:

-   Short strings (up to 1500 bytes) are indexed and can be used in query filter
    conditions and sort orders.
-   Long strings (up to 1 megabyte) are not indexed and cannot be used in query
    filters and sort orders.

Note: The long byte string type is named
[`Blob`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Blob.html)
in the Datastore API. This type is unrelated to blobs as used in the [Blobstore
API](../blobstore.md).

<a name="Value_type_ordering"></a>

When a query involves a property with values of mixed types, Datastore uses a
deterministic ordering based on the internal representations:

1.  Null values
1.  Fixed-point numbers
    *  Integers
    *  Dates and times

    *  Ratings

1.  Boolean values
1.  Byte sequences
    *  Byte slices (short)Byte string
    *  Unicode string
    *  Blobstore keys
1.  Floating-point numbers
1.  Geographical points

1.  Google Accounts users

1.  Datastore keys

Because long text strings, long byte strings, and embedded entitieslong byte
slices and long strings are not indexed, they have no ordering defined.

Note: Integers and floating-point numbers are considered separate types in
Datastore. If an entity uses a mix of integers and floats for the same property,
all integers will be sorted before all floats: for example,<br><br>`7` < `3.2`

## Working with entities

Applications can use the Datastore API to create, retrieve, update, and delete
entities. If the application knows the complete key for an entity (or can derive
it from its parent key, kind, and identifier), it can use the key to operate
directly on the entity. An application can also obtain an entity's key as a
result of a Datastore query; see the [Datastore Queries](queries) page for more
information.

The Java Datastore API uses methods of the
[`DatastoreService`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreService.html)
interface to operate on entities. You obtain a `DatastoreService` object by
calling the static method
[`DatastoreServiceFactory.getDatastoreService()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/IDatastoreServiceFactory.html#com_google_appengine_api_datastore_IDatastoreServiceFactory_getDatastoreService_com_google_appengine_api_datastore_DatastoreServiceConfig_):

[View `EntitiesTest.java` on GitHub (region:
working_with_entities)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

### Creating an entity

You can create a new entity by constructing an instance of class
[`Entity`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Entity.html),
supplying the entity's kind as an argument to the
[`Entity()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Entity.html#com_google_appengine_api_datastore_Entity_Entity_java_lang_String_)
constructor.

After populating the entity's properties if necessary, you save it to the
datastore by passing it as an argument to the
[`DatastoreService.put()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreService.html#com_google_appengine_api_datastore_DatastoreService_put_com_google_appengine_api_datastore_Entity_)
method. You can specify the entity's key name by passing it as the second
argument to the constructor:

[View `EntitiesTest.java` on GitHub (region:
creating_an_entity_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

If you don't provide a key name, Datastore will automatically generate a numeric
ID for the entity's key:

[View `EntitiesTest.java` on GitHub (region:
creating_an_entity_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

### Retrieving an entity

To retrieve an entity identified by a given key, pass the
[`Key`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Key.html)
object to the
[`DatastoreService.get()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreService.html#com_google_appengine_api_datastore_DatastoreService_get_com_google_appengine_api_datastore_Key_)
method:

[View `EntitiesTest.java` on GitHub (region:
retrieving_an_entity)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

### Updating an entity

To update an existing entity, modify the attributes of the Entity object, then
pass it to the
[`DatastoreService.put()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreService.html#com_google_appengine_api_datastore_DatastoreService_put_com_google_appengine_api_datastore_Entity_)
method. The object data overwrites the existing entity. The entire object is
sent to Datastore with every call to `put()`.

Note: The Datastore API does not distinguish between creating a new entity and
updating an existing one. If the object's key represents an entity that already
exists, the put() method overwrites the existing entity. You can use a
[transaction](../../../transactions.md) to test whether an entity with a given
key exists before creating one.

### Deleting an entity

Given an entity's key, you can delete the entity with the
[`DatastoreService.delete()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreService.html#com_google_appengine_api_datastore_DatastoreService_delete_com_google_appengine_api_datastore_Key____)
method:

[View `EntitiesTest.java` on GitHub (region:
deleting_an_entity)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

### Repeated properties

You can store multiple values within a single property.

[View `EntitiesTest.java` on GitHub (region:
repeated_properties)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

### Embedded entities

You may sometimes find it convenient to embed one entity as a property of
another entity. This can be useful, for instance, for creating a hierarchical
structure of property values within an entity. The Java class
[`EmbeddedEntity`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/EmbeddedEntity.html)
allows you to do this:

[View `EntitiesTest.java` on GitHub (region:
embedded_entities_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

When an embedded entity is included in indexes, you can query on subproperties.
If you exclude an embedded entity from indexing, then all subproperties are also
excluded from indexing. You can optionally associate a key with an embedded
entity, but (unlike a full-fledged entity) the key is not required and, even if
present, cannot be used to retrieve the entity.

Instead of populating the embedded entity's properties manually, you can use the
[`setPropertiesFrom()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/PropertyContainer.html#com_google_appengine_api_datastore_PropertyContainer_setPropertiesFrom_com_google_appengine_api_datastore_PropertyContainer_)
method to copy them from an existing entity:

[View `EntitiesTest.java` on GitHub (region:
embedded_entities_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

You can later use the same method to recover the original entity from the
embedded entity:

[View `EntitiesTest.java` on GitHub (region:
embedded_entities_3)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

### Batch operations

The `DatastoreService` methods
[`put()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreService.html#com_google_appengine_api_datastore_DatastoreService_put_java_lang_Iterable_com_google_appengine_api_datastore_Entity__),
[`get()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreService.html#com_google_appengine_api_datastore_DatastoreService_get_java_lang_Iterable_com_google_appengine_api_datastore_Key__),
and
[`delete()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreService.html#com_google_appengine_api_datastore_DatastoreService_delete_java_lang_Iterable_com_google_appengine_api_datastore_Key__)
(and their AsyncDatastoreService counterparts) have batch versions that accept
an
[iterable](https://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Iterable.html)
object (of class
[`Entity`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Entity.html)
for `put()`,
[`Key`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Key.html)
for `get()` and `delete()`) and use it to operate on multiple entities in a
single Datastore call:

[View `EntitiesTest.java` on GitHub (region:
gae_batch_operations)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/java25_samples/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

These batch operations group all the entities or keys by entity group and then
perform the requested operation on each entity group in parallel. Such batch
calls are faster than making separate calls for each individual entity, because
they incur the overhead for only one service call. If multiple entity groups are
involved, the work for all the groups is performed in parallel on the server
side.

Note: A batch `put()` or `delete()` call may succeed for some entities but not
others. If it is important that the call succeed completely or fail completely,
use a [transaction](../../../transactions.md) with all affected entities in the
same entity group. Attempting a batch operation inside a transaction with
entities or keys belonging to multiple entity groups will result in an
`IllegalArgumentException`.

### Generating keys

Applications can use the class
[`KeyFactory`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/KeyFactory.html)
to create a
[`Key`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Key.html)
object for an entity from known components, such as the entity's kind and
identifier. For an entity with no parent, pass the kind and identifier (either a
key name string or a numeric ID) to the static method
[`KeyFactory.createKey()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/KeyFactory.html#com_google_appengine_api_datastore_KeyFactory_createKey_java_lang_String_long_)
to create the key. The following examples create a key for an entity of kind
`Person` with key name `"GreatGrandpa"` or numeric ID `74219`:

[View `EntitiesTest.java` on GitHub (region:
generating_keys_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

If the key includes a path component, you can use the helper class
[`KeyFactory.Builder`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/KeyFactory/Builder.html)
to build the path. This class's
[`addChild`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/KeyFactory/Builder.html#com_google_appengine_api_datastore_KeyFactory_Builder_addChild_java_lang_String_long_)
method adds a single entity to the path and returns the builder itself, so you
can chain together a series of calls, beginning with the root entity, to build
up the path one entity at a time. After building the complete path, call
[`getKey`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/KeyFactory/Builder.html#com_google_appengine_api_datastore_KeyFactory_Builder_getKey__)
to retrieve the resulting key:

[View `EntitiesTest.java` on GitHub (region:
generating_keys_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

Class `KeyFactory` also includes the static methods
[`keyToString`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/KeyFactory.html#com_google_appengine_api_datastore_KeyFactory_keyToString_com_google_appengine_api_datastore_Key_)
and
[`stringToKey`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/KeyFactory.html#com_google_appengine_api_datastore_KeyFactory_stringToKey_java_lang_String_)
for converting between keys and their string representations:

[View `EntitiesTest.java` on GitHub (region:
generating_keys_3)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

The string representation of a key is "web-safe": it does not contain characters
considered special in HTML or in URLs.

Note: The `KeyFactory.keyToString` method is different from
[`Key.toString`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Key.html#com_google_appengine_api_datastore_Key_toString__),
which returns a human-readable string suitable for use in debugging and logging.
If you need a string value that can be converted to a usable key, use
`KeyFactory.keyToString`.<br><br>Note also that a key's string representation is
not encrypted: a user can decode the key string to extract its components,
including the kinds and identifiers of the entity and its ancestors. If it is
important to conceal this information from the user, you must encrypt the key
string yourself before sending it to the user.

### Creating an entity

In Go, you create a new entity by constructing an instance of a Go struct,
populating its fields, and calling
[`datastore.Put`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#Put)
to save it to Datastore. Only exported fields (beginning with an upper case
letter) will be saved to Datastore. You can specify the entity's key name by
passing a non-empty `stringID` argument to
[`datastore.NewKey`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#NewKey):

If you provide an empty key name, or use
[`datastore.NewIncompleteKey`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#NewIncompleteKey),
Datastore will automatically generate a numeric ID for the entity's key:

### Retrieving an entity

To retrieve an entity identified by a given key, pass the `*datastore.Key` as an
argument to the
[`datastore.Get`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#Get)
function. You can generate the `*datastore.Key` using the
[`datastore.NewKey`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#NewKey)
function.

`datastore.Get` populates an instance of the appropriate Go struct.

### Updating an entity

To update an existing entity, modify the attributes of the struct, then call
[`datastore.Put`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#Put).
The data overwrites the existing entity. The entire object is sent to {{
datastore_name_short }} with every call to `datastore.Put`.

Note: The Datastore API does not distinguish between creating a new entity and
updating an existing one. If the key represents an entity that already exists,
the `datastore.Put` function overwrites the existing entity. You can use a
transaction to test whether an entity with a given key exists before creating
one.

### Deleting an entity

Given an entity's key, you can delete the entity with the
[`datastore.Delete`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#Delete)
function:

### Batch operations

[`datastore.Put`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#Put),
[`datastore.Get`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#Get)
and
[`datastore.Delete`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#Delete)
have bulk variants called
[`datastore.PutMulti`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#PutMulti),
[`datastore.GetMulti`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#GetMulti)
and
[`datastore.DeleteMulti`](https://cloud.google.com/appengine/docs/standard/go/datastore/reference#DeleteMulti).
They permit acting on multiple entities in a single Datastore call:

Batch operations do not change your costs. You will be charged for every key in
a batched operation, whether or not each key exists. The size of the entities
involved in an operation does not affect the cost.

Note: A call to `datastore.PutMulti` or `datastore.DeleteMulti` may succeed for
some entities but not others. If it is important that the call succeed
completely or fail completely, you must use a transaction, and all affected
entities must be in the same entity group.

### Using an empty list

Datastore historically did not have a representation for a property representing
an empty list. The Java SDK worked around this by storing empty collections as
null values, so there is no way to distinguish between null values and empty
lists. To maintain backward compatibility, this remains the default behavior,
synopsized as follows:

*   Null properties are written as null to Datastore
*   Empty collections are written as null to Datastore
*   A null is read as null from Datastore
*   An empty collection is read as null.

Important: A read modify write of an entity with an empty list will cause that
list to be turned into a null value.

However, if you change the default behavior, the SDK for Java will support
storage of empty lists. **We recommend you consider the implications of changing
the default behavior of your application and then turn on support for empty
lists**.

To change default behavior so you can use empty lists, set the
[DATASTORE_EMPTY_LIST_SUPPORT](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreServiceConfig.html#com_google_appengine_api_datastore_DatastoreServiceConfig_DATASTORE_EMPTY_LIST_SUPPORT)
property during your app initialization as follows:

System.setProperty(DatastoreServiceConfig.DATASTORE_EMPTY_LIST_SUPPORT,
Boolean.TRUE.toString());

With this property set to `true` as shown above:

*   Null properties are written as null to Datastore
*   Empty collections are written as empty list to Datastore
*   A null is read as null from Datastore
*   When reading from Datastore an empty list is returned as an
    empty Collection.

Important: Your queries might be affected when you turn on empty list support.
Null values are indexed in Datastore but empty lists are not. If you were
storing empty lists as nulls and then querying for null to find them, then
changing to empty list will cause these queries to not return results.

We recommend using the
<a href="/appengine/docs/standard/services/ndb">NDB Client Library for Datastore</a>,
which has several benefits compared to this client library, such as automatic
entity caching via the Memcache API. If you are currently using the older DB
Client Library, see the
<a href="/appengine/docs/standard/services/ndb/db_to_ndb">DB to NDB Migration Guide</a>.
