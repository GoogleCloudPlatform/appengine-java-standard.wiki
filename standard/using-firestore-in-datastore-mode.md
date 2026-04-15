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

# Using Cloud Firestore in Datastore Mode

Cloud Firestore is a NoSQL document database built for automatic scaling, high
performance, and ease of application development. It is the newest version of
Cloud Datastore and introduces several improvements over Datastore.

Because [Cloud Datastore](https://cloud.google.com/datastore/docs/) is optimized
for server use cases and for App Engine, we recommend using Datastore mode for
databases that will be used primarily by App Engine apps. Cloud Firestore in
Native mode is most useful for mobile and real-time notification use cases. For
more information about Firestore modes, see [Choosing between Native Mode and
Datastore mode](https://cloud.google.com/datastore/docs/firestore-or-datastore).

## Using Datastore mode with App Engine

To use Datastore mode with App Engine:

0. If you haven't already done so,
[create a
database](https://cloud.google.com/datastore/docs/store-query-data#create_a_database)
and choose Cloud Firestore in Datastore mode.

You can use existing Cloud Datastore databases with App Engine apps. These
existing databases [will be automatically upgraded to Cloud Firestore in
Datastore mode](https://cloud.google.com/datastore/docs/upgrade-to-firestore).

0. In your app, declare Cloud Datastore as a dependency by using the
`go get cloud.google.com/go/datastore` command. Alternatively, you can declare
dependencies in your app's `go.mod` file. Learn more [about specifying
dependencies](https://cloud.google.com/appengine/docs/standard/go/specifying-dependencies).

0. Use the Google Cloud Client Library to
[read and write
entities](https://cloud.google.com/datastore/docs/concepts/entities) and to
[query data](https://cloud.google.com/datastore/docs/concepts/queries).

0. In your app, declare Cloud Datastore as a dependency by
[adding the library to your app's dependencies
file](https://cloud.google.com/datastore/docs/reference/libraries#client-libraries-install-java).

0. Use the Google Cloud Client Library to
[read and write
entities](https://cloud.google.com/datastore/docs/concepts/entities) and to
[query data](https://cloud.google.com/datastore/docs/concepts/queries).

0. In your app, declare Cloud Datastore as a dependency by adding
`@google-cloud/datastore` to your app's `package.json` file. Learn more [about
specifying
dependencies](https://cloud.google.com/appengine/docs/standard/nodejs/specifying-dependencies).

0. Use the Google Cloud Client Library to
[read and write
entities](https://cloud.google.com/datastore/docs/concepts/entities) and to
[query data](https://cloud.google.com/datastore/docs/concepts/queries).

0. In your app, declare Cloud Datastore as a dependency by adding
`google/cloud-datastore` to your app's `composer.json` file and running
`composer install` from your app's directory. Learn more [about specifying
dependencies](https://cloud.google.com/appengine/docs/standard/php-gen2/specifying-dependencies).

0. Use the Google Cloud Client Library to
[read and write
entities](https://cloud.google.com/datastore/docs/concepts/entities) and to
[query data](https://cloud.google.com/datastore/docs/concepts/queries).

0. In your app, declare Cloud Datastore as a dependency by adding
`google-cloud-datastore` to your app's `Gemfile`. Learn more [about specifying
dependencies](https://cloud.google.com/appengine/docs/standard/ruby/specifying-dependencies).

0. Use the Google Cloud Client Library to
[read and write
entities](https://cloud.google.com/datastore/docs/concepts/entities) and to
[query data](https://cloud.google.com/datastore/docs/concepts/queries).

0. If you have a new Python 3 apps, you should use the
[Datastore mode client
library](https://cloud.google.com/datastore/docs/reference/libraries) to
interact with Datastore mode:

1. In your app, declare Cloud Datastore as a dependency by adding
      `google-cloud-datastore` to your app's `requirements.txt` file. Learn more
[about specifying
dependencies](https://cloud.google.com/appengine/docs/standard/python3/specifying-dependencies).

1. Use the Google Cloud Client Library to
      [read and write entities](https://cloud.google.com/datastore/docs/concepts/entities)
      and to [query data](https://cloud.google.com/datastore/docs/concepts/queries).

0. If you are planning to upgrade your Python 2 app to Python 3, Google recommends
porting your Python 2 app that uses [App Engine
NDB](https://cloud.google.com/appengine/docs/standard/python/ndb/) to Python 3,
and _then_ [migrating to Cloud
NDB](https://cloud.google.com/appengine/migration-center/standard/python/migrate-to-cloud-ndb).
To learn how to access App Engine NDB in Python 3, see the [Accessing App Engine
legacy bundled services for Python
3](https://cloud.google.com/appengine/docs/standard/python3/services/access).

For additional resources plus an example of migrating from a Python 2 `webapp`
app using App Engine NDB to an equivalent Python 3 Flask app with App Engine NDB
enabled, see the [bundled services for Python
3](https://cloud.google.com/appengine/docs/standard/python3/services/access#example_app_engine_ndb).

## Configuring indexes

Datastore mode uses
[indexes](https://cloud.google.com/datastore/docs/concepts/indexes) for every
query your application makes. The indexes are updated whenever an entity
changes, so the results can be returned quickly when the app makes a query.

Datastore mode automatically creates single-property indexes for use with simple
types of queries. For complex queries that include multiple properties, you'll
need to configure composite indexes in your app's `index.yaml` file.

The App Engine development server will update your `index.yaml` file with the
composite indexes needed to run your tests. Similarly, the [Datastore mode
emulator can generate indexes](https://cloud.google.com/datastore/docs/tools/)
when you run tests.

You can also add the indexes to your app's `index.yaml` file
[manually](../configuring-datastore-indexes-with-index-yaml.md) if you do not
run local tests or your tests do not include complex queries.

## Setting database permissions

By default, your app has all the permissions required to read and write to
Datastore mode and Cloud Firestore databases in your Google Cloud project.

To manage these permissions, each App Engine app uses a [default service
account](https://cloud.google.com/appengine/docs/standard/default-service-account)
that gives full read and write access to Datastore mode and Cloud Firestore
databases in the same project as the app. You can [change the permissions of the
default service account](../access-control.md#modify-service-account), but your
app may lose access unless you assign an IAM role with the [required
permissions](https://cloud.google.com/datastore/docs/access/iam#required_permissions).

For information about allowing other users, apps, or projects to access a
database, see [Accessing your
database](https://cloud.google.com/datastore/docs/activate).

## Using the Datastore mode emulator for local testing

The gcloud CLI for Java includes a [local development
server](https://cloud.google.com/appengine/docs/standard/java/tools/using-local-server)
for testing your application on your computer. The local development server
emulates the App Engine Java runtime environment and all of its services,
including Datastore mode.

The development server generates configuration for Datastore mode indexes needed
by your application, determined from the queries it performs while you are
testing it.

The gcloud CLI includes a local [emulator of the production Datastore mode mode
environment](https://cloud.google.com/datastore/docs/tools/datastore-emulator).
You can use the emulator to develop and test your application locally. In
addition, the emulator can help you generate indexes for your production
Datastore mode mode instance and delete unneeded indexes.

If you use the App Engine [local development
server](https://cloud.google.com/appengine/docs/standard/python/tools/using-local-server)
to test your app, you can ensure that the server will use the Datastore mode
emulator by setting the `--support_datastore_emulator=true` flag when starting
the server.

If you are using the Datastore mode emulator, dev_appserver will display:

    ... Using Cloud Datastore Emulator.

## Pricing, quotas, and limits

Datastore mode offers a free quota with daily limits. Paid accounts offer
unlimited storage, read, and write operations. More information is available on
the [Datastore Quotas](quotas.md#Datastore) page.
