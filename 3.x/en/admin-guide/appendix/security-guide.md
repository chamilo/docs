# Security Guide

This guide covers security best practices for running a Chamilo 3.0 platform in production. Security is a shared responsibility between the platform software, your server configuration, and ongoing operational practices.

For the built-in monitoring and auditing tools referenced throughout this guide (login attempt logs, intrusion detection, password strength scans, and file integrity checks), see the [Security](../security/README.md) chapter.

## Remove the Install Folder

The install folder (`public/main/install`) has very specific requirements, because it must be able to install and update Chamilo, sometimes on a platform that is not fully configured yet. For this reason it has historically been a target of attacks.

Once Chamilo is installed, you do not need it for day-to-day operation. It is better to remove it altogether:

```
rm -rf public/main/install
```

This is also why the [Health Check](../health-check.md) block of the administration page warns you while the folder is still there. When you need to run an update, restore the folder from a fresh copy of the package, then remove it again afterwards.

## Keep Chamilo Updated

The most important security practice is keeping your Chamilo installation up to date.

* Subscribe to the Chamilo security X account (@chamilosecurity) or watch the GitHub repository for release announcements.
* Apply security patches promptly. Minor updates within the 3.0 branch are designed to be safe to apply.
* Follow the [upgrade process](../installation/upgrading.md) for each update.

## HTTPS

Always serve Chamilo over HTTPS in production.

* Obtain an SSL/TLS certificate (Let's Encrypt provides free certificates via Certbot).
* Configure your web server to redirect all HTTP traffic to HTTPS.
* Enable the HSTS (HTTP Strict Transport Security) header to prevent downgrade attacks:

  ```
  Strict-Transport-Security: max-age=31536000; includeSubDomains
  ```

Without HTTPS, login credentials, session cookies, and all user data are transmitted in plain text and can be intercepted on the network.

## File Permissions

Restrict file permissions to the minimum necessary.

| Path | Owner | Permissions | Notes |
|------|-------|-------------|-------|
| Application files (source code) | root or deploy user | 755 (dirs), 644 (files) | Web server needs read-only access. |
| `var/` | web server user | 775 | Must be writable for Symfony cache, logs and file uploads |
| `.env` | root or deploy user | 640 | Contains secrets. Web server needs read access only during normal use, but needs write access during installation. |
| `config/` | root or deploy user | 750 (dirs), 640 (files) | Contains secrets. Web server needs read access only during normal use, but needs write access during installation. |

With these permissions, the web server can only read `.env` and `config/` if it belongs to their **group**. After the installation, on a system where it runs as `www-data`:

```bash
sudo chown -R root:www-data config/ .env
sudo chmod -R u=rwX,g=rX,o= config/ .env
```

Replace `www-data` with the group your web server runs as, and `root` with your deploy user if you have one.

Never set permissions to 777. Never run the web server as root.

## Password Policies

Configure strong password requirements in [Security Settings](../platform-settings/security-settings.md):

* Minimum length of 8 characters (12+ recommended).
* Require a mix of uppercase, lowercase, numbers, and special characters.
* Consider enabling password expiration for compliance-driven environments.
* Educate users about choosing strong, unique passwords.

### Temporary passwords and mandatory 2FA (Chamilo 3.1)

Use the [Security Settings](../platform-settings/security-settings.md) to require renewal of administrator-issued local passwords, optionally with a validity period, and to require TOTP authentication for selected platform roles. These policies are independent; a user who must renew a temporary password completes the password change before any required new authenticator enrolment.

Roll out the policies on a test portal first. Verify sign-in, password renewal, expiration, enrolment, recovery codes and administrator-assisted recovery. Keep an authorized recovery procedure available and verify integrations and Access URL configurations separately before enforcing the policies in production. Do not treat an exemption from role-based enforcement as a way to remove an already configured authenticator.

## Rate Limiting and Brute-Force Protection

### Application Level

Chamilo has built-in limits on how often sensitive actions can be repeated (from v3.1). See [Rate, Upload and Storage Limits](../security/usage-limits.md) for their values and how to change them.

* Set **Max login attempts before blocking account** (`login_max_attempt_before_blocking_account`) to a small value (for example 5).
* Enable **CAPTCHA** on the login page. CAPTCHA is on/off — it is not switched on automatically after N failed logins. Pair it with **CAPTCHA mistakes before blocking** (`captcha_number_mistakes_to_block_account`) to lock out an account that keeps failing the CAPTCHA.
* Review the [Login Attempts](../security/login-attempts.md) report periodically to spot brute-force patterns, and the [Simple IDS](../security/simple-ids.md) report for other flagged requests (XSS attempts, path traversal, and similar).

### Server Level

Use **fail2ban** to monitor login failures and block offending IP addresses:

```ini
# /etc/fail2ban/jail.d/chamilo.conf
[chamilo]
enabled = true
port = http,https
filter = chamilo-auth
logpath = /path/to/chamilo/var/log/prod.log
maxretry = 5
bantime = 900
```

Create a matching filter in `/etc/fail2ban/filter.d/chamilo-auth.conf` to match authentication failure log entries.

## Session Management

* Set a reasonable **session lifetime** (e.g., 3600 seconds / 1 hour) in security settings.
* Configure **session cookie flags** in your Symfony configuration:

  ```yaml
  # config/packages/framework.yaml
  framework:
      session:
          cookie_secure: true      # Only send over HTTPS
          cookie_httponly: true     # Not accessible via JavaScript
          cookie_samesite: lax     # CSRF protection
  ```

* Consider disabling "Remember me" on platforms with sensitive content.

## HTTP Security Headers

Configure your web server to send appropriate security headers. Since Chamilo 3.1, [Content Security Policy](../platform-settings/content-security-policy.md) can also be configured inside the application for shared-layout HTML responses. It is disabled by default. Start with Report only on a staging portal, review violations, and consider enforcement only after testing. Do not blindly duplicate or replace CSP headers at the web server: multiple enforced policies restrict the same response cumulatively, and specialized resource policies must remain intact.

| Header | Value | Purpose |
|--------|-------|---------|
| `X-Content-Type-Options` | `nosniff` | Prevents MIME-type sniffing. |
| `X-Frame-Options` | `SAMEORIGIN` | Prevents clickjacking via iframes. |
| `X-XSS-Protection` | `1; mode=block` | Legacy XSS protection for older browsers. |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Controls referrer information leakage. |
| `Content-Security-Policy` | Varies | Controls which resources can be loaded. Requires careful tuning for Chamilo. |

Example for Apache:

```apache
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "SAMEORIGIN"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
```

Example for Nginx:

```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

## File Upload Security

* Block executable file extensions (exe, bat, sh, php, phtml, cgi) in [Security Settings](../platform-settings/security-settings.md).
* Configure your web server to **never execute uploaded files**. For Apache, add to the entire var/ directory:

  ```apache
  <Directory /path/to/chamilo/var>
      php_admin_flag engine off
      RemoveHandler .php .phtml .php3 .php5
  </Directory>
  ```

* Scan uploaded files with an antivirus (ClamAV) if your environment requires it.

## Database Security

* Use a **dedicated database user** for Chamilo with only the privileges it needs (SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP, INDEX on the Chamilo database).
* Do not use the root database account.
* Ensure the database is not accessible from the public internet. Bind it to localhost or a private network.
* Enable database audit logging for compliance-sensitive environments.

## Backups

* Schedule **daily automated backups** of both the database and uploaded files.
* Store backups in a separate location from the server (offsite or cloud storage).
* Test backup restoration periodically to verify that backups are usable.
* Encrypt backups if they contain sensitive data.

See [Backups](../maintenance/backups.md) for detailed instructions.

## Monitoring

* Monitor Chamilo logs at `var/log/prod.log` for errors and suspicious activity.
* Set up server monitoring (CPU, memory, disk) to detect resource exhaustion.
* Configure alerts for repeated authentication failures.
* Periodically review user accounts for unauthorized or dormant accounts.
* Schedule [File Integrity](../security/file-integrity.md) checks (Chamilo 3.0+) in cron to be notified when installed files change unexpectedly, and run the [Password Strength Checker](../security/password-strength-checker.md) periodically, especially after bulk user imports.

## Checklist

Use this checklist when deploying or auditing a Chamilo installation:

- [ ] HTTPS enabled with valid certificate
- [ ] HTTP to HTTPS redirect configured
- [ ] `APP_ENV=prod` and `APP_DEBUG=0` in `.env`
- [ ] Unique `APP_SECRET` generated
- [ ] File permissions restricted (no 777)
- [ ] Password policy configured
- [ ] Max login attempts and CAPTCHA enabled
- [ ] Executable file extensions blocked
- [ ] Security headers configured on web server
- [ ] Session cookie flags set (secure, httponly, samesite)
- [ ] Database user has minimal privileges
- [ ] Automated backups scheduled and tested
- [ ] File integrity baseline established and scan scheduled in cron (Chamilo 3.0+)
- [ ] Log monitoring in place
- [ ] Chamilo version is current
