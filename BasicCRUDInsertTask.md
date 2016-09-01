## About

An [AsyncTask](https://developer.android.com/reference/android/os/AsyncTask.html) for inserting data in the background. The task uses the [THREAD_POOL_EXECUTOR](https://developer.android.com/reference/android/os/AsyncTask.html#THREAD_POOL_EXECUTOR) allowing multiple tasks to operate concurrently.

## Invocation

To start the insert task create the basic builder pattern:

```java
new BasicCRUDInsertTask.Builder(context)
   .forUri(CityContract.URI)
   .usingValues(cityValues)
   .start();
```

The context will be used to fetch the application context so the task will not reference any view objects while running in the background.

Optionally save a reference to the task if you desire to cancel an operation. It is designed to call and forget allowing the operation to complete independently of the caller.


### Providing values via usingValues()

You may provide a single ContentValues object to insert a single row, or a ContentValues[] to perform a bulk insert operation.

### Optional Methods:

#### requestResultBroadcast()

If specified, the task will use the [LocalBroadcastManager](https://developer.android.com/reference/android/support/v4/content/LocalBroadcastManager.html) to send a local broadcast Intent with the INSERT_COMPLETE_ACTION with the following extras:

* EXTRA_ROWS: The number of rows inserted
* EXTRA_URI: If a single row was requested, this will reference the URI to the row. Otherwise it will be null

