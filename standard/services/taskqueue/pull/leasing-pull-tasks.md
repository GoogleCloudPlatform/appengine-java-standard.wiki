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

# Leasing Pull Tasks

Pull Queues is not supported for this runtime.

Once tasks are in a pull queue, a worker can lease them. After the tasks are
processed the worker must delete them.

## Before you begin

* Create a [pull queue](creating-pull-queues.md).
* [Create tasks](creating-tasks.md)
and add them to the pull queue.

## Important context

* This method is only applicable to workers that are running within a service in
the standard environment.
* When you use pull queues, you are responsible for scaling your workers based on
your processing volume.

## Leasing tasks

After the tasks are in the queue, a worker can lease one or more of them using
the

[`lease_tasks()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/Queue.html#com_google_appengine_api_taskqueue_Queue_leaseTasks_long_java_util_concurrent_TimeUnit_long_)

[`taskqueue.Lease`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/taskqueue#google_golang_org_appengine_v2_taskqueue_Task_Lease)

[`lease_tasks()`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Queue#lease_tasks)
method. There may be a short delay before tasks recently added using
[`add()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/Queue.html#com_google_appengine_api_taskqueue_Queue_add__)

[`taskqueue.Add`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/taskqueue#google_golang_org_appengine_v2_taskqueue_Task_Add)

[`add()`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Queue#add)
become available via
[`lease_tasks()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/Queue.html#com_google_appengine_api_taskqueue_Queue_leaseTasks_long_java_util_concurrent_TimeUnit_long_)

[`taskqueue.Lease`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/taskqueue#google_golang_org_appengine_v2_taskqueue_Task_Lease)

[`lease_tasks()`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Queue#lease_tasks)
.

When you request a lease, you specify the number of tasks to lease (up to a
maximum of 1,000 tasks) and the duration of the lease in seconds (up to a
maximum of one week). The lease duration needs to be long enough to ensure that
the slowest task will have time to finish before the lease period expires. You
can modify a task lease using
[`modifyTaskLease()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/Queue.html#com_google_appengine_api_taskqueue_Queue_modifyTaskLease_com_google_appengine_api_taskqueue_TaskHandle_long_java_util_concurrent_TimeUnit_)

[`taskqueue.ModifyLease`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/taskqueue#google_golang_org_appengine_v2_taskqueue_ModifyLease)

[`modify_task_lease()`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Queue#modify_task_lease)
.

Leasing a task makes it unavailable for processing by another worker, and it
remains unavailable until the lease expires.

The
[`lease_tasks()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/Queue.html#com_google_appengine_api_taskqueue_Queue_leaseTasks_long_java_util_concurrent_TimeUnit_long_)

[`taskqueue.Lease`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/taskqueue#google_golang_org_appengine_v2_taskqueue_Task_Lease)

[`lease_tasks()`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Queue#lease_tasks)
method returns a
[Task](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Task)
object containing a list of tasks leased from the queue.

Note: `taskqueue.Lease`

`lease_tasks()` operates only on pull queues. If you attempt to lease tasks
added in a push queue, App Engine returns an errorthrows an exception.

The following code sample leases tasks from the queue `pull-queue` for one hour:

[View `TaskqueueServlet.java` on GitHub (region:
lease_tasks)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/taskqueues-pull/src/main/java/com/example/taskqueue/TaskqueueServlet.java)

### Batching with task tags

Not all tasks are alike; your code can "tag" tasks and then choose tasks to
lease by tag. The tag acts as a filter.

[View `TaskqueueServlet.java` on GitHub (region:
add_task_w_tag)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/taskqueues-pull/src/main/java/com/example/taskqueue/TaskqueueServlet.java)

Then lease the filtered tasks:

[View `TaskqueueServlet.java` on GitHub (region:
lease_tasks_by_tag)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/taskqueues-pull/src/main/java/com/example/taskqueue/TaskqueueServlet.java)

The following code sample leases 100 tasks from the queue `pull-queue` for one
hour:

### Batching with task tags

Not all tasks are alike; your code can "tag" tasks and then choose tasks to
lease by tag. The tag acts as a filter. The following code sample demonstrates
how to tag tasks and then lease by tags:

The following code sample leases 100 tasks from the queue `pull-queue` for one
hour:

### Batching with task tags

Not all tasks are alike; your code can "tag" tasks and then choose tasks to
lease by tag. The tag acts as a filter.

### Regulating polling rates

Workers that poll the queue for tasks to lease should detect whether they are
attempting to lease tasks faster than the queue can supply them. If this failure
occurs, a back-off error will be returned from `taskqueue.Lease`. Your code must
handle these errors, back off from calling `taskqueue.Lease`, and then try again
later. To avoid this problem, consider setting a higher RPC deadline when
calling `taskqueue.Lease`. You should also back off when a lease request returns
an empty list of tasks. If you generate more than 10 LeaseTasks requests per
queue per second, only the first 10 requests will return results. If requests
exceed this limit, `OK` is returned with zero results.

Workers that poll the queue for tasks to lease should detect whether they are
attempting to lease tasks faster than the queue can supply them. If this failure
occurs, the following exceptions from
[`lease_tasks()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/Queue.html#com_google_appengine_api_taskqueue_Queue_leaseTasks_long_java_util_concurrent_TimeUnit_long_)

[`taskqueue.Lease`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/taskqueue#google_golang_org_appengine_v2_taskqueue_Task_Lease)

[`lease_tasks()`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Queue#lease_tasks)
can be generated:

* [`TransientFailureException`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/TransientFailureException.html)
* [`ApiDeadlineExceededException`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/apphosting/api/ApiProxy/ApiDeadlineExceededException.html)

<ul>
<li>`google.appengine.api.taskqueue.TransientError`</li>
<li>`google.appengine.runtime.apiproxy_errors.DeadlineExceededError`</li>
</ul>

<br/>Your code must catch these exceptions, back off from calling
[`lease_tasks()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/Queue.html#com_google_appengine_api_taskqueue_Queue_leaseTasks_long_java_util_concurrent_TimeUnit_long_)

[`taskqueue.Lease`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/taskqueue#google_golang_org_appengine_v2_taskqueue_Task_Lease)

[`lease_tasks()`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Queue#lease_tasks)
, and then try again later. To avoid this problem, consider setting a higher RPC
deadline when calling
[`lease_tasks()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/Queue.html#com_google_appengine_api_taskqueue_Queue_leaseTasks_long_java_util_concurrent_TimeUnit_long_)

[`taskqueue.Lease`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/taskqueue#google_golang_org_appengine_v2_taskqueue_Task_Lease)

[`lease_tasks()`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Queue#lease_tasks)
. You should also back off when a lease request returns an empty list of
tasks.<br/><br/>If you generate more than 10 LeaseTasks requests per queue per
second, only the first 10 requests will return results. If requests exceed this
limit, `OK` is returned with zero results.

## Monitoring tasks in the Google Cloud console

To view information about all the tasks and queues in your application:

1. Open the **Cloud Tasks** page in the Google Cloud console and look for the *Pull* value in column **Type**.

     [Go to Cloud Tasks](cloudtasks)

1. Click on the name of the queue in which you are interested, opening the queue details page. It displays all of the tasks in the selected queue.

## Deleting tasks

Once a worker completes a task, it needs to delete the task from the queue. If
you see tasks remaining in a queue after a worker finishes processing them, it
is likely that the worker failed; in this case, the tasks will be processed by
another worker.

You can delete an individual task or a list of tasks using
[`deleteTask()`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/Queue.html#com_google_appengine_api_taskqueue_Queue_deleteTask_java_lang_String_).
You must know the name of a task in order to delete it. You can find task names
in the [`Task
object`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/taskqueue/TaskOptions.html)
returned by `taskqueue.Lease`

`lease_tasks()` .

The following code sample demonstrates how to delete a task from a queue:

[View `TaskqueueServlet.java` on GitHub (region:
delete_task)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/taskqueues-pull/src/main/java/com/example/taskqueue/TaskqueueServlet.java)

You can delete a list of tasks, such as that returned by `taskqueue.Lease`, by
passing it to
[`taskqueue.DeleteMulti`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/taskqueue#google_golang_org_appengine_v2_taskqueue_DeleteMulti):

You can delete a list of tasks, such as that returned by `taskqueue.Lease`

`lease_tasks()` , simply by passing it to
[`delete_tasks()`](https://cloud.google.com/appengine/docs/standard/python3/reference/services/bundled/google/appengine/api/taskqueue/Queue#delete_tasks):

## An end-to-end example of pull queues

For a simple but complete end-to-end example of using pull queues in Python, see
[appengine-pullqueue-counter](https://github.com/GoogleCloudPlatform/appengine-pullqueue-counter).
