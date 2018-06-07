
<img src="templates.png" alt="templates table" align="left" />

<img src="projects.png" alt="projects table" align="right" />

<img src="grids.png" alt="grids table" align="right" />

<img src="entries.png" alt="entries table" align="right" />

One of the two ways Coordinate [persists state](https://en.wikipedia.org/wiki/Persistence_(computer_science)) is by storage in four [SQLite](https://en.wikipedia.org/wiki/SQLite) tables named `templates`, `projects`, `grids`, and `entries` and described by the [entity-relationship](https://en.wikipedia.org/wiki/Entity–relationship_model) diagrams.  If the tables need to be created, Coordinate creates them by executing the SQL statements inside an XML file whose contents are shown below.

<br clear="all" />

```xml
<sql>
    <statement>
        CREATE TABLE IF NOT EXISTS templates
        (
            _id        INTEGER PRIMARY KEY AUTOINCREMENT,
            title      TEXT    NOT NULL UNIQUE,
            type       INTEGER NOT NULL CHECK(type BETWEEN 0 AND 2),
            rows       INTEGER NOT NULL CHECK(rows >= 0),
            cols       INTEGER NOT NULL CHECK(cols >= 0),

            erand      INTEGER CHECK(erand >= 0),
            ecells     TEXT,
            erows      TEXT,
            ecols      TEXT,

            cnumb      INTEGER NOT NULL CHECK(cnumb BETWEEN 0 AND 1),
            rnumb      INTEGER NOT NULL CHECK(rnumb BETWEEN 0 AND 1),

            entryLabel TEXT,

            options    TEXT,

            stamp      INTEGER
        )
    </statement>

    <statement>
        CREATE TABLE IF NOT EXISTS projects
        (
            _id   INTEGER PRIMARY KEY AUTOINCREMENT,
            title TEXT NOT NULL UNIQUE,
            stamp INTEGER
        )
    </statement>

    <statement>
        CREATE TABLE IF NOT EXISTS grids
        (
            _id          INTEGER PRIMARY KEY AUTOINCREMENT,
            temp         INTEGER NOT NULL,
            projectId    INTEGER,
            person       TEXT,
            activeRow    INTEGER CHECK(activeRow >= 0),
            activeCol    INTEGER CHECK(activeCol >= 0),
            options      TEXT,
            stamp        INTEGER
        )
    </statement>

    <statement>
        CREATE TABLE IF NOT EXISTS entries
        (
            _id     INTEGER PRIMARY KEY AUTOINCREMENT,
            grid    INTEGER NOT NULL,
            row     INTEGER NOT NULL CHECK(row >= 1),
            col     INTEGER NOT NULL CHECK(col >= 1),
            edata   TEXT,
            stamp   INTEGER
        )
    </statement>
</sql>
```

The other way Coordinate persists state is by storage provided by [`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html).  Coordinate persists the longs `CurrentGrid` and `CurrentProject`, the boolean `SoundOFF`, and the integer `UpdateVersion`.
