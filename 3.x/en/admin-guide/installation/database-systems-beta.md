# Database systems (SQLite, PostgreSQL, SQL Server and Oracle, beta) **v3.1**

Chamilo is developed and supported on MySQL and MariaDB. The installation wizard also offers four **experimental** systems (SQLite, PostgreSQL, SQL Server and Oracle), so that fresh installations can be tried on them. Only the systems whose PHP extension is loaded on the server are offered (see [SQL Server and Oracle](#sql-server-and-oracle-beta) for what they need):

| System | Status | PHP extension (Debian/Ubuntu package) |
|---|---|---|
| MySQL / MariaDB | supported, default | `pdo_mysql` (`php-mysql`) |
| SQLite (beta) | experimental | `pdo_sqlite` (`php-sqlite3`) |
| PostgreSQL (beta) | experimental | `pdo_pgsql` (`php-pgsql`) |
| SQL Server (beta) | experimental | `pdo_sqlsrv` (PECL, with the Microsoft ODBC Driver 18 for SQL Server) |
| Oracle (beta) | experimental | `oci8` (PECL, with Oracle Instant Client) |

> Support for SQLite, PostgreSQL, SQL Server and Oracle is experimental: do not use it in production. Upgrades from earlier versions are only available on MySQL/MariaDB, and **the plugins are not supported on the experimental systems**.

## Choosing the system

Step 2 of the wizard (Requirements) lists the **PHP extensions for the database** in their own group, under a separator: one per system (MySQL / MariaDB, PostgreSQL, SQL Server, Oracle and SQLite). A missing extension is only a warning, **but at least one of them must be available**: if none is, the wizard shows an error and does not let you go on.

In step 4 (Database settings), pick the system in the **Database system** list. The list only offers the systems whose PHP extension is loaded on the server.

* **MySQL / MariaDB**: host, port, user, password and database name, as before.
* **SQLite (beta)**: no server. Give the path of the database file, relative to the Chamilo directory. It must be inside the `var/` directory (an absolute path is accepted if it is inside `var/` too; default `var/data/chamilo.sqlite`), is created if it does not exist, and must not already contain an installed Chamilo. The web server must be able to write in that directory. Move the file out of the project after installing: see [Hardening the SQLite file](#hardening-the-sqlite-file).
* **PostgreSQL (beta)**: host, port (default 5432), user, password and database name. The database is created when the user has the `CREATEDB` privilege; otherwise create it beforehand and enter its name. The `citext` extension must be available (see [Case-insensitive text](#case-insensitive-text-postgresql-and-sqlite)).
* **SQL Server (beta)**: host, port (default 1433), user, password and database name. The database is created when the user is allowed to; otherwise create it beforehand. Tick **Trust the server certificate** when the server signs its own certificate (the default of the container images): the ODBC Driver 18 refuses such a connection otherwise. The database **must be empty**.
* **Oracle (beta)**: host, port (default 1521), user, password and the **service name** (for example `FREEPDB1`). Oracle has no `CREATE DATABASE` for a web application: the user is the owner of the schema, and both the user and the service must exist beforehand. The schema **must be empty**.

SQL Server and Oracle are never emptied by the wizard: if the database already has tables, the installation stops and nothing is erased (the other systems keep dropping what an earlier installation left, as before).

Changing the system switches the port to the default of the new system (3306, 5432, 1433 or 1521) if you had not changed it. Press **Check database connection**. A missing PHP extension is reported there, with what to install; restart the web server after installing it.

## What the wizard writes

MySQL/MariaDB keeps the `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER` and `DATABASE_PASSWORD` variables of `.env`. For the other systems the wizard also writes a `DATABASE_URL` line, which takes precedence:

```
DATABASE_URL='sqlite:////var/www/chamilo/var/data/chamilo.sqlite'
DATABASE_URL='postgresql://user:password@127.0.0.1:5432/chamilo?serverVersion=16&charset=utf8'
DATABASE_URL='pdo-sqlsrv://user:password@127.0.0.1:1433/chamilo?trustServerCertificate=1'
DATABASE_URL='oci8://user:password@127.0.0.1:1521/FREEPDB1?service=true&charset=AL32UTF8'
```

The user and password are URL-encoded. For PostgreSQL the `serverVersion` is the major version detected on the server (for example `16`). `trustServerCertificate=1` is written only when the box was ticked. The schema of a new installation on these systems is created from the entities, and all migrations are recorded as executed: the migration files are written for MySQL/MariaDB and are not run on them.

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

## SQL Server and Oracle (beta)

These two systems are beta. The web installer offers them for a **new installation only** (when their PHP extension is loaded, see [Choosing the system](#choosing-the-system)): there is no migration path from an existing MySQL/MariaDB installation, and an upgrade is only possible on MySQL/MariaDB. As on the other beta systems, the migration files are written for MySQL/MariaDB and are not run on them.

Both PHP extensions come from PECL and need a vendor library, which is why no distribution package exists:

* **SQL Server**: install the Microsoft ODBC Driver 18 for SQL Server, then the `sqlsrv` and `pdo_sqlsrv` extensions (`pecl install pdo_sqlsrv`), and enable `pdo_sqlsrv`.
* **Oracle**: install Oracle Instant Client (the Basic package, and the SDK to build the extension), then `pecl install oci8`, and enable `oci8`. Storing the sessions in the database (`SESSION_STORED_IN_DB=true`) also needs `pdo_oci`, which is built from the PHP sources; it is not needed otherwise.

Restart the web server after enabling an extension, and the requirements step will show it as available.

Creating the schema takes much longer on Oracle than on the other systems (several minutes against less than a minute on SQL Server): the last step of the wizard stays on "Please wait, this could take a while..." until it ends.

An administrator who writes the connection by hand can still do so: Chamilo reads the system from the scheme of `DATABASE_URL` (see [How `DATABASE_URL` is read](#how-database_url-is-read)); the Doctrine DBAL documentation describes the URL format of each driver. What was checked in the code:

* **SQL Server**: the scheme `pdo-sqlsrv://` (or `mssql://`) selects the `pdo_sqlsrv` driver, for example `pdo-sqlsrv://user:password@host:1433/chamilo`. Add `?trustServerCertificate=1` to trust a self-signed certificate.
* **Oracle**: the scheme `oci8://` selects the `oci8` driver. With a host, DBAL reads the database name as an Oracle SID unless the `service` parameter is set; to connect to a service name, add it to the URL, for example `oci8://user:password@host:1521/FREEPDB1?service=true`. The wizard writes these two forms, and both were used to install and run a portal.

### SQL Server

* **Tested on** SQL Server 2022 (Developer edition), with the PHP driver `pdo_sqlsrv` and the Microsoft ODBC Driver 18 for SQL Server. Driver 18 encrypts the connection by default: with a self-signed certificate, the `TrustServerCertificate` option is needed. Chamilo's own test setup sets it in `config/packages/` under `doctrine.dbal.options` (`TrustServerCertificate: 'yes'`). Prefer a certificate your servers trust in production.
* **Delete cascades are emulated.** SQL Server refuses a foreign key that may cause cycles or multiple cascade paths, and the platform has more of them than it accepts. Chamilo therefore declares those keys without a cascade action and creates `INSTEAD OF DELETE` triggers that remove (or set to NULL) the child rows, as `ON DELETE CASCADE` and `ON DELETE SET NULL` do elsewhere.
* **The triggers are written when the schema is created.** A table, or a foreign key, added later to an installation that already exists does not get its trigger automatically: it has to be written by hand (the docblock of `SqlServerCascadeTriggers` explains how). Keep this in mind for custom tables and for upgrades that add tables.
* **Reserved table names.** The tables `user` and `session` are quoted by Chamilo before the SQL reaches the server, including in the raw SQL of the legacy pages.

### Oracle

* **Oracle Database 12.2 or later is required.** Identifiers can have 128 bytes from 12.2; Chamilo's Oracle platform reports that limit. Older versions (30-byte identifiers) do not work.
* **Tested on** Oracle AI Database 26ai Free, with the PHP extension `oci8` built against Oracle Instant Client.
* **Empty strings are NULL.** Oracle stores an empty string as NULL. Chamilo reads a NULL back from a text column as an empty string, so the two are treated alike on this system.
* **Session settings.** Chamilo sets the Oracle session up to behave like MySQL (ISO date formats, `.` as decimal separator, comparisons and `LIKE` that ignore case and accents).

### Limits of SQL Server and Oracle

* Only the GET pages of the platform and the project's own automated test suite have been exercised. Not every write path has been tested.
* The raw SQL of the legacy pages (written for MySQL/MariaDB) is rewritten on the fly. A custom plugin that carries its own raw MySQL SQL may fail on these systems.
* Some reports use features that are not available on SQL Server: for example, the distinct, ordered list of values (`GROUP_CONCAT(DISTINCT ...)`) has no equivalent there, because `STRING_AGG()` has no `DISTINCT`, and Chamilo refuses to emulate it rather than return duplicates.

## Plugins

The installers of all the plugins create their tables with the same portable schema code, so plugins can be installed and uninstalled on PostgreSQL and SQLite too (the MySQL/MariaDB tables are unchanged). The plugin tests on PostgreSQL are not complete yet: treat plugins as beta as well. **On SQL Server and Oracle the plugins are not supported yet.**

## Other limits

* SQLite accepts one writer at a time: use it to try Chamilo, not for a platform with concurrent users.
* PostgreSQL, SQLite, SQL Server and Oracle are only for new installations.

## Differences in the schema on SQLite and PostgreSQL

The schema is generated from the entities, which were written for MySQL/MariaDB. On MySQL/MariaDB nothing changes (the generated DDL is the one every existing installation and migration relies on). On SQLite and PostgreSQL Chamilo adapts the generated schema:

* Explicit index names are prefixed with `idx_` and the table name (for example `idx_c_lp_session_id`), because on these systems the index names are shared by the whole database, and with the table names on PostgreSQL, whereas the entities reuse the same names on many tables. Names are shortened with a hash when they exceed the identifier limit (63 characters on PostgreSQL). Index names generated by Doctrine (`IDX_...`, `UNIQ_...`) are left as they are.
* The columns declared with MySQL-specific SQL become portable ones: `resource_node.title` is a `TEXT` column, and the creation and modification dates of survey answers (`c_survey_answer`) default to the current time.
* On PostgreSQL, boolean columns are stored as small integers (0/1) and JSON columns as text; their defaults are written as numbers.
* Limitation: on these systems `c_survey_answer.updated_at` is not refreshed automatically by the database when a row is updated (MySQL does it through `ON UPDATE CURRENT_TIMESTAMP`).
