# SSO Configuration

This page covers topics that apply across authentication methods.

## Multiple providers

You can enable more than one authentication method at the same time. Each enabled provider shows its own button on the login page alongside the standard username/password form. Users choose their preferred method.

Keep the standard form enabled so platform administrators can always log in, even if an external provider is misconfigured.

## A login page for one method **v3.1**

You can give an authentication method its own page with the `route` option in `config/authentication.yaml`. That page shows the home page with only this method: a page for an OAuth2 provider or CAS shows only its button, without the username/password form. The method then no longer appears on the standard login page, which keeps the other methods.

For example, to offer Azure sign-in to managers on `https://campus.example.com/gestionnaire` only:

```yaml
            oauth2:
                azure:
                    enabled: true
                    title: 'Azure'
                    route: 'gestionnaire'
```

* The option exists for every OAuth2 provider, `cas` and `ldap`. On an LDAP page the form signs in through LDAP only.
* The route is a single path segment of letters, digits, `-` and `_`. Leading and trailing slashes are ignored.
* Choose a path that no page of the platform uses, such as `login` or `courses`: the existing page wins and the method page never appears.
* When two methods declare the same route, the first one in the file keeps it.
* `force_as_login_method` and `force_redirect` are ignored for a method that has a route, since the standard login page no longer offers it.
* Leave `route` empty, or remove it, to keep the method on the standard login page.
* Clear the cache after changing `config/authentication.yaml`.

### A separate page for local accounts

The local username/password form can have its own page too, in a `platform` section. The standard login page then shows only the other methods. For example, to keep the home page for Azure sign-in and let local accounts sign in on `https://campus.example.com/interimaire`:

```yaml
        default:
            platform:
                route: 'interimaire'
            oauth2:
                azure:
                    enabled: true
                    title: 'Azure'
                    route: ''
```

* The same rules apply as for the other methods. The local form keeps its route even if another method declares the same one.
* The LDAP option of the form disappears with it, from both pages. With LDAP enabled, give LDAP its own route, or set its `force_as_login_method` to show the LDAP form on the standard page.
* When the session of a local account expires on another page, the user is sent to the standard login page, which no longer shows the form: they sign in again from the local page.
* Only the display changes: the platform still accepts a username and password sent from any page.

## Authentication priority

When multiple methods are active, the system checks credentials in this order:

1. LDAP (if `force_as_login_method` is set)
2. OAuth2 providers (in the order they appear in `authentication.yaml`)
3. Internal Chamilo database

## JWT tokens for API access

Chamilo uses JWT (JSON Web Tokens) for its REST API. Token lifetime and refresh behaviour are configured in `config/packages/lexik_jwt_authentication.yaml`. This is separate from the SSO login flow and applies to API clients only.

## Troubleshooting

### Login button does not appear after configuration

The cache must be cleared after every change to `authentication.yaml`:

```bash
php bin/console cache:clear && php bin/console cache:warmup
```

### Users cannot log in via SSO

* **Redirect URI mismatch** — The URI registered in your identity provider must exactly match `https://your-chamilo-url/connect/<provider>/check`.
* **Clock drift** — SSO tokens are time-sensitive. Ensure your server clock is synchronized (NTP).
* **SSL certificate** — Chamilo must trust the identity provider's certificate. Check for self-signed certificate issues.
* **Logs** — Review `var/log/` and your identity provider's logs for specific error messages.

### Users are created with the wrong role

Check the role mapping configuration for the provider. New users default to the student role unless a group or attribute mapping promotes them.

### Users exist in the provider but cannot access Chamilo

* If `allow_create_new_users` is false, the user must already have a Chamilo account whose email or username matches the provider's data.
* Check that the user is not deactivated in Chamilo.
* For Azure, review `existing_user_verification_order` to understand how Chamilo matches incoming users to existing accounts.
