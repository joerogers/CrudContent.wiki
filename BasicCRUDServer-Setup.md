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

The following are the options you may use with the builder:

