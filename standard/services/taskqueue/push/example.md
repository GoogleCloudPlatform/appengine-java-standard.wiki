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

# Use Push Queues

## A Java Task Queue Example

The following code adds a task to a queue with options.

In `index.html`:

[View `index.html` on GitHub (region:
index_file)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine/taskqueue/push-samples/src/main/webapp/index.html)

In `Enqueue.java`:

[View `Enqueue.java` on GitHub (region:
enqueue)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/taskqueues-push/src/main/java/com/example/appengine/taskqueue/push/Enqueue.java)

In `Worker.java`:

[View `Worker.java` on GitHub (region:
worker)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/taskqueues-push/src/main/java/com/example/appengine/taskqueue/push/Worker.java)

Tasks added to this queue will execute by calling the request handler at the URL
`/worker` with the parameter `key`. They will execute at the rate set in the
`queue.xml` file, or the default rate of 5 tasks per second.

