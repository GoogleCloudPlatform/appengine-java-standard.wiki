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

**Access control** determines who has permission to access services and
resources in a Google Cloud project. In App Engine, there are a few separate use
cases for setting up access control:

* [Granting team members access](#developers) to your Google Cloud project so
they can set up services and deploy apps.

* [Granting your app access](#apps) to Google Cloud services, such as Cloud
Storage. All Cloud services require authentication and authorization for every
API call, including calls from your App Engine app.

* [Granting your users access](#users) to resources in a Google Cloud project.
While this use case isn't common, there may be cases in which your app needs to
request access to a Cloud resource on behalf of a user. For example, your app
may need to access data that belongs to your users.

This page provides an overview of setting up access control in each use case.

For background information on how Google Cloud Platform handles access control,
see the [overview of Identity and Access Management (IAM)](/iam/docs/overview).

## Granting access to team members

To give a developer access to your Google Cloud project, create one or both of
the following:

* [A user account](#user_account), which is associated with a Google account and
is intended to represent a specific individual on your project.

A user account can be used to authenticate from the following tools: * Google
Cloud console * [gcloud CLI](/sdk/docs/authorizing#user-account) * IDEs and
build tools that use the gcloud CLI to test and deploy
    App Engine apps

* [A service account](#service_account), which is intended to represent an
application or a process instead of a person. Use service accounts in your
automated build, test, and deployment processes, especially if multiple
developers can run these processes.

A service account can be used to authenticate from the following tools:

* [gcloud CLI](/sdk/docs/authorizing#service-account) * IDEs and build tools
that use gcloud CLI tools to test and deploy
    App Engine apps

### Creating a user account

0. Open the IAM page in the Google Cloud console.
<a class="button button-primary" href="iam-admin/iam"
target="console" track-type="task" track-name="consoleLink"
track-metadata-position="body" track-metadata-end-goal="addPermissions">Open the
IAM page</a>

0. Click **Select a project**, choose a project, and click **Open**.

0. Click **Add**.

0. Enter an email address.

0. Select roles that [grant access to App Engine
features](/appengine/docs/legacy/standard/java/roles).

If the user also needs access to other Cloud services, select [roles that grant
access to other Cloud services](/iam/docs/understanding-roles).

0. Click **Save**.

The user can now sign into Google Cloud console as well as [authorize the gcloud
CLI](/sdk/docs/authorizing#user-account).

You can also create user accounts [from gcloud, the REST API, or client
libraries](/iam/docs/granting-changing-revoking-access#updating-gcloud).

### Creating a service account

0. Open the **Service Accounts** page in the Google Cloud console.
<a class="button button-primary" href="iam-admin/serviceaccounts"
target="console" track-type="task" track-name="consoleLink"
track-metadata-position="body" track-metadata-end-goal="addPermissions">Open the
Service Accounts page</a>

0. Select your project and click **Open**.
0. Click **Create Service Account**.
0. Enter a service account name. This should be a user-friendly name for display.
0. Click **Create**.
0. Select roles that [grant access to App Engine
features](/appengine/docs/legacy/standard/java/roles).

If the service account also needs access to other Cloud services, select [roles
that grant access to other Cloud services](/iam/docs/understanding-roles).
0. Click **Continue**.
0. Optionally, specify user accounts who can manage the service account.
You can also specify user accounts who can use the service account to
[indirectly access all the
resources](/iam/docs/service-account-permissions#user-role) to which the service
account has access.
0. Click **Save**.

A list of existing service accounts appears.

0. Optionally, if you need to use your service account outside of
Google Cloud, follow the instructions to [create a service account
key](/iam/docs/creating-managing-service-account-keys#creating_service_account_keys).

#### Next steps
* If you're using the service account in your automated build and deployment
processes, [authorize the gcloud CLI with a service
account](/sdk/docs/authorizing#service-account).
* If you're using the service account with an IDE, follow the instructions
provided by the IDE.
* If you need to use a unique identity for a version of your App Engine app when accessing other Google Cloud services or executing tasks, you can specify a
[user-managed service
account](/appengine/docs/legacy/standard/java/user-managed-service-accounts) in
App Engine.

## Granting your app access to Cloud services

Every call to a Cloud service needs to be authenticated and authorized,
including calls from an App Engine app to other Cloud services such as Cloud
Storage.

By default, calls from your App Engine app to services in the same project are
authorized. Here's how the default flow works:

<ol>
<li>To initiate calls to a Cloud service, your app creates a client object,
which contains the credentials and other data your app needs to interact with
the service. If you don't specify credentials in the client's constructor, the
client looks for credentials in the app's environment.

Here's an example of creating a client for Cloud Storage:

<div id="java-code-sample" class="ds-selector-tabs"
       data-ds-scope="code-sample">

    </div>
</li>
<li>By default, the app's environment contains credentials from the
<a href="/appengine/docs/standard/java/service-account">default App Engine
service account</a>.

This service account is created by Google when you create an App Engine app and
is given full permissions to manage and use all Cloud services in a Google Cloud
project. </li>
</ol>

You can override this default flow by doing any of the following:

* Set the `GOOGLE_APPLICATION_CREDENTIALS` environment variable. If this
variable is set, Cloud services use the credentials specified by the variable
instead of the default service account.

* Specify credentials when you instantiate the `Client` object for a Cloud service.
For example, if your app is calling a Cloud service in a different project, you
may need to [pass credentials
manually](/docs/authentication/production#passing_the_path_to_the_service_account_key_in_code).

<a name="store_credentials"/>
If you set the `GOOGLE_APPLICATION_CREDENTIALS` environment variable or pass
credentials in your code, we recommend that you store your credentials in one of
the following ways:

* Store your credentials in a secure location such as
Cloud Datastore and retrieve them at runtime.
* Keep the credentials in your code but encrypt them with a keystore, such as
Cloud KMS.

To learn about the advantages of each approach, see [Choosing a secret
management
solution](/kms/docs/secret-management#choosing_a_secret_management_solution).

## Granting users access to Cloud resources

If you want your app to read user data from another Google service, you'll need
to set up [OAuth 2.0 for Web Server
Applications](https://developers.google.com/identity/protocols/OAuth2WebServer).
For example, if you want to pull a user's data from Google Drive and bring it
into your app, use OAuth 2.0 for Web Server Applications to share specific data
while keeping other data, such as usernames and passwords, private.

### {{g_suite_name}} domain-wide delegation of authority

If you have a {{g_suite_name}} (formerly G Suite) domain, an administrator of
the domain can authorize an application to access user data on behalf of users
in the {{g_suite_name}} domain. For example, an application that uses the Google
Calendar API to add events to the calendars of all users in a {{g_suite_name}}
domain would use a service account to access the Google Calendar API on behalf
of users.

Authorizing a service account to access data on behalf of users in a domain is
sometimes referred to as "delegating domain-wide authority" to a service
account. This still uses OAuth 2.0, and requires a {{g_suite_name}} domain
administrator to [authorize domain-wide authority to the service
account](https://developers.google.com/identity/protocols/OAuth2ServiceAccount#delegatingauthority).

## Specifying a service account
App Engine lets you use two types of service accounts:

* The

[App Engine default service
account](/appengine/docs/legacy/standard/java/service-account)

is the default identity for all versions of your App Engine app if a
user-managed service account isn't specified.

Depending on your organization policy configuration, the default service account
might automatically be granted the <a
href="/iam/docs/roles-overview#basic">Editor role</a> on your project. We
strongly recommend that you disable the automatic role grant by <a
href="/resource-manager/docs/organization-policy/restricting-service-accounts#disable_service_account_default_grants">
enforcing the `iam.automaticIamGrantsForDefaultServiceAccounts` organization
policy constraint</a>. If you created your organization after May 3, 2024, this
constraint is enforced by default.

If you disable the automatic role grant, you must decide which roles to grant to
the default service accounts, and then <a
href="/iam/docs/granting-changing-revoking-access">grant these roles</a>
yourself.

If the default service account already has the Editor role, we recommend that
you replace the Editor role with less permissive roles.

To safely modify the service account's roles, use <a
href="/policy-intelligence/docs/simulate-iam-policies">Policy Simulator</a> to
see the impact of the change, and then <a
href="/iam/docs/granting-changing-revoking-access">grant and revoke the
appropriate roles</a>.

* The [user-managed service account](/appengine/docs/legacy/standard/java/user-managed-service-accounts)
is a service account you create in Identity and Access Management (IAM). You can
specify a user-managed service account for a version, and it will be used when
accessing other App Engine services and executing tasks for that version.

