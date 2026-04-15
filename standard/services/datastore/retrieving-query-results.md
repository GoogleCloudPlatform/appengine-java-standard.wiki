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

# Retrieving query results

Not applicable to this runtime.

After constructing a query, you can specify a number of retrieval options to
further control the results it returns. See [datastore queries](queries) for
more information on structuring queries for your app.

## Retrieving a single entity

To retrieve just a single entity matching your query, use the method
[`PreparedQuery.asSingleEntity()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/PreparedQuery.html#com_google_appengine_api_datastore_PreparedQuery_asSingleEntity__):

[View `QueriesTest.java` on GitHub (region:
single_retrieval_example)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/QueriesTest.java)

This returns the first result found in the index that matches the query. (If
there is more than one matching result, it throws a
[`TooManyResultsException`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/PreparedQuery/TooManyResultsException.html#com_google_appengine_api_datastore_PreparedQuery_TooManyResultsException_TooManyResultsException__).)

## Iterating through query results

When iterating through the results of a query using the
[`Run`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/datastore#google_golang_org_appengine_v2_datastore_Query_Run)
method of a
[`Query`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/datastore#google_golang_org_appengine_v2_datastore_Query)
value

[`PreparedQuery.asIterable()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/PreparedQuery.html#com_google_appengine_api_datastore_PreparedQuery_asIterable__)
and
[`PreparedQuery.asIterator()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/PreparedQuery.html#com_google_appengine_api_datastore_PreparedQuery_asIterator__)
methods, Datastore retrieves the results in batches. By default each batch
contains 20 results. , but you can change this value using
[`FetchOptions.chunkSize()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/FetchOptions.html#com_google_appengine_api_datastore_FetchOptions_chunkSize_int_).
You can continue iterating through query results until all are returned or the
request times out.

To iterate over each entity that matches your query, use the
[`Run`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/datastore#google_golang_org_appengine_v2_datastore_Query_Run)
method to obtain an
[`Iterator`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/datastore#google_golang_org_appengine_v2_datastore_Iterator),
with which you can step through each entity using the `Iterator`'s
[`Next`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/datastore#google_golang_org_appengine_v2_datastore_Iterator_Next)
method.

To retrieve all entities matching your query at once, use the
[`GetAll`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/datastore#google_golang_org_appengine_v2_datastore_Query_GetAll)
method.

## Retrieving selected properties from an entity

To retrieve only selected properties of an entity rather than the entire entity,
use a [*projection query*](projectionqueries). This type of query runs faster
and costs less than one that returns complete entities.

Similarly, a [*keys-only query*](queries#keys-only_queries) saves time and
resources by returning just the keys to the entities it matches, rather than the
full entities themselves. To create this type of query, call the `KeysOnly`
method when constructing the `Query`. use the
[`Query.setKeysOnly()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/Query.html#com_google_appengine_api_datastore_Query_setKeysOnly__)
method:

[View `QueriesTest.java` on GitHub (region:
keys_only_example)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/QueriesTest.java)

## Setting a limit for your query

You can specify a *limit* for your query to control the maximum number of
results returned in one batch. The following example retrieves the five tallest
people from Datastore:

[View `QueriesTest.java` on GitHub (region:
query_limit_example)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/QueriesTest.java)

## What's next?

* Learn the [common restrictions](queries-restrictions.md) for queries on
Datastore. * Learn about [query cursors](query-cursors.md), which allow an
application to retrieve a query's results in convenient batches. * [Understand
data consistency](data-consistency.md) and how data consistency works with
different types of queries on Datastore. * Learn the [basic syntax and structure
of queries](queries.md) for Datastore.

We recommend using the
<a href="/appengine/docs/standard/services/ndb">NDB Client Library for Datastore</a>,
which has several benefits compared to this client library, such as automatic
entity caching via the Memcache API. If you are currently using the older DB
Client Library, see the
<a href="/appengine/docs/standard/services/ndb/db_to_ndb">DB to NDB Migration Guide</a>.
