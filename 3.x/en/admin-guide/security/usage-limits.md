# Rate, Upload and Storage Limits

Chamilo limits how often some actions can be repeated, how large uploaded files can be and how much space they can use. This page lists these limits and says where to change each one.

* **Rate limits** are set in a configuration file.
* **Upload sizes and quotas** are set in PHP, in the platform settings or in the course.

## Rate limits

The defaults are in `config/packages/framework.yaml`, under `framework.rate_limiter`. There is no administration page for them.

Each limit applies to a period that moves with time. For example, "5 per minute" means 5 in the last 60 seconds. When a limit is reached, the action is refused (usually with the HTTP status `429`) until enough time has passed.

### Signing in and accounts

| Limit | Default | Counted per | Name |
|-------|---------|-------------|------|
| Password login attempts against one account (from v3.1). A successful login resets the count. | 20 per 15 minutes | Account, from any address | `login_account` |
| Two-factor codes | 5 per minute | User | `two_factor_challenge` |
| Password changes made by users themselves (from v3.1). A successful change resets the count. | 5 per 15 minutes | User | `user_password_change` |
| Wrong passwords when exporting personal data (from v3.1) | 5 per 15 minutes | User | `personal_data_export_password` |
| Submissions of the registration form (from v3.1) | 30 per 10 minutes | IP address | `registration_attempt` |
| Accounts created through the registration form (from v3.1) | 10 per hour | IP address | `registration_success` |

If many people register from behind the same IP address, for example on a campus network, raise `registration_success`. If your platform is behind a reverse proxy, configure `TRUSTED_PROXIES`, so that the limits count the address of each visitor and not the address of the proxy.

A second protection against password guessing is set in `config/packages/security.yaml` (`login_throttling`): 5 attempts per minute on the web login and 10 per minute on the API, for the same username from the same IP address. One IP address can make at most five times that number of attempts across all usernames.

You can also lock accounts after repeated failures with the settings [`login_max_attempt_before_blocking_account` and `captcha_number_mistakes_to_block_account`](../platform-settings/security-settings.md).

### Messages, invitations and uploads

| Limit | Default | Counted per | Name |
|-------|---------|-------------|------|
| Friend requests, invitations and social network messages (from v3.1). Administrators are not limited. | 60 per hour | Sender | `social_contact` |
| Survey invitations sent to external e-mail addresses (from v3.1) | 100 addresses per hour | Sender | `survey_external_invitations` |
| Files sent to `/api/resource_files`, such as message attachments (from v3.1). Administrators are not limited. | 500 MiB per day | User | `resource_file_upload` |
| Link previews | 5 per minute | IP address | `opengraph_fetch` |

A friend request sent from the friends page counts twice, once for the request and once for its notification.

The `resource_file_upload` limit is a volume, not a number of files. Each file counts for at least 1 MiB. It applies to files that are uploaded before being attached to anything, so that no course or user quota counts them. Each of these files is also limited in size by [`message_max_upload_filesize`](../platform-settings/message-settings.md#message_max_upload_filesize). Documents, assignments and other uploads are not concerned.

### Integrations

| Limit | Default | Counted per | Name |
|-------|---------|-------------|------|
| [MCP](../mcp.md) authentication | 120 per minute | IP address | `mcp_authentication` |
| External API key authentication | 120 per minute | IP address | `external_api_authentication` |
| [OAuth](../authentication/oauth-server.md) client registration | 5 per hour | IP address | `oauth_registration` |
| OAuth authorization requests | 30 per minute | IP address | `oauth_authorization` |
| OAuth token requests | 60 per minute | IP address | `oauth_token` |
| OAuth token revocations | 30 per minute | IP address | `oauth_revocation` |

### Change a rate limit

Upgrades replace `config/packages/framework.yaml`, so put your own values in a separate file, for example `config/packages/prod/rate_limits.yaml`:

```yaml
framework:
    rate_limiter:
        resource_file_upload:
            limit: 1000
            interval: '1 day'
```

Then clear the cache:

```bash
php bin/console cache:clear --env=prod
```

## Upload sizes

Several limits can apply to one upload. The smallest one wins.

| Limit | Where to set it |
|-------|-----------------|
| Any uploaded file | PHP: `upload_max_filesize` and `post_max_size`. Also check the request body limit of your web server or reverse proxy. |
| Message attachments | [`message_max_upload_filesize`](../platform-settings/message-settings.md#message_max_upload_filesize) |
| Dropbox files | [`dropbox_max_filesize`](../platform-settings/dropbox-settings.md#dropbox_max_filesize) |
| Files scanned by the antivirus (from v3.1) | [Antivirus Upload Scanning](antivirus-upload-scanning.md) |

See also [Large file uploads](../installation/server-requirements.md#large-file-uploads).

## Storage quotas

| Quota | Where to set it |
|-------|-----------------|
| Documents of one course | The disk quota of the course. [`default_document_quotum`](../platform-settings/document-settings.md#default_document_quotum) gives its value to new courses. |
| Documents of one group | [`default_group_quotum`](../platform-settings/document-settings.md#default_group_quotum) |
| Personal files of one user (from v3.1) | [`personal_files_quota_mb`](../platform-settings/platform-settings.md#personal_files_quota_mb) |
| Dropbox, per user and per course (from v3.1) | [`dropbox_user_quota_mb` and `dropbox_course_quota_mb`](../platform-settings/dropbox-settings.md#dropbox_user_quota_mb) |
