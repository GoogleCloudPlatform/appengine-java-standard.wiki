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

# App Engine Maven Plugin Goals and Parameters

After you

[add the gcloud CLI-based App Engine Maven plugin to your
project](../../using-maven.md#adding_the_maven_plugin_to_an_existing_project_optional)
, the following App Engine-specific Maven goals are available:

<table>
<thead>
<tr>
    <th>Goal</th>
    <th>Description</th>
</tr>
</thead>
<tbody>
<tr>
    <td>`appengine:cloudSdkLogin`</td>
    <td>Sets the global gcloud CLI state for **account**.</td>
</tr> <tr>
    <td>`appengine:deploy`</td>
    <td>Stages and deploys an application to App Engine.</td>
</tr> <tr>
    <td>`appengine:deployAll`</td>
    <td>Stages and deploys an application with all of its valid yaml
      configurations simultaneously to App Engine.</td>
</tr> <tr>
    <td>`appengine:deployCron`</td>
    <td>Stages and deploys a `cron.yaml` configuration
    file to App Engine.</td>
</tr> <tr>
    <td>`appengine:deployDispatch`</td>
    <td>Stages and deploys a `dispatch.yaml` configuration
    file to App Engine.</td>
</tr> <tr>
    <td>`appengine:deployDos`</td>
    <td>Stages and deploys a `dos.yaml` configuration
    file to App Engine.</td>
</tr> <tr>
    <td>`appengine:deployIndex`</td>
    <td>Stages and deploys an `index.yaml` configuration
    file to App Engine.</td>
</tr> <tr>
    <td>`appengine:deployQueue`</td>
    <td>Stages and deploys a `queue.yaml` configuration
    file to App Engine.</td>
</tr> <tr>
    <td>`appengine:help`</td>
    <td>Displays help information on the App Engine Maven plugin.</td>
</tr> <tr>
    <td>`appengine:run`</td>
    <td>
      Runs the App Engine development server. When the server is
      running, it continuously checks to determine whether
      `appengine-web.xml` has changed. If it has, the server reloads
      the application. You do not need to stop and restart your application
      because of changes to `appengine-web.xml`. This goal is supported for the legacy bundled services.
    </td>
</tr> <tr>
    <td>`appengine:stage`</td>
    <td>Generates an application directory for deployment.</td>
</tr> <tr>
    <td>`appengine:start`</td>
    <td>
      Starts running the App Engine devserver asynchronously and then
      returns to the command line. When this goal runs, the behavior is the same
      as the `run` goal except that Maven continues processing goals
      and exits after the server is up and running. This goal is supported for the legacy bundled services.
    </td>
</tr> <tr>
    <td>`appengine:stop`</td>
    <td>Stops a running App Engine web development server. This goal is supported for the legacy bundled services.</td>
</tr>
</tbody>
</table>

Note: The goals
[`appengine:run`](https://cloud.google.com/appengine/docs/legacy/standard/java/maven-reference#appenginerun),
[`appengine:start`](https://cloud.google.com/appengine/docs/legacy/standard/java/maven-reference#appenginestart),
and
[`appengine:stop`](https://cloud.google.com/appengine/docs/legacy/standard/java/maven-reference#appenginestop)
only apply to apps that use the legacy bundled services and deploy with an
[`appengine-web.xml`](config/appref-xml.md) file in the standard environment.

For more information on how to set up and use Maven, see

[Using
Maven](https://cloud.google.com/appengine/docs/legacy/standard/java/maven-reference#appenginedeploy).

## Using parameters

Each goal has associated parameters that you can specify in the `pom.xml` file.
For example:

appengine_maven_plugin_settings_flex

Note: The parameter prefixes, such as `devserver`, are optional. You can add
`<port>8080</port>` instead of `<devserver.port>8080</devserver.port>`.

You can also define configuration parameters in the command line, following the
pattern `-D[USER_PROPERTY]=[PARAMETER_VALUE]`.

For example, to specify a directory to which to stage your application:

    mvn appengine:stage -Dapp.stage.stagingDirectory=[YOUR_STAGING_DIRECTORY]

See the following sections for a list of the parameters that are available for
each goal.

## `appengine:deploy`

Stages and deploys an application to App Engine.

You can use the following parameters, some of which correspond to [`gcloud app
deploy` command line
flags](https://cloud.google.com/sdk/gcloud/reference/app/deploy) or [`gcloud app
services` command line
flags](https://cloud.google.com/sdk/gcloud/reference/app/services):

<table>
<thead>
    <tr>
      <th>Parameter</th>
      <th>Description</th>
      <th>User Property</th>
    </tr>
</thead> <tbody>
    <tr>
      <td>`appEngineDirectory`</td>
      <td>The directory that contains `app.yaml` and other supported
          App Engine configuration files. Default is
          `${basedir}/src/main/appengine`.</td>
      <td>`app.stage.appEngineDirectory`</td>
    </tr>
    <tr>
      <td>`artifact`</td>
      <td>The location of the JAR or WAR archive to deploy. Default is
          `${project.build.directory}/${project.build.finalName}.${project.packaging}`.</td>
      <td>`app.stage.artifact`</td>
    </tr>
    <tr>
      <td>`bucket`</td>
      <td>The Cloud Storage bucket used to stage files associated with
          the deployment. If this argument is not specified, the application's
          default bucket is used.</td>
      <td>`app.deploy.bucket`</td>
    </tr>
    <tr>
      <td>`cloudSdkPath`</td>
      <td>Optional parameter to configure the location of the gcloud CLI.
          Default is to automatically discover from the PATH or standard install
          location.</td>
      <td>`cloudSdkPath`</td>
    </tr>
    <tr>
      <td>`deployables`</td>
      <td>The YAML files for the services or configurations you want to deploy.
          Default is the `app.yaml` file in the staging directory.
          If that is not found, attempts to automatically generate necessary
          configuration files (such as `app.yaml`) in the staging
          directory.</td>
      <td>`app.deploy.deployables`</td>
    </tr>
    <tr>
      <td>`dockerDirectory`</td>
      <td>The directory containing the Dockerfile and other Docker resources.
        Default is
          `${basedir}/src/main/docker/`.</td>
      <td>`app.stage.dockerDirectory`</td>
    </tr>
    <tr>
      <td>`imageUrl`</td>
      <td>Deploy with a specific Docker image. `ImageUrl` must be
        a valid {{ar_name}} name, for example, `docker.pkg.dev/foo`,
      where `foo` is the name of the image.</td>
      <td>`app.deploy.imageUrl`</td>
    </tr>
    <tr>
      <td>`projectId`</td>
      <td>The Google Cloud project name to use for this invocation.
          Default is the current project selected when
          <a href="/sdk/gcloud/reference/init">initializing `gcloud`</a>.</td>
      <td>`app.deploy.projectId`</td>
    </tr>
    <tr>
      <td>`promote`</td>
      <td>Promote the deployed version to receive all traffic. Default is
          `True`.</td>
      <td>`app.deploy.promote`</td>
    </tr>
    <tr>
      <td>`server`</td>
      <td>The App Engine server to connect to. Typically, you do not
        need to change this value.</td>
      <td>`app.deploy.server`</td>
    </tr>
    <tr>
      <td>`stagingDirectory`</td>
      <td>Required. The directory to which to stage the application. Default is
          `${project.build.directory}/appengine-staging`.</td>
      <td>`app.stage.stagingDirectory`</td>
    </tr>
    <tr>
      <td>`stopPreviousVersion`</td>
      <td>Stop the previously running version when deploying a new version that
          receives all traffic.</td>
      <td>`app.deploy.stopPreviousVersion`</td>
    </tr>
    <tr>
      <td>`version`</td>
      <td>The version of the app that will be created or replaced by this
      deployment. If you do not specify a version, one will be generated for
      you.</td>
      <td>`app.deploy.version`</td>
    </tr>
</tbody>
</table>

## `appengine:help`

Displays help information on the App Engine Maven plugin. To display parameter
details, call:

    mvn appengine:help -Ddetail=true -Dgoal=[GOAL_NAME]

You can use the following parameters:

<table>
<thead>
<tr>
    <th>Parameter</th>
    <th>Description</th>
    <th>User Property</th>
</tr>
</thead>
<tbody>
<tr>
    <td>`detail`</td>
    <td>If true, display all settable properties for each goal. Default is
        `False`.</td>
    <td>`detail`</td>
</tr> <tr>
    <td>`goal`</td>
    <td>The name of the goal for which to show help. If unspecified, all goals
        will be displayed.</td>
    <td>`goal`</td>
</tr> <tr>
    <td>`indentSize`</td>
    <td>The number of spaces per indentation level. Should be a positive number.
        Default is `2`.</td>
    <td>`indentSize`</td>
</tr> <tr>
    <td>`lineLength`</td>
    <td>The maximum length of a display line. Should be a positive number.
        Default is `80`.</td>
    <td>`lineLength`</td>
</tr>
</tbody>
</table>

## `appengine:run`

Runs the App Engine development web server. When the server is running, it
continuously checks to determine whether `appengine-web.xml` has changed. If it
has, the server reloads the application. This means that you do not need to stop
and restart your application because of changes to `appengine-web.xml`.

You can use the following parameters, some of which correspond to the [local
development server command line
flags](https://cloud.google.com/appengine/docs/standard/tools/using-local-server?tab=java):

<table>
<thead>
<tr>
    <th>Property</th>
    <th>Description</th>
    <th>Plugin configuration</th>
    <th>Command line configuration</th>
</tr>
</thead>
<tbody>
<tr>
    <td>`automaticRestart`</td>
    <td>
      Restart instances automatically when web application files (resources
      or class files) are changed. To configure Maven to put the compiled class
      files in the correct directory of the web app application, you must change
      the Maven outputDirectory setting:

```xml
<build>
  <outputDirectory>
    target/${project.artifactId}-${project.version}/WEB-INF/classes
  </outputDirectory>
  ...
<plugins>
...
```

    </td>
    <td>`devserver.automaticRestart`</td>
    <td>`app.devserver.automaticRestart`</td>
</tr> <tr>
    <td>`environment`</td>
    <td>
      A map of environment variables to send to the local development server.
      Example:

```xml
<environment>
  <key1>value1</key1>
  <key2>value2</key2>
</environment>
```

    </td>
    <td>`devserver.environment`</td>
    <td>`app.devserver.environment`</td>
</tr> <tr>
    <td>`jvmFlags`</td>
    <td>
      Additional arguments to pass to the java command when launching an
      instance of the app. May be specified more than once. Example:

```xml
<jvmFlags>
  <jvmFlag>-Xmx1024m</jvmFlag>
  <jvmFlag>-Xms256m</jvmFlag>
</jvmFlags>
```

    </td>
    <td>`devserver.jvmFlags`</td>
    <td>`app.devserver.jvmFlags`</td>
</tr> <tr>
    <td>`host`</td>
    <td>
      Host name to which application services should bind. Default is
      `localhost`.
    </td>
    <td>`devserver.host`</td>
    <td>`app.devserver.host`</td>
</tr> <tr>
    <td>`port`</td>
    <td>
      Lowest port to which application services should bind. Default is
      `8080`.
    </td>
    <td>`devserver.port`</td>
    <td>`app.devserver.port`</td>
</tr> <tr>
    <td>`serverVersion`</td>
    <td>
    Server version to launch, options are "1" and "2-alpha". Default is "1".
    </td>
    <td>`devserver.serverVersion`</td>
    <td>`app.devserver.serverVersion`</td>
</tr> <tr>
    <td>`services`</td>
    <td>
      Required. Path(s) to a directory containing a directory containing
      `WEB-INF/web.xml`. Default is `build/exploded-app`.
    </td>
    <td>`devserver.services`</td>
    <td>`app.devserver.services`</td>
</tr>
</tbody>
</table>

## `appengine:stage`

Generates an application build directory for deployment.

You can use the following parameters:

<table>
<thead>
<tr>
    <th>Parameter</th>
    <th>Description</th>
    <th>User Property</th>
</tr>
</thead>
<tbody>
<tr>
    <td>`appEngineDirectory`</td>
    <td>The directory that contains `app.yaml` and other supported
      App Engine configuration files. Default is
      `${basedir}/src/main/appengine`.</td>
    <td>`app.stage.appEngineDirectory`</td>
</tr> <tr>
    <td>`artifact`</td>
    <td>The location of the JAR or WAR archive to deploy. Default is
        `${project.build.directory}/${project.build.finalName}.${project.packaging}`.</td>
    <td>`app.stage.artifact`</td>
</tr> <tr>
    <td>`cloudSdkPath`</td>
    <td>Optional parameter to configure the location of the gcloud CLI.</td>
    <td>`cloudSdkPath`</td>
</tr> <tr>
    <td>`dockerDirectory`</td>
    <td>The directory containing the Dockerfile and other Docker resources.
      Default is
      `${basedir}/src/main/docker/``${basedir}/src/main/docker/`.</td>
    <td>`app.stage.dockerDirectory`</td>
</tr> <tr>
    <td>`stagingDirectory`</td>
    <td>Required. The directory to which to stage the application. Default is
        `${project.build.directory}/appengine-staging`</td>
    <td>`app.stage.stagingDirectory`</td>
</tr>
</tbody>
</table>

## `appengine:start`

Starts running the App Engine development web server asynchronously and then
returns to the command line. When this goal runs, the behavior is the same as
the `run` goal except that Maven continues processing goals and exits after the
server is up and running.

You can use the following parameters:

<table>
<thead>
<tr>
    <th>Property</th>
    <th>Description</th>
    <th>Plugin configuration</th>
    <th>Command line configuration</th>
</tr>
</thead>
<tbody>
<tr>
    <td>`environment`</td>
    <td>
      A map of environment variables to send to the local development server.
      Example:

```xml
<environment>
  <key1>value1</key1>
  <key2>value2</key2>
</environment>
```

    </td>
    <td>`devserver.environment`</td>
    <td>`app.devserver.environment`</td>
</tr> <tr>
    <td>`jvmFlags`</td>
    <td>
      Additional arguments to pass to the java command when launching an
      instance of the app. May be specified more than once. Example:

```xml
<jvmFlags>
  <jvmFlag>-Xmx1024m</jvmFlag>
  <jvmFlag>-Xms256m</jvmFlag>
</jvmFlags>
```

    </td>
    <td>`devserver.jvmFlags`</td>
    <td>`app.devserver.jvmFlags`</td>
</tr> <tr>
    <td>`host`</td>
    <td>
      Host name to which application services should bind. Default is
      `localhost`.
    </td>
    <td>`devserver.host`</td>
    <td>`app.devserver.host`</td>
</tr> <tr>
    <td>`port`</td>
    <td>
      Lowest port to which application services should bind. Default is
      `8080`.
    </td>
    <td>`devserver.port`</td>
    <td>`app.devserver.port`</td>
</tr> <tr>
    <td>`serverVersion`</td>
    <td>
    Server version to launch, options are "1" and "2-alpha". Default is "1".
    </td>
    <td>`devserver.serverVersion`</td>
    <td>`app.devserver.serverVersion`</td>
</tr> <tr>
    <td>`services`</td>
    <td>
      Required. Path(s) to a directory containing a directory containing
      `WEB-INF/web.xml`. Default is `build/exploded-app`.
    </td>
    <td>`devserver.services`</td>
    <td>`app.devserver.services`</td>
</tr> <tr>
    <td>`startSuccessTimeout`</td>
    <td>
      Amount of time in seconds to wait for the Dev App Server to start in the
      background (when using appengineStart).
    </td>
    <td>`devserver.startSuccessTimeout`</td>
    <td>`app.devserver.startSuccessTimeout`</td>
</tr>
</tbody>
</table>

## `appengine:stop`

Stops a running App Engine web development server.

You can use the following parameters:

<table>
<thead>
<tr>
    <th>Parameter</th>
    <th>Description</th>
    <th>Plugin configuration</th>
    <th>Command line configuration</th>
</tr>
</thead>
<tbody>
<tr>
    <td>`host`</td>
    <td>Host name to which the admin server should bind. Default is
        `localhost`</td>
    <td>`devserver.adminHost`</td>
    <td>`app.devserver.adminHost`</td>
</tr> <tr>
    <td>`port`</td>
    <td>Port to which the admin server should bind. Default is
        `8000`.</td>
    <td>`devserver.adminPort`</td>
    <td>`app.devserver.adminPort`</td>
</tr> <tr>
    <td>`cloudSdkHome`</td>
    <td>
      Optional parameter to configure the location of the gcloud CLI.
      If this property is not specified, then the plugin automatically downloads
      the gcloud CLI.</td>
    <td>`cloudSdkHome`</td>
    <td>`cloudSdkHome`</td>
</tr>
</tbody>
</table>
