# Security

The **Security** block on the administration dashboard groups the platform's built-in security monitoring and auditing tools. It is separate from [Security Settings](../platform-settings/security-settings.md), which configures security *policy* (password rules, CAPTCHA, HTTP security headers, and so on) — this block gives you the *reports and tools* that watch the platform for suspicious activity and unwanted changes.

![The Security block on the administration dashboard, listing Activities audit, Login attempts, Simple IDS, Password strength checker, and File integrity](../../.gitbook/assets/admin-security-block.png)

The block was introduced in Chamilo 2.0 and extended in later releases. Chamilo 3.1 adds the **Antivirus scan report** for optional ClamAV upload scanning.

## Accessing the Security Block

From the administration panel, the **Security** block appears alongside the other dashboard blocks (Users, Courses, Platform management, System, and so on). Click any of its links to open the corresponding tool.

## What's in the Block

* **[Activities Audit](activities-audit.md)** — Browse important administrative and platform events (user, course, session, and other changes) by event type
* **[Login Attempts](login-attempts.md)** — Review failed and successful login attempts, with charts and a searchable log
* **[Simple IDS](simple-ids.md)** — See requests flagged by Chamilo's built-in, lightweight intrusion detection system
* **[Password Strength Checker](password-strength-checker.md)** — Scan active users for passwords that match a list of commonly used passwords
* **[File Integrity](file-integrity.md)** *(new in Chamilo 3.0)* — Detect unexpected additions, modifications, deletions, or permission changes in the installed files
* **[Antivirus Upload Scanning](antivirus-upload-scanning.md)** *(new in Chamilo 3.1)* — Review clean scans, detections and scan errors, with status filtering and CSV export

## Open Badges 3.0 **v3.1**

The **Open Badges 3.0** link opens issuer management, credential issuance and revocation history for the current portal. See [Open Badges 3.0](../skills/open-badges-3.md) for the setting, digital signing keys and scheduled command.

## Additional Confidential Reporting Workflow

[Confidential Reporting](confidential-reporting.md) is an optional, permission-controlled reporting and investigation feature. It is separate from the administrator monitoring tools listed above.

## Built-in Limits

[Rate, Upload and Storage Limits](usage-limits.md) (from v3.1) lists how often actions can be repeated, how large uploads can be and which quotas apply.

## Who Can Access It

The monitoring tools listed above require **Portal Administrator** access. File integrity's scan, pause, and re-baseline actions additionally require **Global Administrator** access, and pausing alerts or establishing a new baseline requires re-entering your own password — see [File Integrity](file-integrity.md#actions) for details.
