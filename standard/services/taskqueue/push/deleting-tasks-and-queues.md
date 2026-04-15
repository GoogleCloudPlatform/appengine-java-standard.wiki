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

# Delete Tasks and Queues

This page describes how to delete tasks from a push queue and how to delete
queues. In some cases you might need to delete a task that cannot be completed
successfully, no matter how many times it is retried.

## Delete tasks from a queue

To delete a task from the Google Cloud console:

1. Open the Cloud Tasks page in the console.

    [Go to Cloud Tasks](cloudtasks)

1. Click the name of the queue from which you want to remove the task.

1. Select the task that you want to delete and click **Delete selected tasks**.

    <img src="/appengine/docs/images/console/delete-task.png" alt="The Delete
      selected tasks button is the last in the list of actions at the top
      right of the page." class="screenshot"/>

1. Click **Delete**.

* { API }

    Use
[`deleteTask()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/Queue.html#com_google_appengine_api_taskqueue_Queue_deleteTask_java_lang_String_)

[`taskqueue.Delete`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/taskqueue#google_golang_org_appengine_v2_taskqueue_Delete)

[`delete_tasks()`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Queue#delete_tasks)
to delete an individual task:

* { Console }

    To delete a task from the Google Cloud console:

1. Open the Cloud Tasks page in the console.

    [Go to Cloud Tasks](cloudtasks)

1. Click the name of the queue from which you want to remove the task.

1. Select the task that you want to delete and click **Delete selected tasks**.

    <img src="/appengine/docs/images/console/delete-task.png" alt="The Delete
      selected tasks button is the last in the list of actions at the top
      right of the page." class="screenshot"/>

1. Click **Delete**.

## Purging all tasks from a queue

To delete a task from the Google Cloud console:

1. Open the Cloud Tasks page in the console.

    [Go to Cloud Tasks](cloudtasks)

1. Click the name of the queue from which you want to remove the task.

1. Select the task that you want to delete and click **Delete all tasks**.

    <img src="/appengine/docs/images/console/delete-all-tasks.png" alt="The
      Delete all tasks button purges all tasks from the queue."
      class="screenshot"/>

1. Click **Delete**.

* { API }

    Use
[`purge()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/Queue.html#com_google_appengine_api_taskqueue_Queue_purge__)

[`taskqueue.Purge`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/taskqueue#google_golang_org_appengine_v2_taskqueue_Purge)

[`purge()`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Queue#purge)
to delete all tasks from the specified queue:

* { Console }

    To delete a task from the Google Cloud console:

1. Open the Cloud Tasks page in the console.

    [Go to Cloud Tasks](cloudtasks)

1. Click the name of the queue from which you want to remove the task.

1. Select the task that you want to delete and click **Delete all tasks**.

    <img src="/appengine/docs/images/console/delete-all-tasks.png" alt="The
      Delete all tasks button purges all tasks from the queue."
      class="screenshot"/>

1. Click **Delete**.

All tasks created before the moment of purging are expunged. Purge operations
can take up to one minute to take effect.

It can take several hours to reclaim the quotas freed up by purging a queue.

Warning: Do not create new tasks immediately after purging a queue. Wait at
least a second. Tasks created in close temporal proximity to a purge call will
also be purged.

## Pausing queues

You can pause a queue by removing its definition from your `queue.yaml` file and
then uploading the edited `queue.yaml` file. Setting any queue's rate to 0 will
also pause the queue.

Any tasks that remain on a paused queue or any new tasks that are added to it
will not be processed. You can resume the paused queue by uploading a new
`queue.yaml` file with the queue defined and rate set to a non-zero value.
Paused queues continue to count as a part of your quota.

You can also pause a queue from within the [Cloud Tasks page in the Google Cloud
console](cloudtasks).

## Deleting queues

It is a best practice to pause a queue before you delete it:

1. Remove the queue definition from your `queue.yaml` file.

1. Upload the change to your `queue.yaml` file.

       gcloud app deploy queue.yaml

Once the queue is removed from your `queue.yaml` file, use the Google Cloud
console to delete it.

1. In the Google Cloud console, select the queue.

    [Go to Cloud Tasks](cloudtasks)

1. Click **Delete queue**.

If you delete a queue from the Google Cloud console, you must wait 7 days before
recreating with the same name.
