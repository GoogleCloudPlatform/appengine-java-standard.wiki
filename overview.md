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

Historically, the standard environment provided several scalable, proprietary
services for app development. These services were bundled with <a
href="/appengine/docs/standard/runtimes">first-generation runtimes</a> (also
called App Engine *legacy runtimes*), which include <a
href="/appengine/docs/legacy/standard/python/runtime">Python 2</a>, <a
href="/appengine/docs/legacy/standard/java/runtime">Java 8</a>, <a
href="/appengine/docs/legacy/standard/go111/runtime">Go 1.11</a>, and <a
href="/appengine/docs/legacy/standard/php/runtime">PHP 5.5</a>. Because several
of the legacy runtimes are no longer maintained by their respective open-source
communities, as an App Engine developer, you may face hard choices on whether to
invest time and effort in migrating to a newer runtime or else incur growing
costs to retain your app on a legacy runtime.

Recognizing this challenge, Google Cloud is committed to providing you with a
more incremental migration path to newer runtimes. To reduce runtime migration
complexity, Google Cloud now supports a set of App Engine and their associated
APIs on second-generation runtimes, which include <a
href="/appengine/docs/standard/python3/runtime">Python 3</a>, <a
href="/appengine/docs/standard/java-gen2/runtime">Java 11</a>, <a
href="/appengine/docs/standard/go/runtime">Go 1.12+</a>, and <a
href="/appengine/docs/standard/php-gen2/runtime">PHP 7/8</a>. Your app can call
App Engine APIs for second-generation runtimes through language-idiomatic
libraries.

<figure id="bundled-services-image">
<img src="/appengine/docs/legacy/images/bundled-services.svg"
    alt="Accessing App Engine bundled services in first- and second generation runtimes">
<figcaption>**Figure 1.** How apps access the App Engine</figcaption>
</figure>

In runtime migration scenarios, you often also have the option to use Google
Cloud products that offer similar functionality as the App Engine. For the App
Engine that are not available as separate products in Google Cloud, such as
image processing, search, and messaging, you can use third-party providers or
other workarounds as suggested in the <a
href="/appengine/docs/standard/runtimes">Runtimes guide</a>.

To learn more about these options for migrating your app, see [Migrate off of
App Engine](/appengine/migration-center/standard/services/migrating-services).
If you need to access the App Engine when migrating to second-generation
runtimes, see [Access App Engine for Java
11/17](/appengine/docs/standard/java-gen2/services/access).

