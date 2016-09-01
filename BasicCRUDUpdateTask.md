## About

An [AsyncTask](https://developer.android.com/reference/android/os/AsyncTask.html) for updating data in the background. The task uses the [THREAD_POOL_EXECUTOR](https://developer.android.com/reference/android/os/AsyncTask.html#THREAD_POOL_EXECUTOR) allowing multiple tasks to operate concurrently.

## Invocation

To start the update task create the basic builder pattern:

```java
new BasicCRUDUpdateTask.Builder(context)
   .forUri(CityContract.URI)
   .usingValues(cityValues)
   .start();
```

The context will be used to fetch the application context so the task will not reference any view objects while running in the background.

Optionally save a reference to the task if you desire to cancel an operation. It is designed to call and forget allowing the operation to complete independently of the caller.


### Optional Methods:

#### whereMatchesId(long)

If specified, updates the row having the specified id. 

Note: if you provided a Uri with the rowId already appended, then you should avoid calling this method as it will append the rowId to the end of the Uri provided.

#### whereMatchesSelection(String selection, String... selectionArgs)

If specified, updates the rows matching the selection/selection args. 

Note: will throw an exception if whereMatchesId() is also called.

#### requestResultBroadcast()

If specified, the task will use the [LocalBroadcastManager](https://developer.android.com/reference/android/support/v4/content/LocalBroadcastManager.html) to send a local broadcast Intent with the UPDATE_COMPLETE_ACTION with the following extras:

* EXTRA_ROWS: The number of rows inserted

