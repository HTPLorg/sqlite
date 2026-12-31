# sqlite 0.1.0

SQLite for HTPL programs: an embedded relational database with no
server, wrapping the `sqlite_*` builtins that are built into the
HTPL binary. Official HTPL gadget. Version 0.1.0.

## Install

```sh
htpl pm install sqlite
htpl pm install sqlite@0.1.0
```

Import namespaced and call through the alias:

```html
<import src="gadgets/sqlite/gadget.htpl" as="sqlite" />
<var name="db" value="sqlite.open(':memory:')" />
```

## API

### Wrappers (same names as the builtins, namespaced by the import alias)

- `open(path) -> number`: Open a database, return its handle id (a
  number, starting at 1 per interpreter; a handle is Copy).
  `open(':memory:')` opens an in-memory database, destroyed when its
  handle closes. Relative paths resolve against the `.htpl` file's
  directory, like `read_file`.
- `exec(db, sql, params) -> object {changes, last_insert_rowid}` -
  Run one statement; result rows are discarded. `changes` is rows
  modified (DDL and `BEGIN` / `COMMIT` / `ROLLBACK`: 0);
  `last_insert_rowid` is the connection's current last-insert rowid
  (0 if no insert has happened on it yet).
- `query(db, sql, params) -> array of row objects`: Run one
  statement and return its rows in order; zero rows is `[]`. A write
  through `query` executes and returns `[]`.
- `close(db) -> true`: Close the connection, remove the handle.
  Closing twice, or using a closed or forged handle, is a catchable
  error: `invalid sqlite handle: <id>`.

### Helpers

- `query_one(db, sql, params) -> object or null`: First row of
  `query(db, sql, params)`, or `null` when the query returns no rows.
- `query_value(db, sql, params) -> value or null`: First column of
  the first row, or `null` when the query returns no rows. E.g.
  `query_value(db, 'SELECT COUNT(*) FROM users', [])` is the row
  count as a number.
- `select_all(db, table) -> array of row objects`: All rows:
  `SELECT * FROM <table>`.
- `count(db, table) -> number`: Row count:
  `SELECT COUNT(*) AS n FROM <table>`.
- `insert(db, table, obj) -> object {changes, last_insert_rowid}` -
  `INSERT` one row built from `obj`: its keys (in insertion order)
  are the columns, its values bind to `?` placeholders in the same
  order. E.g. `insert(db, 'users', {email: 'asha@example.com',
  active: true})` runs
  `INSERT INTO users (email, active) VALUES (?, ?)`.
- `begin(db) / commit(db) / rollback(db) -> exec result` -
  `BEGIN` / `COMMIT` / `ROLLBACK` via `exec`. There are no
  transaction builtins; these are SQL through `exec`.

## Calling convention: `params` is explicit

Pass `params` explicitly; pass `[]` when there are none.
HTPL user functions have no optional or defaulted parameters, so
the wrappers cannot match
the builtins' optional form: `exec(db, sql)` and `query(db, sql)`
are arity errors: write `exec(db, sql, [])`.

## Table names are trusted identifiers

`select_all` / `count` / `insert` concatenate the table name into
the SQL: a table name cannot be a `?` param. The table is a
**trusted identifier, never user input**: pass a literal table name
from your own code, never a value read from a user, a file, or the
network. Values always go through `?` params, never into the SQL
string.

## Errors

Every builtin error passes through verbatim and is catchable with
`<try>`/`<catch>` (`err.message`), e.g.
`sqlite error: UNIQUE constraint failed: users.email`,
`sqlite error: no such table: users`,
`sqlite_exec() expects 1 parameters, got 0`,
`cannot open database: <path>`.

## Limits

Native only: `sqlite_*` refuse in the WASM/browser runtime
(`sqlite_open() is not supported in the WASM runtime`, and the
twins), so this gadget works in `htpl run` and in tests, not in the
browser Playground. In `eval_htpl` the `db` capability is required
(`permission denied: sqlite_open needs 'db'` without it). BLOB
columns read back as arrays of byte numbers; a BLOB can only be
written via a hex literal in the SQL itself (`X'00FF'`), never as a
param. `PRAGMA foreign_keys` is off by default, as in SQLite
itself.

## Usage example

```html
<htpl>
  <import src="gadgets/sqlite/gadget.htpl" as="sqlite" />
  <var name="db" value="sqlite.open(':memory:')" />
  <var name="c" value="sqlite.exec(db, 'CREATE TABLE users (id INTEGER PRIMARY KEY, email TEXT UNIQUE, active INTEGER)', [])" />
  <var name="i1" value="sqlite.insert(db, 'users', {email: 'asha@example.com', active: true})" />
  <var name="i2" value="sqlite.insert(db, 'users', {email: 'ben@example.com', active: false})" />
  <var name="row" value="sqlite.query_one(db, 'SELECT email FROM users WHERE id = ?', [1])" />
  <print>{{row.email}}</print>
  <var name="n" value="sqlite.count(db, 'users')" />
  <print>{{n}}</print>
  <var name="closed" value="sqlite.close(db)" />
</htpl>
```

Output:

```text
asha@example.com
2
```

## Ownership

Every function takes its arguments once and never reuses a moved
value; the builtins borrow, and a handle (a number) is Copy. Like
every gadget, do not pass the same string/array/object variable to
two user-function calls: pass a fresh literal, or a field read,
each time.

## License

MITNC-1.0. See [LICENSE](LICENSE).
