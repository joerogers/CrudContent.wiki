## Create

To create an instantiate the loader just follow this builder pattern in the Activity.onCreate() or Fragment.onActivityCreated() method.

    BasicCRUDLoader.newInstance(getContext(), getLoaderManager())
            .forUri(CityContract.URI)
            .selectColumns(CityAdapter.PROJECTION)
            .orderBy(orderByClause)
            .callback(new LoaderCallback())
            .loaderId(LoaderIds.CITY_LOADER)
            .initLoader();


If you also need to modify the query, you may also use restartLoader() instead as needed.

The following methods are supported by the builder pattern:

* forUri(URI uri)
* selectColumns(String... columns)
* distinct()
* whereMatchesId(long rowId)
* whereMatchesSelection(String selection, String... selectionArgs)
* callback(BasicCRUDLoader.Callback)
* loaderId(int id)
* orderBy(String orderByClause)
* limit(String limitClause)
* initLoader()
* restartLoader()

See the Java doc for the BasicCRUDLoader class for more details on these methods

## Callback

The callback implements the BasicCRUDLoader.Callback interface. The onCursorLoaded(int loaderId, Cursor) method will be called whenever a new cursor is created by the loader. Like the standard CursorLoader, you should not close the cursor as it is managed by the loader. When the loader is destroyed, "null" will be based as the cursor to indicate that all references to the cursor should be freed.

If you are using an CursorAdapter, it is recommended you use swapCursor() when this method is called including when the cursor is null to free the existing cursor from the adapter.