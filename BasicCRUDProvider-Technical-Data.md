# BasicCRUDProvider Technical Data


## URI scheme
To use this provider your URI must match the following scheme:

     content://{authority}/{table}

The *authority* should match the value you configure the provider with in the Android manifest.

The *table* is added as an additional segment after the authority. The name **must** match the table name as defined in the database, or the requested operation will fail.

In addition if requesting a specific row in the database, a final segment with the *id* is expected:
    
     content://{authority}/{table}/{id}

## Conflict Algorithms

### CONFLICT_ROLLBACK

For Insert, Bulk Insert, or Update any conflict will result in the database remaining unchanged. Essentially rollback is an all or nothing operation. In order to modify the database, no conflicts must occur with the data.

* Insert result will be null (conflict occurred) or URI referencing the inserted row.
* Bulk Insert/Update: result will be 0 (conflict occurred) or n (no conflict occurred).

This is the **default** for insert or update operations for the provider.

### CONFLICT_IGNORE

For insert or bulk insert operations, if there is a conflict during insert, the conflicting row will remain in the database and the insert operation will be *ignored*. However any non-conflicting insert operations will succeed. They may result in less than *n* operations from occurring in a bulk insert request of *n* rows.

For update, if there is a conflict, the row being updated, that initiates the conflict will remain unchanged. Any other rows that do not result in a conflict will be updated.

* Insert result will be null (conflict occurred) or URI referencing the inserted row.
* Bulk Insert will be 0 (all inserts conflict), n (all inserts successful) or between 0 and n if only some rows conflict.
* Update will be 0 (all updated rows conflict), n (no conflicts occurred), or between 0 and n if only some rows conflict.

### CONFLICT_REPLACE 

For insert or bulk insert operations, if there is a conflict, the existing row in the database will be removed and any foreign key cascade operations will be executed. The new row will be inserted and a new "ID" for the row will be generated.

For update operations, if there is a conflict, the existing row now in conflict with the update will be removed and any foreign key cascade operations will be executed. The update will be applied to the row. This may result in fewer rows in the database after the update than when it started. 

* For insert operations the result will always be the URI of the newly inserted row.
* For bulk insert operations the result will always be n
* For update operations the result will always be n rows updated. However the database may not contain the same number of rows as it did prior to the update operation.

## Special Query Parameters

The following query parameters are supported on the URI:

Requesting distinct rows:
    
    content://{authority}/{table}?distinct=true

Requesting only the first "n" rows of data:

    content://{authority}/{table}?limit={n}

The parameters maybe combined to request a max of n distinct rows. If using the BasicCRUDLoader, the builder pattern provides methods to automatically add the parameters to the URI.

However, if forming the URI manually, it is recommend using the [URI Builder](http://developer.android.com/reference/android/net/Uri.Builder.html) to add query parameters in the name value pairs using the constants defined on the BasicCRUDProvider class.

## Transactions

The provider uses transactions for insert, update and deletes to provide optimal performance and the ability to cleanly implement rollbacks if desired. It will use the proper type of transaction depending on if [write ahead logging](http://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.html#enableWriteAheadLogging()) is enabled on the database.

It is recommended configuring write ahead logging via the SQLiteOpenHelper.

## Content Provider MIME Types

By default the getType() method will return the following:

directory:   

    vnd.android.cursor.dir/{authority}/{table}

single row:  

    vnd.android.cursor.item/{authority}/{table}

