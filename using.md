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

# Using Memcache

This page describes how to configure and monitor the memcache service for your
application using the Google Cloud console. It also describes how to do common
tasks using the JCache interface and how to handle concurrent writes using the
low-level App Engine memcache API for Java. To learn more about memcache, read
the [Memcache Overview](/appengine/docs/legacy/standard/java/memcache/).

<aside class="note"> This API is supported for first-generation runtimes and can be used when
<a href="/appengine/docs/standard/java-gen2 python3 php-gen2
go/services/access">upgrading to corresponding second-generation runtimes</a>.
If you are updating to the App Engine Java 11/17 Python 3 PHP 7/8 Go 1.12+
runtime, refer to the <a
href="/appengine/migration-center/standard/migrate-to-second-gen/php-differences">migration
guide</a> to learn about your migration options for App Engine.
</aside>

## Configuring memcache

<ol>
<li>Go to the Memcache page in the Google Cloud console.<br>
<a href="https://console.cloud.google.com/appengine/memcache" target="console"
class="button button-primary">Go to the Memcache page</a></li>
<li>Select the memcache service level you want to use:
<ul>
<li>**Shared** (default) - free and provides cache capacity on a best-effort
      basis.</li>
<li>**Dedicated** - billed by the GB-hour of cache size and provides a fixed
      cache capacity assigned exclusively to your application.</li>
</ul>

Learn more about available service classes in <a href="#service_levels">Memcache
Overview</a>.

</li>
</ol>

## Using JCache

The App Engine Java SDK supports the JCache interface (<a
href="http://jcp.org/en/jsr/detail?id=107">JSR 107</a>) for accessing memcache.
The interface is included in the `javax.cache` package.

With JCache, you can set and get values, control how values expire from the
cache, inspect the contents of the cache, and get statistics about the cache.
You can also use "listeners" to add custom behavior when setting and deleting
values.

The App Engine implementation tries to implement a loyal subset of the JCache
API standard. (For more information about JCache, see <a
href="http://jcp.org/en/jsr/detail?id=107">JSR 107</a>.) However, instead of
using JCache, you may want to consider using the <a
href="/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/memcache/package-summary">low-level
Memcache API</a> to access more features of the underlying service.

### Getting a cache instance

You use an implementation of the `javax.cache.Cache` interface to interact with
the cache.  You obtain a Cache instance using a CacheFactory, which you obtain
from a static method on the CacheManager.  The following code gets a Cache
instance with the default configuration:

<pre class="suppresswarning prettyprint lang-java">
import java.util.Collections; import javax.cache.Cache; import
javax.cache.CacheException; import javax.cache.CacheFactory; import
javax.cache.CacheManager;

// ...
        Cache cache;
        try {
            CacheFactory cacheFactory = CacheManager.getInstance().getCacheFactory();
            cache = cacheFactory.createCache(Collections.emptyMap());
        } catch (CacheException e) {
            // ...
        }</pre>

The CacheFactory's `createCache()` method takes a Map of configuration
properties.  These properties are discussed below.  To accept the defaults, give
the method an empty Map.

### Putting and getting values

The Cache behaves like a Map: You store keys and values using the `put()`
method, and retrieve values using the `get()` method.  You can use any
Serializable object for either the key or the value.

<pre class="suppresswarning prettyprint lang-java">
        String key;      // ...
        byte[] value;    // ...

        // Put the value into the cache.
        cache.put(key, value);

        // Get the value from the cache.
        value = (byte[]) cache.get(key);</pre>

To put multiple values, you can call the `putAll()` method with a Map as its
argument.

To remove a value from the cache (to evict it immediately), call the `remove()`
method with the key as its argument.  To remove every value from the cache for
the application, call the `clear()` method.

The `containsKey()` method takes a key and returns a `boolean` (`true` or
`false`) to indicate whether a value with that key exists in the cache.  The
`isEmpty()` method tests whether the cache is empty.  The `size()` method
returns the number of values currently in the cache.

### Configuring expiration

By default, all values remain in the cache as long as possible, until evicted
due to memory pressure, removed explicitly by the app, or made unavailable for
another reason (such as an outage).  The app can specify an expiration time for
values, a maximum amount of time the value will be available.  The expiration
time can be set as an amount of time relative to when the value is set, or as an
absolute date and time.

You specify the expiration policy using configuration properties when you create
the Cache instance.  All values put with that instance use the same expiration
policy.  For example, to configure a Cache instance to expire values one hour
(3,600 seconds) after they are set:

<pre class="suppresswarning prettyprint lang-java">
import java.util.HashMap; import java.util.Map; import javax.cache.Cache; import
javax.cache.CacheException; import javax.cache.CacheFactory; import
javax.cache.CacheManager; import javax.concurrent.TimeUnit; import
com.google.appengine.api.memcache.jsr107cache.GCacheFactory;

// ...
        Cache cache;
        try {
            CacheFactory cacheFactory = CacheManager.getInstance().getCacheFactory();
            Map&lt;Object, Object&gt; properties = new HashMap<>();
            properties.put(GCacheFactory.EXPIRATION_DELTA, TimeUnit.HOURS.toSeconds(1));
            cache = cacheFactory.createCache(properties);
        } catch (CacheException e) {
            // ...
        }</pre>

The following properties control value expiration:

<ul>
<li>`GCacheFactory.EXPIRATION_DELTA`: expire values the given amount of time
relative to when they are put, as an Integer number of seconds</li>
<li>`GCacheFactory.EXPIRATION_DELTA_MILLIS`: expire values the given amount of
time relative to when they are put, as an Integer number of milliseconds</li>
<li>`GCacheFactory.EXPIRATION`: expire values at the given date and time, as a
java.util.Date</li>
</ul>

### Configuring the set policy

By default, setting a value in the cache adds the value if there is no value
with the given key, and replaces a value if there is a value with the given key.
You can configure the cache to only add (protect existing values) or only
replace values (do not add).

<pre class="suppresswarning prettyprint lang-java">
import java.util.HashMap; import java.util.Map; import
com.google.appengine.api.memcache.MemcacheService;

// ...
        Map&lt;Object, Object&gt; properties = new HashMap<>();
        properties.put(MemcacheService.SetPolicy.ADD_ONLY_IF_NOT_PRESENT, true);</pre>

The following properties control the set policy:

<ul>
<li>`MemcacheService.SetPolicy.SET_ALWAYS`: add the value if no value with the
key exists, replace an existing value if a value with the key exists; this is
the default</li> <li>`MemcacheService.SetPolicy.ADD_ONLY_IF_NOT_PRESENT`: add
the value if no value with the key exists, do nothing if the key exists</li>
<li>`MemcacheService.SetPolicy.REPLACE_ONLY_IF_PRESENT`: do nothing if no value
with the key exists, replace an existing value if a value with the key
exists</li>
</ul>

### Retrieving cache statistics

The app can retrieve statistics about its own use of the cache.  These
statistics are useful for monitoring and tuning cache behavior.  You access
statistics using a CacheStatistics object, which you get by calling the Cache's
`getCacheStatistics()` method.

Available statistics include the number of cache hits (gets for keys that
existed), the number of cache misses (gets for keys that did not exist), and the
number of values in the cache.

<pre class="suppresswarning prettyprint lang-java">
import javax.cache.CacheStatistics;

        CacheStatistics stats = cache.getCacheStatistics();
        int hits = stats.getCacheHits();
        int misses = stats.getCacheMisses();</pre>

The App Engine implementation does not support resetting the `hit` and `miss`
counts, which are maintained indefinitely but may be reset due to transient
conditions of the memcache servers.

## Monitoring memcache in the Google Cloud console

1. Go to the Memcache page in the Google Cloud console.<br>
[Go to the Memcache
page](https://console.cloud.google.com/appengine/memcache)<br>
1. Look at the following reports:
    + **Memcache service level**: Shows if your application is using the Shared
      or Dedicated service level.
      If you are an owner of the project, you can switch between the two. Learn
      more about the [service levels](./#service_levels).
    + **Hit ratio**: Shows the percentage of data requests that were served from
      the cache, as well as the raw number of data requests that were served
      from the cache.
    + **Items in the cache**.
    + **Oldest item age**: The age of the oldest cached item. Note that the age
      of an item is reset every time it is used, either read or written.
    + **Total cache size**.
1. You can take any of the following actions:
    + **New key**: Add a new key to the cache.
    + **Find a key**: Retrieve an existing key.
    + **Flush cache**: Remove all the key-value pairs from the cache.

1. (Dedicated memcache only) Look through the list of **Hot keys**.
    + "Hot keys" are keys that receive more than 100 queries per second (QPS) in
      the memcache.
    + This list includes up to 100 hot keys, sorted by highest QPS.

## Handling concurrent writes

If you're updating the value of a memcache key that might receive other
concurrent write requests, you must use the low-level memcache methods
[`putIfUntouched`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/memcache/MemcacheService#putifuntouched)
and
[`getIdentifiable`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/memcache/MemcacheService#getidentifiable)
instead of `put` and `get`. The methods `putIfUntouched` and `getIdentifiable`
avoid race conditions by allowing multiple requests that are being handled
concurrently to update the value of the same memcache key atomically.

The code snippet below shows one way to safely update the value of a key that
might have concurrent update requests from other clients:

[View `MemcacheConcurrentServlet.java` on GitHub (region:
example)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/memcache/src/main/java/com/example/appengine/memcache/MemcacheConcurrentServlet.java)

Note: These methods are also available in the
[`AsyncMemcacheService`](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/memcache/AsyncMemcacheService).

A refinement you could add to this sample code is to set a limit on the number
of retries, to avoid blocking for so long that your App Engine request times
out.

## What's next

+   Learn more about memcache in the [Memcache Overview](index).

+   Refer to the documentation for the [low-level memcache
    API](/appengine/docs/legacy/standard/java/javadoc/com/google/appengine/api/memcache/package-summary)
    and for
    [JCache](http://jcp.org/en/jsr/detail?id=107).

