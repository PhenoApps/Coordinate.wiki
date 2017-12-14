
<img src="templates.png" alt="templates table" align="left" />

<img src="grids.png" alt="grids table" align="right" />

<img src="entries.png" alt="entries table" align="right" />

One of the two ways Coordinate [persists state](https://en.wikipedia.org/wiki/Persistence_(computer_science)) is by storage in three [SQLite](https://en.wikipedia.org/wiki/SQLite) tables named `templates`, `grids`, and `entries` and described by the [entity-relationship](https://en.wikipedia.org/wiki/Entity–relationship_model) diagrams.  If the tables need to be created, Coordinate creates them by executing the SQL statements inside an XML file whose contents are shown below.

<br clear="all" />

```xml
<sql>
        <statement>
        CREATE TABLE IF NOT EXISTS templates
        (
                _id                     INTEGER PRIMARY KEY AUTOINCREMENT,
                title                   TEXT,
                type                    INTEGER,
                rows                    INTEGER,
                cols                    INTEGER,

                ecells                  TEXT,
                erows                   TEXT,
                ecols                   TEXT,

                cnumb                   INTEGER,
                rnumb                   INTEGER,

                options                 TEXT,

                stamp                   INTEGER
        )
        </statement>

        <statement>
        CREATE TABLE IF NOT EXISTS grids
        (
                _id             INTEGER PRIMARY KEY AUTOINCREMENT,
                temp            INTEGER,
                title           TEXT,
                stamp           INTEGER
        )
        </statement>

        <statement>
        CREATE TABLE IF NOT EXISTS entries
        (
                _id             INTEGER PRIMARY KEY AUTOINCREMENT,
                grid            INTEGER,
                row             INTEGER,
                col             INTEGER,
                edata           TEXT,
                stamp           INTEGER
        )
        </statement>
</sql>
```

The other way Coordinate persists state is by storage provided by [`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html).  Coordinate persists the string `Person`, the long `CurrentGrid`, and the integer `UpdateVersion`.
