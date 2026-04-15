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

The App Engine Cron Service allows you to configure regularly scheduled tasks
that operate at defined times or regular intervals. These tasks are commonly
known as *cron jobs*. These cron jobs are automatically triggered by the App
Engine Cron Service. For instance, you might use this to send out a report email
on a daily basis, to update some cached data every 10 minutes, or to update some
summary information once an hour.

A cron job will invoke a URL, using an HTTP `GET` request that is [subject to
the same limits as other HTTP
requests](/appengine/docs/legacy/standard/java/how-instances-are-managed#timeout)
.

Free applications can have up to 20 scheduled tasks. Paid applications can have
up to 250 scheduled tasks.

Important: For a cron task to be considered successful it must return an HTTP
status code between 200 and 299 (inclusive).

To deploy or update schedules, your account requires one of the following
[Identity and Access Management](/iam/docs/roles-overview#basic) roles:

- Owner
- Editor

You can set the permission on the [IAM page in the Google Cloud
console](https://console.cloud.google.com/iam-admin/iam).

## About the `cron` configuration file

A `cron.xml` file in the `WEB-INF` directory of your application (alongside
`app.yaml`) configures scheduled tasks for your Java application. The following
is an example `cron.xml` file:

    cron:
    - description: "daily summary job"
      url: /tasks/summary
      schedule: every 24 hours
    - description: "monday morning mailout"
      url: /mail/weekly
      schedule: every monday 09:00
      timezone: Australia/NSW
    - description: "new daily summary job"
      url: /tasks/summary
      schedule: every 24 hours
      target: beta

The `cron.xml` file  consists of definitions for each of your cron jobs. A job
definition must have a `&lt;url&gt;` and a `&lt;schedule&gt;`. You can also
optionally specify a `&lt;description&gt;`, `&lt;timezone&gt;`,
`&lt;target&gt;`, and `&lt;retry-parameters&gt;`:

<dl>
<dt>`&lt;url&gt;`</dt> <dd>
    Required. The URL in your app to which you want the Cron service to send job
    requests.
</dd>

<dt>`&lt;schedule&gt;`</dt> <dd>
    Required. Defines the schedule of when you want the job to run, <a
    href="#cron_xml_The_schedule_format">see
    the syntax below</a>.
</dd>

<dt>`&lt;description&gt;`</dt> <dd>
    Optional. Describes your cron job, which is visible from within the
    Google Cloud console
    and the local development server's admin interface.
</dd>

<dt>`&lt;timezone&gt;`</dt> <dd>
    Optional. The name of the <a class="external" target="_blank"
    href="https://wikipedia.org/wiki/List_of_zoneinfo_time_zones">time zone</a>,
    or "zoneinfo", that you want to use for your job schedule. If you don't
    specify a time zone, the schedule uses `UTC`, which is
    also known as`GMT`.
</dd>

<dt id="cron_xml_Cron_and_app_versions"> `&lt;target&gt;`</dt> <dd>
    Optional. The name of a specific service in your app. When
    `&lt;target&gt;` is specified, the Cron service targets the
    job request to that service in your app. The job requests are routed to the
    versions in the specified service that are configured for traffic. <a href="/appengine/docs/legacy/standard/java/how-requests-are-routed">
    Learn how requests are routed.</a>

      Important considerations for `&lt;target&gt;`:

    <ul>
      <li>
        If you have <a
        href="/appengine/docs/legacy/standard/java/splitting-traffic">
        traffic splitting</a> enabled, your job requests will not be split
        between the versions that you have configured:
        <ul>
          <li>
            IP address splitting: Job requests from the Cron service are always
            sent from the same IP address and therefore, get routed to the same
            version every time.
          </li>
          <li>
            Cookie splitting: Job requests do not include a cookie with the
            request and therefore, do not get routed to any other versions.
          </li>
        </ul>
      </li>
      <li>
        If you use a <a href="/appengine/docs/standard/java/how-requests-are-routed#routing_with_a_dispatch_file">
        dispatch file</a>, your jobs can get re-routed when the same URL is also
        configured in the `dispatch.yaml`. For example, if the
        `/tasks/hello_service2` URL is defined in both of the
        following `cron.xml` and `dispatch.yaml`
        files, the job requests are sent to `service2`, even though
        `target: service1` is specified:

          `cron.yaml`:

        <pre class="prettyprint lang-yaml">cron:
- description: "test dispatch vs target"
url: /tasks/hello_service2 schedule: every 1 mins target: service1</pre>
        `dispatch.yaml`:
<pre class="prettyprint lang-yaml">dispatch:
- url: '*/tasks/hello_service2'
service: service2</pre>
    </li>
    </ul>
</dd> <dt>`&lt;retry-parameters&gt;`</dt> <dd>
    Optional. Specifies to rerun failed jobs, <a href="#retries">see the syntax
    below</a>.
</dd>
</dl>

<a id="cron_xml_The_schedule_format"></a>

<a id="retries"></a>
## Specifying retries

If a cron job's request handler returns a status code that is not in the range
200–299 (inclusive) App Engine considers that job to have failed. By default,
failed jobs are not retried. You can cause failed jobs to be retried by
including a `&lt;retry-parameters&gt;` block in your configuration file.

Here is a sample cron.yaml file that contains a single cron job configured to
retry up to five times with a starting backoff of 2.5 seconds that doubles each
time.

    cron:
    - description: "retry demo"
      url: /retry
      schedule: every 10 mins
      retry_parameters:
        job_retry_limit: 5
        min_backoff_seconds: 2.5
        max_doublings: 5

### Cron retries syntax

The retry parameters are described in the table below.

<table>
<thead>
    <tr>
      <th>Element</th>
      <th>Description</th>
    </tr>
</thead> <tbody>
    <tr id="retry_limit">
      <td>`&lt;job-retry-limit&gt;`</td>
      <td>
        An integer that represents the maximum number of retry attempts for a
        failed cron job. The minimum value is `0`, and the maximum
        value is `5`. If you also specify `&lt;job-age-limit&gt;`,
        App Engine retries the cron job until it reaches both limits.
        The default value for `&lt;job-retry-limit&gt;` is `0`.
      </td>
    </tr>
    <tr id="age_limit">
      <td>`&lt;job-age-limit&gt;`</td>
      <td>
        The time limit for retrying a failed cron job, measured from when the
        cron job first runs. The value is a number followed by a unit of
        time, where the unit is `s`for seconds, `m`for
        minutes, `h` for hours, or `d` for days. For
        example, the value `5d` specifies a limit of five days after
        the cron job's first execution attempt. If you also specify
        `&lt;job-retry-limit&gt;`, App Engine retries the cron job until it
        reaches both limits.
      </td>
    </tr>
    <tr id="min_backoff">
      <td>`&lt;min-backoff-seconds&gt;`</td>
      <td>
        The minimum number of seconds to wait before retrying a cron job after
        it fails.
      </td>
    </tr>
    <tr id="max_backoff">
      <td>`&lt;max-backoff-seconds&gt;`</td>
      <td>
        The maximum number of seconds to wait before retrying a cron job after
        it fails.
      </td>
    </tr>
    <tr id="max_doublings">
      <td>`&lt;max-doublings&gt;`</td>
      <td>
        The maximum number of times that the interval between failed cron job
        retries will be doubled before the increase becomes constant. The
        constant is:
        2**(`max_doublings` - 1) * `min_backoff`.
      </td>
    </tr>
</tbody>
</table>

<a id="securing_urls_for_cron"></a>
## Validating cron requests

You might want to validate that requests to your cron URLs are coming from App
Engine and not from another source. You can do so by validating an HTTP header
and the source IP address for the request:

+ Requests from the Cron Service will contain the following HTTP header:

        X-Appengine-Cron: true

    This and [other headers](/appengine/docs/legacy/standard/java/reference/request-response-headers#removed_headers)
    are set internally by App Engine. If a client sends these headers,
    they are removed from the request.

+  App Engine issues Cron requests from the IP address
`0.1.0.2`. For Cron jobs created with older gcloud versions (earlier than
326.0.0), Cron requests will come from `0.1.0.1`.

    Note: If you define a firewall, you must
    [set a firewall rule](/appengine/docs/legacy/standard/java/understanding-firewalls) for IP
    address `0.1.0.2` or `0.1.0.1` to allow your app to receive requests from the Cron service.

In Jetty or Tomcat, you might perform this validation in a
[filter](http://docs.oracle.com/javaee/7/api/javax/servlet/Filter.html).

## Uploading cron jobs

To upload your cron jobs, you must specify the `cron.xml` as a parameter to the
following gcloud command:

    gcloud app deploy cron.xml

## Deleting cron jobs

To delete all cron jobs, change the `cron.xml` file to just contain:

    cron:

## Cron support in the Google Cloud console

You can check on scheduled cron jobs on the  Google Cloud console [Cron jobs
page](https://console.cloud.google.com/project/_/appengine/cronjobs).

You can also visit the [Logs page](https://console.cloud.google.com/logs) see
when cron jobs were added or removed.

