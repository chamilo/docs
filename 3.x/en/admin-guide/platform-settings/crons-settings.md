# Cron Jobs Settings

Configuration of scheduled jobs (cron tasks) shipped with Chamilo.

Access these settings under **Administration > Configuration settings > Cron Jobs**. This category contains **10 settings**, listed below with the title and comment shipped in the platform's settings fixtures (`SettingsCurrentFixtures.php`).

> The variable name in code is shown in monospace. Use it when scripting via the API or when you need to change those settings at a global level by editing [`config/settings_override.yaml`](https://github.com/chamilo/chamilo-lms/wiki/Configurations#configsettings_overridesyaml).

## Settings

### `cron_remind_course_expiration_activate`

**Remind Course Expiration cron**

Enable the Remind Course Expiration cron

*Default: `false`*

### `cron_remind_course_expiration_frequency`

**Frequency for the Remind Course Expiration cron**

Number of days before the expiration of the course to consider to send reminder mail

### `cron_remind_course_finished_activate`

**Send course finished notification**

Whether to send an e-mail to students when their course (session) is finished. This requires cron tasks to be configured (see main/cron/ directory).

*Default: `false`*

### `cron_certificate_expiry_reminder_activate`

**Certificate expiry reminder cron**

Enable the `app:send-certificate-expiry-reminders` cron, which reminds learners whose certificates have expired or are about to expire.

*Default: `false`*

### `cron_certificate_expiry_reminder_days`

**Certificate expiry reminder window (days)**

Default number of days ahead to scan for certificates about to expire, used unless the cron is run with `--days-ahead`.

*Default: `30`*

### `cron_training_follow_up_enabled` **v3.1**

**Enable training follow-up emails**

Enable recurring training reminders on this access URL. Configure the command separately.

*Default: `false`*

### `cron_training_follow_up_interval_days` **v3.1**

**Training follow-up interval (days)**

Minimum interval before the first reminder and between delivery attempts, from 1 to 365 days.

*Default: `7`*

### `cron_training_follow_up_criterion` **v3.1**

**Training follow-up recipients**

Choose incomplete learning paths (`progress`), certificate not issued (`certificate`), or either condition (`either`).

*Default: `progress`*

### `cron_training_follow_up_subject` **v3.1**

**Training follow-up email subject**

Reusable plain-text subject (maximum 255 bytes, no line breaks).

*Default: `Training reminder: ((course_name))`*

### `cron_training_follow_up_body` **v3.1**

**Training follow-up email template**

Reusable plain-text body (maximum 20,000 bytes). The default greets the learner and identifies the pending course, session and portal URL. Both subject and body support the placeholders listed below.

## Certificate Expiry Reminders

Gradebook certificates can be given a validity period (in days), configured per gradebook category — see [Certificates and Skills](../../teacher-guide/tracking-and-reporting/certificates-and-skills.md). Once a certificate has an expiry date, Chamilo can remind the learner by e-mail and internal message as it approaches (or after it passes) that expiry date.

Enabling `cron_certificate_expiry_reminder_activate` above only turns on the *feature*; the reminder is actually sent by a console command that you still need to schedule at the OS level (e.g. via `crontab`), since Chamilo does not run its own background scheduler:

```bash
php bin/console app:send-certificate-expiry-reminders
```

Useful options:

| Option | Effect |
|--------|--------|
| `--days-ahead=N` | How many days ahead of expiry to include (defaults to `cron_certificate_expiry_reminder_days`) |
| `--force` | Actually send the reminders. Without it, the command only reports what it *would* send — safe to run to check before wiring it into cron |
| `--resend` | Re-send reminders even for a certificate/expiry-date pair already notified |
| `--access-url-id=N` | Restrict the scan to one portal (multi-URL installations) |
| `--include-unsubscribed-users` | Also notify learners who unsubscribed from platform e-mails |

Teachers can send the same reminders manually, without needing this cron — see [Certificates and Skills](../../teacher-guide/tracking-and-reporting/certificates-and-skills.md#certificate-validity-and-expiry).

## Automatic Survey Invitations

Teachers can opt in to automatic e-mail invitations for newly enrolled learners on an eligible published survey. See [Surveys](../../teacher-guide/assessing-learners/surveys.md#automatically-inviting-newly-enrolled-learners) for the teacher workflow. This is a per-survey rule rather than a new global Cron Jobs setting.

Run the command from the Chamilo LMS repository root, using the application's configured environment and the appropriate account. First inspect the pending invitations without sending mail:

```bash
php bin/console app:send-survey-invitations
```

Once the schema is up to date and mail delivery is configured, schedule the following command through the operating system or your existing job scheduler:

```bash
php bin/console app:send-survey-invitations --send
```

| Option | Effect |
|--------|--------|
| `--send` | Actually send invitations. Without this flag, the command reports eligible recipients only |
| `--survey-id=N` | Limit the run to one survey identifier |

The command processes enabled rules for open surveys in their course, session and portal context. It uses the portal's `mail.mailer_dsn` configuration and excludes learners already invited. The output reports pending, sent and failed counts per survey context. Check failures and the invitation history before retrying: a previously reserved invitation may need a manual reminder rather than another automatic delivery attempt. Transport acceptance is not confirmation of mailbox delivery.

The feature requires the survey invitation history and automatic/external invitation schema introduced in Chamilo 3.1 (see [PR #9643](https://github.com/chamilo/chamilo-lms/pull/9643) and [PR #9644](https://github.com/chamilo/chamilo-lms/pull/9644)). Apply the corresponding migrations through the normal Chamilo upgrade procedure before enabling the scheduled job.

## Scheduled Announcements

The existing scheduled announcements command also processes enrollment-relative announcements for duration-based sessions. Enable `announcement.allow_scheduled_announcements` for the relevant portal and create rules from the session overview (see [Scheduled Announcements](../sessions/managing-sessions.md#scheduled-announcements)). The Chamilo 3.1 schema must be up to date and mail delivery must be configured.

Run from the Chamilo LMS repository root with the application's configured environment and the appropriate account. To count due enrollment-relative recipients for a specific session and portal without sending, replace `SESSION_ID` and `PORTAL_ID` with their positive numeric identifiers:

```bash
php bin/console app:send-scheduled-announcements --relative-session=SESSION_ID --relative-portal=PORTAL_ID --relative-dry-run
```

Schedule the existing command through the operating system or your job scheduler:

```bash
php bin/console app:send-scheduled-announcements
```

The normal command sends due session (fixed and enrollment-relative) and course announcements across portals. It is not a dry run. If it is already scheduled, no second recurring job is required for enrollment-relative rules.

| Option | Effect |
|--------|--------|
| `--relative-session=N` | Limit processing to enrollment-relative announcements for the specified session |
| `--relative-portal=N` | Specify its access URL (portal) identifier; required together with `--relative-session` |
| `--relative-dry-run` | Count due recipients without sending; requires both identifiers |

The targeted mode processes only enrollment-relative announcements. Review the due, sent and failed counts and the session's **Needs review** column. A failed or uncertain delivery is not automatically retried; investigate the mail transport before any manual follow-up. A sent status indicates acceptance by the configured mail transport, not confirmed mailbox delivery.

## Recurring Training Follow-up Emails

Use this job to remind learners about incomplete training **in sessions**. It is separate from certificate expiry reminders, scheduled announcements and manual course automation. Direct course enrollments outside a session are not processed by this job. (from v3.1)

1. Upgrade Chamilo to the schema that includes training follow-up settings and delivery tracking (see [PR #9687](https://github.com/chamilo/chamilo-lms/pull/9687)).
2. Configure the interval, recipient criterion, subject and message under **Cron Jobs** for the relevant portal. Each access URL must explicitly enable sending; inheriting the main portal's enabled setting is not sufficient.
3. Verify the platform sender and [email configuration](../installation/email-configuration.md).
4. Preview eligible enrollments before scheduling actual delivery.

The job checks active learner enrollments in accessible session courses belonging to the selected portal. It excludes coaches, expired or inactive accounts, closed or hidden courses, and finished or cancelled sessions. Access dates and duration-based session expiry are taken into account. The first reminder becomes due after the configured interval from the applicable registration, enrollment or access start date; later attempts use the last attempt date.

* **Incomplete learning paths:** uses progress of eligible published learning paths. When progress cannot be determined reliably (for example, no applicable path or restricted content), it does not treat that as incomplete.
* **Certificate not issued:** requires a certificate-enabled gradebook in that course and session. An already issued certificate counts even if the learner has not downloaded it.
* **Either condition:** matches either of the above.

### Message placeholders

Use these exact placeholders in the subject or body; unknown placeholder names are rejected.

| Placeholder | Replacement |
|---|---|
| `((user_first_name))` | Learner's first name |
| `((user_last_name))` | Learner's last name |
| `((user_complete_name))` | Learner's full name |
| `((course_name))` | Course title |
| `((session_name))` | Session title |
| `((session_end_date))` | Applicable end date (UTC) |
| `((remaining_days))` | Days remaining until the applicable end |
| `((lp_progress))` | Learning path progress percentage |
| `((portal_url))` | Portal URL |

Unavailable dates or progress are rendered as `Not available`. For example:

```text
Hello ((user_first_name)),

Please continue your training in ((course_name)) (session: ((session_name))).
Current progress: ((lp_progress)).
Visit ((portal_url)) to continue.
```

### Preview and schedule

Run from the Chamilo LMS repository root. Replace `PORTAL_ID` with the positive numeric access URL identifier, and optionally restrict a preview to a particular session using `--session=SESSION_ID`.

```bash
php bin/console app:send-training-follow-ups --portal=PORTAL_ID --dry-run
```

Preview is the default, even when sending is disabled. It does not send mail or reserve a delivery. After checking the due count and the portal's settings, schedule the following command using the operating system's scheduler, with the appropriate application account and environment:

```bash
php bin/console app:send-training-follow-ups --portal=PORTAL_ID --send
```

| Option | Effect |
|---|---|
| `--portal=N` | Required access URL identifier |
| `--session=N` | Restrict to a session belonging to that portal |
| `--limit=N` | Maximum due enrollments per run (1–1000; default 100) |
| `--dry-run` | Preview only; cannot be combined with `--send` |
| `--send` | Send eligible reminders if explicitly enabled for the portal |

The command reports checked, due, sent, failed and skipped counts. Delivery attempts are tracked per portal and course-session enrollment to prevent repeated delivery within the interval. Failed deliveries are eligible again after the interval; unresolved delivery claims are not automatically retried because the mail transport may already have accepted them. Investigate logs and unresolved claims before rerunning. A sent status does not guarantee delivery to the mailbox.

## Open Badges 3.0 signing and maintenance **v3.1**

The `security.open_badges3_self_service` setting allows learners to request signed badges and opts a portal into automatic issuer provisioning. Schedule the following Symfony command under the dedicated signing operator account, once per installation:

```bash
php bin/console chamilo:open-badges3:work --apply
```

A one-minute interval is recommended. The command provisions new opted-in issuers, reuses their private keys, processes pending operations and refreshes signed revocation status lists. It is not a setting in the Cron Jobs category and is not started automatically by Chamilo. See [Open Badges 3.0](../skills/open-badges-3.md#configure-the-scheduled-command-cron) for the complete crontab example, permissions, backups and existing issuer adoption.
