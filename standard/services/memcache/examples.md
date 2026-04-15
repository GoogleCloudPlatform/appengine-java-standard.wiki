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

# Memcache Examples

No examples are available for this runtime.

This page provides code examples in Java for using the [low-level Memcache
API](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/memcache.html).

Python code for using Memcache. Memcache is a high-performance, distributed
memory object caching system that provides fast access to cached data. To learn
more about memcache, read the [Memcache Overview](index).

## Synchronous usage

Low-level API example using the synchronous `MemcacheService`:

[View `MemcacheSyncCacheServlet.java` on GitHub (region:
example)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/memcache/src/main/java/com/example/appengine/memcache/MemcacheSyncCacheServlet.java)

## Asynchronous usage

Low-level API example using `AsyncMemcacheService`:

[View `MemcacheAsyncCacheServlet.java` on GitHub (region:
example)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/memcache/src/main/java/com/example/appengine/memcache/MemcacheAsyncCacheServlet.java)

For more information on the low-level API, see the [Memcache
Javadoc](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/memcache.html).

## The memcache Pattern

Memcache is typically used with the following pattern:

* The application receives a query from the user or the application. * The
application checks whether the data needed to satisfy that query is in memcache.
     * If the data is in memcache, the application uses that data.
     * If the data is not in memcache, the application queries the datastore and stores the results in memcache for future requests.

The pseudocode below represents a typical memcache request:

`ndb` internally uses memcache to speed up queries. However, if you wish, you
can also explicitly add memcache calls to gain more control about the speed-ups.

## Caching data

The following example demonstrates several ways to set values in memcache using
the Python API.

To learn more about the `add()`, `set_multi()`, and `set()` methods, see the
[memcache Python API
documentation](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/memcache).

Note: The standard Python
[pickle](https://docs.python.org/3.8/library/pickle.html) module is used to auto
pickle and depickle data moved into and out of memcache.
