## Storage


<img src="templates_projects.png" alt="templates and projects tables"
  align="left" /><img src="grids_entries.png" alt="grids and entries tables" align="right" />One of the three ways Coordinate [persists state](https://en.wikipedia.org/wiki/Persistence_(computer_science)) is by storage in four [SQLite](https://en.wikipedia.org/wiki/SQLite) tables named `templates`, `projects`, `grids`, and `entries` and described by the [entity-relationship](https://en.wikipedia.org/wiki/Entity–relationship_model) diagrams.  If the tables need to be created, Coordinate creates them by executing the SQL statements inside an XML file whose contents are shown below.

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

The second way Coordinate persists state is by storage provided by [`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html).  Coordinate persists the longs `CurrentGrid` and `CurrentProject` and the integer `UpdateVersion`.

The third way Coordinate persists state is by preferences XML resource.  Coordinate persists the `ListPreference`s Advancement, ProjectExport, and UniquenessList and the `CheckBoxPreference`s SoundOn and UniquenessCheckBox.



## Database structure

<img src="optionalField.png" alt="OptionalField Classes and Containers" />

<img src="Cells.png" alt="Cells Class Diagram" />

<img src="TemplateModels.png" alt="TemplateModels Class Diagram" />

<img src="EntryModels.png" alt="EntryModels Class Diagram" />

<img src="JoinedGridModels.png" alt="JoinedGridModels Class Diagram" />

<img src="Exporter.png" alt="Exporter Class Diagram" />

<img src="Table.png" alt="Table Class Diagram" />

<img src="Deleter.png" alt="Deleter Class Diagram" />

<img src="Elements.png" alt="Elements Class Diagram" />
