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

# `appengine-web.xml` reference

Note: If you use legacy bundled services and want to upgrade to Java 25, you can
choose to continue using `javax.servlet.*` APIs only if your apps run on Java
Enterprise Edition 8 (EE 8). You must update your `appengine-web.xml` file if
you choose to remain on EE 8. To learn more about your configuration options,
see [Upgrade an existing application](../upgrade-java-runtime.md).

You should use the `appengine-web.xml` file for configuring your app only if you
are migrating an existing app from the App Engine Java 8 runtime to the latest
supported Java version and you want to [use the legacy bundled
services](../services/access.md). If you are using an `appengine-web.xml` in
your project, the `app.yaml` is automatically generated for you at deployment.

App Engine Java applications use a configuration file, named
`appengine-web.xml`, to specify information about your app and to identify which
files in the app's `WAR` file are static files (like images) and which are
resource files used by the application.

## Syntax

An App Engine Java app must have a file named `appengine-web.xml` in its WAR, in
the directory `WEB-INF/`. This is an XML file whose root element is
`<appengine-web-app>`.

You can find the Document Type Definition and schema specifications for the
`appengine-web.xml` in the SDK's `docs/` directory.

Note: The standard `appengine-web.xml` file defines the default service. You
will need to specify additional configuration parameters for each non-default
service, which were formerly known as modules. These are described in the
[overview of App Engine](https://cloud.google.com/appengine/docs/standard/). You
can also apply these configuration parameters to the default service.

<table class="fixed">
<thead>
    <tr>
      <th width="20%">Element</th>
      <th>Description</th>
    </tr>
</thead> <tbody>
    <tr id="application">
      <td>`&lt;application&gt;`</td>
      <td>

          Not required if you deploy your app using gcloud CLI-based
          tooling, such as the `gcloud app deploy` command, IntelliJ
          plugins, Maven or Gradle plugins. The
          gcloud CLI-based tooling ignore this element and
          get the project ID from the {{gcloud_name_abbr}} config project property. Note that
          although you can override the project ID using the gcloud CLI, this sets a machine-wide project ID, which may cause
          confusion if you are developing multiple projects.
          The `&lt;application&gt;` element contains the
          application's project ID. This is the project ID you register when you
          create your project in the .

      </td>
    </tr>
    <tr id="app_engine_apis">
      <td>
        `&lt;app-engine-apis&gt;`
      </td>
      <td>
        Optional. If you want to use the
          <a href="/appengine/docs/standard/java-gen2/services/access">App Engine legacy bundled services for second-generation runtimes</a>,
          set this field to `true`.
      </td>
    </tr>
    <tr id="entrypoint">
      <td>
        `&lt;entrypoint&gt;`
      </td>
      <td>
        Optional and only for second-generation runtimes.
          Overrides the default entrypoint which is the process command
          line that boots the Java application. By default, the generated
          entrypoint for a F4 instance class (memory settings are calculated
          from the instance class) is equivalent to the following configuration:

```xml
<appengine-web-app xmlns="http://appengine.google.com/ns/1.0">
  <entrypoint>
   java
   -showversion -Xms32M -Xmx819M -XX:+UseG1GC -XX:+ParallelRefProcEnabled
   -XX:+PrintCommandLineFlags
   --add-opens java.base/java.lang=ALL-UNNAMED
   --add-opens java.base/java.nio.charset=ALL-UNNAMED
   --add-opens java.logging/java.util.logging=ALL-UNNAMED
   --add-opens java.base/java.util.concurrent=ALL-UNNAMED
   -Dclasspath.runtimebase=/base/java_runtime
   -Djava.class.path=/base/java_runtime/runtime-main.jar
   -Djava.library.path=/base/java_runtime:
   com/google/apphosting/runtime/JavaRuntimeMainWithDefaults
   --fixed_application_path=/workspace
   /base/java_runtime
  </entrypoint>
</appengine-web-app>
```

        You can modify the configuration to add extra JVM process flags or define your own process to boot.
        Notice that the application is deployed in the `/workspace` directory,
        while the runtime JARs are located under `/base/java_runtime` directory.

      <a href=
           "/appengine/docs/standard/java-gen2/services/access#default-entrypoint">
          Learn how to customize the entry point for the Java runtime using environment variables</a>.
      </td>
    </tr>
    <tr id="async_session_persistence">
      <td>`&lt;async-session-persistence&gt;`</td>
      <td>

          Optional.
          It's possible to reduce request latency by configuring your
          application to asynchronously write HTTP session data to the
          Cloud Datastore:

```xml
<async-session-persistence enabled="true" />
```

          With async session persistence turned on, App Engine will
          submit a Task Queue task to write session data to the Cloud Datastore before
          writing the data to memcache.
          By default the task will be submitted to the `default` queue. If you'd
          like to use a different queue, add the `queue-name` attribute:

```xml
<async-session-persistence enabled="true" queue-name="myqueue"/>
```

          Session data is always written synchronously to memcache. If a
          request tries to read the session data when memcache is not available
          (or the session data has been flushed), it will fail over to Cloud Datastore,
          which might not yet have the most recent session data. This
          means that asynchronous session persistence can cause your application
          to see stale session data. However, for most applications the latency
          benefit far outweighs the risk.

      </td>
    </tr>

    <tr id="auto_policy_id">
      <td id="auto_id_policy">`&lt;auto-id-policy&gt;`</td>
      <td>
        Optional. If you are <a
        href="/appengine/docs/standard/services/datastore/entities?tab=java">
        setting entity identifiers automatically</a>, you can change the method
        employed by setting the auto ID policy. The following are valid options:

        <dl>
          <dt id="auto_policy_id_default">`default`</dt>
          <dd>
            Default. Uses scattered auto IDs that are large well-distributed
            integers that are small enough to be represented by 64-bit floats.
          </dd>

          <dt id="auto_policy_id_legacy">`legacy`</dt>
          <dd>
            The legacy option will be deprecated in a future release and will
            eventually be removed. For more information, see the <a
href="http://googlecloudplatform.blogspot.com/2013/05/update-on-datastore-auto-ids.html"
            target="_blank">blog post announcing this
            change</a>.
          </dd>
        </dl></td>
    </tr>

    <tr id="automatic_scaling">
      <td>`&lt;automatic-scaling&gt;`</td>
      <td>

          Optional. For a full explanation, see the <a
          href="#scaling_elements_automatic_scaling">automatic scaling</a>
          section.

      </td>
    </tr>

    <tr id="basic_scaling">
      <td>`&lt;basic-scaling&gt;`</td>
      <td>

          Optional. For a full explanation, see the <a
          href="#scaling_elements_basic_scaling">basic scaling</a> section.

      </td>
    </tr>

    <tr id="environment_variables">
      <td>`&lt;env-variables&gt;`</td>
      <td>

          Optional.
          The `appengine-web.xml` file can define environment variables
          that are set when the application is running.

```xml
<env-variables>
<env-var name="DEFAULT_ENCODING" value="UTF-8" />
</env-variables>
```

          To avoid conflicts with your local environment, the development server
          does not set environment variables based on this file, and requires
          that the local environment have these variables already set to
          matching values.

```sh
export DEFAULT_ENCODING="UTF-8"
dev_appserver war
```

          When deployed to App Engine, the environment is created with
          these variables already set.

        To determine how long a connection remains inactive without any data
        transmission before the client closes it, configure an idle timeout using
        the following syntax:

```xml
<env-variables>
<env-var name="APPENGINE_API_CALLS_IDLE_TIMEOUT_MS" value="TIMEOUT_IN_MS" />
</env-variables>
```

        Replace `TIMEOUT_IN_MS` with the required timeout in
        milliseconds.

        To match a 60-second overall request/URL Fetch deadline,
        set it to `60000`. Alternatively, setting it slightly less
        than the server-side timeout (often 60 seconds) might be beneficial, for
        example, `59000`. The current default is `58000`
        milliseconds.

        This idle timeout configuration isn't the same as the overall request
        deadline for scaling, or the URL Fetch API deadline that you configure using
        <code><a href="#url-fetch-timeout">appengine.api.urlfetch.defaultDeadline</a></code>.

      </td>
    </tr>

    <tr id="inbound_services">
      <td>`&lt;inbound-services&gt;`</td>
      <td>

          Optional.
          Before an application can receive email, the
          application must be configured to enable the service.
          You enable the service for a Java app by including an
          `&lt;inbound-services&gt;` section in the
          `appengine-web.xml` file.

        The following inbound service is available:

        <dl>

          <dt id="inbound_services_mail">`mail`</dt>
          <dd>
            Allows your application to <a
            href="/appengine/docs/standard/services/mail/receiving-mail-with-mail-api?tab=java">receive mail</a>.
          </dd>
</dl>
      </td>
    </tr>
    <tr id="instance_class">
      <td>`&lt;instance-class&gt;`</td>
      <td>

          Optional.
          The instance class size for this module.

          The following
          <a href="/appengine/docs/standard#instance_classes">instance classes</a>
          are available when specifying different scaling options:

          <dl>
              <dt>
                <a href="#scaling_elements_automatic_scaling">
                  `automatic_scaling`
                </a>
              </dt>
              <dd>
                 When using automatic scaling, the F1, F2, F4, and F4_1G
                instance classes are available.
              </dd>
              <dd>
                *Default:* F1 is assigned if you don't specify an
                instance class along with the <a
                href="#scaling_elements_automatic_scaling">
                `automatic_scaling`</a> element.
              </dd>

              <dt>
                <a href="#scaling_elements_basic_scaling">
                  `basic_scaling`
                </a>
              </dt>
              <dd>
                When using basic scaling, the B1, B2, B4, B4_1G, and B8 instance
                classes are available.
              </dd>
              <dd>
                *Default:* B2 is assigned if you don't specify a
                instance class along with the <a
                href="#scaling_elements_basic_scaling">
                `basic_scaling`</a> element.
              </dd>

              <dt>
                <a href="#scaling_elements_manual_scaling">
                  `manual_scaling`
                </a>
              </dt>
              <dd>
                When using manual scaling, the B1, B2, B4, B4_1G, and B8
                instance classes are available.
              </dd>
              <dd>
                *Default:* B2 is assigned if you don't specify a
                instance class along with the <a
                href="#scaling_elements_manual_scaling">
                `manual_scaling`</a> element.
              <p class="note">
            **Note:** If `instance-class`
            is set to `F2` or higher, you can optimize your instances by setting
            <a href="#automatic_scaling_max_concurrent_requests">`max-concurrent-requests`</a>
            to a value higher than 10, which is the default.
            To find the optimal value, gradually increase it and monitor the performance of your
            application.

              </dd>
          </dl>
          </td>
    </tr>

    <tr id="manual_scaling">
      <td>`&lt;manual-scaling&gt;`</td>
      <td>

          Optional. For a full explanation, see the <a
          href="#scaling_elements_manual_scaling">manual scaling</a> section.

      </td>
    </tr>

    <tr id="precompilation_enabled">
      <td>`&lt;precompilation-enabled&gt;`</td>
      <td>

          Optional.
          App Engine uses a "precompilation" process with the Java bytecode of
          an app to enhance the performance of the app in the Java runtime
          environment. Precompiled code functions identically to the original
          bytecode.

          If for some reason you prefer that your app not use precompilation,
          you can turn it off by adding the following to your
          `appengine-web.xml` file:

```xml
<precompilation-enabled>false</precompilation-enabled>
```

      </td>
    </tr>

    <tr id="module">
      <td>`&lt;module&gt;`</td>
      <td>
        <p class="note">
          **Note: ** Modules are now named
          <a href="/appengine/docs/an-overview-of-app-engine">Services</a>
          and services are still declared in `appengine-web.xml`
          files as modules, for example:
          `&lt;module&gt;service_name&lt;/module&gt;`.

          Required if creating a service. Optional for the default service.
          Each service and each version must have a name. A name can contain
          numbers, letters, and hyphens. It cannot be longer than 63 characters,
          start or end with a hyphen, and contain the
          string `-dot`. Choose a unique name for each service and each
          version. Don't reuse names between services and versions.

          Also see <a href="#service">service</a>.

      </td>
    </tr>
    <tr id="public_root">
      <td>`&lt;public-root&gt;`</td>
      <td>

          Optional.
          The `&lt;public-root&gt;` is a directory in your application
          that contains the static files for your application. When a request
          for a static file is made, the `&lt;public-root&gt;` for your
          application is prepended to the request path. This gives the path of
          an application file containing the content that is being requested.

          The default `&lt;public-root&gt;` is `/`.

          For example, the following would map the URL path
          `/index.html` to the application path
          `/static/index.html`:

```xml
<public-root>/static</public-root>
```

      </td>
    </tr>

    <tr id="resource_files">
      <td>`&lt;resource-files&gt;`</td>
      <td>

          Optional. The files listed in the
          `&lt;resource-files&gt;` element are accessible by the
          application code using the file system. These files are stored on the
          application servers with the app as opposed to how static files are
          stored and served.

          The `&lt;resource-files&gt;` element can contain the
          following elements:

        <dl>
          <dt id="resource_files_include">
            `&lt;include&gt;`
          </dt>
          <dd>
            An `&lt;include&gt;` element designates the files as
            resource files and available to your application code. These files
            are only available to your code on a read-only basis and not for
            traffic serving.
            <a href="#include_exclude">Including and excluding files</a>.
          </dd>

          <dt id="resource_files_exclude">
            `&lt;exclude&gt;`
          </dt>
          <dd>

               Files and directories matching `&lt;exclude&gt;`
               patterns won't be uploaded or available to your application
               code. However, these files and directories will still be
               accessible to your application when running on the local
               Development Server. For more information, see
               <a href="#include_exclude">Including and excluding files</a>.

            **Example:**

```xml

```

              This example demonstrates how to designate all `.xml`
              files as resource files except those in the `feeds/`
              directory and all of its subdirectories.

          </dd>
        </dl>

          App Engine resource files are read using `java.io.File` or
      `javax.servlet.ServletContext.getResource/getResourceAsStream`.
          They aren't accessible with `Class.getResourceAsStream()`.

      </td>
    </tr>

    <tr id="runtime">
      <td>`&lt;runtime&gt;`</td>
      <td>

          To use the latest supported Java version, you must specify this entry with the value
          `java25`.

            **Example:**

```xml
<runtime>java25</runtime>
```

      </td>
    </tr>

    <tr id="service">
      <td>`&lt;service&gt;`</td>
      <td>
        Services were formerly known as <a href="#module">modules</a>.
        Defining a service as:
        `&lt;service&gt;service_name&lt;/service &gt;`
        is supported only by <a
        href="/sdk/gcloud/reference/app/">{{gcloud_name_abbr}} app</a>
        commands.
      </td>
    </tr>

    <tr id="service-account">
      <td>`&lt;service-account&gt;`</td>
      <td>

          Optional. The `&lt;service-account&gt;` element lets you specify a
          <a href="/appengine/docs/standard/user-managed-service-accounts">user-managed service account</a>
          as the identity for the version. The specified service account will be
          used when accessing other Google Cloud services and executing tasks.

       **Example:**

```xml
<service-account>[SERVICE_ACCOUNT_NAME]@[PROJECT_ID].</service-account>
```

      </td>
    </tr>

    <tr id="sessions_enabled">
      <td>`&lt;sessions-enabled&gt;`</td>
      <td>

          Optional.
          App Engine includes an implementation of sessions, using <a
href="https://docs.oracle.com/javaee/7/api/javax/servlet/http/HttpSession.html"
          target="_blank">the servlet session interface</a>.
          The implementation stores session data in Cloud Datastore for
          persistence, and also uses memcache for speed. As with most other servlet
          containers, the session attributes that are set with `session.setAttribute()`
          during the request are persisted at the end of the request.

          This feature is off by default. To turn it on, add the following to
          `appengine-web.xml`:

        **Example:**

```xml
<sessions-enabled>true</sessions-enabled>
```

          The implementation creates Cloud Datastore entities of the kind
          `_ah_SESSION`, and memcache entries using keys with a
          prefix of `_ahs`. You can delete these entities using the
          {{dataflow_name}} template.

        <p class="note">
          **Note**: Because App Engine stores session data in
          Cloud Datastore and memcache, all values stored in the session must
          implement the `java.io.Serializable` interface.

          See <a href="#async_session_persistence">
          `async-session-persistence`</a> element for reducing the
          latency of the storage of session data.

      </td>
    </tr>

    <tr id="ssl_enabled">
      <td>`&lt;ssl-enabled&gt;`</td>
      <td>

          Optional.
          By default, any user can access any URL using either HTTP or HTTPS.
          You can configure an app to require HTTPS for certain URLs in the
          deployment descriptor. See <a
          href="/appengine/docs/standard/java-gen2/config/webxml#Secure_URLs">Deployment
          Descriptor: Secure URLs</a>.

          If you want to disallow the use of HTTPS for the application, put the
          following in the `appengine-web.xml` file:

```xml
<ssl-enabled>false</ssl-enabled>
```

          There is no way to disallow HTTPS for some URL paths and not others in the Java
          runtime environment.

      </td>
    </tr>

    <tr id="static_error_handlers">
      <td>`&lt;static-error-handlers&gt;`</td>
      <td>

          Optional.
          When certain errors occur, App Engine serves a generic error
          page. You can configure your app to serve a custom static file instead
          of these generic error pages, so long as the custom error data is less
          than 10 kilobytes. You can set up different static files to be served
          for each supported error code by specifying the files in your app's
          `appengine-web.xml` file. To serve custom error pages, add a
          `&lt;static-error-handlers&gt;` section to your
          `appengine-web.xml`, as ins this example:

```xml

```

        <p class="warning">
          **Warning**: Make sure that the path to the error
          response file does not overlap with static file handler paths.

          Each `file` entry indicates a static file that should be
          served in place of the generic error response. The
          `error-code` indicates which error code should cause the
          associated file to be served. Supported error codes are as follows:

        <dl>
          <dt id="over_quota">`over_quota`</dt>
          <dd>
            Indicates that the app has <a href="/appengine/docs/quotas">exceeded
            a resource quota</a>.
          </dd>

          <dt id="timeout">`timeout`</dt>
          <dd>
            Served if a deadline is reached before there is a response from your
            app.
          </dd>
        </dl>

          The `error-code` is optional; if it's not specified, the
          given file is the default error response for your app.

          You can optionally specify a `mime-type` to use when
          serving the custom error. See <a
          href="http://www.iana.org/assignments/media-types/" target="_blank">a complete list of MIME types</a>.

      </td>
    </tr>

    <tr id="static_files">
      <td><a name="handlers_http_headers"></a>`&lt;static-files&gt;`</td>
      <td>

          Optional.
          The `&lt;static-files&gt;` element specifies patterns that
          match file paths to include and exclude from the list of static files,
          overriding or amending the default behavior. Static file are served
          from dedicated servers and caches that are separate from the
          application servers and are useful for serving static content such as
          images, CSS stylesheets or JavaScript files.

          The `&lt;static-files&gt;` element can contain the
          following elements:

        <dl>
          <dt id="static_files_include">`&lt;include&gt;`</dt>
          <dd>

              An `&lt;include&gt;` element overrides the default
              behavior of including all non-JSP files. The
              `&lt;include&gt;` element can specify HTTP
              headers to use when responding to request for the specified
              resources. For more information, see
              <a href="#include_exclude">Including and excluding
              files</a>.

              You can override the default static cache expiration by specifying
              the `expiration` attribute on the include element.
              The value is a string of numbers and units, separated by spaces, where units can
be `d` for days, `h` for hours, `m` for minutes, and `s` for seconds. For
example, `"4d 5h"` sets cache expiration to 4 days and 5 hours after the file is
first requested. For more information,
              see <a href="/appengine/docs/standard/how-requests-are-handled#static_cache_expiration">Cache
              expiration</a>.

          </dd>

          <dt id="static_files_exclude">`&lt;exclude&gt;`</dt>
          <dd>
             Files and directories matching `&lt;exclude&gt;`
             patterns won't be uploaded when you deploy your app to
             App Engine. However, these files and directories will still
             be accessible to your application when running on the local
             Development Server. For more information, see
             <a href="#include_exclude">Including and excluding
             files</a>.
          </dd>
        </dl>

        **Example**

```xml

```

      </td>
    </tr>

    <tr id="system_properties">
      <td>`&lt;system-properties&gt;`</td>
      <td>

          Optional. The `appengine-web.xml` file can define system
          properties and environment variables that are set when the application
          is running.

```xml

```

Optional. You can configure an HTTP connector for improving CPU and memory
utilization. If your application interacts with Cloud Datastore or Task Queues
operations, <a
href="/appengine/docs/standard/monitoring-and-alerting-latency#setting_up_monitoring_and_alerting">set
up monitoring</a> to monitor performance and behavior impacts after enabling
this feature.

```xml
<system-properties>
    <property name="appengine.use.httpconnector" value="true"/>
  </system-properties>
```

          Optional. You can configure the underlying Java 17 runtime to work
          on EE 8, Java 21 on EE 10, or Java 25 on EE 11 using the following system property. For more
          information regarding EE support, see <a href="/appengine/docs/standard/java-gen2/upgrade-java-runtime#upgrade-java">Upgrade Java on a compatible Enterprise Edition (EE) version</a>.

```xml
<system-properties>
    <property name="appengine.use.EE11" value="true"/><!--only for Java 25-->
  </system-properties>
```

        Starting in Java 21, you can configure your
        Java web server to use virtual threads. For example:

```xml
<system-properties>
    <property name="appengine.use.virtualthreads" value="true"/>
  </system-properties>
```

For more information regarding thread support, see <a
href="https://webtide.com/jetty-12-virtual-threads-support/"
target="_blank">Jetty 12 – Virtual Threads Support</a>.
      </td>
    </tr>

    <tr id="url-stream-handler">
      <td>`&lt;url-stream-handler&gt;`</td>
      <td>
        Optional. Possible values, `native` or `urlfetch`.

          The default value is `native`, which means that standard
          Java network classes use the standard Java HTTP(S) transport.
          To use this setting, you must enable billing for your app, or you
          will get exceptions, which are documented in
          <a href="/appengine/docs/standard/services/urlfetch/issue-requests">Issue requests</a>.

          If you set `url-stream-handler` to
          `urlfetch`,
          <a href="https://docs.oracle.com/javase/8/docs/api/java/net/URL.html#openConnection--">`URL.openConnection`</a>
          and related methods will use URL Fetch for `http` and `https` transport.

```xml
<url-stream-handler>urlfetch</url-stream-handler>
```

      </td>
    </tr>
    <tr id="version">
      <td>`&lt;version&gt;`</td>
      <td>

          The `&lt;version&gt;` element contains the version
          identifier for the latest version of the app's code. The version
          identifier can contain lowercase letters, digits, and hyphens.  It
          cannot begin with the prefix "ah-" and the names "default" and
          "latest" are reserved and cannot be used.

          Version names should begin with a letter, to distinguish them from
          numeric instances which are always specified by a number. This avoids
          the ambiguity with URLs like `123.my-module.uc.r.appspot.com`,
          which can be interpreted two ways: If version "123" exists, the target
          will be version "123" of the given module. If that version does not
          exist, the target will be instance number 123 of the default version
          of the
          module.

      </td>
    </tr>

    <tr id="warmup_requests_enabled">
      <td>`&lt;warmup-requests-enabled&gt;`</td>
      <td>

          Optional. Default: true. Warmup requests are enabled by default for
          Java applications.

          With <href="/appengine/docs/standard/configuring-warmup-requests">warmup requests</a>
         enabled, the App Engine infrastructure issues `GET`
          requests to `/_ah/warmup`, initializing
          `&lt;load-on-startup&gt;` servlets,
          `ServletContextListeners`</a>, and
          custom warmup servlets,
          which allow you to initialize your application's code as it requires.
          You might need to implement your own handler for
          `/_ah/warmup` depending on which of these methods you
          choose.

          To disable warmup requests, specify `false` for this
          element:

```xml
<warmup-requests-enabled>false</warmup-requests-enabled>
```

      </td>
    </tr>
    <tr id="vpc_access_connector">
      <td>`&lt;vpc-access-connector&gt;`</td>
      <td>

          Optional.
          Configures your application to use a Serverless VPC Access
          connector, enabling the application to send requests to internal
          resources in your VPC network. Specify the fully-qualified name of a
          connector in the `&lt;name&gt;` element:

```xml
<vpc-access-connector>
  <name>projects/[PROJECT_ID]/locations/[REGION]/connectors/[CONNECTOR_NAME]</name>
</vpc-access-connector>
```

          For more information, see
          <a href="/appengine/docs/standard/connecting-vpc">Connecting to internal resources in a VPC network</a>.

      </td>
    </tr>
</tbody>
</table>

### Scaling elements

The following table lists the options for defining how you can specify that your
application should scale.

For a comparison of the performance features of the scaling types, see [Scaling
dynamic
instances](../../../how-instances-are-managed.md#scaling_dynamic_instances).

<table class="fixed">
<thead>
    <tr>
      <th width="20%">Element</th>
      <th>Description</th>
    </tr>
</thead> <tbody>
    <tr id="scaling_elements_automatic_scaling">
      <td>`&lt;automatic-scaling&gt;`</td>
      <td>

          Optional. Automatic scaling is assumed by default with a default
          instance class of `F1` unless specified otherwise.

          The `automatic_scaling` element sets minimum and maximum
          levels for number of instances, latency, and concurrent connections
          for a module.

          This element can contain the following elements:

        <dl>
          <dt id="automatic_scaling_target_cpu_utilization">`&lt;target-cpu-utilization&gt;`</dt>
          <dd>
            Optional.  Specify a value from 0.5 to 0.95.
            This parameter specifies
            the CPU usage threshold at which new instances will be
            started to handle traffic, enabling you to balance between
            performance and cost, with lower values increasing performance and
            increasing cost, and higher values decreasing performance but
            also decreasing cost. For example, a value of 0.7 means that new
              instances will be started after CPU usage reaches 70 percent.
          </dd>
         <dt id="automatic_scaling_target_throughput_utilization">`&lt;target-throughput-utilization&gt;`</dt>
          <dd>
            Optional. Specify a value from 0.5 to 0.95.
            Used with `max-concurrent-requests` to specify when
              a new instance is started due to concurrent requests. When the
              number of concurrent requests reaches a value equal to
              `max-concurrent-requests` times
              `target-throughput-utilization`, the scheduler starts
              a new instance.
          </dd>
          <dt id="automatic_scaling_max_instances">`&lt;max-instances&gt;`</dt>
          <dd>
            Optional. The maximum number of instances for App Engine to create
            for this application version. This is useful to limit the costs of a
            module. Specify a value between 0 and 2147483647.
          </dd>
          <dt id="automatic_scaling_min_instances">`&lt;min-instances&gt;`</dt>
          <dd>
            Optional. The minimum number of instances for App Engine to create
            for this module version. These instances serve traffic when
            requests arrive, and continue to serve traffic even when
            additional instances are started up as required to handle traffic.

            Specify a value from 0 to 1000. You can set
            the parameter to the value 0 to allow scaling to 0 instances to
            lower costs when no requests are being served. Note that you are
            charged for the number of instances specified whether they are
              receiving traffic or not.
          </dd>
          <dt id="automatic_scaling_max_concurrent_requests">
            `&lt;max-concurrent-requests&gt;`
          </dt>
          <dd>

              Optional. The number of concurrent requests an automatic scaling
              instance can accept before the scheduler spawns a new instance
              (Default: 10, Maximum: 80).

              You might experience increased API latency if this setting is too
              high. Note that the scheduler might spawn a new instance before
              the actual maximum number of requests is reached.

            <p class="note">
            **Note:** If <code><a href="#instance_class">instance-class</a></code>
            is set to `F2` or higher, you can optimize your instances by setting
            `max-concurrent-requests` to a value higher than 10, which is the default.
            To find the optimal value, gradually increase it and monitor the performance of your
            application.

          </dd>

          <dt id="automatic_scaling_max_idle_instances">
            `&lt;max-idle-instances&gt;`
          </dt>
          <dd>

              The maximum number of idle instances that App Engine should
              maintain for this version. The default value is "automatic."

              Keep the following in mind:

            <ul>
              <li>
                A high maximum reduces the number of idle instances more
                gradually when load levels return to normal after a spike. This
                helps your application maintain steady performance through
                fluctuations in request load, but also raises the number of idle
                instances (and consequent running costs) during such periods of
                heavy load.
              </li>
              <li>
                A low maximum keeps running costs lower, but can degrade
                performance in the face of volatile load levels.
              </li>
            </ul>
            <p class="note">
              **Note:** When settling back to normal levels after a
              load spike, the number of idle instances can temporarily exceed
              your specified maximum. However, you won't be charged for more
              instances than the maximum number you've specified.

          </dd>

          <dt id="automatic_scaling_max_pending_latency">
            `&lt;max-pending-latency&gt;`
          </dt>
          <dd>

              The maximum amount of time that App Engine should allow a request
              to wait in the pending queue before starting additional instances
              to handle requests so that pending latency is reduced.

            <ul>
              <li>
                A low maximum means App Engine will start new instances sooner
                for pending requests, improving performance but raising running
                costs.
              </li>
              <li>
                A high maximum means users might wait longer for their requests
                to be served, if there are pending requests and no idle
                instances to serve them, but your application will cost less to
                run.
              </li>
            </ul>
          </dd>
<dt id="automatic_scaling_min_idle_instances">
            `&lt;min-idle-instances&gt;`
          </dt>
          <dd>

              The number of instances to be kept running
              and ready to serve traffic.This setting only applies to the
              version that receives most of the traffic. Keep the following in
              mind:

            <ul>
              <li>
                A low minimum helps keep your running costs down during idle
                periods, but means that fewer instances might be immediately
                available to respond to a sudden load spike.
              </li>
              <li id="automatic_scaling_minimum">

                   A high minimum lets you prime the application for rapid
                  spikes in request load. App Engine keeps the minimum number of
                  instances running to serve incoming requests. You are charged
                  for instances, whether or not they are handling
                  requests. For this feature to function properly, you
                  must make sure that <a
                  href="/appengine/docs/standard/configuring-warmup-requests?tab=java">
                  warmup requests</a> are enabled and that your application
                  handles warmup requests.

                  If you set a minimum number of idle instances, pending latency
                  will have less effect on your application's performance.
                  Because App Engine keeps idle instances in reserve, it is
                  unlikely that requests will enter the pending queue except in
                  exceptionally high load spikes. You will need to test your
                  application and expected traffic volume to determine the ideal
                  number of instances to keep in reserve.

              </li>
            </ul>
          </dd>
          <dt id="automatic_scaling_min_pending_latency">
            `&lt;min-pending-latency&gt;`
          </dt>
          <dd>

              The minimum amount of time in seconds that App Engine should allow
              a request to wait in the pending queue before starting a new
              instance to handle it. Specify a value from 0.01 to 15.

            <ul>
              <li>
                A low minimum means requests must spend less time in the pending
                queue when all existing instances are active. This improves
                performance but increases the cost of running your application.
              </li>
              <li>
                A high minimum means requests will remain pending longer if all
                existing instances are active. This lowers running costs but
                increases the time users must wait for their requests to be
                served.
              </li>
            </ul>
          </dd>

        </dl>

        **Example**

```xml

```

      </td>
    </tr>

    <tr id="scaling_elements_basic_scaling">
      <td>`&lt;basic-scaling&gt;`</td>
      <td>

          Optional.
          The `&lt;basic-scaling&gt;` element sets the number of
          instances for a module.

          This element can contain the following elements:

        <dl>
          <dt id="basic_scaling_idle_timeout">`&lt;idle-timeout&gt;`</dt>
          <dd>
            Optional. The instance will be shut down this amount of time after
            receiving its last request. The default is 5 minutes.
          </dd>

          <dt id="basic_scaling_max_instances">`&lt;max-instances&gt;`</dt>
          <dd>
            Required. The maximum number of instances for App Engine to create
            for this module version. This is useful to limit the costs of a
            module.
          </dd>
        </dl>

        **Example**

```xml

```

      </td>
    </tr>
    <tr id="scaling_elements_manual_scaling">
      <td>`&lt;manual-scaling&gt;`</td>
      <td>

          Optional.
          The `&lt;manual-scaling&gt;` element enables manual scaling
          for a module and sets the number of instances for a module.

          This element can contain the following elements:

        <dl>
          <dt id="manual_scaling_instances">`&lt;instances&gt;`</dt>
          <dd>
            The number of instances to assign to the module at the start.
          </dd>
        </dl>

        **Example**

```xml

```

      </td>
    </tr>

</tbody>
</table>

### Staging elements

Much of the work done during a deployment occurs locally in a preparation step
called *staging*, where JAR files are assembled, JSPs are compiled, and so
forth. You can optionally configure certain parts of the staging behavior using
staging elements in the application configuration file. Most applications will
deploy successfully without manually configuring staging behavior. If your app
doesn't deploy, you may need to configure staging using the options shown in the
following table.

<table class="fixed">
<thead>
    <tr>
      <th width="20%">Element</th>
      <th>Description</th>
    </tr>
</thead> <tbody>
    <tr id="staging">
      <td>`&lt;staging&gt;`</td>
      <td>

          Optional. Most applications don't need to change default behavior.

          The staging element lets you specify a particular staging
          configuration if needed for deployment.

          This element can contain the following elements:

        <dl>
          <dt id="enable_jar_splitting">
            `&lt;enable-jar-splitting&gt;`
          </dt>
          <dd>

              Optional. Split large jar files (> 10 Megabytes) into smaller
              fragments.
              (Default: true).

          </dd>

          <dt id="jar_splitting_excludes">
            `&lt;jar-splitting-excludes&gt;`
          </dt>
          <dd>

              Specifies a comma-separated list of file suffixes.
              If `enable-jar-splitting` is enabled, all files that
              match the suffixes will be excluded from all JARs.

          </dd>

          <dt id="disable-jar-jsps">
            `&lt;disable_jar_jsps&gt;`
          </dt>
          <dd>

              Don't jar classes generated from JSPs.
              (Default: false).

          </dd>

          <dt id="enable_jar_classes">
            `&lt;enable-jar-classes&gt;`
          </dt>
          <dd>

              Jar the contents of WEB-INF/classes.
              (Default: true).

          </dd>

          <dt id="delete_jsps">
            `&lt;delete-jsps&gt;`
          </dt>
          <dd>

              Delete the JSP source files after compilation.
              (Default: true).

          </dd>
          <dt id="compile_encoding">
            `&lt;compile-encoding&gt;`
          </dt>
          <dd>

              Input encoding of source files for compilation.
              (Default: utf-8).

          </dd>
        </dl>
        For example:

```
<staging>
          <delete-jsps>false</delete-jsps>
        </staging>
```

      </td>
    </tr>
</tbody>
</table>

### Staging option defaults

The defaults for staging options are different depending on whether you use
gcloud CLI-based tooling, such as the gcloud CLI, or the gcloud CLI-based
[Maven](../using-maven.md), [Gradle](../using-gradle.md), or
[IntelliJ](https://cloud.google.com/tools/intellij/docs/) plugins.

Staging element          |  App Engine SDK-based defaults -|  gcloud CLI-based
defaults ---------------          |  -----------------------------  |
------------------------ `enable-jar-splitting`   |   `false`
|  `true` `jar-splitting-excludes` |   N/A                            |  N/A
`disable-jar-jsps`       |  `false`                        |  `false`
`enable-jar-classes`     |  `false`                        |  `true`. This can
impact class loading order, so if your app depends on a certain order using the
former `false` default, you can set this to `false`. `delete-jsps`            |
`false`                        |  `true` `compile-encoding`       |  `utf-8`
|  `utf-8`

### Include and exclude syntax

Path patterns are specified using zero or more `&lt;include&gt;` and
`&lt;exclude&gt;` elements. In a pattern, `'*'` represents zero or more of any
character in a file or directory name, and `**` represents zero or more
directories in a path. Files and directories matching `&lt;exclude&gt;` patterns
won't be uploaded when you deploy your app to App Engine. However, these files
and directories will still be accessible to your application when running on the
local Development Server.

An `&lt;include&gt;` element overrides the default behavior of including all
files. An `&lt;exclude&gt;` element applies after all `&lt;include&gt;` patterns
(as well as the default if no explicit `&lt;include&gt;` is provided).

The following example demonstrates how to designate all `png` files as static
files (except those in the `data/` directory and all of its subdirectories):

You can also set HTTP headers to use when responding to requests to these static
resources.

Note: If the `path` string doesn't start with a slash, then the HTTP headers, if
any, work on App Engine but do **not** work on the Development Server.

## MIME types for static files

By default, static files are served using a MIME type selected based on the
filename extension. You can associate custom MIME types with filename extensions
for static files using `mime-mapping` elements in `web.xml`.

## URLFetch timeout

You can set a deadline for each [URLFetch][urlfetch] request. By default, the
deadline for a fetch is 5 seconds. You can change this default by including the
following setting in your `appengine-web.xml` configuration file. Specify the
timeout in seconds:

    <system-properties>
        <property name="appengine.api.urlfetch.defaultDeadline" value="10"/>
    </system-properties>

[urlfetch]:
/appengine/docs/standard/services/urlfetch/issue-requests#setting_a_request_timeout
