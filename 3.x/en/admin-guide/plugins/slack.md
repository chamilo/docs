# Slack

The **Slack** plugin sends course notifications and reminders to a Slack workspace. It works with Slack's free plan. Course-wide news goes to one Slack channel. Personal messages (grades and reminders) go to each learner as a direct message.

## What the Plugin Sends

| Event | Where it goes | When |
| --- | --- | --- |
| New course announcement | Channel | Sent to the whole course (not to a group) and not scheduled for later |
| New assignment, with its deadline | Channel | Published to the whole course (not to a group or to some learners only) |
| New forum thread or reply | Channel | Visible to the whole course: the forum is published, not in a group, and the post is approved if moderation is on |
| New grade on a Gradebook evaluation | Direct message to the learner | The evaluation is visible. Needs the bot token |
| Assignment deadline reminder | Channel | A set number of days before the deadline (2 by default). Needs the reminder command |
| Unfinished course reminder | Direct message to the learner | The learner has not finished the course's learning paths and has not opened the course for a set number of days (7 by default). Needs the bot token and the reminder command |

Channel messages show the course name (and the session name, if any), the title, a short excerpt and a button to open the item in Chamilo. Content that only some people may see never goes to the channel: group content, assignments for some learners only, and anything in a closed or hidden course. Grades only go to the learner.

Chamilo finds each learner's Slack account by their e-mail address, so it must be the same in both. If Slack returns an error, Chamilo logs it; the user's action in Chamilo still works.

## Creating the Slack App

1. In Slack, create an app at <https://api.slack.com/apps> (**From scratch**) in your workspace.
2. Set up one or both of these:
   * **Incoming Webhooks**: turn them on, click **Add New Webhook to Workspace**, choose the channel and copy the webhook URL. A webhook can only post to that channel. It cannot send direct messages.
   * **OAuth & Permissions**: add the bot token scopes `chat:write`, `im:write`, `users:read` and `users:read.email`, install the app and copy the **Bot User OAuth Token** (`xoxb-...`). Invite the app to the channel (`/invite @AppName`) and copy the channel ID from the channel details.

## Setting Up the Plugin

1. In the [plugin manager](managing-plugins.md), find **Slack**, then click **Install** and **Enable**.
2. Click **Configure** and fill in:
   * **Incoming webhook URL** and/or **Bot token**. These are secrets: after saving, the fields stay empty. Leave them empty to keep the stored value.
   * **Channel**: the channel ID (for example `C0123456789`), used with the bot token.
   * The events to send: **Course announcements**, **New assignments**, **Forum posts**, **Grades**, **Assignment deadline reminders** (with **Days before the deadline**) and **Unfinished course reminders** (with **Days without access before the reminder**).
3. Save.

With a bot token and a channel, course-wide messages are sent by the bot. Otherwise they go through the webhook. Grades and unfinished course reminders need the bot token.

To keep the secrets out of the database, the server administrator can set them in `config/plugin.yaml`, for example from environment variables. Values in this file replace the ones in the form:

```yaml
parameters:
  plugin_settings:
    default:
      Slack:
        bot_token: '%env(SLACK_BOT_TOKEN)%'
        webhook_url: '%env(SLACK_WEBHOOK_URL)%'
```

For GovSlack, the same file accepts `api_base_url: 'https://slack-gov.com/api'`.

## Sending Reminders

Reminders are sent by a console command. Ask your server administrator to run it once a day, at the same time, for example with this cron line:

```
0 8 * * * www-data php /var/www/chamilo/bin/console slack:send-reminders
```

Add `--dry-run -v` to list what would be sent without sending it. Add `--limit` to change the maximum number of direct messages per run (200 by default).
