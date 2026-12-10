# web/orm

ActiveRecord-style ORM over Clay's `Db` prototype.

## Usage

```clay
import("web/orm")

db = Db open("app.db")
db exec("CREATE TABLE IF NOT EXISTS todos (id INTEGER PRIMARY KEY AUTOINCREMENT, title TEXT, done INTEGER DEFAULT 0)")

Todo = Model define(db, "todos", ["title", "done"])

// Create
d = Dict clone
d set("title", "Buy milk")
todo = Todo create(d)

// Read
todos = Todo all()                  // Array of model instances
todo = Todo find(1)                 // Single instance or nil
done = Todo where("done", 1)        // Array matching condition

// Access and change fields
todo get("title")                   // "Buy milk"
todo id                             // 1
todo set("done", 1)
todo save                           // UPDATE
todo destroy                        // DELETE

// Count
Todo count()                        // number of records
```

## API

### Model (class methods)

| Method | Description |
|--------|-------------|
| `define(db, table, columns)` | Create a model for a table |
| `create(dict)` | INSERT a new record, returns instance with id |
| `find(id)` | SELECT by id, returns instance or nil |
| `all()` | SELECT all records, returns Array |
| `where(col, val)` | SELECT with WHERE, returns Array |
| `count()` | COUNT all records |
| `update(id, dict)` | UPDATE the given columns of a record |
| `delete(id)` | DELETE a record |

An id must be an integer, or a String of digits (as it comes from a URL);
anything else raises, so a request can't change the SQL.

### Model Instance

| Method | Description |
|--------|-------------|
| `id` | The record's primary key |
| `get(col)` | A column's value |
| `set(col, val)` | Change a column's value (in memory until `save`) |
| `save()` | UPDATE the record with its current values |
| `destroy()` | DELETE the record |

The row itself is in `_data` (a Dict), the Model in `_model`.
