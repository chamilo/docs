# Cron Jobs Settings

Configuration of scheduled jobs (cron tasks) shipped with Chamilo.

Access these settings under **Administration > Configuration settings > Cron Jobs**. This category contains **5 settings**, listed below with the title and comment shipped in the platform's settings fixtures (`SettingsCurrentFixtures.php`).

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
