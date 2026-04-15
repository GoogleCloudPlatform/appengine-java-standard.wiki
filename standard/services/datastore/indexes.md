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

# Datastore Indexes

> **Warning:** **Warning:**The following describes using the index configuration file,
> `datastore-indexes.xml`, associated with the App Engine SDK, which is now
> deprecated.
> You should move to <a href = "/sdk/docs/">Cloud SDK</a>-based tooling such as the gcloud CLI command
>   line, which uses the <a href= "/appengine/docs/standard/configuring-datastore-indexes-with-index-yaml">`index.yaml` configuration file</a>.

App Engine predefines a simple index on each property of an entity. An App
Engine application can define further custom indexes in an
<em><a href="/appengine/docs/standard/configuring-datastore-indexes-with-index-yaml">index configuration file</a></em>
named `datastore-indexes.xml`, which is generated in your application's
`/war/WEB-INF/appengine-generated` directory `index.yaml`. The development
server automatically adds suggestions to this file as it encounters queries that
cannot be executed with the existing indexes. You can tune indexes manually by
editing the file before uploading the application.

<p class="note">**Note:**
The index-based query mechanism supports a wide range of queries and is suitable
for most applications. However, it does not support some kinds of query common
in other database technologies: in particular, joins and aggregate queries
aren't supported within the Datastore query engine. See

      <a href="/appengine/docs/standard/services/datastore/queries#Restrictions_on_queries">
        Datastore Queries</a> page

for limitations on  Datastore queries.

## Index definition and structure

An index is defined on a list of properties of a given [entity
kind](entities#Kinds_and_identifiers), with a corresponding order (ascending or
descending) for each property. For use with ancestor queries, the index may also
optionally include an entity's ancestors.

An index table contains a column for every property named in the index's
definition. Each row of the table represents an entity in Datastore that is a
potential result for queries based on the index. An entity is included in the
index only if it has an indexed value set for every property used in the index;
if the index definition refers to a property for which the entity has no value,
that entity will not appear in the index and hence will never be returned as a
result for any query based on the index.

Note: Datastore distinguishes between an entity that does not possess a property
and one that possesses the property with a null value (`null`). If you
explicitly assign a null value to an entity's property, that entity may be
included in the results of a query referring to that property.

Note: Indexes composed of multiple properties require that each individual
property must not be set to [unindexed](#Unindexed_properties).

The rows of an index table are sorted first by ancestor and then by property
values, in the order specified in the index definition. The *perfect index* for
a query, which allows the query to be executed most efficiently, is defined on
the following properties, in order:

1. Properties used in equality filters
2. Property used in an inequality filter (of which there can be [no more than
one](queries#key_filters))
3. Properties used in sort orders

This ensures that all results for every possible execution of the query appear
in consecutive rows of the table. Datastore executes a query using a perfect
index by the following steps:

1. Identifies the index corresponding to the query's kind, filter properties,
filter operators, and sort orders.
2. Scans from the beginning of the index to the first entity that meets all of
the query's filter conditions.
3. Continues scanning the index, returning each entity in turn, until it
    - encounters an entity that does not meet the filter conditions, or
    - reaches the end of the index, or
    - has collected the maximum number of results requested by the query.

For example, consider the following query:

[View `IndexesServlet.java` on GitHub (region:
queries_and_indexes_example_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore-indexes-perfect/src/main/java/com/example/appengine/IndexesServlet.java)

The perfect index for this query is a table of keys for entities of kind
`Person`, with columns for the values of the `lastName``LastName` and
`Height``height` properties. The index is sorted first in ascending order by
`lastName``LastName` and then in descending order by `Height``height`.

To generate these indexes, configure your indexes like this:

    <?xml version="1.0" encoding="utf-8"?>
    <datastore-indexes autoGenerate="false">
      <datastore-index kind="Person" ancestor="false" source="manual">
        <property name="lastName" direction="asc"/>
        <property name="height" direction="desc"/>
      </datastore-index>
    </datastore-indexes>

    indexes:
    - kind: Person
      properties:
      - name: LastName
        direction: asc
      - name: Height
        direction: desc

Two queries of the same form but with different filter values use the same
index. For example, the following query uses the same index as the one above:

[View `IndexesServlet.java` on GitHub (region:
queries_and_indexes_example_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore-indexes-perfect/src/main/java/com/example/appengine/IndexesServlet.java)

The following two queries also use the same index, despite their different
forms:

[View `IndexesServlet.java` on GitHub (region:
queries_and_indexes_example_3)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore-indexes-perfect/src/main/java/com/example/appengine/IndexesServlet.java)

and

[View `IndexesServlet.java` on GitHub (region:
queries_and_indexes_example_4)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore-indexes-perfect/src/main/java/com/example/appengine/IndexesServlet.java)

Note: You can get a list of your application's indexes at runtime by calling the
methods
[`DatastoreService.getIndexes()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreService.html#com_google_appengine_api_datastore_DatastoreService_getIndexes__)
or
[`AsyncDatastoreService.getIndexes()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/AsyncDatastoreService.html#com_google_appengine_api_datastore_AsyncDatastoreService_getIndexes__).

Caution: Using a perfect index can significantly increase the cost of writing
entities, especially in the case of [exploding indexes](#Index_limits).

## Index configuration

By default, Datastore automatically predefines an index for each property of
each entity kind. These predefined indexes are sufficient to perform many simple
queries, such as equality-only queries and simple inequality queries. For all
other queries, the application must define the indexes it needs in an [*index
configuration file*](../../../configuring-datastore-indexes-with-index-yaml.md)
named `index.yaml`. If the application tries to perform a query that cannot be
executed with the available indexes (either predefined or specified in the index
configuration file), the query will fail with a
[`DatastoreNeedIndexException`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreNeedIndexException.html).

Datastore builds automatic indexes for queries of the following forms:

- Kindless queries using only ancestor and key filters
- Queries using only ancestor and equality filters
- Queries using only inequality filters (which are [limited to a single
property](queries#key_filters))
- Queries using only ancestor filters, equality filters on properties, and
inequality filters on keys
- Queries with no filters and only one sort order on a property, either
ascending or descending

Other forms of query require their indexes to be specified in the index
configuration file, including:

- Queries with ancestor and inequality filters
- Queries with one or more inequality filters on a property and one or more
equality filters on other properties
- Queries with a sort order on keys in descending order
- Queries with multiple sort orders

Note: Datastore automatically suggests indexes that are appropriate for most
applications. Depending on your application's use of Datastore and the size and
shape of your data, manual adjustments to your indexes may be warranted. For
example, writing entities with multiple property values may result in an
[exploding index](#Index_limits) with high write costs.

Note: The development web server can help make it easier to manage your index
configuration file. Instead of failing to execute a query that requires an index
and does not have one, the development web server can generate an index
configuration that would allow the query to succeed. If your local testing of an
application exercises every possible query the application will issue, using
every combination of filter and sort order, the generated entries will represent
a complete set of indexes. If your testing does not exercise every possible
query form, you can review and adjust the index configuration file before
uploading the application.

## Indexes and properties

Here are a few special considerations to keep in mind about indexes and how they
relate to the properties of entities in Datastore:

### Properties with mixed value types

When two entities have properties of the same name but different value types, an
index of the property sorts the entities first by [value
type](entities#Value_type_sort_order) and then by a [secondary
ordering](entities#Value_type_sort_order) appropriate to each type. For example,
if two entities each have a property named `age`, one with an integer value and
one with a string value, the entity with the integer value always precedes the
one with the string value when sorted by the `age` property, regardless of the
property values themselves.

This is especially worth noting in the case of integers and floating-point
numbers, which are treated as separate types by Datastore. Because all integers
are sorted before all floats, a property with the integer value `38` is sorted
before one with the floating-point value `37.5`.

### Unindexed properties

If you know you will never have to filter or sort on a particular property, you
can tell Datastore not to maintain index entries for that property by declaring
the property *unindexed*. This lowers the cost of running your application by
decreasing the number of Datastore writes it has to perform. An entity with an
unindexed property behaves as if the property were not set: queries with a
filter or sort order on the unindexed property will never match that entity.

Note: If a property appears in an index composed of multiple properties, then
setting it to unindexed will prevent it from being indexed in the composed
index.<br><br> For example, suppose that an entity has properties **a** and
**b** and that you want to create an index able to satisfy queries like `WHERE a
="bike" and b="red"`. Also suppose that you don't care about the queries `WHERE
a="bike"` and `WHERE b="red"`. If you set **a** to unindexed and create an index
for **a** and **b** Datastore will not create index entries for the **a** and
**b** index and so the `WHERE a="bike" and b="red"` query won't work.  For
Datastore to create entries for the **a** and **b** indexes, both **a** and
**b** must be indexed.

Note: In addition to any unindexed properties you declare explicitly, those
typed as long text strings
([`Text`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Text.html)),
long byte strings
([`Blob`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Blob.html)),
and embedded entities
([`EmbeddedEntity`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/EmbeddedEntity.html))
`[]byte` are automatically treated as unindexed.

In the low-level Java Datastore API, properties are defined as indexed or
unindexed on a per-entity basis, depending on the method you use to set them
([`setProperty()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/PropertyContainer.html#com_google_appengine_api_datastore_PropertyContainer_getProperties__)
or
[`setUnindexedProperty()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/PropertyContainer.html#com_google_appengine_api_datastore_PropertyContainer_setUnindexedProperty_java_lang_String_java_lang_Object_)):

[View `IndexesTest.java` on GitHub (region:
unindexed_properties_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/IndexesTest.java)

You can change an indexed property to unindexed by resetting its value with
`setUnindexedProperty()`, or from unindexed to indexed by resetting it with
`setProperty()`.

You declare a property unindexed by setting `noindex` in the [struct field
tag](http://golang.org/ref/spec#Struct_types):

Note, however, that changing a property from unindexed to indexed does not
affect any existing entities that may have been created before the change.
Queries filtering on the property will not return such existing entities,
because the entities weren't written to the query's index when they were
created. To make the entities accessible by future queries, you must rewrite
them to Datastore so that they will be entered in the appropriate indexes. That
is, you must do the following for each such existing entity:

1. Retrieve (get) the entity from Datastore.
3. Write (put) the entity back to Datastore.

Similarly, changing a property from indexed to unindexed only affects entities
subsequently written to Datastore. The index entries for any existing entities
with that property will continue to exist until the entities are updated or
deleted. To avoid unwanted results, you must purge your code of all queries that
filter or sort by the (now unindexed) property.

## Index limits

Datastore imposes [limits](./#Quotas_and_limits) on the number and overall size
of index entries that can be associated with a single entity. These limits are
large, and most applications are not affected. However, there are circumstances
in which you might encounter the limits.

As described [above](#Index_configuration), Datastore creates an entry in a
predefined index for every property of every entity except long text strings
([`Text`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Text.html)),
long byte strings
([`Blob`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Blob.html)),
and embedded entities
([`EmbeddedEntity`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/EmbeddedEntity.html))
`[]byte` fields and those you have explicitly declared as
[unindexed](#Unindexed_properties). The property may also be included in
additional, custom indexes declared in your [`index.yaml` configuration
file](../../../configuring-datastore-indexes-with-index-yaml.md). Provided that
an entity has no list properties, it will have at most one entry in each such
custom index (for non-ancestor indexes) or one for each of the entity's
ancestors (for ancestor indexes). Each of these index entries must be updated
every time the value of the property changes.

For a property that has a single value for each entity, each possible value
needs to be stored just once per entity in the property's predefined index. Even
so, it is possible for an entity with a large number of such single-valued
properties to exceed the index entry or size limit. Similarly, an entity that
can have multiple values for the same property requires a separate index entry
for each value; again, if the number of possible values is large, such an entity
can exceed the entry limit.

The situation becomes worse in the case of entities with multiple properties,
each of which can take on multiple values. To accommodate such an entity, the
index must include an entry for every possible *combination* of property values.
Custom indexes that refer to multiple properties, each with multiple values, can
"explode" combinatorially, requiring large numbers of entries for an entity with
only a relatively small number of possible property values. Such *exploding
indexes* can dramatically increase the cost of writing an entity to Datastore,
because of the large number of index entries that must be updated, and also can
easily cause the entity to exceed the index entry or size limit.

Consider the query

[View `IndexesServlet.java` on GitHub (region:
exploding_index_example_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore-indexes/src/main/java/com/example/appengine/IndexesServlet.java)

which causes the SDK to suggest the following index:

[View `datastore-indexes.xml` on
GitHub](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore-indexes/src/main/webapp/WEB-INF/datastore-indexes.xml)

This index will require a total of `|x|` `*` `|y|` `*` `|date|` entries for each
entity (where `|x|` denotes the number of values associated with the entity for
property `x`). For example, the following code

[View `IndexesServletTest.java` on GitHub (region:
exploding_index_example_3)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore-indexes-exploding/src/test/java/com/example/appengine/IndexesServletTest.java)

This index will require a total of `|X|` `*` `|Y|` `*` `|Date|` entries for each
entity (where `|X|` denotes the number of values associated with the entity for
property `X`). For example, the following code

creates an entity with four values for property `x`, three values for property
`y`, and `date` set to the current date. This will require 12 index entries, one
for each possible combination of property values:

(`1`, `"red"`, `<now>`) (`1`, `"green"`, `<now>`) (`1`, `"blue"`, `<now>`)

(`2`, `"red"`, `<now>`) (`2`, `"green"`, `<now>`) (`2`, `"blue"`, `<now>`)

(`3`, `"red"`, `<now>`) (`3`, `"green"`, `<now>`) (`3`, `"blue"`, `<now>`)

(`4`, `"red"`, `<now>`) (`4`, `"green"`, `<now>`) (`4`, `"blue"`, `<now>`)

When the same property is repeated multiple times, Datastore can detect
exploding indexes and suggest an alternative index. However, in all other
circumstances (such as the query defined in this example), Datastore will
generate an exploding index. In this case, you can circumvent the exploding
index by manually configuring an index in your index configuration file:

[View `datastore-indexes.xml` on
GitHub](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore-indexes-exploding/src/main/webapp/WEB-INF/datastore-indexes.xml)

This reduces the number of entries needed to only `(|x|` `*` `|date|` `+` `|y|`
`*` `|date|)`, or 7 entries instead of 12:

This reduces the number of entries needed to only `(|X|` `*` `|Date|` `+` `|Y|`
`*` `|Date|)`, or 7 entries instead of 12:

(`1`, `<now>`) (`2`, `<now>`) (`3`, `<now>`) (`4`, `<now>`)

(`"red"`, `<now>`) (`"green"`, `<now>`) (`"blue"`, `<now>`)

an
[`IllegalArgumentException`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/IllegalArgumentException.html)
an error. The text of the errorexception describes which limit was exceeded
(`"Too many indexed properties"` or `"Index entries too large"`) and which
custom index was the cause. If you create a new index that would exceed the
limits for any entity when built, queries against the index will fail and the
index will appear in the `Error` state in the Google Cloud console. To resolve
indexes in the `Error` state:

1. Remove the index in the `Error` state from your `index.yaml` file.

1. Run the following command from the directory where your `index.yaml` is
located to remove that index from Datastore:

        gcloud datastore indexes cleanup index.yaml

1. Resolve the cause of the error. For example:
    - Reformulate the index definition and corresponding queries.
    - Remove the entities that are causing the index to explode.

1. Add the index back to your `index.yaml` file.

1. Run the following command from the directory where your `index.yaml` is
located to create the index in Datastore:

        gcloud datastore indexes create index.yaml

You can avoid exploding indexes by avoiding queries that would require a custom
index using a list property. As described above, this includes queries with
multiple sort orders or queries with a mix of equality and inequality filters.

Not applicable to this runtime.

We recommend using the
<a href="/appengine/docs/standard/services/ndb">NDB Client Library for Datastore</a>,
which has several benefits compared to this client library, such as automatic
entity caching via the Memcache API. If you are currently using the older DB
Client Library, see the
<a href="/appengine/docs/standard/services/ndb/db_to_ndb">DB to NDB Migration Guide</a>.
