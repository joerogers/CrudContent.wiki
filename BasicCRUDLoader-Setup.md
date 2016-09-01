## Creating a loader

To create an instantiate the loader just follow this builder pattern in the Activity.onCreate() or Fragment.onActivityCreated() method.

```java
BasicCRUDLoader.newInstance(getContext(), getLoaderManager())
        .forUri(CityContract.URI)
        .selectColumns(CityAdapter.PROJECTION)
        .orderBy(orderByClause)
        .callback(new LoaderCallback())
        .loaderId(LoaderIds.CITY_LOADER)
        .initLoader();
```

If you also need to modify the query, you may also use restartLoader() instead as needed.

The following methods are supported by the builder pattern:

Required: 
* forUri(URI uri)
* callback(BasicCRUDLoader.Callback)
* initLoader() or
* restartLoader()

Optional:
* loaderId(int id) (defaults to 1 if not provided)
* selectColumns(String... columns)
* distinct()
* whereMatchesId(long rowId)
* whereMatchesSelection(String selection, String... selectionArgs)
* orderBy(String orderByClause)
* limit(String limitClause)

See the Java doc for the BasicCRUDLoader class for more details on these methods. Note: methods taking String... arguments may be passed a String[] or a list of comma separated string values.

## Callback

When a loader is created, an implementation of the BasicCRUDLoader.Callback interface must be provided to the loader. The **onCursorLoaded(int loaderId, Cursor)** method will be called whenever a new cursor is created by the loader. Like the standard CursorLoader, you should not close the cursor as it is managed by the loader and will be closed automatically. When the loader is destroyed, "null" will be passed as the cursor to indicate that all references to the cursor should be freed.

If you are using an CursorAdapter, it is recommended you call [swapCursor](http://developer.android.com/reference/android/widget/CursorAdapter.html#swapCursor(android.database.Cursor)) when the callback is called passing the new cursor value (including null).