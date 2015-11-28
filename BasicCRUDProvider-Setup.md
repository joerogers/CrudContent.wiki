## Provide Authority

Provide the authority as specified in the Android manifest and do any custom configuration via the constructor of the provider. In this example the authority is prefixed with the application id constant defined by the build variant which can be useful if different application ids are used for both debug and release builds.

#### Manifest example

    <provider
        android:name=".provider.SampleProvider"
        android:authorities="${applicationId}.provider.SampleProvider"
        android:enabled="true"
        android:exported="false"/>

#### Constructor example

    /* package */ static final String AUTHORITY = BuildConfig.APPLICATION_ID 
                                               + ".provider.SampleProvider";

    public SampleProvider() {
        super(AUTHORITY);
    }


## Provide SQLiteOpenHelper

The provider doesn't specify the actual database structure. Instead you provide that via a [SQLiteOpenHelper](http://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper.html) to instantiate the database and any tables you wish to use with the provider.

    @NonNull
    @Override
    protected SQLiteOpenHelper getDbHelper() {
        return new DBHelper(getContext());
    }

## Provide conflict algorithms (Optional)

By default the provider uses the CONFLICT_REPLACE algorithm for all tables during both insert, and update operations.

The table the is being inserted or updated will be passed. You my provide the same algorithm for all tables, for selected tables, etc. There is a separate method for insert and update to provide the most flexibility.

To override all tables for insert use this example:

    @Override
    protected int getInsertConflictAlgorithm(@NonNull String table) {
        return CONFLICT_IGNORE;
    }

To override a specific table for update:

    @Override
    protected int getUpdateConflictAlgorithm(@NonNull String table) {
        switch (table) {
            case TABLE1:
                return CONFLICT_IGNORE;
            default:
                return CONFLICT_ROLLBACK;
        }
    }

[Conflict Algorithm Types](https://github.com/joerogers/CrudContent/wiki/BasicCRUDProvider-Specs#conflict-algorithms)

## Accessing Provider

See the following link explaining the URI scheme, conflict algorithms, transaction types, etc for utilizing the
provider:

[Full Technical Specification](https://github.com/joerogers/CrudContent/wiki/BasicCRUDProvider-Specs)