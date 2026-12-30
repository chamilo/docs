# OAuth2

OAuth2 authentication is configured in `config/authentication.yaml`. Chamilo includes built-in support for Azure AD, Keycloak, Facebook, and any generic OAuth2-compliant provider.

## Step 1 — Register Chamilo in your identity provider

Create an application in your provider's admin panel and set the **redirect URI** to:

```
https://your-chamilo-url/connect/<provider>/check
```

Where `<provider>` is `azure`, `keycloak`, `facebook`, or the name you give a generic provider. Note the **Client ID** and **Client Secret**.

## Step 2 — Configure authentication.yaml

Enable the provider and supply its credentials. All providers share these common keys:

| Key | Description |
|-----|-------------|
| `enabled` | `true` to activate |
| `title` | Label shown on the login button |
| `client_id` | From your identity provider |
| `client_secret` | From your identity provider |
| `allow_create_new_users` | Auto-create a Chamilo account on first login |
| `allow_update_user_info` | Sync user data on each login |
| `force_as_login_method` | Hide the other methods, and show this provider's button alone |
| `force_redirect` | Send an anonymous visitor to this provider automatically, with no button to click |
| `skip_force_redirect_in` | List of URL fragments that `force_redirect` leaves alone |

### Azure AD (Microsoft Entra ID)

Azure has its own dedicated page covering app registration, group-based role mapping, certificate authentication, and the account-provisioning sync commands — see [Azure Entra ID](azure-entra-id.md).

### Keycloak

```yaml
authentication:
  1:
    oauth2:
      keycloak:
        enabled: true
        title: "Sign in with Keycloak"
        client_id: "<client-id>"
        client_secret: "<client-secret>"
        auth_server_url: "https://keycloak.yourorg.com"
        realm: "your-realm"
```

`version` is optional: the version of your Keycloak server, such as `"25.0.2"`. The default is `20.0.0` (from v3.1), which also works with later versions. Do not set a version lower than `20.0.0` for a later server: Chamilo would not request the `openid` scope, and the login would fail.

Keycloak ignores `allow_create_new_users` and `allow_update_user_info`. The first login of a person who has no account always creates one, with the student role. Each login updates the name, the e-mail and the username, but never the role of an existing account (from v3.1).

A new account needs an e-mail address: if Keycloak does not return one, the login stops with a message. An account that is already linked to the Keycloak user can still log in, and keeps its current e-mail. (from v3.1)

### Facebook

```yaml
authentication:
  1:
    oauth2:
      facebook:
        enabled: true
        title: "Sign in with Facebook"
        client_id: "<app-id>"
        client_secret: "<app-secret>"
        graph_api_version: "v27.0"
```

`graph_api_version` is optional; the default is `v27.0` (from v3.1). Meta retires each version of the Graph API after about two years. If your `authentication.yaml` sets a retired version such as `v20.0`, remove the key or change it to a [version that Meta still supports](https://developers.facebook.com/docs/graph-api/changelog/).

Facebook ignores `allow_create_new_users` and `allow_update_user_info`. The first login of a person who has no account always creates one, with the student role. Each login updates the name, the e-mail and the username, but never the role of an existing account (from v3.1).

A new account needs an e-mail address. If the person does not share it with the app, or has none in their Facebook account, the login stops with a message. An account that is already linked to the Facebook user can still log in, and keeps its current e-mail and username. (from v3.1)

### Generic OAuth2

Use this for Google, GitLab, or any OAuth2-compliant provider:

```yaml
authentication:
  1:
    oauth2:
      myprovider:
        enabled: true
        title: "Sign in with MyProvider"
        client_id: "<client-id>"
        client_secret: "<client-secret>"
        urlAuthorize: "https://provider.example.com/oauth/authorize"
        urlAccessToken: "https://provider.example.com/oauth/token"
        urlResourceOwnerDetails: "https://provider.example.com/api/user"
        scopes: ["openid", "email", "profile"]
        allow_create_new_users: true
```

Field mapping (how provider attributes map to Chamilo's `firstname`, `lastname`, `email`, etc.) and role mapping are also configurable. See the [wiki](https://github.com/chamilo/chamilo-lms/wiki/External-Authentication-configuration) for the full list of mapping keys.

## Optional — Send every visitor to the provider automatically

Two keys control how much of the login page a visitor still sees. They are independent, and they answer different needs:

| Key | What the visitor sees |
|-----|-----------------------|
| `force_as_login_method: true` | The login page, reduced to this provider's button. The visitor clicks it. |
| `force_redirect: true` | No login page at all. The browser goes to the provider on its own. |

Use `force_redirect` when the identity provider owns every account, and the local login form has no purpose:

```yaml
authentication:
  1:
    oauth2:
      keycloak:
        enabled: true
        title: "Sign in with Keycloak"
        force_redirect: true
        skip_force_redirect_in: ['/catalogue']
```

Only one provider can force the redirect. If several declare it, the first enabled one wins. LDAP cannot declare it, because it authenticates through the local form.

The redirect applies to a page the browser displays, and to nothing else. These requests always stay where they are:

* An API, SCIM, MCP or XHR call, which cannot follow a handshake meant for a browser.
* An image, a stylesheet or a file download.
* Any write (POST, PUT, DELETE), because a browser replays a redirected write as a GET and drops the body.
* The provider handshake itself (`/connect/...`) and `/logout`, which would otherwise build an endless loop.
* A visitor who already has a session, including the anonymous account of a public course.

Add a URL fragment to `skip_force_redirect_in` for each public area that must stay open, such as a course catalogue.

### The escape hatch

An unreachable provider would lock every account out, the local administrator included. Append `skipForcedRedirect=1` to any URL to reach the local login form anyway:

```
https://your-chamilo-url/login?skipForcedRedirect=1
```

The choice stays in the session, so the pages that follow keep showing the form. It also cancels `force_as_login_method` for that session, which puts every login method back on the page. To give the platform back to the provider, use `?skipForcedRedirect=0`, or close the browser session.

The parameter belongs to `force_redirect` alone. While no provider declares that key, the parameter does nothing at all, and `force_as_login_method` keeps its single button.

Keep this URL with your recovery notes. Test it before you enable `force_redirect` in production.

## Step 3 — Clear cache and test

```bash
php bin/console cache:clear && php bin/console cache:warmup
```

Log out of Chamilo. The configured provider's button should appear on the login page. Test with a dedicated account before rolling out to all users.

## Linking logins to existing accounts

Chamilo links a provider login to a Chamilo account by the provider's permanent user id, not by the username or the e-mail. It stores that id in a user extra field:

| Provider | Extra field | Provider id |
|---|---|---|
| Keycloak | `keycloak_id` | `sub` claim |
| Facebook | `facebook_id` | Facebook user id |
| Generic OAuth2 | `oauth2_id` | value at `responseResourceOwnerId` |
| Azure / Entra ID | `azure_uid` | Entra object id |

The first login of a new person creates the account (when provisioning is enabled) and stores the id.

A login reaches an account that already exists only in one of these cases:

* The account holds the same provider id.
* The account is enrolled in that provider (Administration > Users > Edit > Authentication methods) and holds no provider id yet. The first login then stores the id.

For the generic provider, `allow_existing_user_match_by_username: true` also links an account that is not enrolled, if it belongs to the current access URL, has no password login (`platform`) and no `oauth2_id`. The login then enrolls the account in the provider on that URL. Enable it only when the provider's usernames are trusted.

For Facebook, the e-mail finds the account. An empty e-mail finds no account. If several accounts share the e-mail, only the one enrolled in Facebook is linked; if more than one is enrolled, the login fails.

A login never adds a provider to an account that is not enrolled in it, nor an account to an access URL: on a multi-URL platform, the account must belong to the URL and be enrolled in the provider on that URL. If the username or e-mail of the login belongs to an account that cannot be linked, the login fails with "This account is not linked to this login method", and the account is not changed.

If the username changes at the provider and the new username belongs to another account, the linked account keeps its current username.

The same applies to LDAP logins: an existing account is never added to the current access URL.

### Storing the ids of existing accounts

To link accounts before their first login, export the ids from the provider and run:

```bash
php bin/console chamilo:oauth2:bind-subject-ids keycloak users.csv --dry-run
php bin/console chamilo:oauth2:bind-subject-ids keycloak users.csv
```

The provider is `keycloak`, `facebook` or `generic`. The CSV file has no header and one `username,provider id` row per account. The command never changes an account that already holds another id, nor an id that already belongs to another account: it lists them for a manual decision.

For Azure, use `php bin/console app:azure-backfill-user-uid`, which reads the directory through Microsoft Graph.

## Login records **v3.1**

A login through any OAuth2 provider updates the last login date and the login history, as a password login does. If the user must enter a 2FA code, Chamilo records the login only after the correct code.

The [`prevent_multiple_simultaneous_login`](../platform-settings/security-settings.md) setting also applies to these logins.

## Tips

* Keep the standard login form enabled so administrators can always log in if OAuth2 has issues. If you set `force_redirect`, learn the `?skipForcedRedirect=1` URL instead: it is the only way back to that form.
* Role assignment defaults to student; use group mapping (Azure) to promote users to teacher or admin roles automatically — see [Azure Entra ID](azure-entra-id.md) for details on that and on matching incoming users to existing accounts.
