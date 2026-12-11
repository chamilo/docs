# Open Badges 3.0 Issuance and Verification

Chamilo 3.1 supports signed Open Badges 3.0 credentials for acquired skills, alongside [Open Badges 2.0](open-badges-2.md) and version 1 exports. When a signed version 3 credential is available, it is the primary download, with version 1 and 2 alternatives. No external badge service, API key or changes to `.env` are required for the issuer.

## Enable issuance

1. Complete the normal Chamilo installation or upgrade, including the Open Badges 3.0 schema and setting migrations. Back up the database before upgrading; do not execute migrations that have already been applied.
2. Use an active, non-login-only access URL with a unique canonical HTTPS origin (for example `https://learning.example.org`, without a URL path). Configure HTTPS and trusted proxy settings correctly. Set a valid institution name; the automatic issuer setup uses `platform.institution`, falling back to `platform.site_name`.
3. Under **Administration > Configuration settings > Security**, set **Allow learners to request Open Badges 3.0** (`security.open_badges3_self_service`) to **Yes** (`true`). The default is `false`. Each access URL must explicitly opt in; for secondary portals the main setting must also permit local changes and must not be locked. An inherited value alone is not sufficient.
4. Configure the periodic Symfony command described below. The next successful run initializes new opted-in issuers, without requiring an administrator to generate keys manually.
5. Open **Administration > Security > Open Badges 3.0** (`/admin/open-badges3`) on the relevant portal and check the institution, signing key identifier and signed status list.

## Digital signatures and private keys

Open Badges 3.0 credentials are signed verifiable credentials. This implementation uses RSA and RS256 (a signed JWT). The private key signs credentials and status lists; the public key lets recipients and verifiers check the signature. The signing command uses PHP OpenSSL to generate a dedicated 3072-bit RSA key for each new issuer. Existing keys are reused, not generated again on every run.

Run the signing command with a trusted, dedicated operating-system account, separate from the web-server account. This is not a Chamilo user account. The operator needs a private, writable home directory, access to the application and its configured database, and the application's required writable directories. Do not run the job as root or give the web-server account access to the signing directory.

Managed private keys are stored under `$HOME/.chamilo-open-badges3/<installation-hash>/`, where the installation hash is derived from the canonical project directory. Key filenames include the portal ID and public key fingerprint. Directories are private (mode `0700`); newly created private key files use mode `0600`. The directory is outside the Chamilo project. The command refuses unsafe paths and does not overwrite existing or orphaned keys. The database stores issuer metadata, public keys, signed credentials, image snapshots and operation history, not the private keys. PNG exports are assembled from the stored snapshot and signed credential when downloaded.

Back up the private key directory securely along with the database. Keep the same operator account, home and installation path across routine updates. When moving an installation or restoring a backup, preserve the issuer origin and restore or adopt its matching key; do not generate a replacement identity to recover a missing key. Never include private keys in a repository, support attachment or public log.

## Configure the scheduled command (cron)

Run from the application root, as the dedicated signing operator, using the configured application environment:

```bash
php bin/console chamilo:open-badges3:work --apply
```

For an initial check on a single portal, add `--portal-id=1` (replace `1` with the relevant access URL ID). The `--apply` option explicitly authorizes provisioning and processing; omit it only if you intend the command to reject the run without performing these operations.

Schedule one command per installation, not one per portal. For example, edit the signing operator's own crontab with `crontab -e` and add the following entry for a production deployment:

```cron
* * * * * cd /var/www/chamilo && APP_ENV=prod APP_DEBUG=0 /usr/bin/php bin/console chamilo:open-badges3:work --apply --no-interaction
```

Replace `/var/www/chamilo`, `/usr/bin/php` and the environment with the actual deployment values. Ensure the cron environment has the correct `HOME`, PHP OpenSSL extension, application configuration and database access. Run the same command successfully under that account before scheduling it. Monitor cron output and nonzero exit codes through the deployment's normal logging/alerting system; protect and rotate logs if redirecting output to a file. See [Cron Jobs Settings](../platform-settings/crons-settings.md) for other Chamilo scheduled jobs.

A one-minute interval is recommended to reduce issuance delays, not required by the Open Badges standard. Each run scans active portals, provisions opted-in new issuers and handles up to ten pending operations per managed issuer. It also checks signed status freshness even if the queue is empty; the status list is valid for 24 hours and refreshed when within two hours of expiry. A nonblocking installation lock prevents overlapping managed runs using the same account and storage. After initial provisioning, idle runs reuse the existing key and lock file, and do not create a new badge or key file each minute.

If the command is not scheduled, new issuers are not automatically initialized, pending issuance and revocation requests are not processed, and an existing signed status list may expire. The status endpoint then returns HTTP 503 until refreshed. Existing signed credentials remain stored and owner downloads remain possible, but a verifier cannot establish current revocation status while it is unavailable. Eligible version 1 and 2 exports do not depend on the signing command.

## Manage and issue badges

Configure a skill with a title, description, criteria and a valid supported PNG image (the default image can be used when no custom asset is assigned). Award the skill through the normal skills workflow. The award must be acquired, enabled and eligible in its portal; course or session awards must be validated. The recipient must be active, belong to the portal and have a valid email address. Missing custom images must be restored, not silently replaced.

- **Learners:** open an acquired skill from the profile or Gradebook, select **Request issuance · v3**, and confirm publication of achievement metadata and inclusion of a salted email hash in the credential. Refresh after the scheduled command processes the request. Download the signed PNG or original JWT. The final eligibility checks take place on the server, so a visible request button does not guarantee issuance.
- **Administrators:** open **Administration > Security > Open Badges 3.0**, filter eligible assignments, preview the achievement and confirm recipient approval before queueing issuance. Review operation history, queue permanent revocation or cancel a pending request. The command rechecks authorization and eligibility before signing; a queued request is not yet completed.

Disabling self-service prevents new learner requests and processing of pending self-service requests. It does not revoke existing credentials, stop administrative issuance or stop maintenance of existing managed issuers. The learner setting is also the opt-in for automatic provisioning of new issuers. Administrators who want an issuer without learner self-service can use the explicit operator command below.

## Existing issuers, maintenance and key rotation

An issuer configured manually before automatic provisioning is not replaced or processed by the managed command until its matching private key is adopted. Keep using its existing operator job or, to migrate to the managed command, stop the old scheduled job, confirm that no old process is still running, and run the following as the dedicated signing operator:

```bash
php bin/console chamilo:open-badges3:work --portal-id=1 --adopt-key=/secure/operator/issuer.pem --apply
```

Replace the ID and absolute key path. Adoption checks the fingerprint against the published key, copies the key into private managed storage without changing the original, and may process pending operations. After successful adoption, use only the managed scheduled job for that issuer. Do not operate two signing jobs on the same issuer during the transition.

For an explicitly configured issuer (including one without learner self-service), the existing operator command remains available. Generate a dedicated RSA key securely outside the project if needed, with mode `0600`, then initialize only a new issuer:

```bash
php bin/console chamilo:open-badges3:issuer initialize --portal-id=1 --issuer-name='Example institution' --key-file=/secure/operator/issuer.pem --apply
```

Use `chamilo:open-badges3:issuer process --portal-id=1 --key-file=/secure/operator/issuer.pem --apply` for manually managed issuance. This processes at most one pending operation per invocation. For managed operation, adopt the key as described above instead of scheduling both commands.

Use `maintain` with the same portal, key and apply options to refresh the signed status list and count missing or changed academic sources that require review. It does not automatically revoke credentials. Revocation is permanent; deleting or editing an academic assignment does not itself revoke an already signed credential. The credential history retains the original signed record, including revoked credentials, so verifiers must check its status. Legacy exports are restricted when a matching award is revoked or cannot safely be associated with its academic history.

For key rotation, pause scheduled processing, create a new dedicated RSA key securely and use `chamilo:open-badges3:issuer rotate` with `--portal-id`, `--key-file`, `--new-key-file` and `--apply`. Adopt the new matching key into managed storage before resuming the managed schedule. Historical public keys remain available. Never reinitialize an existing issuer or change its canonical origin without a migration plan.

## Verification and troubleshooting

Public issuer and verification data are served from the issuer's HTTPS origin:

| Endpoint | Purpose |
| --- | --- |
| `/.well-known/open-badges/issuer` | Issuer profile |
| `/.well-known/jwks.json` | Public signing keys |
| `/.well-known/open-badges/keys/<fingerprint>` | Current or historical public key |
| `/.well-known/open-badges/status/1` | Signed revocation status list |
| `/.well-known/open-badges/achievements/<key>` | Public achievement snapshot |
| `/.well-known/open-badges/achievements/<key>.png` | Achievement image |

The original signed JWT and PNG credential are private to the credential owner. Public achievement metadata does not contain recipient identifiers; the signed credential includes a salted email hash. Treat exported credentials as personal data. A verifier must check the signature, trusted issuer identity, credential validity and revocation status. The status shown by Chamilo is not independent verification.

If the issuer is not configured, check the portal setting, canonical HTTPS URL, institution name and cron account. If requests remain pending or fail, check operation history, cron logs, database connectivity, permissions and key matching. If status becomes unavailable, restore the scheduled command using the existing issuer key and confirm the signed status endpoint returns HTTP 200. Do not delete keys, issuers or credential rows to resolve these issues.

## Scope of this implementation

This is an issuer pilot, not a claim of 1EdTech certification or general wallet interoperability. It supports one status list of 131,072 indices per issuer, no reissuance of retired academic awards, no automatic revocation when academic sources change, no Badge Connect transfer and no automatic bulk issuance of historical awards. Validate independent interoperability and operational capacity before relying on this feature in production.
