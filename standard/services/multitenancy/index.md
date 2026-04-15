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

# Namespaces API for legacy bundled services

Not applicable to this runtime.

The Namespaces API makes it easy to compartmentalize your App Engine data. This
API is implemented via a new package called the [namespace
manager](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/NamespaceManager.html)

the [`appengine.Namespace`
function](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest#google_golang_org_appengine_v2_Namespace)

a new package called the [namespace
manager](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/namespace_manager)
, and is incorporated in certain [namespace-enabled
APIs](#App_Engine_APIs_that_use_namespaces).

When you set a namespace in the namespace manager, these APIs get the current
namespace and use it globally. You can explicitly declare a namespace locally,
but you need to exercise caution when explicitly declaring namespaces, because
you could inadvertently create data leaks and other bugs. Any App Engine request
can access any namespace, leaving the application to enforce an access control
policy across namespaces.

You can use the Namespaces API to build a wide range of applications. One of the
most compelling uses of this API is for multitenant applications, as described
below.

## About multitenancy

*Multitenancy* is the name given to a software architecture in which one
instance of an application, running on a remote server, serves many client
organizations (also known as *tenants*).

Using a multitenant architecture simplifies administration and provisioning of
tenants. You can provide a more streamlined, customized user experience, and
also aggregate different silos of data under a single database schema. As a
result, your applications become more scalable as well as more cost-effective as
you scale. Data becomes easier to segregate and analyze across tenants because
all tenants share the same database schema. Different user groups see custom
content wrapped within a more efficient application.

## Building a multitenant application with the Namespaces API

Using the Namespaces API, you can easily partition data across tenants simply by
specifying a unique namespace string for each tenant. You simply [set the
namespace](multitenancy.md#Setting_the_current_namespace) for each tenant
globally using the namespace manager (as opposed to setting it explicitly for a
specific request). The [namespace-enabled
APIs](#App_Engine_APIs_that_use_namespaces) always use this current namespace by
default.

The Namespaces API is integrated with {{g_suite_name}}, allowing you to use your
{{g_suite_name}} domain as the current namespace. Because {{g_suite_name}} lets
you deploy your app to any domain that you own, you can easily [set unique
namespaces](multitenancy.md#Setting_the_current_namespace) for all domains
linked to your {{g_suite_name}} account.

When designing multitenant applications, you need to prevent data from leaking
across namespaces. For more information, please see [Avoiding Data
Leaks](multitenancy.md#Avoiding_data_leaks).

## App Engine APIs that use namespaces

App Engine currently supports namespaces in second-generation runtimes for the
following APIs:

- [Datastore](multitenancy.md#Using_namespaces_with_the_Datastore)
- [Memcache](multitenancy.md#Using_namespaces_with_the_Memcache)
- [Task Queue](multitenancy.md#Using_namespaces_with_the_Task_Queue)
- [Search](multitenancy.md#Using_namespaces_with_Search)

## Other uses for the Namespace API

While the Namespaces API enables multitenancy on App Engine, it has a number of
other uses, including:

- Compartmentalizing user information
- Separating admin data from application data
- Creating separate datastore instances for testing and production
- Running multiple apps on a single App Engine instance
