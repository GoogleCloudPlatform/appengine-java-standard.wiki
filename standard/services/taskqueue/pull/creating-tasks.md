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

# Creating Pull Tasks

Pull Queues is not supported for this runtime.

Once you have [created a pull queue](creating-pull-queues.md), you can create
tasks and add them to the queue.

First you need the [name](../../../reference/queueref.md#name) of the queue,
which is defined in `queue.xml`.`queue.yaml`.

Then you set `Method` to `PULL`.

Then you use the builder and
[`TaskOptions.Method.PULL`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/TaskOptions/Method.html)
to add the task.

Then you set the
[Task](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Task)
`method` to `PULL`.

The following example puts tasks in a pull queue named `pull-queue`:

First, get the queue using the queue name defined in the ` `queue.xml`

`queue.yaml` `:

[View `TaskqueueServlet.java` on GitHub (region:
get_queue)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/taskqueues-pull/src/main/java/com/example/taskqueue/TaskqueueServlet.java)

Then use the queue's `add()` method with `TaskOptions.Method.PULL` to place
tasks in a pull queue named `pull-queue`:

[View `TaskqueueServlet.java` on GitHub (region:
add_task)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/taskqueues-pull/src/main/java/com/example/taskqueue/TaskqueueServlet.java)

## What's next

- Learn how to [lease tasks](leasing-pull-tasks.md).
