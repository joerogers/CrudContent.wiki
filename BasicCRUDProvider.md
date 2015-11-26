### Basic CRUD Provider
The provider is best for relatively straight forward database operations where each transaction is working on a single table. Views may be used, but the appropriate triggers should be added to manage inserts, updates and/or deletes.

Essentially at a minimum you will need to provide a [SQLiteOpenHelper](http://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper.html) that instantiates the database and any tables you wish to use with the provider. 
 
The provider uses transactions for insert, update and deletes to provide optimal performance and the ability to cleanly implement rollbacks if desired. It will use the proper type of transaction depending on if [write ahead logging](http://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.html#enableWriteAheadLogging()) is enabled on the database.

#### URI scheme
To use this provider your URI must match the following scheme:

     content://{authority}/{table}

The *authority* should match the value you configure the provider with in the Android manifest.

The *table* is added as an additional segment after the authority. The name **must** match the table name as defined in the database, or the requested operation will fail.

In addition if requesting a specific row in the database, a final segment with the *id* is expected:
    
     content://{authority}/{table}/{id}

#### Special Query Parameters

The following query parameters are supported on the URI:

Requesting distinct rows:
    
    content://{authority}/{table}?distinct=true

Requesting only the first "n" rows of data:

    content://{authority}/{table}?limit={n}

The parameters maybe combined to request a max of n distinct rows. If using the BasicCRUDLoader, the builder pattern provides methods to automatically form the URI.

However, if forming the URI manually, it is recommend using the [URI Builder](http://developer.android.com/reference/android/net/Uri.Builder.html) to add query parameters in the name value pairs using the constants defined on the BasicCRUDProvider class.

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