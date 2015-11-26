### Basic CRUD Provider
The provider is best for relatively straight forward database operations where each transaction is working on a single table. Views may be used, but the appropriate triggers should be added to manage inserts, updates and/or deletes.

Essentially at a minimum you will need to provide a [SQLiteOpenHelper](http://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper.html) that instantiates the database and any tables you wish to use with the provider. 
 


#### URI scheme
To use this provider your URI must match the following scheme:

     content://{authority}/{table}

The *authority* should match the value you configure the provider with in the Android manifest.

The *table* is added as an additional segment after the authority. The name **must** match the table name as defined in the database, or the requested operation will fail.

In addition if requesting a specific row in the database, a final segment with the *id* is expected:
    
     content://{authority}/{table}/{id}

#### Conflict Algorithms

The provider supports three types of conflict algorithms for insert operations and the same three for updates. Insert and update could use different operations.
* CONFLICT_ROLLBACK - 0 or n rows.  Essentially an all or nothing operation. This is the default
* CONFLICT_IGNORE - 0 to n rows. 0 is 100% failure, n is 100% success, n/2 = 50% success, etc
* CONFLICT_REPLACE - n rows, should always be 100% successful

If logging is enabled, more information on any errors will be recorded.

Note: if any errors occur in bulkInsert, update, or delete the provider will return 0 to indicate an error occurred if you are manually invoking the provider, or using the callback for the BasicCRUDService.

#### Special Query Parameters

The following query parameters are supported on the URI:

Requesting distinct rows:
    
    content://{authority}/{table}?distinct=true

Requesting only the first "n" rows of data:

    content://{authority}/{table}?limit={n}

The parameters maybe combined to request a max of n distinct rows. If using the BasicCRUDLoader, the builder pattern provides methods to automatically add the parameters to the URI.

However, if forming the URI manually, it is recommend using the [URI Builder](http://developer.android.com/reference/android/net/Uri.Builder.html) to add query parameters in the name value pairs using the constants defined on the BasicCRUDProvider class.

#### Transactions

The provider uses transactions for insert, update and deletes to provide optimal performance and the ability to cleanly implement rollbacks if desired. It will use the proper type of transaction depending on if [write ahead logging](http://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.html#enableWriteAheadLogging()) is enabled on the database.

It is recommended configuring write ahead logging via the SQLiteOpenHelper.

#### Content Provider MIME Types

By default the getType() method will return the following:

directory:   

    vnd.android.cursor.dir/{authority}/{table}

single row:  

    vnd.android.cursor.item/{authority}/{table}


Note: if any errors occur in bulkInsert, update, or delete the provider will return 0 to indicate an error occurred. Depending on the conflict method the following will happen:
* CONFLICT_ROLLBACK - 0 or n rows.  Essentially an all or nothing operation. This is the default
* CONFLICT_IGNORE - 0 to n rows. 0 is 100% failure, n is 100% success, n/2 = 50% success, etc
* CONFLICT_REPLACE - n rows, should always be 100% successful

If logging is enabled, more information on any errors will be recorded.