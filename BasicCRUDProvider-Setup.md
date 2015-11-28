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

[Full Technical Specification](https://github.com/joerogers/CrudContent/wiki/BasicCRUDProvider-Specs)