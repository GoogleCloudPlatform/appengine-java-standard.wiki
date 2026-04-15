# App Engine Standard Environment (Java) Documentation

## Guides

- **App Engine standard environment**
- [Standard environment overview](overview)

- **Discover Java standard environment runtimes**
- [Overview](standard/java-gen2/runtime) - [Upgrade an existing
app](standard/java-gen2/upgrade-java-runtime) - [Migrate from the
first-generation to the second-generation runtimes](java-differences)

- **Get started**
- Set up your environment
- [Set up your development environment](standard/setting-up-environment) -
Set up optional tools
    - Apache Maven
      - [Using Maven and the App Engine plugin](standard/java-gen2/using-maven)
      - [Maven Plugin goals and parameters](standard/java-gen2/maven-reference)
    - Gradle
      - [Use the App Engine plugin](standard/java-gen2/using-gradle)
- [Set up your Cloud project](standard/managing-projects-apps-billing)
- Grant access
- [Set up access control](access-control) - [View roles that grant access to
App Engine](standard/roles) - [Configure service
accounts](standard/configure-service-accounts)
- Design your app
- [Structure web services](configuration-files) - [Handle
requests](how-requests-are-handled) - [Route
requests](how-requests-are-routed)
- Define configuration files
- Java
    - [Define runtime settings](standard/java-gen2/configuring-your-app-with-app-yaml)
    - [Specify dependencies](standard/java-gen2/specifying-dependencies)
- [Test and deploy your app](testing-and-deploying-your-app)
- Test on the local development server
- [Using the local development server](standard/tools/using-local-server) -
[Command options](local-devserver-command)

- **Configure your app**
- Set up networking
- [Map custom domains](mapping-custom-domains) - [Secure custom domains with
SSL](securing-custom-domains-with-ssl) - Virtual private cloud (VPC)
    - [Connect to a VPC network](connecting-vpc)
- Store data and files
- [Use Cloud Firestore in Datastore
mode](standard/using-firestore-in-datastore-mode) 
- [Use Cloud Storage (cloud file hosting)](using-cloud-storage)
- [Cache data with Memorystore](standard/using-memorystore)
- Create triggers
- [Write and respond to Pub/Sub
messages](standard/writing-and-responding-to-pub-sub-messages)
- Secure your app
- [Authenticate users](authenticating-users)

- **Operate and maintain**
- [Manage instances](how-instances-are-managed)
- Manage your app's traffic
- [Split traffic](splitting-traffic)
- [Schedule cron jobs](scheduling-jobs-with-cron-yaml)

- **Automate tasks**

- **Monitor, log, and debug**
- [Write and view logs](standard/writing-application-logs)
- [Monitor and alerts latency](monitoring-and-alerting-latency)

- **Access legacy bundled services**
- [Java 17+](standard/java-gen2/services/access)
- Available APIs
- [Overview](overview) - [Blobstore](standard/services/blobstore) -
Datastore
    - Client library concepts
      - [Entity, properties and keys](standard/services/datastore/entities)
      - [Indexes](standard/services/datastore/indexes)
      - [Queries](standard/services/datastore/queries)
      - [Query cursors](standard/services/datastore/query-cursors)
      - [Query data consistency](standard/services/datastore/data-consistency)
      - [Query restrictions](standard/services/datastore/queries-restrictions)
      - [Retrieving query results](standard/services/datastore/retrieving-query-results)
      - [Structuring data for strong consistency](standard/services/datastore/structuring-for-strong-consistency)
      - [Transactions](standard/services/datastore/transactions)
    - [Configuring Datastore indexes](configuring-datastore-indexes-with-index-yaml)
- Mail
    - [Mail API Overview](standard/services/mail/index)
    - [Bulk mail guidelines](standard/services/mail/bulk-mail)
    - [Sending mail](standard/services/mail/sending-mail-with-mail-api)
    - [Receiving mail](standard/services/mail/receiving-mail-with-mail-api)
    - [Receiving bounce notification](standard/services/mail/bounce)
- Memcache
    - [Memcache Overview](standard/services/memcache/index)
    - [Using Memcache](standard/services/memcache/using)
    - [Memcache Examples](standard/services/memcache/examples)
- Namespaces API
    - [Namespaces API Overview](standard/services/multitenancy/index)
    - [Multitenancy with Namespaces](standard/services/multitenancy/multitenancy)
- Task Queues
    - [Task Queue Overview](standard/services/taskqueue/index)
    - Using Push Queues
      - [Using Push Queues](standard/services/taskqueue/push/index)
      - [Creating Push Queues](standard/services/taskqueue/push/creating-push-queues)
      - [Creating Push Tasks](standard/services/taskqueue/push/creating-push-tasks)
      - [Creating Task Handlers](standard/services/taskqueue/push/creating-handlers)
      - [Deleting Tasks and Queues](standard/services/taskqueue/push/deleting-tasks-and-queues)
    - Using Pull Queues
      - [Using Pull Queues](standard/services/taskqueue/pull/index)
      - [Creating Pull Queues](standard/services/taskqueue/pull/creating-pull-queues)
      - [Creating Pull Tasks](standard/services/taskqueue/pull/creating-tasks)
      - [Leasing Pull Tasks](standard/services/taskqueue/pull/leasing-pull-tasks)

## Reference

- **Configuration files**
- [app.yaml](standard/reference/app-yaml)
- [appengine-web.xml](standard/java-gen2/config/appref-xml)
- [cron.yaml](scheduling-jobs-with-cron-yaml)
- [dispatch.yaml](dispatch-yaml)
- [index.yaml](configuring-datastore-indexes-with-index-yaml)
- [queue.yaml](standard/reference/queueref)
- [web.xml](standard/java-gen2/config/webxml)

## Resources

- **Standard environment**
- [All resources](standard/resources)
- Pricing and quotas
- [Quotas and limits](standard/quotas)
- [Locations](locations)
- Runtime lifecycle
- [Runtime lifecycle](standard/lifecycle/runtime-lifecycle) - [Support
schedule](standard/lifecycle/support-schedule)

## Additional Resources

- [Local unit testing](localunittesting)
- [Migrating from Mail to SMTP](mail-to-smtp)
- [Migrate from Appcfg to gcloud](sdk-gcloud-migration)
- [Task Queue Push Example](standard/services/taskqueue/push/example)
- [Structuring for strong consistency (legacy)](structuring_for_strong_consistency)
