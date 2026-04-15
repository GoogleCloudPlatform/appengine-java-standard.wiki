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

project: /appengine/docs/standard/_project.yaml

# Setting up your development environment

Use the following steps to set up your local environment for developing and
deploying your App Engine services:

1. Install the latest version of Go.

See [Go runtime
environment](https://cloud.google.com/appengine/docs/standard/go/runtime) for a
list of the supported versions.

1. Install and initialize the [gcloud CLI](https://cloud.google.com/sdk/docs/install)
for deploying and managing your apps. If you already have the gcloud CLI
installed and initialized, run the [`gcloud components
update`](https://cloud.google.com/sdk/gcloud/reference/components/update)
command to update to the latest release.

By downloading, you agree to be bound by the
[Terms](https://cloud.google.com/terms) that govern use of the gcloud CLI for
App Engine.

1. Install the [gcloud component](https://cloud.google.com/sdk/docs/managing-components) that includes the
App Engine extension for Go.

If you used the `apt` or `yum` package managers to install the gcloud CLI, [use
those same package managers to install the gcloud CLI
component](https://cloud.google.com/sdk/docs/components#external_package_managers).

Otherwise, use the following command:

```
gcloud components install app-engine-go
```

**Optional tools**:

[Install Git](https://git-scm.com/download/) for access to code, samples,
libraries, and tools in the [Google Cloud
GitHub](https://github.com/GoogleCloudPlatform) repository.

1. Install the latest release of Java.

See [Java runtime environment](java-gen2/runtime.md) for a list of the supported
versions.

1. Install and initialize the [gcloud CLI](https://cloud.google.com/sdk/docs/install)
for deploying and managing your apps. If you already have the gcloud CLI
installed and initialized, run the [`gcloud components
update`](https://cloud.google.com/sdk/gcloud/reference/components/update)
command to update to the latest release.

By downloading, you agree to be bound by the
[Terms](https://cloud.google.com/terms) that govern use of the gcloud CLI for
App Engine.

1. Install the [gcloud component](https://cloud.google.com/sdk/docs/managing-components) that includes the
App Engine extension for a [supported](lifecycle/support-schedule.md#java) Java
version. If you used the `apt` or `yum` package managers to install the gcloud
CLI, [use those same package managers to install the gcloud CLI
component](https://cloud.google.com/sdk/docs/components#external_package_managers).

Otherwise, use the following command:

```
gcloud components install app-engine-java
```

**Optional tools**:

* [Install Git](https://git-scm.com/download/) for access to code, samples,
libraries, and tools in the [Google Cloud
GitHub](https://github.com/GoogleCloudPlatform) repository. * Install tools. You
can use the Maven or Gradle plugins to
    build, deploy, and manage your Java services:
    * [Apache Maven and the App Engine Plugin](java-gen2/using-maven.md)
    * [Gradle and the App Engine Plugin](java-gen2/using-gradle.md)

     Note that you must also configure access for Cloud Build.

     When you deploy your services, Cloud Build is used to build each
     service into a container before that container is deployed to
     App Engine. Cloud Build does not have permission to deploy
     Java apps by default. After you
     [create you Google Cloud project](managing-projects-apps-billing.md)
     so you need to [give Cloud Build permission to deploy your
     services](https://cloud.google.com/build/docs/securing-builds/set-service-account-permissions#granting_additional_access)
     to your Google Cloud project. Note that Cloud Build builds each
     container in the region where you create your project.

1. Install the latest release of Node.js.
See [Node.js runtime
environment](https://cloud.google.com/appengine/docs/standard/nodejs/runtime)
for a list of the supported versions.

1. Install and initialize the [gcloud CLI](https://cloud.google.com/sdk/docs/install) for
deploying and managing your apps. If you already have the gcloud CLI installed
and initialized, run the [`gcloud components
update`](https://cloud.google.com/sdk/gcloud/reference/components/update)
command to update to the latest release.

By downloading, you agree to be bound by the
[Terms](https://cloud.google.com/terms) that govern use of the gcloud CLI for
App Engine.

**Optional tools**:

* [Install Git](https://git-scm.com/download/) for access to code,
samples, libraries, and tools in the [Google Cloud
GitHub](https://github.com/GoogleCloudPlatform) repository.
* The [npm](https://www.npmjs.com/) package manager is usually installed
alongside Node.js, but you also have the option to install the [Yarn package
manager](https://yarnpkg.com/) as an alternative.

Important: For the best experience on Windows, upgrade to the latest version of
Node.js package manager (`npm`) by running `npm install -g npm`. The latest
`npm` installs dependencies in a flat directory structure, so installations are
unlikely to conflict with the Windows maximum path length of 255 characters. If
you prefer to keep using an older version of `npm`, you can reduce the length of
paths by moving your project to the root of your drive, for example, `C:\ `.

* [Install nvm](https://github.com/nvm-sh/nvm#installing-and-updating)
to easily manage your Node.js and npm installations.

If you use Windows, see
[nvm-windows](https://github.com/coreybutler/nvm-windows).

* Install your preferred tooling or framework, for example you can use the
[Express.js](http://expressjs.com/) framework.

1. Install the latest release of PHP.

See [PHP runtime
environment](https://cloud.google.com/appengine/docs/standard/php-gen2/runtime)
for a list of the supported versions.

1. Install and initialize the [gcloud CLI](https://cloud.google.com/sdk/docs/install)
for deploying and managing your apps. If you already have the gcloud CLI
installed and initialized, run the [`gcloud components
update`](https://cloud.google.com/sdk/gcloud/reference/components/update)
command to update to the latest release.

By downloading, you agree to be bound by the
[Terms](https://cloud.google.com/terms) that govern use of the gcloud CLI for
App Engine.

**Optional tools**:

* [Install Git](https://git-scm.com/download/) for access to code,
samples, libraries, and tools in the [Google Cloud
GitHub](https://github.com/GoogleCloudPlatform) repository.
* To manage dependencies,
[download Composer](https://getcomposer.org/download/) and make sure the
Composer executable is [installed
globally](https://getcomposer.org/doc/00-intro.md#globally).

1. Install the latest release of Ruby.
See [Ruby runtime
environment](https://cloud.google.com/appengine/docs/standard/ruby/runtime) for
a list of the supported versions.
1. Install and initialize the [gcloud CLI](https://cloud.google.com/sdk/docs/install)
for deploying and managing your apps. If you already have the gcloud CLI
installed and initialized, run the [`gcloud components
update`](https://cloud.google.com/sdk/gcloud/reference/components/update)
command to update to the latest release.

By downloading, you agree to be bound by the
[Terms](https://cloud.google.com/terms) that govern use of the gcloud CLI for
App Engine.

**Optional tools**:

* [Install Git](https://git-scm.com/download/) for access to code, samples,
libraries, and tools in the [Google Cloud
GitHub](https://github.com/GoogleCloudPlatform) repository. * Install your
preferred tooling or framework, for example the
[Sinatra](http://www.sinatrarb.com/) or [Ruby on Rails](http://rubyonrails.org/)
frameworks. * To easily manage your Ruby dependencies, install
[Bundler](https://bundler.io/):

    ```
    gem install bundler
    ```

1. Install the latest release of Python 3.

See [Python 3 runtime
environment](https://cloud.google.com/appengine/docs/standard/python3/runtime)
for a list of the supported versions.

1. Install and initialize the [gcloud CLI](https://cloud.google.com/sdk/docs/install)
for deploying and managing your apps. If you already have the gcloud CLI
installed and initialized, run the [`gcloud components
update`](https://cloud.google.com/sdk/gcloud/reference/components/update)
command to update to the latest release. By downloading, you agree to be bound
by the [Terms](https://cloud.google.com/terms) that govern use of the gcloud CLI
for App Engine.

**Optional tools**:

* [Install Git](https://git-scm.com/download/) for access to code,
samples, libraries, and tools in the [Google Cloud
GitHub](https://github.com/GoogleCloudPlatform) repository.
* Install your preferred tooling or framework, for example you can use any
of the following frameworks to develop your Python 3 app: *
[Flask](http://flask.pocoo.org/) * [Django](https://www.djangoproject.com) *
[Pyramid](http://www.pylonsproject.org/) * [Bottle](http://bottlepy.org/) *
[web.py](http://webpy.org/) * [Tornado](http://www.tornadoweb.org/)
