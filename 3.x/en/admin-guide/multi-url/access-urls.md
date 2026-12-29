# Access URLs

Access URLs allow a single Chamilo installation to serve multiple separate portals.

This tool is also reachable from the administration dashboard's [Platform](../platform/README.md) block, as **Configure multiple access URL**.


## Use Cases

* **Multi-tenant deployments** — Host separate training portals for different organizations on a single server
* **Departmental portals** — Give each department its own branded portal (e.g., `hr.training.company.com`, `it.training.company.com`)
* **Regional portals** — Separate portals for different regions or languages

## How It Works

Each access URL is a separate entry point to the same Chamilo installation:

* Users can be assigned to one or more access URLs
* Courses and sessions belong to specific access URLs
* Platform settings can be customized per access URL
* Branding and themes can differ per URL
* Users on one portal cannot see users or courses on another (unless explicitly shared)

## Configuration

### Enabling Multi-URL

Multi-URL must be enabled in the Chamilo configuration (typically in the environment settings). This is usually done during initial setup.

### Creating an Access URL

1. From the administration panel, navigate to **Access URLs**
2. Click **Add URL**
3. Enter the URL (e.g., `https://portal2.yoursite.com`) and a description
4. Check the **Parent URL**. It starts on the first URL (the administration URL of the multi-URL) and cannot be left empty; pick another URL to nest the new one under it — see [URL Hierarchy](#url-hierarchy) below
5. Check the **Color theme** of the new URL. It starts on the theme of the selected parent URL; changing the parent changes it too, until you pick a theme yourself. Themes are created and edited on the **Colors** page (**Administration > Configuration > Colors**, linked under the field) — see [Color themes](../system/branding/color-themes.md)
6. Save

### Assigning Users and Courses

* **Users** — Assign users to specific access URLs. A user can belong to multiple URLs.
* **Courses** — Assign courses to specific access URLs
* **Sessions** — Assign sessions to specific access URLs

To assign or remove many users at once, open the **Edit users and URLs** page of the multi-URL management and use one of its two CSV buttons:

* **Assign users to URLs from CSV** — Adds each user to the URL given on the same line. Existing assignments are kept.
* **Remove users from URLs with a CSV file** — Removes each user from the URL given on the same line. Only existing assignments are removed, after a confirmation.

The CSV file is comma-separated, with two columns: the username and the URL, for example `jdoe,https://campus.example.com/`. A first line `username,url` is optional. A URL without `http` at the start gets `https://`, and a missing final `/` is added. After the upload, a report gives the result of each line, for example a user or a URL that was not found. Both pages are reserved to global administrators.

Courses work the same way, from the **Edit courses of an URL** page and its two buttons **Assign courses to URLs from CSV** and **Remove courses from URLs with a CSV file**. Their CSV file has two columns: the course code and the URL, for example `MATH101,https://campus.example.com/`, with an optional first line `code,url`. An administrator who manages only part of the URLs can only act on the courses and URLs they manage; the others are reported as not found (from v3.1).

A user created from **Administration > Users > Add a user**, or with **Create new user** on the session admin registration page, gets access to the URL they were created on. If users log in through the **login-only URL**, enable **Give new users access to the login-only URL** (`registration.on_user_creation_automatically_add_access_to_login_only_url`, in **Administration > Settings > Registration**, off by default). New users created from those two pages then also get access to the login-only URL, with the same authentication method they have on their own URL, so they can log in there (from v3.1).

### Per-URL Settings

Each access URL can have its own:

* **Color theme** — Different visual branding
* **Platform name and logo** — Custom identity
* **Settings overrides** — Certain platform settings can be customized per URL

## URL Hierarchy

Access URLs can be organized into a parent/child tree instead of a flat list. When creating or editing a URL, an unrestricted Global Administrator (see [Subtree Administrators](#subtree-administrators) below) can pick any other URL as its **Parent URL**:

![Edit URL dialog with the Parent URL dropdown open, listing the other access URLs available as a parent](../../.gitbook/assets/admin-access-url-parent-select.png)

* The dropdown never offers the URL being edited, or any of its own descendants, as a possible parent — this prevents creating a cycle. The backend re-validates this regardless of what the interface shows.
* Every URL except the first one has a parent. The creation dialog requires one and starts on the first URL. The **login-only URL** is not imposed as parent: the login page redirects to any URL, wherever it sits in the tree (since v3.1; before, every new URL was placed under the login-only URL when one existed).
* The first URL — the only one with no parent — is the **root** of the tree. On an update to v3.1, a migration gives the first URL as parent to every URL that had none, so all the URLs of an installation form a single tree.

Wherever access URLs are listed — the Multi-URL dashboard and the Access URLs management page — the tree is shown through indentation, a parent immediately followed by its own children (siblings sorted alphabetically), instead of a separate "Parent" column:

![Access URLs list showing a root URL with two child URLs, one of which has its own child URL, indented to reflect the hierarchy](../../.gitbook/assets/admin-access-url-hierarchy-list.png)

## Subtree Administrators

The URL hierarchy also determines what a [Global Administrator](../users/user-roles.md) can manage:

* One registered on the **root** URL of a tree is **unrestricted**: they manage every access URL, exactly as before this feature existed.
* One registered only on a **non-root** URL is **scoped**: the Multi-URL and Access URLs pages only show that URL and its descendants, and the logins chart on the Multi-URL dashboard reads "Logins (your URLs)" instead of "Logins (all URLs combined)".

Regardless of scope, the following stay reserved to an **unrestricted** Global Administrator — a scoped administrator cannot perform them even for URLs within their own subtree:

* Creating a new access URL
* Editing an access URL's own URL, description, or parent
* Activating or deactivating an access URL
* Deleting an access URL (the root URL of the whole installation can never be deleted, by anyone)
* Registering themselves into every access URL at once

A scoped administrator can still manage everything *assigned to* the URLs in their subtree — users, courses, sessions, branding, and settings — just not the access URL entries themselves.

### Portal Administrators on a Multi-URL Platform **v3.1**

As soon as a platform has more than one access URL, a **Portal Administrator** (who is not a Global Administrator) only manages the users, courses and sessions of the URLs they are registered on:

* Being registered on the root URL does not give access to the other URLs.
* The URLs below their own are not included.
* Actions reserved to an unrestricted administrator, such as creating or editing access URLs, require a Global Administrator registered on a root URL.

To let someone manage several portals, either register them on each of these URLs or give them the Global Administrator role. On a single-URL platform, nothing changes.

## Keeping Only the Users and Sessions of One URL **v3.1**

To reduce a multi-URL platform to the users and sessions of a single access URL (for example, to move one URL to its own installation), two console commands delete everything that is not attached to that URL. Run them from the Chamilo application root, on a database you have backed up: the deletions cannot be undone.

| Command | Deletes | Keeps |
|---|---|---|
| `chamilo:delete-sessions-outside-access-url` | Every session that is not attached to the URL, sessions attached to no URL included, with their subscriptions, their tracking and the content created inside them | The courses and their base content, and the user accounts |
| `chamilo:delete-users-outside-access-url` | Every account that is not subscribed to the URL, whatever its status and role, administrators included | The accounts given with `--keep-username`, the anonymous user and the fallback user |

Both commands take the URL to keep with `--url`, written as in the Access URLs list (the trailing slash is optional). `--keep-username` can be repeated, once per account to keep; the command stops if one of these usernames does not exist, so that a typo never leaves the account to delete.

Like the [repair commands](../maintenance/repair-commands.md), they are read-only by default. A first run shows how many sessions or accounts would be deleted, with a sample, and lists in full the administrator accounts that would be deleted. Run the command again with `--apply --expected-count=N`, where N is the number reported by the first run:

```bash
php bin/console chamilo:delete-sessions-outside-access-url --url=https://campus.example.com/
php bin/console chamilo:delete-sessions-outside-access-url --url=https://campus.example.com/ --apply --expected-count=433

php bin/console chamilo:delete-users-outside-access-url --url=https://campus.example.com/ \
  --keep-username=admin --keep-username=support
php bin/console chamilo:delete-users-outside-access-url --url=https://campus.example.com/ \
  --keep-username=admin --keep-username=support --apply --expected-count=942
```

* **No course is deleted.** Deleting an account is the same as **Delete permanently** in the user list: the account's resources are handed over to the fallback user. An account that is the only teacher of a course is not deleted; the command lists it at the end.
* **A session can be skipped.** A session that a sequence (prerequisites) depends on is not deleted, and neither is one that is still in the database after the deletion. The command lists them at the end and ends with an error.

## Tips

* **Decide early** — If choosing a multi-URL setup, you should do that at the start of your Chamilo project as it requires leaving the first URL relatively empty of content. Enabling multi-URL afterwards is more challenging (requires manual databases changes).
* **Plan URL structure** — Decide on your URL scheme before creating access URLs, as changing URLs later affects all existing links and bookmarks
* **DNS configuration** — Each access URL must resolve to the same Chamilo server. Configure DNS records accordingly.
* **Global administrator** — Use the Global Administrator role to manage across all access URLs. To delegate management of just one branch instead, register the administrator on a non-root URL — see [Subtree Administrators](#subtree-administrators)
