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

# Entities, Properties, and Keys

<aside class="note"> This API is supported for first-generation runtimes and can be used when
<a href="/appengine/docs/standard/java-gen2 python3 php-gen2
go/services/access">upgrading to corresponding second-generation runtimes</a>.
If you are updating to the App Engine Java 11/17 Python 3 PHP 7/8 Go 1.12+
runtime, refer to the <a
href="/appengine/migration-center/standard/migrate-to-second-gen/php-differences">migration
guide</a> to learn about your migration options for App Engine.
</aside>

Data objects in Datastore are known as *entities*. An entity has one or more
named *properties*, each of which can have one or more values. Entities of the
same kind do not need to have the same properties, and an entity's values for a
given property do not all need to be of the same data type. (If necessary, an
application can establish and enforce such restrictions in its own data model.)

Datastore supports a variety of [data types for property
values](#Properties_and_value_types). These include, among others:

- Integers
- Floating-point numbers
- Strings
- Dates
- Binary data

For a full list of types, see [Properties and value
types](/appengine/docs/legacy/standard/java/datastore/entities#Properties_and_value_types).

Each entity in Datastore has a *key* that uniquely identifies it. The key
consists of the following components:

<ul>
<li>The *namespace* of the entity, which allows for <a
href="/appengine/docs/legacy/standard/java/multitenancy/">multitenancy</a></li>
<li>The <a href="#Kinds_and_identifiers">*kind*</a> of the entity, which
categorizes it for the purpose of Datastore queries</li> <li>An <a
href="#Kinds_and_identifiers">*identifier*</a> for the individual entity, which
can be either
      <ul>
        <li>a *key name* string</li>
        <li>an integer *numeric ID*</li>
      </ul>
</li> <li>An optional <a href="#Ancestor_paths">*ancestor path*</a> locating the
entity within the Datastore hierarchy</li>
</ul>

An application can fetch an individual entity from Datastore using the entity's
key, or it can retrieve one or more entities by issuing a [*query*](queries)
based on the entities' keys or property values.

The Java App Engine SDK includes a simple API, provided in the package
[`com.google.appengine.api.datastore`](/appengine/docs/legacy/standard/java/javadoc//datastore/package-summary),
that supports the features of Datastore directly. All of the examples in this
document are based on this low-level API; you can choose to use it either
directly in your application or as a basis on which to build your own data
management layer.

Datastore itself does not enforce any restrictions on the structure of entities,
such as whether a given property has a value of a particular type; this task is
left to the application.

<h2 id="Kinds_and_identifiers">Kinds and identifiers</h2>

Each Datastore entity is of a particular *kind,* which categorizes the entity
for the purpose of queries: for instance, a human resources application might
represent each employee at a company with an entity of kind `Employee`. In the
Java Datastore API, you specify an entity's kind when you create it, as an
argument to the
[`Entity()`](/appengine/docs/legacy/standard/java/javadoc//datastore/Entity#Entity-java.lang.String-)
constructor. All kind names that begin with two underscores (`__`) are reserved
and may not be used.

The following example creates an entity of kind `Employee`, populates its
property values, and saves it to Datastore:

[View `EntitiesTest.java` on GitHub (region:
kind_example)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

In addition to a kind, each entity has an *identifier*, assigned when the entity
is created. Because it is part of the entity's key, the identifier is associated
permanently with the entity and cannot be changed. It can be assigned in either
of two ways:

- Your application can specify its own *key name* string for the entity.
- You can have Datastore automatically assign the entity an integer *numeric ID*.

To assign an entity a key name, provide the name as the second argument to the
constructor when you create the entity:

[View `EntitiesTest.java` on GitHub (region:
identifiers_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

To have Datastore assign a numeric ID automatically, omit this argument:

[View `EntitiesTest.java` on GitHub (region:
identifiers_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

<h3 id="Assigning_identifiers">Assigning identifiers</h3>

Datastore can be configured to generate auto IDs using [two different auto id
policies](/appengine/docs/legacy/standard/java/config/appref#auto_policy_id):

- The `default` policy generates a random sequence of unused IDs that are approximately uniformly distributed. Each ID can be up to 16 decimal digits long.
- The `legacy` policy creates a sequence of non-consecutive smaller integer IDs.

If you want to display the entity IDs to the user, and/or depend upon their
order, the best thing to do is use manual allocation.

Note: Instead of using key name strings or generating numeric IDs automatically,
advanced applications may sometimes wish to assign their own numeric IDs
manually to the entities they create. Be aware, however, that there is nothing
to prevent Datastore from assigning one of your manual numeric IDs to another
entity. The only way to avoid such conflicts is to have your application obtain
a block of IDs with the methods
[`DatastoreService.allocateIds()`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreService#allocateIds-java.lang.String-long-)
or
[`AsyncDatastoreService.allocateIds()`](/appengine/docs/legacy/standard/java/javadoc//datastore/AsyncDatastoreService#allocateIds-java.lang.String-long-).
Datastore's automatic ID generator will keep track of IDs that have been
allocated with these methods and will avoid reusing them for another entity, so
you can safely use such IDs without conflict.

Datastore generates a random sequence of unused IDs that are approximately
uniformly distributed. Each ID can be up to 16 decimal digits long.

<h2 id="Ancestor_paths">Ancestor paths</h2>

To designate an entity's parent, provide the parent entity's key as an argument
to the
[`Entity()`](/appengine/docs/legacy/standard/java/javadoc//datastore/Entity#Entity-java.lang.String-com.google.appengine.api.datastore.Key-)
constructor when creating the child entity. You can get the key by calling the
parent entity's
[`getKey()`](/appengine/docs/legacy/standard/java/javadoc//datastore/Entity#getKey--)
method:

[View `EntitiesTest.java` on GitHub (region:
parent_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

If the new entity also has a key name, provide the key name as the second
argument to the `Entity()` constructor and the key of the parent entity as the
third argument:

[View `EntitiesTest.java` on GitHub (region:
parent_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

<h2 id="Transactions_and_entity_groups">Transactions and entity groups</h2>

Every attempt to create, update, or delete an entity takes place in the context
of a
[*transaction*](/appengine/docs/legacy/standard/java/datastore/transactions). A
single transaction can include any number of such operations. To maintain the
consistency of the data, the transaction ensures that all of the operations it
contains are applied to Datastore as a unit or, if any of the operations fails,
that none of them are applied. Furthermore, all strongly- consistent reads
(ancestor queries or gets) performed within the same transaction observe a
consistent snapshot of the data.

Note: If your application receives an exception when attempting to commit a
transaction, it does not necessarily mean that the transaction has failed. It is
possible to receive a
[`DatastoreTimeoutException`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreTimeoutException)
or
[`DatastoreFailureException`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreFailureException)
even when a transaction has been committed and will eventually be applied
successfully. Whenever possible, structure your Datastore transactions so that
the end result will be unaffected if the same transaction is applied more than
once.

As mentioned above, an entity group is a set of entities connected through
ancestry to a common root element. The organization of data into entity groups
can limit what transactions can be performed:

- All the data accessed by a transaction must be contained in at most 25 entity groups.
- If you want to use queries within a transaction, your data must be organized into entity groups in such a way that you can specify ancestor filters that will match the right data.
- There is a write throughput limit of about one transaction per second within a single entity group. This limitation exists because Datastore performs masterless, synchronous replication of each entity group over a wide geographic area to provide high reliability and fault tolerance.

In many applications, it is acceptable to use eventual consistency (i.e. a
non-ancestor query spanning multiple entity groups, which may at times return
slightly stale data) when obtaining a broad view of unrelated data, and then to
use strong consistency (an ancestor query, or a `get` of a single entity) when
viewing or editing a single set of highly related data. In such applications, it
is usually a good approach to use a separate entity group for each set of highly
related data. For more information, see [Structuring for Strong
Consistency](structuring_for_strong_consistency).

Note: Avoid storing sensitive information in the entity group key. Entity group
keys may be retained after the entity group is deleted in order to provide fast
and reliable service across Datastore.

<h2 id="Properties_and_value_types">Properties and value types</h2>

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

Value type | Java type(s) | Sort order | Notes ---------- | ------------ |
---------- | ----- Integer |
`short`<br>`int`<br>`long`<br>`java.lang.Short`<br>`java.lang.Integer`<br>`java.lang.Long`
| Numeric | Stored as long integer, then converted to the field
type<br><br>Out-of-range values overflow Floating-point number |
`float`<br>`double`<br>`java.lang.Float`<br>`java.lang.Double` | Numeric |
64-bit double precision,<br>IEEE 754 Boolean | `boolean`<br>`java.lang.Boolean`
| `false`<`true` | Text string (short) | `java.lang.String` | Unicode | Up to
1500 bytes<br><br>Values greater than 1500 bytes throw
`IllegalArgumentException` Text string (long) |
[`com.google.appengine.api.datastore.Text`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/Text)
| None | Up to 1 megabyte<br><br>Not indexed Byte string (short) |
[`com.google.appengine.api.datastore.ShortBlob`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/ShortBlob)
| Byte order | Up to 1500 bytes<br><br>Values longer than 1500 bytes throw
`IllegalArgumentException` Byte string (long) |
[`com.google.appengine.api.datastore.Blob`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/Blob)
| None | Up to 1 megabyte<br><br>Not indexed Date and time | `java.util.Date` |
Chronological | Geographical point |
[`com.google.appengine.api.datastore.GeoPt`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/GeoPt)
| By latitude,<br>then longitude | Postal address |
[`com.google.appengine.api.datastore.PostalAddress`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/PostalAddress)
| Unicode | Telephone number |
[`com.google.appengine.api.datastore.PhoneNumber`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/PhoneNumber)
| Unicode | Email address |
[`com.google.appengine.api.datastore.Email`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/Email)
| Unicode | Google Accounts user |
[`com.google.appengine.api.users.User`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/users/User)
| Email address<br>in Unicode order | Instant messaging handle |
[`com.google.appengine.api.datastore.IMHandle`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/IMHandle)
| Unicode | Link |
[`com.google.appengine.api.datastore.Link`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/Link)
| Unicode | Category |
[`com.google.appengine.api.datastore.Category`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/Category)
| Unicode | Rating |
[`com.google.appengine.api.datastore.Rating`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/Rating)
| Numeric | Datastore key |
[`com.google.appengine.api.datastore.Key`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/Key)<br>or
the referenced object (as a child) | By path elements<br>(kind,
identifier,<br>kind, identifier...) | Up to 1500 bytes<br><br>Values longer than
1500 bytes throw `IllegalArgumentException` Blobstore key |
[`com.google.appengine.api.blobstore.BlobKey`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/blobstore/BlobKey)
| Byte order | [Embedded entity](#Embedded_entities) |
[`com.google.appengine.api.datastore.EmbeddedEntity`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/EmbeddedEntity)
| None | Not indexed Null | `null` | None |

<p class="special">**Important:** We strongly recommend that you avoid storing a `users.User` as a property value, because this includes the email address along with the unique ID. If a user changes their email address and you compare their old, stored
`user.User` to the new `user.User` value, they won't match. Instead, use the
`User` *user ID value* as the user's stable unique identifier.

For text strings and unencoded binary data (byte strings), Datastore supports
two value types:

- Short strings (up to 1500 bytes) are indexed and can be used in query filter conditions and sort orders.
- Long strings (up to 1 megabyte) are not indexed and cannot be used in query filters and sort orders.

Note: The long byte string type is named
[`Blob`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/Blob)
in the Datastore API. This type is unrelated to blobs as used in the [Blobstore
API](/appengine/docs/legacy/standard/java/blobstore).

<a name="Value_type_ordering"></a>

When a query involves a property with values of mixed types, Datastore uses a
deterministic ordering based on the internal representations:
<ol>
<li>Null values</li>
<li>Fixed-point numbers
<ul>
<li>Integers
<li>Dates and times</li>

<li>Ratings</li>

</ul></li>
<li>Boolean values</li>
<li>Byte sequences
<ul>

<li>Byte string</li>

<li>Unicode string</li>
    <li>Blobstore keys</li>
</ul></li>
<li>Floating-point numbers</li>

<li>Geographical points</li>

<li>Google Accounts users</li>

<li>Datastore keys</li>
</ol>

Because long text strings, long byte strings, and embedded entities are not
indexed, they have no ordering defined.

Note: Integers and floating-point numbers are considered separate types in
Datastore. If an entity uses a mix of integers and floats for the same property,
all integers will be sorted before all floats: for example,<br><br>`  7` < `3.2`

<h2 id="Working_with_entities">Working with entities</h2>

Applications can use the Datastore API to create, retrieve, update, and delete
entities. If the application knows the complete key for an entity (or can derive
it from its parent key, kind, and identifier), it can use the key to operate
directly on the entity. An application can also obtain an entity's key as a
result of a Datastore query; see the [Datastore Queries](queries) page for more
information.

The Java Datastore API uses methods of the
[`DatastoreService`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreService)
interface to operate on entities. You obtain a `DatastoreService` object by
calling the static method
[`DatastoreServiceFactory.getDatastoreService()`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreServiceFactory#getDatastoreService--):

[View `EntitiesTest.java` on GitHub (region:
working_with_entities)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

<h3 id="Creating_an_entity">Creating an entity</h3>

You can create a new entity by constructing an instance of class
[`Entity`](/appengine/docs/legacy/standard/java/javadoc//datastore/Entity),
supplying the entity's kind as an argument to the
[`Entity()`](/appengine/docs/legacy/standard/java/javadoc//datastore/Entity#Entity-java.lang.String-)
constructor.

After populating the entity's properties if necessary, you save it to the
datastore by passing it as an argument to the
[`DatastoreService.put()`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreService#put-com.google.appengine.api.datastore.Entity-)
method. You can specify the entity's key name by passing it as the second
argument to the constructor:

[View `EntitiesTest.java` on GitHub (region:
creating_an_entity_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

If you don't provide a key name, Datastore will automatically generate a numeric
ID for the entity's key:

[View `EntitiesTest.java` on GitHub (region:
creating_an_entity_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

<h3 id="Retrieving_an_entity">Retrieving an entity</h3>

To retrieve an entity identified by a given key, pass the
[`Key`](/appengine/docs/legacy/standard/java/javadoc//datastore/Key) object to
the
[`DatastoreService.get()`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreService#get-com.google.appengine.api.datastore.Key-)
method:

[View `EntitiesTest.java` on GitHub (region:
retrieving_an_entity)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

<h3 id="Updating_an_entity">Updating an entity</h3>

To update an existing entity, modify the attributes of the Entity object, then
pass it to the
[`DatastoreService.put()`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreService#put-com.google.appengine.api.datastore.Entity-)
method. The object data overwrites the existing entity. The entire object is
sent to Datastore with every call to `put()`.

Note: The Datastore API does not distinguish between creating a new entity and
updating an existing one. If the object's key represents an entity that already
exists, the put() method overwrites the existing entity. You can use a
[transaction](/appengine/docs/legacy/standard/java/datastore/transactions) to
test whether an entity with a given key exists before creating one.

<h3 id="Deleting_an_entity">Deleting an entity</h3>

Given an entity's key, you can delete the entity with the
[`DatastoreService.delete()`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreService#delete-com.google.appengine.api.datastore.Key...-)
method:

[View `EntitiesTest.java` on GitHub (region:
deleting_an_entity)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

<h3 id="Repeated_properties">Repeated properties</h3>

You can store multiple values within a single property.

[View `EntitiesTest.java` on GitHub (region:
repeated_properties)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

<h3 id="Embedded_entities">Embedded entities</h3>

You may sometimes find it convenient to embed one entity as a property of
another entity. This can be useful, for instance, for creating a hierarchical
structure of property values within an entity. The Java class
[`EmbeddedEntity`](/appengine/docs/legacy/standard/java/javadoc//datastore/EmbeddedEntity)
allows you to do this:

[View `EntitiesTest.java` on GitHub (region:
embedded_entities_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

When an embedded entity is included in indexes, you can query on subproperties.
If you exclude an embedded entity from indexing, then all subproperties are also
excluded from indexing. You can optionally associate a key with an embedded
entity, but (unlike a full-fledged entity) the key is not required and, even if
present, cannot be used to retrieve the entity.

Instead of populating the embedded entity's properties manually, you can use the
[`setPropertiesFrom()`](/appengine/docs/legacy/standard/java/javadoc//datastore/PropertyContainer#setPropertiesFrom-com.google.appengine.api.datastore.PropertyContainer-)
method to copy them from an existing entity:

[View `EntitiesTest.java` on GitHub (region:
embedded_entities_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

You can later use the same method to recover the original entity from the
embedded entity:

[View `EntitiesTest.java` on GitHub (region:
embedded_entities_3)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

<h3 id="Batch_operations">Batch operations</h3>

The `DatastoreService` methods
[`put()`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreService#put-java.lang.Iterable-),
[`get()`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreService#get-java.lang.Iterable-),
and
[`delete()`](/appengine/docs/legacy/standard/java/javadoc//datastore/DatastoreService#delete-java.lang.Iterable-)
(and their AsyncDatastoreService counterparts) have batch versions that accept
an
[iterable](https://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Iterable.html)
object (of class
[`Entity`](/appengine/docs/legacy/standard/java/javadoc//datastore/Entity) for
`put()`, [`Key`](/appengine/docs/legacy/standard/java/javadoc//datastore/Key)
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
use a [transaction](/appengine/docs/legacy/standard/java/datastore/transactions)
with all affected entities in the same entity group. Attempting a batch
operation inside a transaction with entities or keys belonging to multiple
entity groups will result in an `IllegalArgumentException`.

<h3 id="Generating_keys">Generating keys</h3>

Applications can use the class
[`KeyFactory`](/appengine/docs/legacy/standard/java/javadoc//datastore/KeyFactory)
to create a [`Key`](/appengine/docs/legacy/standard/java/javadoc//datastore/Key)
object for an entity from known components, such as the entity's kind and
identifier. For an entity with no parent, pass the kind and identifier (either a
key name string or a numeric ID) to the static method
[`KeyFactory.createKey()`](/appengine/docs/legacy/standard/java/javadoc//datastore/KeyFactory#createKey-java.lang.String,%20long-)
to create the key. The following examples create a key for an entity of kind
`Person` with key name `"GreatGrandpa"` or numeric ID `74219`:

[View `EntitiesTest.java` on GitHub (region:
generating_keys_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

If the key includes a path component, you can use the helper class
[`KeyFactory.Builder`](/appengine/docs/legacy/standard/java/javadoc//datastore/KeyFactory.Builder)
to build the path. This class's
[`addChild`](/appengine/docs/legacy/standard/java/javadoc//datastore/KeyFactory.Builder#addChild-java.lang.String,%20long-)
method adds a single entity to the path and returns the builder itself, so you
can chain together a series of calls, beginning with the root entity, to build
up the path one entity at a time. After building the complete path, call
[`getKey`](/appengine/docs/legacy/standard/java/javadoc//datastore/KeyFactory.Builder#getKey--)
to retrieve the resulting key:

[View `EntitiesTest.java` on GitHub (region:
generating_keys_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

Class `KeyFactory` also includes the static methods
[`keyToString`](/appengine/docs/legacy/standard/java/javadoc//datastore/KeyFactory#keyToString-com.google.appengine.api.datastore.Key-)
and
[`stringToKey`](/appengine/docs/legacy/standard/java/javadoc//datastore/KeyFactory#stringToKey-java.lang.String-)
for converting between keys and their string representations:

[View `EntitiesTest.java` on GitHub (region:
generating_keys_3)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/EntitiesTest.java)

The string representation of a key is "web-safe": it does not contain characters
considered special in HTML or in URLs.

Note: The `KeyFactory.keyToString` method is different from
[`Key.toString`](/appengine/docs/legacy/standard/java/javadoc//datastore/Key#toString--),
which returns a human-readable string suitable for use in debugging and logging.
If you need a string value that can be converted to a usable key, use
`KeyFactory.keyToString`.<br><br>Note also that a key's string representation is
not encrypted: a user can decode the key string to extract its components,
including the kinds and identifiers of the entity and its ancestors. If it is
important to conceal this information from the user, you must encrypt the key
string yourself before sending it to the user.

<h3 id="Using_an_empty_list">Using an empty list</h3>

Datastore historically did not have a representation for a property representing
an empty list.  The Java SDK worked around this by storing empty collections as
null values, so there is no way to distinguish between null values and empty
lists. To maintain backward compatibility, this remains the default behavior,
synopsized as follows:

* Null properties are written as null to Datastore
* Empty collections are written as null to Datastore
* A null is read as null from Datastore
* An empty collection is read as null.

Important: A read modify write of an entity with an empty list will cause that
list to be turned into a null value.

However, if you change the default behavior, the SDK for Java will support
storage of empty lists. **We recommend you consider the implications of changing
the default behavior of your application and then turn on support for empty
lists**.

To change default behavior so you can use empty lists, set the
[DATASTORE_EMPTY_LIST_SUPPORT](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/datastore/DatastoreServiceConfig#DATASTORE_EMPTY_LIST_SUPPORT)
property during your app initialization as follows:

    System.setProperty(DatastoreServiceConfig.DATASTORE_EMPTY_LIST_SUPPORT, Boolean.TRUE.toString());

With this property set to `true` as shown above:

* Null properties are written as null to Datastore
* Empty collections are written as empty list to Datastore
* A null is read as null from Datastore
* When reading from Datastore an empty list is returned as an
empty Collection.

Important: Your queries might be affected when you turn on empty list support.
Null values are indexed in Datastore but empty lists are not.  If you were
storing empty lists as nulls and then querying for null to find them, then
changing to empty list will cause these queries to not return results.

