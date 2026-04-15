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

# Transactions

Not applicable to this runtime.

Cloud Datastore supports *transactions*. A transaction is an operation or set of
operations that is atomic—either all of the operations in the transaction occur,
or none of them occur. An application can perform multiple operations and
calculations in a single transaction.

## Using transactions

A *transaction* is a set of Datastore operations on one or more entities. Each
transaction is guaranteed to be atomic, which means that transactions are never
partially applied. Either all of the operations in the transaction are applied,
or none of them are applied. Transactions have a maximum duration of 60 seconds
with a 10 second idle expiration time after 30 seconds.

An operation might fail when:

- Too many concurrent modifications are attempted on the same entity group.
- The transaction exceeds a resource limit.
- Datastore encounters an internal error.

In all these cases, the Datastore API raises an exception. returns an error.

Note: If your app receives an error when submitting a transaction, it does not
always mean that the transaction failed. You can receive
[`ErrConcurrentTransaction`](https://cloud.google.com/appengine/docs/standard/go/reference/services/bundled/latest/datastore#google_golang_org_appengine_v2_datastore_ErrConcurrentTransaction)
in cases where transactions have been committed and eventually will be applied
successfully. Whenever possible, make your Datastore transactions idempotent so
that if you repeat a transaction, the end result will be the same.

Note: If your application receives an exception when committing a transaction,
it does not always mean that the transaction failed. You can receive
[`DatastoreTimeoutException`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreTimeoutException.html)
or
[`DatastoreFailureException`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/DatastoreFailureException.html)
exceptions in cases where transactions have been committed and eventually will
be applied successfully. Whenever possible, make your Datastore transactions
idempotent so that if you repeat a transaction, the end result will be the same.

Transactions are an optional feature of Datastore; you're not required to use
transactions to perform Datastore operations.

The `datastore.RunInTransaction` function runs the provided function in a
transaction.

```go
package counter

import (
	"context"
	"fmt"
	"net/http"

	"google.golang.org/appengine/v2"
	"google.golang.org/appengine/v2/datastore"
	"google.golang.org/appengine/v2/log"
	"google.golang.org/appengine/v2/taskqueue"
)

func init() {
	http.HandleFunc("/", handler)
}

type Counter struct {
	Count int
}

func handler(w http.ResponseWriter, r *http.Request) {
	ctx := appengine.NewContext(r)

	key := datastore.NewKey(ctx, "Counter", "mycounter", 0, nil)
	count := new(Counter)
	err := datastore.RunInTransaction(ctx, func(ctx context.Context) error {
		// Note: this function's argument ctx shadows the variable ctx
		//       from the surrounding function.
		err := datastore.Get(ctx, key, count)
		if err != nil && err != datastore.ErrNoSuchEntity {
			return err
		}
		count.Count++
		_, err = datastore.Put(ctx, key, count)
		return err
	}, nil)
	if err != nil {
		log.Errorf(ctx, "Transaction failed: %v", err)
		http.Error(w, "Internal Server Error", 500)
		return
	}

	fmt.Fprintf(w, "Current count: %d", count.Count)
}
```

If the function returns `nil`, `RunInTransaction` attempts to commit the
transaction, returning `nil` if it succeeds. If the function returns a non-`nil`
error value, any Datastore changes are not applied and `RunInTransaction`
returns that same error.

If `RunInTransaction` cannot commit the transaction because of a conflict it
tries again, giving up after three attempts. This means that the transaction
function should be idempotent, which means they have the same result when
executed multiple times. Note that `datastore.Get` is not idempotent when
unmarshaling slice fields.

Here is an example of updating field named `vacationDays` in an entity of kind
`Employee` named `Joe`:

[View `TransactionsTest.java` on GitHub (region:
using_transactions)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/TransactionsTest.java)

Note that in order to keep our examples more succinct we sometimes omit the
`finally` block that performs a rollback if the transaction is still active. In
production code it is important to ensure that every transaction is either
explicitly committed or rolled back.

### Entity groups

Every entity belongs to an [*entity
group*](entities.md#Transactions_and_entity_groups), a set of one or more
entities that can be manipulated in a single transaction. Entity group
relationships tell App Engine to store several entities in the same part of the
distributed network. A transaction sets up Datastore operations for an entity
group, and all of the operations are applied as a group, or not at all if the
transaction fails.

When the application creates an entity, it can assign another entity as the
*parent* of the new entity. Assigning a parent to a new entity puts the new
entity in the same entity group as the parent entity.

An entity without a parent is a *root* entity. An entity that is a parent for
another entity can also have a parent. A chain of parent entities from an entity
up to the root is the *path* for the entity, and members of the path are the
entity's *ancestors*. The parent of an entity is defined when the entity is
created, and cannot be changed later.

Every entity with a given root entity as an ancestor is in the same entity
group. All entities in a group are stored in the same Datastore node. A single
transaction can modify multiple entities in a single group, or add new entities
to the group by making the new entity's parent an existing entity in the group.
The following code snippet demonstrates transactions on various types of
entities:

[View `TransactionsTest.java` on GitHub (region:
entity_groups)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/TransactionsTest.java)

### Creating an entity in a specific entity group

When your application constructs a new entity, you can assign it to an entity
group by supplying the key of another entity. The example below constructs the
key of a `MessageBoard` entity, then uses that key to create and persist a
`Message` entity that resides in the same entity group as the `MessageBoard`:

[View `TransactionsTest.java` on GitHub (region:
creating_an_entity_in_a_specific_entity_group)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/TransactionsTest.java)

### Using cross-group transactions

Cross-group transactions (also called XG transactions) operate across multiple
entity groups, behaving like single-group transactions described above except
that cross-group transactions don't fail if code tries to update entities from
more than one entity group.

Using a cross-group transaction is similar to using a single-group transaction,
except that you need to specify that you want the transaction to be cross-group
when you begin the transaction, using
[`TransactionOptions`](https://javadoc.io/doc/com.google.appengine/appengine-api-1.0-sdk/latest/com/google/appengine/api/datastore/TransactionOptions.html):

[View `TransactionsTest.java` on GitHub (region:
cross-group_XG_transactions_using_the_Java_low-level_API)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/TransactionsTest.java)

## What can be done in a transaction

Cloud Datastore imposes restrictions on what can be done inside a single
transaction.

All Datastore operations in a transaction must operate on entities in the same
[entity group](entities.md#Transactions_and_entity_groups) if the transaction is
a single-group transaction, or on entities in a maximum of twenty-five entity
groups if the transaction is a cross-group transaction. This includes querying
for entities by ancestor, retrieving entities by key, updating entities, and
deleting entities. Notice that each root entity belongs to a separate entity
group, so a single transaction cannot create or operate on more than one root
entity unless it is a cross-group transaction.

When two or more transactions simultaneously attempt to modify entities in one
or more common entity groups, only the first transaction to commit its changes
can succeed; all the others will fail on commit. Because of this design, using
entity groups limits the number of concurrent writes you can do on any entity in
the groups. When a transaction starts, Cloud Datastore uses [optimistic
concurrency control](https://wikipedia.org/wiki/Optimistic_concurrency_control)
by checking the last update time for the entity groups used in the transaction.
Upon committing a transaction for the entity groups, Cloud Datastore again
checks the last update time for the entity groups used in the transaction. If it
has changed since the initial check, an exception is thrown an error is
returned.

An app can perform a [query](queries.md) during a transaction, but only if it
includes an ancestor filter. An app can also get Datastore entities by key
during a transaction. You can prepare keys prior to the transaction, or you can
build keys inside the transaction with key names or IDs.

## Isolation and consistency

Outside of transactions, Datastore's isolation level is closest to read
committed. Inside of transactions, serializable isolation is enforced. This
means that another transaction cannot concurrently modify the data that is
**read or modified** by this transaction.

In a transaction, all reads reflect the current, consistent state of Datastore
at the time the transaction started. Queries and gets inside a transaction are
guaranteed to see a single, consistent snapshot of Datastore as of the beginning
of the transaction. Entities and index rows in the transaction's entity group
are fully updated so that queries return the complete, correct set of result
entities, without the false positives or false negatives that can occur in
queries outside of transactions.

This consistent snapshot view also extends to reads after writes inside
transactions. Unlike with most databases, queries and gets inside a Datastore
transaction do *not* see the results of previous writes inside that transaction.
Specifically, if an entity is modified or deleted within a transaction, a query
or get returns the *original* version of the entity as of the beginning of the
transaction, or nothing if the entity did not exist then.

## Uses for transactions

This example demonstrates one use of transactions: updating an entity with a new
property value relative to its current value.

This example demonstrates one use of transactions: updating an entity with a new
property value relative to its current value. Because the Datastore API does not
retry transactions, we can add logic for the transaction to be retried in case
another request updates the same `MessageBoard` or any of its `Messages` at the
same time.

[View `TransactionsTest.java` on GitHub (region:
uses_for_transactions_1)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/TransactionsTest.java)

Warning: The above sample depicts transactionally incrementing a counter only
for the sake of simplicity. If your app has counters that are updated
frequently, you should not increment them transactionally, or even within a
single entity. A best practice for working with counters is to shard the counter
into multiple pieces, pick one at random when you need to increment the counter,
and sum the pieces to get the total count.

This requires a transaction because the value might be updated by another user
after this code fetches the object, but before it saves the modified object.
Without a transaction, the user's request uses the value of `count` prior to the
other user's update, and the save overwrites the new value. With a transaction,
the application is told about the other user's update. If the entity is updated
during the transaction, then the transaction is retried until all steps are
completed without interruption. If the entity is updated during the transaction,
then the transaction fails with a `ConcurrentModificationException`. The
application can repeat the transaction to use the new data.

Note: In extremely rare cases, the transaction is fully committed even if a
transaction returns a timeout or internal error exception. For this reason, it's
best to make transactions idempotent whenever possible.

Another common use for transactions is to fetch an entity with a named key, or
create it if it doesn't yet exist:

[View `TransactionsTest.java` on GitHub (region:
uses_for_transactions_2)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/TransactionsTest.java)

As before, a transaction is necessary to handle the case where another user is
attempting to create or update an entity with the same string ID. Without a
transaction, if the entity does not exist and two users attempt to create it,
the second overwrites the first without knowing that it happened. With a
transaction, the second attempt fails atomically. If it makes sense to do, the
application can try again to fetch the entity and update it.

When a transaction fails, you can have your app retry the transaction until it
succeeds, or you can let your users deal with the error by propagating it to
your app's user interface level. You do not have to create a retry loop around
every transaction.

Note: A transaction should happen as quickly as possible to reduce the
likelihood that the entities used by the transaction will change, causing the
transaction to fail. As much as possible, prepare data outside of the
transaction, then execute the transaction to perform Datastore operations that
depend on a consistent state. The application should prepare keys for objects
used outside the transaction then fetch the entities inside the transaction.

Finally, you can use a transaction to read a consistent snapshot of Datastore.
This can be useful when multiple reads are needed to render a page or export
data that must be consistent. These kinds of transactions are often called
*read-only* transactions, since they perform no writes. Read-only single-group
transactions never fail due to concurrent modifications, so you don't have to
implement retries upon failure. However, cross-group transactions can fail due
to concurrent modifications, so these should have retries. Committing and
rolling back a read-only transaction are both no-ops.

[View `TransactionsTest.java` on GitHub (region:
uses_for_transactions_3)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/TransactionsTest.java)

## Transactional task enqueuing

You can enqueue a task as part of a Datastore transaction, such that the task is
only enqueued—and guaranteed to be enqueued—if the transaction is committed
successfully. Once enqueued, the task is not guaranteed to execute immediately,
so the task is not atomic with the transaction. Still, once enqueued, the task
will retry until it succeeds. This applies to any task enqueued during a
`RunInTransaction` function.

Transactional tasks are useful because they allow you to combine non-Datastore
actions to a transaction that depend on the transaction succeeding (such as
sending an email to confirm a purchase). You can also tie Datastore actions to
the transaction, such as to commit changes to entity groups outside of the
transaction if and only if the transaction succeeds.

An application cannot insert more than five transactional tasks into task queues
during a single transaction. Transactional tasks must not have user-specified
names.

You can enqueue a task as part of a Datastore transaction, such that the task is
only enqueued—and guaranteed to be enqueued—if the transaction is committed
successfully. If the transaction does get committed, the task is guaranteed to
be enqueued. Once enqueued, the task is not guaranteed to execute immediately
and any operations performed within the task execute independent of the original
transaction. The task retries until it succeeds. This applies to any task
enqueued in the context of a transaction.

Transactional tasks are useful because they allow you to enlist non-Datastore
actions in a Datastore transaction (such as sending an email to confirm a
purchase). You can also tie Datastore actions to the transaction, such as
committing changes to additional entity groups outside of the transaction if and
only if the transaction succeeds.

An application cannot insert more than five [transactional
tasks](../taskqueue/push/creating-push-tasks.md#enqueuing_tasks_in_cloud_datastore_transactions)
into [task queues](../taskqueue/index.md) during a single transaction.
Transactional tasks must not have user-specified names.

[View `TransactionsTest.java` on GitHub (region:
transactional_task_enqueuing)](https://github.com/GoogleCloudPlatform/java-docs-samples/blob/2e5996c68440134a79f1511c57529fa5cf987628/appengine-java8/datastore/src/test/java/com/example/appengine/TransactionsTest.java)

We recommend using the
<a href="/appengine/docs/standard/services/ndb">NDB Client Library for Datastore</a>,
which has several benefits compared to this client library, such as automatic
entity caching via the Memcache API. If you are currently using the older DB
Client Library, see the
<a href="/appengine/docs/standard/services/ndb/db_to_ndb">DB to NDB Migration Guide</a>.
