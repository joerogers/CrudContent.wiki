### Basic CRUD Content

This library came about from both development and teaching where certain patterns were seen over and over again for interacting with a SQLite database via ContentProvider and Loaders. The key parts that were different were the tables and columns being interacted with along with the "conflict" algorithm required based on the nature of the data.

What this library does is tries to eliminate as much boilerplate code from these patterns along with some "api" adjustments to make it easier to interact with the library. For example instead of methods with a large number of parameters, the library utilizes a variation on the [builder pattern](https://en.wikipedia.org/wiki/Builder_pattern) for reading and writing into the database.

The library consists of the following components:

* **[BasicCRUDProvider](https://github.com/joerogers/CrudContent/wiki/BasicCRUDProvider-Setup)**: A content wrapper that provides insert, bulk insert, update, delete and query operations. Essentially you provide a URI following a specific pattern, a SQLiteOpenHelper to access the database and optionally the insert and/or update conflict algorithms you wish to use for your data.
* **[BasicCRUDLoader](https://github.com/joerogers/CrudContent/wiki/BasicCRUDLoader-Setup)**: A wrapper around creating a CursorLoader and the associated LoaderCallbacks that allows you to focus on forming the query you want to run, not the boilerplate code to make it happen.
* **[BasicCRUDInsertTask](https://github.com/joerogers/CrudContent/wiki/BasicCRUDServer-Setup)**, **[BasicCRUDUpdateTask](https://github.com/joerogers/CrudContent/wiki/BasicCRUDServer-Setup)**, **[BasicCRUDDeleteTask](https://github.com/joerogers/CrudContent/wiki/BasicCRUDServer-Setup)**: Tasks for moving insert, update and delete operations off the main UI thread. Each is created via a builder pattern and optionally will send a local broadcast of the results.
