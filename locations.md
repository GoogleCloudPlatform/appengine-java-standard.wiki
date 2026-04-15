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

App Engine is *regional*, which means the infrastructure that runs your apps is
located in a specific region, and Google manages it so that it is available
redundantly across [all of the zones within that
region](/docs/geography-and-regions).

Meeting your latency, availability, or durability requirements are primary
factors for selecting the region where your apps are run. You can generally
select the region nearest to your app's users, but you should consider [the
locations where App Engine is
available](https://cloud.google.com/about/locations/#region) as well as the
[locations](https://cloud.google.com/about/locations/#region) of the other
Google Cloud products and services that your app uses. Using services across
multiple locations can affect your app's latency as well as its
[pricing](https://cloud.google.com/appengine/pricing).

You cannot change an app's region after you set it.

Note: Two locations, which are called `europe-west` and `us-central` in App
Engine commands and in the Google Cloud console, are called `europe-west1` and
`us-central1`, respectively, elsewhere in Google documentation.

If you already created an App Engine application, you can view its region by
doing one of the following:

* Run the `gcloud app describe` command.

* Open the
[App Engine Dashboard in the Google Cloud console](appengine). The region
appears near the top of the page.
