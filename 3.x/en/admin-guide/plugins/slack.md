# Slack **v3.1**

The Slack plugin sends Chamilo course notifications and reminders to a Slack workspace: new announcements, assignments and forum posts go to a channel, and grades and "you have not finished this course" reminders go to the learner as a direct message. Everything it uses is available on Slack's free plan.

## What is sent, and where

| Event | Destination | Condition |
| --- | --- | --- |
| New course announcement | Channel | Sent to every member of an open course, not to a group, not scheduled for later |
| New assignment (with its deadline) | Channel | Published to the whole course, not a group or per-learner assignment |
| New forum thread or reply | Channel | Visible to the whole course (no moderation pending, or once approved), forum published, not in a group |
| Grade saved on a Gradebook evaluation | Direct message to the learner | The evaluation is visible to learners; needs the bot token |
| Assignment deadline reminder | Channel | Sent by the daily reminder command, a number of days before the deadline |
| Unfinished course reminder | Direct message to the learner | Sent by the daily reminder command, for learners subscribed directly or through a running session, with learning paths below 100% and no access for a number of days |

Content that only some people may see is never posted to a channel, and grades never go anywhere but to the learner. That includes group and per-learner assignments, group forum posts, and anything in a closed or hidden course, which learners cannot see.

Learners are matched to their Slack account by **e-mail address**: the e-mail of the Chamilo account must be the e-mail of the Slack account. A learner who is not in the workspace, or whose e-mails differ, simply receives no direct message, and nothing is reported to them or to you.

Messages are sent after the page has been delivered to the browser, with short timeouts. A Slack error is written to the log and never prevents the action that triggered it.

## Setting up the Slack app

1. Create an app at [api.slack.com/apps](https://api.slack.com/apps) (**From scratch**) in your workspace.
2. Use either or both of the following:
   * **Incoming Webhooks** — turn it on, choose **Add New Webhook to Workspace** and pick the channel. Copy the URL. A webhook always posts to the channel it was created for, and it cannot send direct messages.
   * **OAuth & Permissions** — add the bot token scopes `chat:write`, `im:write`, `users:read` and `users:read.email`, install the app, and copy the **Bot User OAuth Token** (it starts with `xoxb-`). Invite the app to the channel (`/invite @AppName`) and copy the channel ID from the channel details.
3. In Chamilo, open **Administration > Plugins**, install and enable **Slack**, then click **Configure**. See [Managing Plugins](managing-plugins.md).

### Settings

| Setting | Purpose |
| --- | --- |
| Incoming webhook URL | Posts course-wide notifications to the channel chosen when the webhook was created. Used only when no bot token and channel are set |
| Bot token | Needed for direct messages, and to post to a channel of your choice |
| Channel | Channel ID (for example `C0123456789`) for course-wide notifications when using the bot token |
| Course announcements, New assignments, Forum posts | Post these course events to the channel |
| Grades | Send learners a direct message when a teacher saves their score on a visible evaluation. Needs the bot token |
| Assignment deadline reminders, Days before the deadline | Post a reminder to the channel before an assignment deadline (2 days by default) |
| Unfinished course reminders, Days without access before the reminder | Send a direct message to learners who have not finished a course's learning paths and have not opened it for some days (7 days by default). Needs the bot token |

With a bot token and a channel ID, course-wide messages go through the bot. Otherwise they go through the webhook. Once a secret is stored, the form does not show it again: leave the field empty to keep it.

### One channel per course

When a bot token is set, each course can post its channel messages to a channel of its own, which teachers set in their course settings (see [Slack in the course settings](../../teacher-guide/plugins/slack.md)). A course with no channel of its own uses the channel set here. The platform channel can even stay empty if every course that should be notified has its own.

This does not work with a webhook alone, because a webhook is tied to the channel it was created for. For that reason the course setting is only offered when a bot token is set.

{% hint style="warning" %}
A teacher can enter any channel the Slack app has been invited to, including a busy general channel. Invite the app only to the channels where course notifications are welcome.
{% endhint %}

## Keeping the secrets out of the database

The webhook URL and the bot token can be set in `config/plugin.yaml` from environment variables, instead of in the form:

```yaml
parameters:
  plugin_settings:
    default:
      Slack:
        bot_token: '%env(SLACK_BOT_TOKEN)%'
        webhook_url: '%env(SLACK_WEBHOOK_URL)%'
```

Values in `config/plugin.yaml` take precedence over the form. The same file accepts `api_base_url` (for example `https://slack-gov.com/api` for GovSlack).

Web API calls only go to `slack.com` or `slack-gov.com`, over HTTPS. The webhook URL must start with `https://hooks.slack.com/services/` or `https://hooks.slack-gov.com/services/`. Redirects are not followed. The only way to point either at another host is `allow_custom_endpoints: true` in `config/plugin.yaml`, which is meant for testing against a local mock server and nothing else.

## Daily reminders

Deadline and unfinished-course reminders are sent by a console command. Run it once a day, always at the same time, for example from cron:

```
0 8 * * * www-data php /var/www/chamilo/bin/console slack:send-reminders
```

Each reminder covers a window of one day, so a daily run sends each reminder once and nothing has to be stored between runs. Options:

* `--dry-run -v` lists what would be sent without sending anything
* `--limit` caps the number of direct messages in one run (200 by default)

Direct messages are spaced by about 1.25 seconds to stay within Slack's rate limit for finding users by e-mail.

## Tips

* **Test with a private channel first** — invite the app to a test channel, set it as the platform channel and save an announcement in a test course before enabling the plugin everywhere
* **A webhook is the simplest start** — it needs no scopes, but cannot send direct messages or per-course channels. Add the bot token when you need either
* **Missing messages** — check, in order: the plugin is enabled for this portal, the matching event is turned on in the settings, the app has been invited to the channel, and the content is visible to the whole course
