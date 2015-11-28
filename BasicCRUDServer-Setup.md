### Invocation

To invoke the server, start one of the following builder patterns passing a context and the URI representing the table you wish to act on. 

* performInsert
* performBulkInsert
* performUpdate
* performDelete

For example to insert a row, you may have something that looks like:

    BasicCRUDIntentService
       .performInsert(this, CityContract.URI)
       .usingValues(cityValues)
       .start();

The builder will validate various inputs as being compatible with the operation you request.

The following methods are supported by the builder pattern:

#### Methods supported by insert, bulk insert, update and delete:

* resultReceiver(int requestId, BasicCrudResultReceiver)
* start()

#### Methods supported by insert, bulk insert, update:

* usingValues(ContentValues values)
* usingValues(ContentValues[] values)
* usingValues(ArrayList<ContentValues>)) 

Note: insert/update only support arrays with a length of one.

#### Methods supported by update or delete:

* whereMatchesId(long rowId)
* whereMatchesSelection(String selection, String... selectionArgs)

### BasicCRUDResultReceiver

Use this class if you wish to receive the result the database operation. Optionally provide a request id along with the receiver if using the same receiver for multiple requests to identify which request the callback is associated with.

Note: This callback is called asynchronously and maybe called after your activity or fragment has been destroyed. Be sure to properly ensure the receiver isn't leaking the activity or fragment it is associated with. See the sample for a technique on how to do this.
