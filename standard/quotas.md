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

# Quotas and limits

<html devsite>
<head>

</head> <body>

/datastore/docs/pricing.md /datastore/index.html /appengine/pricing.html
/appengine/index.html /appengine/docs/quotas.html Any translated versions of the
topics above.

This document lists the quotas and system limits that apply to App Engine.
<ul>
<li>*Quotas* have default values, but you can typically request
    adjustments.</li>
<li>*System limits* are fixed values that can't be changed.</li>
</ul>
Google Cloud uses quotas to help ensure fairness and reduce spikes in resource
use and availability. A quota restricts how much of a Google Cloud resource your
Google Cloud project can use. Quotas apply to a range of resource types,
including hardware, software, and network components. For example, quotas can
restrict the number of API calls to a service, the number of load balancers used
concurrently by your project, or the number of projects that you can create.
Quotas protect the community of Google Cloud users by preventing the overloading
of services. Quotas also help you to manage your own Google Cloud resources.

The {{cloud_quotas_name}} system does the following:

<ul>
<li>Monitors your consumption of Google Cloud products and services</li>
<li>Restricts your consumption of those resources</li> <li>Provides a way to
    <a href="/docs/quotas/help/request_increase">request changes to the quota value</a>
    and <a href="/docs/quotas/quota-adjuster">automate quota adjustments</a></li>
</ul>

In most cases, when you attempt to consume more of a resource than its quota
allows, the system blocks access to the resource, and the task that you're
trying to perform fails.

Quotas generally apply at the Google Cloud project level. Your use of a resource
in one project doesn't affect your available quota in another project. Within a
Google Cloud project, quotas are shared across all applications and IP
addresses.

For more information, see the <a
href="/docs/quotas/overview">{{cloud_quotas_name}} overview</a>.

There are also *system limits* on App Engine resources. System limits can't be
changed.

An App Engine application can consume resources up to certain quotas. You can
view your application's daily consumption on the Google Cloud console <a
href="appengine/quotadetails" target="console" track-type="tasks"
track-name="consoleLink" track-metadata-position="body"
track-metadata-end-goal="viewQuota"
referrerpolicy="no-referrer-when-downgrade">Quota Details page</a>.

<h2 id="Safety_Quotas_and_Billable_Quotas">Types of quotas</h2>

The following types of quotas apply to App Engine applications:

<ul>
<li>**Free quotas** give your application an amount of each
resource for free. The
    details on free quotas can be found under the <a href="#Resources">resources</a> section on this
    page. After your application exceeds a free quota, you will be <a href="/appengine/pricing">billed</a>
    for any additional use of that resource.
    Only the standard environment provides free quotas.</li>
<li>**Daily quotas** protect the integrity of the App Engine
    system by ensuring that no single app over-consumes a resource to the detriment of other apps.
    If you go above these limits, you'll get an error. Daily quotas are refreshed daily at midnight
    Pacific time.</li>
<li>**Per-minute quotas** protect your application from consuming
all of its resources in very short periods of time, and prevent other
applications from monopolizing a given resource. If your application consumes a
resource too quickly and depletes a per-minute quota, the word "Limited" appears
next to the appropriate quota on the **Quotas** page in the Google Cloud
console. Requests for resources that reach their per-minute maximum are
denied.</li>
</ul>

<a href="/appengine/docs/standard/python/access-control#owner"> Project
owners</a> and <a href="https://support.google.com/cloud/answer/6293536">billing
administrators </a> can <a
href="/appengine/docs/standard/python/console/#billing"> enable billing</a> for
a project.

For details about what happens when a quota is exceeded and how to handle quota
overage conditions, see
<a href="#When_a_Resource_is_Depleted">When a resource is depleted</a>.

<p class="note">
**Tip:** The maximum per-minute quotas accommodate high traffic levels, enough
to handle a spike in traffic from your site getting mentioned in news stories.
If you believe a particular quota does not meet this requirement, <a
href="https://issuetracker.google.com/issues/new?component=187191">submit
feedback in the issue tracker</a>. Note that filing feedback is not a request
for increasing your quota, but it will help us understand which quota is
potentially too low for general use cases.<br><br> If you're expecting extremely
high traffic levels, or for some reason your app requires particularly high
quotas (for example, because of a significant product launch or large load
tests), we recommend that you sign up for a <a
href="/support/#support-options">support package</a>.

<h2 id="How_Resources_are_Replenished">How resources are replenished</h2>

App Engine tracks your application's resource usage against system quotas. App
Engine resets all resource measurements at the beginning of each calendar day
(except for Stored Data, which always represents the amount of datastore storage
in use).

Daily quotas are replenished daily at midnight Pacific time. Per-minute quotas
are refreshed every 60 seconds.

<h2 id="When_a_Resource_is_Depleted">When a resource is depleted</h2>

When an application consumes all of an allocated resource, the resource becomes
unavailable until the quota is replenished. This may mean that your application
will not work until the quota is replenished.

For resources that are required to initiate a request, when the resource is
depleted, App Engine by default returns an HTTP `403` or `503` error code for
the request instead of calling a request handler. This behavior applies to the
<a href="/appengine/quotas#Instances">Instance hours</a> resource.

<p class="note">
**Tip:** You can configure your application to serve a custom error page when
your application exceeds a quota. For details, see the configuration file
reference for Python (<a
href="/appengine/docs/standard/python/config/appref#error_handlers">2.7</a>, <a
href="/appengine/docs/standard/python3/config/appref#error_handlers">3</a>), <a
href="/appengine/docs/standard/java/config/appref#static_error_handlers">
Java</a>, <a href="/appengine/docs/standard/go/config/appref#error_handlers">
Go</a>, PHP (<a
href="/appengine/docs/standard/php/config/appref#error_handlers">5.5</a>, <a
href="/appengine/docs/standard/php7/config/appref#error_handlers">7</a>), or <a
href="/appengine/docs/standard/nodejs/config/appref#error_handlers">Node.js
</a>.

For all other resources, when the resource is depleted, an attempt in the
application to consume the resource results in an exception. This exception can
be caught by the application and handled, such as by displaying a friendly error
message to the user. In the Python API, this exception is
`apiproxy_errors.OverQuotaError`. In the API for Java, this exception is
`com.google.apphosting.api.ApiProxy.OverQuotaException`. In the Go API, the
`appengine.IsOverQuota` function reports whether an error represents an API call
failure due to insufficient available quota.

The following example illustrates how to catch the `OverQuotaError`, which may
be raised by the `SendMessage()` method if an email-related quota has been
exceeded:

<style>
pre {white-space:pre-wrap;}
</style>

```sh
try:
    mail.SendMessage(to='test@example.com', from='admin@example.com',
            subject='Test Email', body='Testing')
except apiproxy_errors.OverQuotaError, message:
    # Log the error. logging.error(message)
    # Display an informative message to the user.
    self.response.out.write('The email could not be sent. '
            'Please try again later.')
```

<p class="note">
**Is your app exceeding the default limits?** You can  <a
href="/support/docs/#contacting_technical_support">contact
    {{support_name}}</a> to request higher throughput limits. If you need a
higher mail quota, you can <a href="https://sendgrid.com/" target="_blank"
class="external">use SendGrid to send email</a>.

<h2 id="Resources">Resources</h2>

An application may use the following resources, subject to quotas. Resources
measured against billable limits are indicated with "(billable)." Resource
amounts represent an allocation over a 24 hour period.

The cost of additional resources is listed on the <a
href="/appengine/pricing">Pricing</a> page.

<h3>Services, versions, and instances</h3>

The maximum number of services and versions that you can deploy depends on your
app's pricing. Both the flexible environment and the standard environment share
the same limits for services and versions. For example, if you have standard
versions and flexible versions in the same app, those versions count towards the
same limit.

<table>
<thead>
    <tr>
      <th>Limit</th>
      <th>Free app</th>
      <th>Paid app</th>
    </tr>
</thead> <tbody>
    <tr>
      <td>Maximum services per app</td>
      <td>5</td>
      <td>210</td>
    </tr>
    <tr>
      <td>Maximum versions per app</td>
      <td>15</td>
      <td>210</td>
    </tr>
</tbody>
</table>

There is also a limit to the number of instances for each service with basic or
manual scaling:

<table>
<thead>
    <tr>
      <th colspan="3" style="text-align:center">
        Maximum instances per manual/basic scaling version
      </th>
    </tr>
</thead> <tbody>
    <tr>
      <th>Free app</th>
      <th>Paid app US</th>
      <th>Paid app EU</th>
    </tr>
    <tr>
      <td>20</td>
      <td>25 (200 for `us-central`)</td>
      <td>25</td>
    </tr>
</tbody>
</table>

There is also a limit to the number of instances across standard versions that
can be running per project and region. The service's <a
href="/appengine/docs/standard/#instance_classes">instance class</a> determines
which limit is applied and the contribution of an instance of that service to
the quota usage. For example, 1 F4 instance counts as 4 normalized frontend
instances. You can view your instance count quota consumption in
<a href="project/_/iam-admin/quotas" target="console" track-type="tasks"
track-name="consoleLink" track-metadata-position="body"
track-metadata-end-goal="viewQuota"
referrerpolicy="no-referrer-when-downgrade">the IAM Quotas page</a>.

<table>
    <thead>
      <tr>
        <th>Description</th>
        <th>Limit</th>
        <th>Can be increased</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Maximum number of frontend instances per project and region measured over a 1 minute period</td>
        <td>Depends on selected region. This limit might be greater in high-capacity regions or lower in recently opened regions.</td>
        <td>Yes</td>
      </tr>
      <tr>
        <td>Maximum number of backend instances per project and region measured over a 1 minute period</td>
        <td>Depends on selected region. This limit might be greater in high-capacity regions or lower in recently opened regions.</td>
        <td>Yes</td>
      </tr>
    </tbody>
</table>

<p class="note">
    **Note:**  You can follow the steps outlined in <a
    href="/docs/quotas/help/request_increase">this page</a> to request higher limits.

There is also a limit to the number of characters in the URL of your
application.

<table>
<thead>
    <tr>
      <th>Description</th>
      <th>Limit</th>
    </tr>
</thead> <tbody>
    <tr>
      <td>Maximum characters in Project URL for <code>*VERSION*-dot-*SERVICE*-dot-*PROJECT_ID*<var><a href="#appengine-urls"
      style="border-bottom: 1px dotted #999" class="devsite-dialog-button"
      data-modal-dialog-id="regional_url" track-type="progressiveHelp"
      track-name="modalHelp"
      track-metadata-goal="regionalURL"></a></var></code> URL</td>
      <td>63</td>
    </tr>
</tbody>
</table>

<h3 id="Default_Gcs_Bucket">Default Cloud Storage bucket</h3>

The Default Cloud Storage bucket has a free quota for daily usage as shown
below. You create this free default bucket in the Google Cloud console
<a href="appengine/settings" referrerpolicy="no-referrer-when-downgrade">App Engine settings</a> page for your project.

    The following quotas apply specifically to use of the default bucket.
    See
    <a href="/storage/pricing">pricing for Cloud Storage Multi-Regional buckets</a>
    for a description of these quotas.

<table width="75%">
<thead> <tr>
    <th width="30%">Resource</th>
    <th>Default limit</th>
</tr> </thead> <tbody> <tr>
    <td>Default Cloud Storage Bucket Stored Data</td>
    <td>First 5 GB free; no maximum</td>
</tr> <tr>
    <td>Default Cloud Storage Bucket <a href="/storage/pricing#operations-pricing">Class A Operations</a></td>
    <td>First 20,000 ops/day free; no maximum</td>
</tr> <tr>
    <td>Default Cloud Storage Bucket <a href="/storage/pricing#operations-pricing">Class B Operations</a></td>
    <td>First 50,000 ops/day free; no maximum</td>
</tr> <tr>
    <td>Default Cloud Storage Bucket Network Egress</td>
    <td>First 1 GB free; no maximum</td>
</tr> </tbody>
</table>

<h3 id="Blobstore">Blobstore</h3>

The following quotas apply specifically to use of the blobstore.

<dl>
<dt>Blobstore stored data</dt> <dd>The total amount of data stored in the
blobstore. Available for both paid and free apps.</dd>
</dl>

<table width="75%">
<thead> <tr>
    <th width="30%">Resource</th>
    <th>Default limit</th>
</tr> </thead> <thead> <tr>
    <td>Blobstore Stored Data</td>
    <td>First 5 GB free; no maximum</td>
</tr> </thead>
</table>

<h3 id="Code">Code and static data storage</h3>
<dl>
<dt>Static data limit</dt> <dd>In all languages except Go, no single static data
file can be larger than
      32MB. The limit for Go is
      64MB.
</dd> <dt>Total storage</dt> <dd>The storage quota applies to the total amount
of code and static data
    stored by all versions of your app.
    The total stored size of code and static files is listed in the Main
    Dashboard table. Individual sizes are displayed on the Versions and
    Backends screens respectively. Apps will be charged $0.026 per GB per month
    for any code and static data storage that exceeds 1 GB.
</dd>
</dl>

<div class="table-bar">US/Europe</div>
<table width="75%">
<thead> <tr>
    <th width="55%">Resource</th>
    <th width="45%">Cost</th>
</tr> </thead> <tbody> <tr>
    <td>Code &amp; Static Data Storage - First 1 GB</td>
    <td>Free</td>
</tr>
    <tr>
    <td>Code &amp; Static Data Storage - Exceeding 1 GB</td>
    <td>0.026/GB/month</td>
</tr> </tbody>
</table>
<div class="table-bar">Asia (Japan)</div>
<table width="75%">
<thead> <tr>
    <th width="55%">Resource</th>
    <th width="45%">Cost</th>
</tr> </thead> <tbody> <tr>
    <td>Code &amp; Static Data Storage - First 1 GB</td>
    <td>Free</td>
</tr>
    <tr>
    <td>Code &amp; Static Data Storage - Exceeding 1 GB</td>
    <td>0.023/GB/month"></td>
</tr> </tbody>
</table>

<h3 id="Datastore">Cloud Datastore</h3>

The **Stored Data (billable)** quota refers to all data stored for the
application in Datastore and Blobstore. Other quotas in the "Datastore" section
of the **Quota Details** screen in the Google Cloud console refer specifically
to the Datastore service.

<dl> <dt>Stored data (billable)</dt> <dd> The total amount of data stored in datastore entities
and corresponding indexes and the Blobstore.

It's important to note that data stored in the datastore may incur significant
overhead. This overhead depends on the number and types of associated
properties, and includes space used by built-in and custom indexes. Each entity
stored in the datastore requires the following metadata:

<ul>
    <li>The entity key, including the kind, the ID or key name, and the keys of the
     entity's ancestors.</li>
    <li>The name and value of each property. Since the datastore is
     schemaless, the name of each property must be stored with the property value for any given
     entity.</li>
    <li>Any built-in and custom index rows that refer to this entity. Each row contains
     the entity kind, any number of property values depending on the index definition, and the entity
     key.</li>
</ul> </dd>

<dt>Number of indexes</dt> <dd>
    The number of Datastore indexes that exist for the application. This
    includes indexes that were created in the past and no longer appear in the
    application's configuration but have not been deleted. See the <a
    href="/datastore/docs/concepts/limits">Datastore limits page</a>
    for additional details about limits.
</dd>

<dt>Write operations</dt> <dd>The total number of Datastore write
operations.</dd>

<dt>Read operations</dt> <dd>The total number of Datastore read operations.</dd>

<dt>Small operations</dt> <dd>The total number of Datastore small operations.
Small operations include calls to allocate Datastore IDs or keys-only
queries.</dd> </dl>

http://google3/third_party/devsite/cloud/en/datastore/pricing.md
http://google3/third_party/devsite/cloud/en/appengine/pricing.html
http://google3/third_party/devsite/cloud/en/appengine/index.html
http://google3/third_party/devsite/cloud/en/appengine/docs/quotas.html Any
translated versions of the topics above.

<table width="75%">
<thead> <tr>
    <th width="30%">Resource</th>
    <th>Default limit</th>
</tr> </thead> <tbody> <tr>
    <td>Stored Data (<a href="#Billable_Resource_Quotas">billable</a>)</td>
    <td>1 GiB free; no maximum.
      <br/><a href="/appengine/pricing#costs-for-datastore-calls">Beyond free quota, billing rates apply.</a>
    </td>
</tr> <tr>
    <td>Number of Indexes</td>
    <td>200</td>
</tr> <tr>
    <td>Entity Reads</td>
    <td>50,000 free; no maximum.
      <br/><a href="/appengine/pricing#costs-for-datastore-calls">Beyond free quota, billing rates apply.</a>
    </td>
</tr> <tr>
    <td>Entity Writes</td>
    <td>20,000 free; no maximum.
      <br/><a href="/appengine/pricing#costs-for-datastore-calls">Beyond free quota, billing rates apply.</a>
    </td>
</tr> <tr>
    <td>Entity Deletes</td>
    <td>20,000 free; no maximum.
      <br/><a href="/appengine/pricing#costs-for-datastore-calls">Beyond free quota, billing rates apply.</a>
    </td>
</tr> <tr>
    <td>Small Operations</td>
    <td>Unlimited</td>
</tr> </tbody>
</table>

<p class="note">
**Note:** Datastore operations generated by the <a
href="/datastore/docs/console/managing-datastore">Datastore Admin</a> and <a
href="/datastore/docs/console/datastore-statistics">Datastore Viewer</a> count
against your application quota.

<h3 id="Deployments">Deployments</h3>

In each App Engine application, you can deploy up to 10,000 times per day.

When you deploy, Cloud Build builds a container image, and stores the image in
the
<a href="/artifact-registry/docs/docker/manage-images">{{ar_name}}</a>. You will incur charges if the
total storage space consumed by the images exceeds the
<a href="/artifact-registry/pricing">free tier</a>.

> **Caution:** **Caution:** {{registry_name}} is deprecated. Effective March 18, 2025,
>   {{registry_name}} is shut down, and writing images to {{registry_name}} is unavailable. For
>   details on the deprecation and how to migrate to {{ar_name }}, see
>   <a href="/container-registry/docs/deprecations/container-registry-deprecation">{{registry_name}} deprecation</a>.

<h3 id="Files">Files</h3>
The following quota applies to the total number of app deployment files.
<table width="75%">
<thead> <tr>
    <th width="30%">Files</th>
    <th>Maximum</th>
</tr> </thead> <tbody>
    <tr>
    <td>Default files per app</td>
    <td>10,000 files<br/>Contact Support to request an increase.</td>
</tr> </tbody>
</table>

<h3 id="Instances">Instance hours</h3>

Instance usage is billed by instance uptime, at a given hourly rate.

There are separate free quotas for "F" and "B"
<a href="/appengine/docs/standard/#instance_classes">instance classes</a> (also known as
"frontend" and "backend" instance classes). Note that when you use App Engine
<a href="/appengine/docs/features#services">Services</a>, the service's instance class determines
which quota applies.

<table>
<thead> <tr>
    <th>Resource</th>
    <th>Free Quota</th>
</tr> </thead> <tbody> <tr>
    <td>F1 instances</td>
    <td>28 free instance hours per day</td>
</tr> <tr>
    <td>B1 instances</td>
    <td>9 free instance hours per day</td>
</tr> </tbody>
</table>

<!DOCTYPE html>
Accrual of instance hours begins when an instance starts and ends as described
below, depending on the
<a href="/appengine/docs/standard/python3/how-instances-are-managed#scaling_types" track-type="inline link">type of scaling</a>
you specify for the instance:
<ul>
<li>Basic or automatic scaling: accrual ends fifteen minutes after an instance
finishes
    processing its last request.
</li> <li>Manual scaling: accrual ends fifteen minutes after an instance shuts
down. </li>
</ul>

If the number of idle instances created by App Engine exceeds the maximum you
specify in the Performance Settings tab of the Google Cloud console, the excess
instances do not accrue instance hours.

<!DOCTYPE html>
<meta charset="utf-8">

> **Note:** **Important:** When you <a href="/billing/docs/how-to/reports"
> class="external" target="_blank" track-type="inline link">view your bill</a>, you will not see the names of the
> individual instance classes in your billing line items. Instead, you see instance hours from the
> "B" classes reported as "Backend Instances", and instance hours from the "F" classes reported as
> "Frontend Instances". The bill will apply the appropriate multiple of instance hours for each
> instance class you use. For example, if you use an F4 instance for one hour, you see
> "Frontend Instance" billing for four instance hours at the F1 rate.

<h3 id="Logs">Logs</h3>

The Logs API is metered when log data is retrieved.

The logs ingestion allotment refers to request logs and application logs data
for an application. Logging for App Engine apps is provided by
{{ops_name_short}}. See
<a href="/stackdriver/pricing_v2">{{ops_name_short}} pricing</a> for more
information on rates and limits.

<h3 id="Mail">Mail</h3>
Mail API consumption is available to view at
<a href="project/_/iam-admin/quotas" target="console" track-type="tasks" track-name="consoleLink" track-metadata-position="body" track-metadata-end-goal="viewQuota" referrerpolicy="no-referrer-when-downgrade">the IAM Quotas page</a>.

<p class="note">
**Note:** To view an application's quota consumption on the IAM Quotas page,
ensure that the <a
href="project/_/marketplace/product/google/appenginereporting.googleapis.com"
target="console" track-type="tasks" track-name="consoleLink"
track-metadata-position="body" track-metadata-end-goal="enableAPI"
referrerpolicy="no-referrer-when-downgrade">App Engine Reporting Service </a> is
enabled for the project. If you can't enable the service, please check your
permissions and the <a
href="project/_/iam-admin/orgpolicies/serviceuser-services" target="console"
track-type="tasks" track-name="consoleLink" track-metadata-position="body"
track-metadata-end-goal="enableAPI"
referrerpolicy="no-referrer-when-downgrade">constraints/serviceuser.services</a>
org policy constraint.

<p class="note">
**Note:**  You can follow the steps outlined in <a
href="/docs/quotas/help/request_increase">this page</a> to request higher
limits.

App Engine bills for email use "by message," counting each email to each
recipient. For example, sending one email to ten recipients counts as 10
messages.

<dl>
<dt>Messages sent to non-admins</dt> <dd>The total number of messages sent by
the application to non-application admins.</dd>

<dt>Messages sent to admins</dt> <dd>The total number of messages to application
admins that have been sent by the application.
      The total size limit for each admin email, including headers, attachments, and body is 16KB.
</dd>

<dt>Message body data sent</dt> <dd>The amount of data sent in the body of email
messages.</dd>

<dt>Attachments sent</dt> <dd>The total number of attachments sent with email
messages.</dd>

<dt>Attachment data sent</dt> <dd>The amount of data sent as attachments to
email messages.</dd>
</dl>

<table width="75%">
<thead> <tr>
    <th width="30%">Resource</th>
    <th width="30%">Default daily limit</th>
    <th>Maximum rate</th>
</tr> </thead> <tbody>
    <tr>
    <td>Recipients emailed</td>
    <td>100 messages</td>
    <td>8 messages/minute</td>
</tr> <tr>
    <td>Admins emailed</td>
    <td>5,000 mails</td>
    <td>24 mails/minute</td>
</tr> <tr>
    <td>Message body data sent</td>
    <td>60 MB</td>
    <td>340 KB/minute</td>
</tr> <tr>
    <td>Attachments sent</td>
    <td>2,000 attachments</td>
    <td>8 attachments/minute</td>
</tr> <tr>
    <td>Attachment data sent</td>
    <td>100 MB</td>
    <td>10 MB/minute</td>
</tr> </tbody>
</table>

You can add up to a maximum of 50 authorized senders for the Mail API.

<h4 id="up_mail_quota">Sending mail above your daily mail quota</h4>

If your app needs higher quotas for sending mail, you can use a third-party mail
provider, such as <a
href="/appengine/docs/standard/python/mail/sendgrid">SendGrid</a>, <a
href="/appengine/docs/standard/python/mail/mailjet">Mailjet</a>, or <a
href="/appengine/docs/standard/python/mail/mailgun">Mailgun</a>.

<h3 id="Memcache">Memcache</h3>
You can view Memcache API consumption on
<a href="project/_/iam-admin/quotas" target="console" track-type="tasks"
track-name="consoleLink" track-metadata-position="body"
track-metadata-end-goal="viewQuota"
referrerpolicy="no-referrer-when-downgrade">the IAM Quotas page</a>. Memcache
API consumption is specified in centi <a
href="/appengine/docs/standard/services/memcache#mcu">Memcache compute units
(MCU)</a>, which are 1/100ths of an MCU. You can use up to millions of
centi-MCUs.

<table>
<thead> <tr>
    <th>Resource or API call</th>
    <th>Description</th>
    <th>System Limit</th>
</tr> </thead> <tbody> <tr>
    <td>Shared Centi Memcache Compute Units Per Region Per Minute</td>
    <td>For each project per region and minute, the available centi-MCUs, which are 1/100ths of an <a href="/appengine/docs/standard/services/memcache?tab=python#mcu">Memcache Compute Unit</a>. Applicable only for <a href="/appengine/docs/standard/services/memcache?#service_levels">Shared Memcache.</a></td>
    <td>90,000,000 centi-MCUs/min/project/region</td>
</tr> </tbody>
</table>

<h3 id="Requests">Requests</h3>

<dl>
<dt>Outgoing bandwidth (billable)</dt> <dd>
    The amount of data sent by the application in response to requests.
    This includes:
    <ul>
      <li>data served in response to both secure requests and non-secure requests by application
        servers, static file servers, or the Blobstore</li>
      <li>data sent in email messages</li>
      <li>data in outgoing HTTP requests sent by the URL fetch service.</li>
    </ul>
</dd> <dt>Incoming bandwidth</dt> <dd>
    The amount of data received by the application from requests. Each incoming HTTP request can
      be no larger than 32MB.
    This includes:
    <ul>
      <li>data received by the application in secure requests and non-secure requests</li>
      <li>uploads to the Blobstore</li>
      <li>data received in response to HTTP requests by the URL fetch service</li>
    </ul>
</dd> <dt>Secure outgoing bandwidth</dt> <dd>The amount of data sent by the
application over a secure connection in response to requests. </dd> <dt>Secure
incoming bandwidth</dt> <dd>The amount of data received by the application over
a secure connection from requests.</dd>
</dl>

> **Note:** **Note:** Outgoing bandwidth is a billable resource, which
>   includes HTTP/HTTPS requests. The first 1 GB of outgoing bandwidth
>   per day is free. There is no daily limit or maximum quota for both outgoing or incoming bandwidth.

<h3 id="search">Search</h3>

Free quotas for Search are listed in the table below. Refer to the <a
href="/appengine/docs/standard/java/search/#quotas">Java</a>, <a
href="/appengine/docs/standard/python/search/#quotas"> Python</a>, and <a
href="/appengine/docs/standard/go/search/#quotas">Go</a> documentation for a
detailed description of each type of Search call.

Search API resources are charged according to the rates on the
<a href="/appengine/pricing#search_pricing">pricing schedule</a>.

<table>
<thead> <tr>
    <th>Resource or API call</th>
    <th>Free Quota</th>
</tr> </thead> <tbody> <tr>
    <td>Total storage (documents and indexes)</td>
    <td>0.25 GB</td>
</tr> <tr>
    <td>Queries</td>
    <td>1000 queries per day</td>
</tr> <tr>
    <td>Adding documents to indexes</td>
    <td>0.01 GB per day</td>
</tr> </tbody>
</table>

The application console quota section displays a raw count of API requests. Note
that when indexing multiple documents in a single call, the call count is
increased by the number of documents.

The Search API imposes these limits to ensure the reliability of the service:

<ul>
    <li>100 aggregated minutes of query execution time per minute,
      *within an app and an index*.</li>
    <li>15,000 Documents added/deleted per minute</li>
</ul>

In addition, there is a limit of 10GB storage per index. When an app tries to
exceed this amount, an insufficient quota error is returned. This limit may be
increased to up to 200GB by submitting a request from the Google Cloud console
<a href="appengine/search" referrerpolicy="no-referrer-when-downgrade">App
Engine Search</a> page.

<p class="note">**Note:** Although these limits are enforced by the minute,
the Google Cloud console displays the daily totals for each. Customers with
<a href="/support/">Standard,
Enhanced, or Premium support</a> can request higher throughput limits by
contacting their support representative.

<h3 id="Task_Queue">Task Queue</h3>

When a task executes, its associated requests count toward the application <a
href="#Requests">request quotas</a> These limits apply to all task queues:

<table width="75%">
<thead> <tr>
    <th width="30%">Resource</th>
    <th width="30%">Daily limit</th>
    <th>Maximum rate</th>
</tr> </thead> <tbody> <tr>
    <td>Task Queue management calls (using the Google Cloud console)</td>
    <td>10,000</td>
    <td>*n/a*</td>
</tr> </tbody>
</table>

<table width="75%">
<thead> <tr>
    <th width="30%">Resource</th>
    <th>Default limit</th>
</tr> </thead> <tbody> <tr>
    <td>Maximum number of queues (includes both push and pull queues but not the default queue)</td>
    <td>100 queues.</td>
</tr> </tbody>
</table>

<p class="note">
**Note:** Once a task has been executed or deleted, the storage it uses is
freed. Your storage quota is updated at regular intervals and might not show the
reclaimed space immediately. See the <a
href="/appengine/docs/standard/python/taskqueue/push/creating-push-queues#setting_storage_limits_for_all_queues">Python</a>,
<a
href="/appengine/docs/standard/java/taskqueue/push/creating-push-queues#setting_storage_limits_for_all_queues">Java</a>,
or <a
href="/appengine/docs/standard/go111/taskqueue/push/creating-push-queues#setting_storage_limits_for_all_queues">Go</a>,
or <a
href="/appengine/docs/standard/php/taskqueue/push/creating-push-queues#setting_storage_limits_for_all_queues">PHP</a>
documentation for more details.

The following limits apply to task queues according to their type:

<table>
<thead><tr><th colspan="2">Push Queue Limits</th></tr></thead>
<tr><td>Maximum task size</td><td>100KB
<tr><td>Queue execution rate</td><td>500 task invocations per second per queue</td></tr>
<tr><td>Maximum countdown/ETA for a task</td><td>30 days from the current date and time</td></tr>
<tr><td>Maximum number of tasks that can be added in a batch</td><td>100 tasks</td></tr>
<tr><td>Maximum number of tasks that can be added in a transaction</td><td>5 tasks</td></tr>
<tr><td>Default maximum number of task queues</td><td>100 queues. Contact Support to request an increase.</td></tr>
</table>

<h3 id="Cron">Cron</h3>

The following quotas apply specifically to Cron jobs.

<dl>
<dt>Cron jobs</dt> <dd>Number of cron jobs.</dd>
</dl>

<table width="75%">
<thead> <tr>
    <th width="30%">Resource</th>
    <th>Default limit</th>
</tr> </thead> <tbody> <tr>
    <td>Cron job</td>
    <td>250 cron jobs</td>
</tr> </tbody>
</table>

<h3 id="UrlFetch">URL Fetch</h3>

<dl>
<dt>URL Fetch API calls</dt> <dd>The total number of times the application
accessed the URL fetch service to perform an HTTP
    or HTTPS request.</dd>

<dt>URL Fetch data sent</dt> <dd>The amount of data sent to the URL fetch
service in requests.</dd>

<dt>URL Fetch data received</dt> <dd>The amount of data received from the URL
fetch service in responses. This also counts toward
    the Incoming Bandwidth quota.</dd>
</dl>

<table width="75%">
<thead> <tr>
    <th width="30%">Resource</th>
    <th width="30%">Daily limit</th>
    <th width="30%">Maximum rate</th>
</tr> </thead> <tbody> <tr>
    <td>UrlFetch API calls</td>
    <td>860,000,000 calls</td>
    <td>660,000 calls/minute</td>
</tr> <tr>
    <td>UrlFetch data sent</td>
    <td>4.5 TB</td>
    <td>3,600 MB/minute</td>
</tr> <tr>
    <td>UrlFetch data received</td>
    <td>4.5 TB</td>
    <td>3,600 MB/minute</td>
</tr> </tbody>
</table>

<h3 id="NetworkingLimits">Networking limits</h3>

The following networking limits apply to App Engine:
<ul>
<li>Outbound connections per second per instance: 500 (cannot be increased)</li>
<li>Outbound DNS resolutions per second per instance: 100 (cannot be
increased)</li> <li>Maximum packets per second per instance: 80,000</li>
<li>Maximum bits per second per instance: 100,000,000</li>

</ul>

</body>
</html>
