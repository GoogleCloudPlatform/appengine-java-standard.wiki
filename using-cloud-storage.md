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

If your Java app needs to read and write files during runtime, or serve files
such as movies, images or other static content, we recommend you use a [Cloud
Storage](/storage/docs/) bucket.

App Engine creates a [default bucket](#default_bucket) when you create an app.
This bucket provides the first 5GB of storage for free and includes a free quota
for Cloud Storage I/O operations. You can [create other Cloud Storage
buckets](/storage/docs/creating-buckets), but only the default bucket includes
the first 5GB of storage for free.

## Using Cloud Storage with App Engine

To use a Cloud Storage bucket from an App Engine app:

0. [View the names of the existing buckets](/storage/docs/listing-buckets)
in your App Engine project. You'll specify these names when you upload or
download data from Cloud Storage.

We recommend that you store the names of your Cloud Storage buckets in your
app's [environment
variables](/appengine/docs/standard/reference/app-yaml#environment_variables)
instead of hard coding them into your app.

0. In your app, declare Cloud Storage as a dependency
by using the `go get cloud.google.com/go/storage` command. Alternatively, you
can declare dependencies in your app's `go.mod` file. Learn more [about
specifying
dependencies](/appengine/docs/legacy/standard/go111/specifying-dependencies).

by [adding the library to your app's dependencies
file](/storage/docs/reference/libraries#client-libraries-install-java).

by adding `google/cloud-storage` to your app's `composer.json` file and running
`composer install` from your app's directory. Learn more about
[composer](https://getcomposer.org).

0. Use the Google Cloud Client Library to
[upload](/storage/docs/uploading-objects) or
[download](/storage/docs/downloading-objects) data from your buckets.

### Using the default bucket

When you create an app, App Engine creates a default bucket that provides the
first 5GB of storage for free. The default bucket also includes a free quota for
Cloud Storage I/O operations. See [Pricing, quotas, and
limits](#pricing_quotas_and_limits) for details. You will be charged for storage
over the 5GB limit.

The name of the default bucket is in the following format:
<pre>
*project-id*.appspot.com
</pre>

App Engine also creates a bucket that it uses for temporary storage when it
deploys new versions of your app. This bucket, named
<code>staging.*project-id*.appspot.com</code>, is for use by
App Engine only. Apps can't interact with this bucket.

### Setting bucket and object permissions

The service account that's associated with your app needs permissions to read
and write to buckets in your project. To learn which permissions are required,
see [IAM roles for Cloud Storage](/storage/docs/access-control/iam-roles).

Typically, the service account that's associated with your app is the [default
App Engine service
account](/appengine/docs/legacy/standard/java/service-account).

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

For information about allowing other users, apps, or projects to access a bucket
and its contents, see [Setting bucket
permissions](/storage/docs/cloud-console#_bucketpermission) and [Setting object
permissions](/storage/docs/cloud-console#_permissions).

## Using Cloud Storage with the local development server

The App Engine local development server doesn't emulate Cloud Storage, so all
Cloud Storage requests must be sent over the Internet to an actual Cloud Storage
bucket.

## Pricing, quotas, and limits

There are no bandwidth charges associated with Cloud Storage client library
calls to Cloud Storage. However, there are [operations
charges](https://cloud.google.com/storage/pricing#operations-pricing). In
addition, the calls count against your [URL fetch
quota](/appengine/docs/quotas#UrlFetch) as the library uses the URL Fetch
service to interact with Cloud Storage.

Notice that Cloud Storage is a pay-to-use service; you will be charged according
to the Cloud Storage [price sheet](https://cloud.google.com/storage/pricing).

