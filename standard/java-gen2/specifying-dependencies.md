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

# Specifying dependencies

You can use any Java compatible libraries with the Java runtime on the App
Engine standard environment.

These instructions use Apache Maven to build, run, and deploy a sample app.

For details about installing Maven, see [Using Apache Maven and the App Engine
plugin](../../using-maven.md).

## Declare and manage dependencies

To manage dependencies using Maven, you need to specify the dependencies in the
`<dependencies>` section inside the
[`pom.xml`](http://maven.apache.org/guides/introduction/introduction-to-the-pom.html)
file of your project.

To manage your project's dependency on Maven itself, you can use the [Maven
Wrapper](https://maven.apache.org/wrapper/). If you do not use the Maven
Wrapper, App Engine defaults to using a recent version of Maven when running
[`gcloud app deploy`](https://cloud.google.com/sdk/gcloud/reference/app/deploy).

### Private dependencies with {{ar_name_short}}

If you need to host private dependencies for your Java app, you can use an
[{{ar_name_short}} Maven
repository](https://cloud.google.com/artifact-registry/docs/java/store-java).
Connecting to a Maven repository hosted on Artifact Registry requires the
[{{ar_name_short}} Maven
Tools](https://github.com/GoogleCloudPlatform/artifact-registry-maven-tools)
plugin for your Maven or Gradle configuration.

## Specify the Java servlet library

Eclipse Jetty and Tomcat apps require the Java servlet library. Specify it in
your `pom.xml` file's `<dependencies>` entry:

Note that frameworks such as [SparkJava](http://sparkjava.com/) or [Spring
Boot](http://projects.spring.io/spring-boot/) won't require the servlet library.

## Use the {{client_lib_name}}

[{{java_client_lib_name}}](https://github.com/googleapis/google-cloud-java)
provide idiomatic access to Google Cloud services. To use a library, declare it
as a dependency.

Typically, you only declare dependencies on the specific libraries that your app
needs. For example, to use the Cloud Storage library:

You can configure the {{java_client_lib_name}} to [handle authentication
automatically](https://cloud.google.com/docs/authentication/client-libraries).
