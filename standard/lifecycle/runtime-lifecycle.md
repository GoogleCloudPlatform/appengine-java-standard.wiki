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

# Runtime lifecycle

The App Engine standard environment
[runtimes](https://cloud.google.com/appengine/docs/standard) use open source
components that are maintained by their respective communities. The runtimes are
identified by their language version, for example, Java 17, Python 3.10, and so
forth.

![Diagram outlining the stages in the lifecycle of an App Engine
runtime](../../images/appengine-runtime-lifecycle.svg)

Google provides support for a runtime during [General availability
(GA)](https://cloud.google.com/products/#product-launch-stages). During this
support window:

* Runtime components are regularly updated with security and bug fixes.
* To maintain stability, App Engine avoids implementing breaking features
or changes into the runtime. Breaking changes will be announced in advance on
the runtime-specific [release notes](../resources.md#release-notes).

When a language version is no longer actively maintained by the respective
community, App Engine will also stop providing maintenance and support for that
language runtime. Before a runtime reaches the end of support phase as described
in the [runtimes support schedule](support-schedule.md), Google will provide a
notification to customers.

Google may make changes to any runtime's support schedule or lifecycle in
accordance with the terms of your agreement for the use of Google Cloud platform
services.

## Runtime lifecycle

|                               | GA-level support | End of Support       | Deprecated           | Decommissioned       |
| ----------------------------- | ---------------- | -------------------- | -------------------- | -------------------- |
| Creation & redeployment       | Yes              |No[^1]                | No                   | No                   |
| Project Configuration Updates | Yes              | Yes                  | No                   | No                   |
| Running existing workloads    | Yes              | Yes                  | Yes                  | May be disabled      |
| UI & CLI Warnings             | Yes              | Yes                  | No                   | No                   |
| Language patches              | Automatic        | No automatic updates | No automatic updates | No automatic updates |
| Patching APIs & SDKs          | Automatic        | No automatic updates | No automatic updates | No automatic updates |
| Patching OS                   | Automatic        | No automatic updates | No automatic updates | No automatic updates |
| Customer Support              | GA-level support | No runtime support   | No runtime support   | No runtime support   |

### Notification period

App Engine will begin issuing in-app notifications 90 days before the
application reaches end of support. Upon notification, you should prepare to
upgrade your application to a newer runtime that is supported in the standard
environment.

### End of support

> **Special:** **Important:** Google will no longer apply security updates or patches to
> components of the runtime environment that have reached end of support. To continue receiving security updates, we
> strongly encourage you to upgrade your application to a supported runtime
> version as soon as it becomes available.
> Deployments for legacy runtimes can be re-enabled using an <a href="/appengine/docs/standard/long-term-support#enabling_deployments_for_legacy_runtimes_reaching_end_of_support">organization policy</a>.

When runtime components reach the end of support date:

* Google will no longer apply security updates or patches to components of the runtime environment.
* Your application will continue to run and receive traffic.
* You will no longer be able to create and/or update the application on the unsupported runtime.
* Issues arising from the use of an unsupported runtime will not be eligible for technical support

We strongly encourage you to upgrade your application to a supported runtime
version as soon as it becomes available to continue receiving security updates
and being eligible for technical support.

For details, see the migration guides:

* [Migrate from Python 2.7 to the latest Python runtime](https://cloud.google.com/appengine/docs/standard/python3/python-differences)
* [Migrate from PHP 5 to the latest PHP runtime](https://cloud.google.com/appengine/docs/standard/php-gen2/php-differences)
* [Migrate from Go 1.11 to the latest Go runtime](https://cloud.google.com/appengine/docs/standard/go/go-differences)
* [Migrate from Java 8 to the latest Java runtime](../../java-differences.md)

In certain cases, Google may permit your Organization to re-enable deployments
in unsupported runtimes, subject to service specific terms and conditions.
Deployments for legacy runtimes can be re-enabled using an [organization
policy](https://cloud.google.com/appengine/docs/standard/long-term-support#enabling_deployments_for_runtimes_reaching_end_of_support).

### Deprecated

If Google allowed your Organization to re-enable deployments in an unsupported
runtime, Google will remove that ability once the runtime is deprecated.

Where practicable, we will make reasonable efforts to notify you in advance of
the deprecation by in-app notifications or other means. In certain instances,
including in circumstances involving critical security vulnerabilities or
similar high severity issues, advance notice may not be practicable.

### Decommissioned

Applications that continue to use a decommissioned runtime may be disabled
without further notice. You must choose a more up-to-date runtime to deploy your
application.

See the runtimes [support schedule](support-schedule.md) for key dates.

[^1]: In certain cases, Google may permit your organization to re-enable
deployments for legacy runtimes using an [organization
policy](https://cloud.google.com/appengine/docs/standard/long-term-support#enabling_deployments_for_runtimes_reaching_end_of_support).
