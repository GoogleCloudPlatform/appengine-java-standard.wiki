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

The standalone App Engine SDK was deprecated as of July 30, 2019, and it is now
shut down. The following table lists features and their recommended
alternatives:
<table>
<thead>
<tr>
<th>Deprecated</th>
<th>Recommended action</th>
</tr>
</thead>
<tbody>
<tr>
<td>standalone App Engine SDK</td>
<td><a href="/sdk/docs/">Download gcloud CLI</a></td>
</tr>
<tr>

<td>Access <a href="/appengine/docs/legacy/standard/java/bundled-services-overview">
App Engine legacy APIs</a> using the App Engine SDK</td>
<td><a href="/appengine/migration-center/standard/services/migrating-services"
track-type="migration" track-name="appEngineMigration">
    Migrate</a> to an unbundled Google Cloud or third-party service, or
<a href="/appengine/docs/legacy/standard/java/runtime">access bundled
services</a> using the {{gae_services_sdk}} if you are using a second-generation
runtime</td>
</tr>

<tr>
<td> `appcfg` commands</td>
<td><a href="/appengine/docs/legacy/standard/java/tools/migrating-from-appcfg-to-gcloud">Migrate from AppCfg to gcloud command line</a></td>
</tr>

<tr>
<td>`dev_appserver.sh` commands</td>
<td>For local development, run the `java_dev_appserver.sh` command from the bin directory of gcloud CLI</td>
</tr>
<tr>
<td>Java App Engine SDK-based plugin for Maven (`com.google.appengine.appengine-maven`)</td>
<td><a href="/appengine/docs/legacy/standard/java/tools/migrate-maven">Migrate to the gcloud CLI-based Maven plugin</a></td>
</tr>
<tr>
<td>Java App Engine SDK-based plugin for Gradle (`com.google.appengine.appengine-gradle`) </td>
<td><a href="/appengine/docs/legacy/standard/java/tools/migrate-gradle">Migrate to the gcloud CLI-based Gradle plugin</a></td>
</tr>
<tr>
<td>`cron.xml`, `datastore-index.xml`, `dispatch.xml`, and `queue.xml` file formats</td>
<td>Migrate automatically using the <a href="#migrate_config_script">`gcloud beta app migrate-config` tool</a> or <a href="#migrate_manually">migrate your `xml` to `yaml` files manually</a>.</td>
</tr>

</tbody>
</table>
## Migration timetable

**July 30, 2019**: The standalone App Engine SDK-based tooling is deprecated.
**August 30, 2020**: The standalone App Engine SDK is not available for download
and might not work, if used. **August 30, 2020**: Google shut down and removed
support for the standalone App Engine SDK.

## Backward non-compatible features

As a result of the shutdown of the `appcfg` tool and the standalone App Engine
SDK, the following features are currently not supported in gcloud CLI:

+ Downloads of your application's files with AppCfg.

