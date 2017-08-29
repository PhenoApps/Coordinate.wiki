One of the two ways Coordinate [persists state](https://en.wikipedia.org/wiki/Persistence_(computer_science)) is by storage in [SQLite](https://en.wikipedia.org/wiki/SQLite) tables.

The other way Coordinate persists state is by storage provided by [`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html).  Coordinate persists the string `Person`, the long `CurrentGrid`, and the integer `UpdateVersion`.
