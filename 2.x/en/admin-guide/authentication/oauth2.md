# OAuth2

OAuth2 authentication is configured in `config/authentication.yaml`. Chamilo includes built-in support for Azure AD, Keycloak, Facebook, and any generic OAuth2-compliant provider.

## Secure your identity provider setup

> **Warning:** Chamilo 2.0 recognises a user who signs in through an external provider by the details that provider sends, mainly the email address. If users can choose or change that detail at the provider, they may be able to sign in to someone else's Chamilo account. Configure every provider so that users cannot pick or change the identifier Chamilo uses to recognise them.

Before you enable any OAuth2 provider:

* **Use a provider your organisation controls**, where you decide who has an account.
* **Keycloak:** disable user self-registration in the realm, and do not let users edit their email address. Make sure Keycloak verifies email addresses: Chamilo only links a login to an existing account when Keycloak marks the email as verified.
* **Generic OAuth2:** the provider must send the `email_verified` claim, set to true only for addresses it has verified. Chamilo only links a login to an existing account by a verified email, never by username.
* **Azure Entra ID:** register a single-tenant application and set `tenant` to your directory (tenant) ID. `common`, `organizations` and `consumers` are refused. See [Azure Entra ID](azure-entra-id.md).
* **Facebook and other public providers:** anyone can create an account there. Do not use them for accounts with privileges, such as administrators, session administrators and teachers. Facebook only signs in accounts already linked to Facebook, or creates new ones.
* **Keep Chamilo 2.0 up to date** with the latest 2.0 release.
* **Prefer Chamilo 3.0 or later** for external authentication. It binds each account to the provider's fixed user ID instead of its email or username.

### After updating Chamilo 2.0

Chamilo 2.0 releases after 2.0.4 apply these rules: no matching by username, email matching only when the provider marks the email as verified, and a required single tenant for Azure. Some users who could sign in before may be refused:

* users who were linked to their account by username;
* users whose email in Chamilo differs from the one at the provider, or is not verified there.

An administrator must correct their email in **Administration > Users** so that it matches the verified email at the provider. Do this before you update, if you can.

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
| `force_as_login_method` | Disable other methods and force this one |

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
        allow_create_new_users: true
```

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
        graph_api_version: "v20.0"
        allow_create_new_users: true
```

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

## Step 3 — Clear cache and test

```bash
php bin/console cache:clear && php bin/console cache:warmup
```

Log out of Chamilo. The configured provider's button should appear on the login page. Test with a dedicated account before rolling out to all users.

## Tips

* Keep the standard login form enabled so administrators can always log in if OAuth2 has issues.
* Role assignment defaults to student; use group mapping (Azure) to promote users to teacher or admin roles automatically — see [Azure Entra ID](azure-entra-id.md) for details on that and on matching incoming users to existing accounts.
