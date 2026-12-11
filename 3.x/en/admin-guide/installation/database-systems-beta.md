# Database systems (SQLite and PostgreSQL, beta)

Chamilo is developed and supported on MySQL and MariaDB. The installation wizard also offers two **experimental** systems, so that fresh installations can be tried on them:

| System | Status | PHP extension (Debian/Ubuntu package) |
|---|---|---|
| MySQL / MariaDB | supported, default | `pdo_mysql` (`php-mysql`) |
| SQLite (beta) | experimental | `pdo_sqlite` (`php-sqlite3`) |
| PostgreSQL (beta) | experimental | `pdo_pgsql` (`php-pgsql`) |

> Support for SQLite and PostgreSQL is experimental: do not use it in production. Upgrades from earlier versions are only available on MySQL/MariaDB.

## Choosing the system

In step 4 of the wizard (Database settings), pick the system in the **Database system** list.

* **MySQL / MariaDB**: host, port, user, password and database name, as before.
* **SQLite (beta)**: no server. Give the path of the database file, relative to the Chamilo directory. It must be inside the `var/` directory (an absolute path is accepted if it is inside `var/` too; default `var/data/chamilo.sqlite`), is created if it does not exist, and must not already contain an installed Chamilo. The web server must be able to write in that directory. Move the file out of the project after installing: see [Hardening the SQLite file](#hardening-the-sqlite-file).
* **PostgreSQL (beta)**: host, port (default 5432), user, password and database name. The database is created when the user has the `CREATEDB` privilege; otherwise create it beforehand and enter its name. The `citext` extension must be available (see [Case-insensitive text](#case-insensitive-text-postgresql-and-sqlite)).

Changing the system to PostgreSQL switches the port from 3306 to 5432 (and back) if you had not changed it. Press **Check database connection**. A missing PHP extension is reported there, with the package to install; restart the web server after installing it. The requirements step (step 2) also lists the SQLite and PostgreSQL extensions, as warnings only.

## What the wizard writes

MySQL/MariaDB keeps the `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER` and `DATABASE_PASSWORD` variables of `.env`. For SQLite and PostgreSQL the wizard also writes a `DATABASE_URL` line, which takes precedence:

```
DATABASE_URL='sqlite:////var/www/chamilo/var/data/chamilo.sqlite'
DATABASE_URL='postgresql://user:password@127.0.0.1:5432/chamilo?serverVersion=16&charset=utf8'
```

The user and password are URL-encoded. For PostgreSQL the `serverVersion` is the major version detected on the server (for example `16`). The schema of a new SQLite or PostgreSQL installation is created from the entities, and all migrations are recorded as executed: the migration files are written for MySQL/MariaDB and are not run on these systems.

## How `DATABASE_URL` is read

`DATABASE_URL` is optional. When it is absent or empty, Chamilo connects to MySQL/MariaDB exactly as before, from the `DATABASE_*` variables and `DATABASE_SERVER_VERSION`. When it is set, it wins over those variables: the system (`mysql://`, `postgresql://`, `sqlite:///`), the host or file and the server version come from the URL. The MySQL-only connection settings (the MySQL PDO options, the `utf8mb4` charset and table options) are applied only when the URL, or its absence, selects MySQL/MariaDB.

A `.env` written for SQLite does not need working `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER` and `DATABASE_PASSWORD` values, but the variables must still exist (they can be empty).

Database-stored sessions (`SESSION_STORED_IN_DB=true`) follow the same rule: the `php_session` table is created and used on the system the URL points to.

## Case-insensitive text (PostgreSQL and SQLite)

MySQL and MariaDB compare text with the `utf8mb4_unicode_ci` collation: `Admin` and `admin` are the same user name, a search for `smith` finds `Smith`, and a unique index refuses `Smith` next to `smith`. PostgreSQL and SQLite are case-sensitive by default, which would allow two accounts `Admin` and `admin`. Chamilo therefore reproduces the MySQL behaviour on them:

* **PostgreSQL: the `citext` extension is required.** The installer runs `CREATE EXTENSION IF NOT EXISTS citext` in the new database. The extension is *trusted* since PostgreSQL 13, so the owner of the database can create it; on older servers, or if the extension files are missing (on some systems they are in the `postgresql-contrib` package), the wizard stops with the message "The citext extension is required: ask your database administrator to run CREATE EXTENSION citext in the database". Create the extension beforehand as a database administrator if needed:

  ```sql
  CREATE EXTENSION IF NOT EXISTS citext;
  ```

  The columns that identify an account or a course use the `CITEXT` type: `user.username`, `user.username_canonical`, `user.email`, `user.email_canonical`, `user.official_code`, `course.code`, `course.visual_code`, `course_category.code`, `course_request.code`, `session.title`, `extra_field.variable` and `access_url.url`. Equality, `LIKE` and unique indexes ignore the case on them (the login `ADMIN` opens the account `admin`).
* **`LIKE` is case-insensitive on PostgreSQL.** Chamilo writes every `LIKE` (and `NOT LIKE`) as `ILIKE` (`NOT ILIKE`) before it reaches the server, in the SQL of the application and of the plugins alike, so every search ignores the case, as on MySQL/MariaDB.
* **SQLite:** the same columns are declared `COLLATE NOCASE`, so equality and unique indexes ignore the case. This only covers the ASCII letters (`A-Z`): `É` and `é` remain different, and so are the `LIKE` comparisons of SQLite on non-ASCII text.
* **Accents:** `utf8mb4_unicode_ci` also ignores accents (`e` equals `é`, `José` is found with `jose`). `citext` and `NOCASE` do **not**: only the case is ignored. A search for `jose` does not find `José` on PostgreSQL or SQLite. (The `unaccent` extension of PostgreSQL could be added later; it is not used.)
* Nothing changes on MySQL/MariaDB: the generated schema is identical.

## Hardening the SQLite file

The wizard only accepts a database file inside the `var/` directory (default `var/data/chamilo.sqlite`). This is deliberate: the wizard runs without authentication, so it must not be able to create a file anywhere on the server. The file is not served over HTTP (the web root is `public/`), but `var/` is the directory the web server may write to, and the database holds everything, including the password hashes. After installing, move it to a directory of its own outside the Chamilo directory:

1. Create the directory and give it to the web server user only. SQLite needs write access to the *directory*, not only to the file, because it creates temporary journal files (`-journal`, `-wal`, `-shm`) next to the database:

   ```bash
   sudo mkdir -p /var/lib/chamilo
   sudo chown www-data:www-data /var/lib/chamilo
   sudo chmod 700 /var/lib/chamilo
   ```

   Replace `www-data` with the user your web server or PHP-FPM pool runs as.
2. Stop the web server, so that nobody writes to the database during the move, then move the file and every file next to it:

   ```bash
   sudo mv /var/www/chamilo/var/data/chamilo.sqlite* /var/lib/chamilo/
   sudo chmod 600 /var/lib/chamilo/chamilo.sqlite
   ```
3. Edit the `DATABASE_URL` line of `.env` (or wherever you set it: `SetEnv` in the virtual host, a PHP-FPM `env[]` or a systemd unit) to use the absolute path. The URL starts with `sqlite:///` followed by the path, which begins with its own slash, hence four slashes:

   ```
   DATABASE_URL='sqlite:////var/lib/chamilo/chamilo.sqlite'
   ```
4. Clear the application cache and restart the web server. If PHP uses `open_basedir`, add the new directory to it.
5. Check that the platform works, then make sure no copy of the database remains in `var/data/`.

Back the file up as carefully as a database dump. Copy it while the web server is stopped, or use `sqlite3 chamilo.sqlite ".backup backup.sqlite"`: a plain copy of a database that is being written to can be inconsistent.

The same advice is in the security hardening guide shipped with Chamilo (`public/documentation/security.html`, section "Placing the SQLite database file (beta)").

## Plugins

The installers of all the plugins create their tables with the same portable schema code, so plugins can be installed and uninstalled on PostgreSQL and SQLite too (the MySQL/MariaDB tables are unchanged). The plugin tests on PostgreSQL are not complete yet: treat plugins as beta as well.

## Other limits

* SQLite accepts one writer at a time: use it to try Chamilo, not for a platform with concurrent users.
* PostgreSQL and SQLite are only for new installations.

## Differences in the schema on SQLite and PostgreSQL

The schema is generated from the entities, which were written for MySQL/MariaDB. On MySQL/MariaDB nothing changes (the generated DDL is the one every existing installation and migration relies on). On SQLite and PostgreSQL Chamilo adapts the generated schema:

* Explicit index names are prefixed with `idx_` and the table name (for example `idx_c_lp_session_id`), because on these systems the index names are shared by the whole database, and with the table names on PostgreSQL, whereas the entities reuse the same names on many tables. Names are shortened with a hash when they exceed the identifier limit (63 characters on PostgreSQL). Index names generated by Doctrine (`IDX_...`, `UNIQ_...`) are left as they are.
* The columns declared with MySQL-specific SQL become portable ones: `resource_node.title` is a `TEXT` column, and the creation and modification dates of survey answers (`c_survey_answer`) default to the current time.
* On PostgreSQL, boolean columns are stored as small integers (0/1) and JSON columns as text; their defaults are written as numbers.
* Limitation: on these systems `c_survey_answer.updated_at` is not refreshed automatically by the database when a row is updated (MySQL does it through `ON UPDATE CURRENT_TIMESTAMP`).
