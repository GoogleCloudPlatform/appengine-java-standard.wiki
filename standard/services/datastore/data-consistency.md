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

# Data Consistency in Datastore Queries

Not applicable to this runtime.

## Data consistency levels

Cloud Datastore queries can deliver their results at either of two consistency
levels:

- [*Strongly consistent*](https://en.wikipedia.org/wiki/Strong_consistency) queries guarantee the freshest results, but may take longer to complete.
- [*Eventually consistent*](https://en.wikipedia.org/wiki/Eventual_consistency) queries generally run faster, but may occasionally return stale results.

In an eventually consistent query, the indexes used to gather the results are
also accessed with eventual consistency. Consequently, such queries may
sometimes return entities that no longer match the original query criteria,
while strongly consistent queries are always transactionally consistent.

## Datastore query data consistency

Queries return their results with different levels of consistency guarantee,
depending on the nature of the query:

- [Ancestor queries](queries.md#ancestor_queries)
(those within an [entity group](entities.md#Ancestor_paths)) are strongly
consistent by default, but can instead be made eventually consistent by setting
the Datastore read policy (see below).
- Non-ancestor queries are always eventually consistent.

Fetching an entity by key, which is also called "lookup by key", is strongly
consistent.

<a id="setting_the_datastore_read_policy"></a>
## Setting the Datastore read policy

To improve performance, you can set the Datastore *read policy* so that all
reads and queries are eventually consistent. (The API also allows you to
explicitly set a strong consistency policy, but this setting will have no
practical effect, since non-ancestor queries are always eventually consistent
regardless of policy.)

You can also set the Datastore *call deadline*, which is the maximum time, in
seconds, that the application will wait for {{ datastore_name_short }} to return
a result before aborting with an error. The default deadline is 60 seconds; it
is not currently possible to set it higher, but you can adjust it downward to
ensure that a particular operation fails quickly (for instance, to return a
faster response to the user).

To set the Datastore read policy in Java, you construct a *Datastore service
configuration*
([`DatastoreServiceConfig`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreServiceConfig.html)),
using the nested helper class
[`DatastoreServiceConfig.Builder`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreServiceConfig/Builder.html),
and pass it an instance of class
[`ReadPolicy`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/ReadPolicy.html).
The following example shows how to set the read policy, the call deadline, or
both:

```java
double deadline = 5.0;

// Construct a read policy for eventual consistency
ReadPolicy policy = new ReadPolicy(ReadPolicy.Consistency.EVENTUAL);

// Set the read policy
DatastoreServiceConfig eventuallyConsistentConfig =
    DatastoreServiceConfig.Builder.withReadPolicy(policy);

// Set the call deadline
DatastoreServiceConfig deadlineConfig = DatastoreServiceConfig.Builder.withDeadline(deadline);

// Set both the read policy and the call deadline
DatastoreServiceConfig datastoreConfig =
    DatastoreServiceConfig.Builder.withReadPolicy(policy).deadline(deadline);

// Get Datastore service with the given configuration
DatastoreService datastore = DatastoreServiceFactory.getDatastoreService(datastoreConfig);

```

## What's next?

* [Learn how to specify what a query returns and further control query
results](retrieving-query-results.md). * Learn the [common
restrictions](queries-restrictions.md) for queries on Datastore. * Learn about
[query cursors](query-cursors.md), which allow an application to retrieve a
query's results in convenient batches. * Learn the [basic syntax and structure
of queries](queries.md) for Datastore.

We recommend using the
<a href="/appengine/docs/standard/services/ndb">NDB Client Library for Datastore</a>,
which has several benefits compared to this client library, such as automatic
entity caching via the Memcache API. If you are currently using the older DB
Client Library, see the
<a href="/appengine/docs/standard/services/ndb/db_to_ndb">DB to NDB Migration Guide</a>.
