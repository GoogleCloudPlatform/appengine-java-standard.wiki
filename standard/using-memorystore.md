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

# Caching data with Memorystore

High performance scalable web applications often use a distributed in-memory
data cache in front of or in place of robust persistent storage for some tasks.
We recommend using Memorystore for Redis as your caching service. Note that
**Memorystore for Redis does not provide a free tier**. See [Memorystore
Pricing](https://cloud.google.com/memorystore#pricing) for details.

Before getting started, make sure your app will stay within the [Memorystore for
Redis quotas](https://cloud.google.com/memorystore/docs/redis/quotas).

## When to use a memory cache

Session data, user preferences, and other data returned by queries for web pages
are good candidates for caching. In general, if a frequently run query returns a
set of results that do not need to appear in your app immediately, you can cache
the results. Subsequent requests can check the cache and only query the database
if the results are absent or have expired.

If you store a value only in Memorystore without backing it up in persistent
storage, be sure that your application behaves acceptably if the value expires
and is removed from the cache. For example, if the sudden absence of a user's
session data would cause the session to malfunction, that data should probably
be stored in the database in addition to Memorystore.

## Understanding Memorystore permissions

Every interaction with a Google Cloud service needs to be authorized. For
example, to interact with a Redis database hosted by Memorystore, your app needs
to supply the credentials of an account that is authorized to access
Memorystore.

By default your app supplies the credentials of the App Engine default [service
account](https://cloud.google.com/iam/docs/service-accounts), which is
authorized to access databases in the same project as your app.

If any of the following conditions are true, you need to use an alternative
authentication technique that explicitly provides credentials:

* Your app and the Memorystore database are in different
Google Cloud projects.

* You have changed the roles assigned to the default App Engine
service account.

For information about alternative authentication techniques, see [Setting up
Authentication for Server to Server Production
Applications](https://cloud.google.com/docs/authentication/production#auth-cloud-implicit-python).

## Overview of using Memorystore

To use Memorystore in your app:

1. [Set up Memorystore for Redis](#setup_redis_db), which requires you
to create a Redis instance on Memorystore and create a Serverless VPC Access
that your app uses to communicate with the Redis instance.

1. Install a client library for Redis and use Redis commands to cache data.

Memorystore for Redis is compatible with [any client library for
Redis](https://redis.io/clients).

     *   {Go}

          This guide describes using the
          [redigo](https://github.com/gomodule/redigo)
          client library to send Redis commands from your app.

     *   {Java}

         This guide describes using the
         [Jedis](https://github.com/xetorthio/jedis)
         client library to send Redis commands from your app. For details about
         using Jedis, see the
         [Jedis wiki](https://github.com/xetorthio/jedis/wiki/Getting-started).

     *   {Node.js}

          This guide describes using the
          [node_redis](http://redis.js.org/)
          client library to send Redis commands from your app.

     *   {PHP}

         This guide describes using the
         [PHPRedis](https://pecl.php.net/package/redis)
         client library to send Redis commands from your app.

     *   {Python}

         This guide describes using the
         [redis-py 3.0](https://pypi.org/project/redis/)
         client library to send Redis commands from your app.

     *   {Ruby}

         This guide describes using the
         [redis-rb](https://github.com/redis/redis-rb)
         client library to send Redis commands from your app.

1. [Test your updates](#testing).

1. [Deploy your app to App Engine](#deploying).

## Setting up Memorystore for Redis

To set up Memorystore for Redis:

1. [Create a Redis instance](https://cloud.google.com/memorystore/docs/redis/creating-managing-instances#creating_a_redis_instance_on_a_vpc_network)
in Memorystore.

When prompted to select a region for your Redis instance, select the <a
href="/appengine/docs/standard/locations" target="_blank"
      style="border-bottom: 1px dotted #999" class="devsite-dialog-button"
      data-modal-dialog-id="regions" track-type="progressiveHelp"
      track-name="modalHelp" track-metadata-goal="regionInfo">same region
in which your App Engine app is located</a>.

1. Note the IP address and port number of the Redis instance you create.
You will use this information when you [create a Redis client](#redis_client) in
your code.

1.  [Connect your App Engine to a VPC network](../connecting-vpc.md).
    Your app can only communicate with Memorystore through a VPC connector.

Be sure to add the VPC connection information to your `app.yaml` file as
described in [Configuring your app use the
connector](../connecting-vpc.md#configuring).

## Installing dependencies

*   **Java:**

     To make the Jedis client library available to your app when it runs
     in App Engine, add the library to your app's dependencies. For example,
     if you use Maven add the following dependency in your `pom.xml` file:

[View `pom.xml` on GitHub (region:
memorystore_dependencies)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/java25_samples/memorystore/redis/pom.xml)

## Creating a Redis client

To interact with a Redis database, your code needs to create a Redis client to
manage the connection to your Redis database. The following sections describe
creating a Redis client using the Redis client library.

### Specifying environment variables

The Redis client library uses two environment variables to assemble the URL for
your Redis database:

* A variable to identify the IP address of the Redis database
you [created in Memorystore](#setup_redis_db).
* A variable to identify the port number of the Redis database
you created in Memorystore.

We recommend you define these variables in your app's `app.yaml` file instead of
defining them directly in your code. This makes it easier to run your app in
different environments, such as a local environment and App Engine. Learn more
about environment variables in the [`app.yaml` reference
page](reference/app-yaml.md).

*   **Java:**

     For example, add the following lines to your `app.yaml` file:

          env_variables:
               redis.host: '10.112.12.112'
               redis.port: '6379'

### Importing Redis and creating the client

*   **Java:**

     When you use the Jedis library, we recommend that you create a
     [JedisPool](https://github.com/xetorthio/jedis/wiki/Getting-started#user-content-using-jedis-in-a-multithreaded-environment), and then use the pool to create a client.
     The following lines of code use the `redis.host` and `redis.port` environment
     variables you defined earlier to create a pool:

[View `AppServletContextListener.java` on GitHub (region:
memorystore_web_listener)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/java25_samples/memorystore/redis/src/main/java/com/example/redis/AppServletContextListener.java)

     To create a client from the pool, use the `JedisPool.getResource()` method.
     For example:

[View `VisitCounterServlet.java` on GitHub (region:
memorystore_visit_servlet)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/java25_samples/memorystore/redis/src/main/java/com/example/redis/VisitCounterServlet.java)

## Using Redis commands to store and retrieve data in the cache

While the Memorystore Redis database [supports most Redis
commands](https://cloud.google.com/memorystore/docs/redis/product-constraints),
you only need to use a few commands to store and retrieve data from the cache.
The following table suggests Redis commands you can use to cache data. To see
how to call these commands from your app, view your client library's
documentation.

<table>
<tr>
    <th style="width:30%">Task</th>
    <th style="width:30%">Redis&nbsp;command</th>
</tr> <tr> <td>Create an entry in the data cache and<br/>
      set an expiration time for the entry</td>
<td><a href="https://redis.io/commands/setnx">SETNX</a><br/>
    <a href="https://redis.io/commands/msetnx">MSETNX</a></td>
</tr> <tr>
    <td>Retrieve data from the cache</td>
    <td><a href="https://redis.io/commands/get">GET</a><br/>
      <a href="https://redis.io/commands/mget">MGET</a></td>
</tr> <tr>
    <td>Replace existing cache values</td>
    <td><a href="https://redis.io/commands/set">SET</a><br/>
      <a href="https://redis.io/commands/mset">MSET</a></td>
</tr> <tr>
    <td>Increment or decrement numeric cache values</td>
    <td><a href="https://redis.io/commands/incr">INCR</a><br/>
      <a href="https://redis.io/commands/incrby">INCRBY</a><br/>
      <a href="https://redis.io/commands/decr">DECR</a><br/>
      <a href="https://redis.io/commands/decrby">DECRBY</a></td>
</tr> <tr>
    <td>Delete entries from the cache</td>
    <td><a href="https://redis.io/commands/del">DEL</a><br/>
      <a href="https://redis.io/commands/unlink">UNLINK</a></td>
</tr> <tr>
    <td>Support concurrent interactions with the cache
    </td>
    <td>See details about <a href="https://redis.io/topics/transactions">Redis transactions</a>.
    <br><br> For Python, the redis-py client library requires
     all transactions to occur in a
     <a href="https://github.com/andymccurdy/redis-py#pipelines">pipeline</a>.
    </td>
</tr>
</table>

## Testing your updates

When you test your app locally, consider running a local instance of Redis to
avoid interacting with production data (Memorystore doesn't provide an
emulator). To install and run Redis locally, follow the directions in the [Redis
documentation](http://redis.io/topics/quickstart). Note that it currently isn't
possible to run Redis locally on Windows.

For more information about testing your apps, see [Testing and deploying your
application](../testing-and-deploying-your-app.md).

## Deploying your app

Once your app is running in the local development server without errors:

1. [Test the app on App Engine](../testing-and-deploying-your-app.md#testing-on-app-engine).

1.  If the app runs without errors,
    [use traffic splitting](../splitting-traffic.md) to slowly
    ramp up traffic for your updated app. Monitor the app closely for any
    database issues before routing more traffic to the updated app.
