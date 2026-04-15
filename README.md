# App Engine Standard Environment (Java) Documentation

## Guides

- **App Engine standard environment**
- [Standard environment overview](overview.md)

- **Discover Java standard environment runtimes**
- [Overview](standard/java-gen2/runtime.md) - [Upgrade an existing
app](standard/java-gen2/upgrade-java-runtime.md) - [Migrate from the
first-generation to the second-generation runtimes](java-differences.md)

- **Get started**
- Set up your environment
- [Set up your development environment](standard/setting-up-environment.md) -
Set up optional tools
    - Apache Maven
      - [Using Maven and the App Engine plugin](standard/java-gen2/using-maven.md)
      - [Maven Plugin goals and parameters](standard/java-gen2/maven-reference.md)
    - Gradle
      - [Use the App Engine plugin](standard/java-gen2/using-gradle.md)
- [Set up your Cloud project](standard/managing-projects-apps-billing.md)
- Grant access
- [Set up access control](access-control.md) - [View roles that grant access to
App Engine](standard/roles.md) - [Configure service
accounts](standard/configure-service-accounts.md)
- Design your app
- [Structure web services](configuration-files.md) - [Handle
requests](how-requests-are-handled.md) - [Route
requests](how-requests-are-routed.md)
- Define configuration files
- Java
    - [Define runtime settings](standard/java-gen2/configuring-your-app-with-app-yaml.md)
    - [Specify dependencies](standard/java-gen2/specifying-dependencies.md)
- [Test and deploy your app](testing-and-deploying-your-app.md)
- Test on the local development server
- [Using the local development server](standard/tools/using-local-server.md) -
[Command options](local-devserver-command.md)

- **Configure your app**
- Set up networking
- [Map custom domains](mapping-custom-domains.md) - [Secure custom domains with
SSL](securing-custom-domains-with-ssl.md) - Virtual private cloud (VPC)
    - [Connect to a VPC network](connecting-vpc.md)
- Store data and files
- [Use Cloud Firestore in Datastore
mode](standard/using-firestore-in-datastore-mode.md) 
- [Use Cloud Storage (cloud file hosting)](using-cloud-storage.md)
- [Cache data with Memorystore](standard/using-memorystore.md)
- Create triggers
- [Write and respond to Pub/Sub
messages](standard/writing-and-responding-to-pub-sub-messages.md)
- Secure your app
- [Authenticate users](authenticating-users.md)

- **Operate and maintain**
- [Manage instances](how-instances-are-managed.md)
- Manage your app's traffic
- [Split traffic](splitting-traffic.md)
- [Schedule cron jobs](scheduling-jobs-with-cron-yaml.md)

- **Automate tasks**

- **Monitor, log, and debug**
- [Write and view logs](standard/writing-application-logs.md)
- [Monitor and alerts latency](monitoring-and-alerting-latency.md)

- **Access legacy bundled services**
- [Java 17+](standard/java-gen2/services/access.md)
- Available APIs
- [Overview](overview.md) - [Blobstore](standard/services/blobstore.md) -
Datastore
    - Client library concepts
      - [Entity, properties and keys](standard/services/datastore/entities.md)
      - [Indexes](standard/services/datastore/indexes.md)
      - [Queries](standard/services/datastore/queries.md)
      - [Query cursors](standard/services/datastore/query-cursors.md)
      - [Query data consistency](standard/services/datastore/data-consistency.md)
      - [Query restrictions](standard/services/datastore/queries-restrictions.md)
      - [Retrieving query results](standard/services/datastore/retrieving-query-results.md)
      - [Structuring data for strong consistency](standard/services/datastore/structuring-for-strong-consistency.md)
      - [Transactions](standard/services/datastore/transactions.md)
    - [Configuring Datastore indexes](configuring-datastore-indexes-with-index-yaml.md)
- Mail
    - [Mail API Overview](standard/services/mail/index.md)
    - [Bulk mail guidelines](standard/services/mail/bulk-mail.md)
    - [Sending mail](standard/services/mail/sending-mail-with-mail-api.md)
    - [Receiving mail](standard/services/mail/receiving-mail-with-mail-api.md)
    - [Receiving bounce notification](standard/services/mail/bounce.md)
- Memcache
    - [Memcache Overview](standard/services/memcache/index.md)
    - [Using Memcache](standard/services/memcache/using.md)
    - [Memcache Examples](standard/services/memcache/examples.md)
- Namespaces API
    - [Namespaces API Overview](standard/services/multitenancy/index.md)
    - [Multitenancy with Namespaces](standard/services/multitenancy/multitenancy.md)
- Task Queues
    - [Task Queue Overview](standard/services/taskqueue/index.md)
    - Using Push Queues
      - [Using Push Queues](standard/services/taskqueue/push/index.md)
      - [Creating Push Queues](standard/services/taskqueue/push/creating-push-queues.md)
      - [Creating Push Tasks](standard/services/taskqueue/push/creating-push-tasks.md)
      - [Creating Task Handlers](standard/services/taskqueue/push/creating-handlers.md)
      - [Deleting Tasks and Queues](standard/services/taskqueue/push/deleting-tasks-and-queues.md)
    - Using Pull Queues
      - [Using Pull Queues](standard/services/taskqueue/pull/index.md)
      - [Creating Pull Queues](standard/services/taskqueue/pull/creating-pull-queues.md)
      - [Creating Pull Tasks](standard/services/taskqueue/pull/creating-tasks.md)
      - [Leasing Pull Tasks](standard/services/taskqueue/pull/leasing-pull-tasks.md)

## Reference

- **Configuration files**
- [app.yaml](standard/reference/app-yaml.md)
- [appengine-web.xml](standard/java-gen2/config/appref-xml.md)
- [cron.yaml](scheduling-jobs-with-cron-yaml.md)
- [dispatch.yaml](dispatch-yaml.md)
- [index.yaml](configuring-datastore-indexes-with-index-yaml.md)
- [queue.yaml](standard/reference/queueref.md)
- [web.xml](standard/java-gen2/config/webxml.md)

## Resources

- **Standard environment**
- [All resources](standard/resources.md)
- Pricing and quotas
- [Quotas and limits](standard/quotas.md)
- [Locations](locations.md)
- Runtime lifecycle
- [Runtime lifecycle](standard/lifecycle/runtime-lifecycle.md) - [Support
schedule](standard/lifecycle/support-schedule.md)

## Additional Resources

- [Local unit testing](localunittesting.md)
- [Migrating from Mail to SMTP](mail-to-smtp.md)
- [Migrate from Appcfg to gcloud](sdk-gcloud-migration.md)
- [Task Queue Push Example](standard/services/taskqueue/push/example.md)
- [Structuring for strong consistency (legacy)](structuring_for_strong_consistency.md)
