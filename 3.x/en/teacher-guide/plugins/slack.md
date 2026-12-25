# Slack **v3.1**

If your administrator has enabled the Slack plugin, Chamilo posts the news of your course to a Slack channel: new announcements, new assignments and new forum threads and replies, plus a reminder before an assignment deadline. Learners who are in your Slack workspace can also receive their grades and course reminders as a direct message.

## What is posted

* **Announcements** sent to everyone in the course — not those sent to a group or to selected users, and not those scheduled for later
* **Assignments** published to the whole course, with their deadline — not group or per-learner assignments, and not drafts
* **Forum threads and replies** visible to the whole course — not those waiting for moderation, and not group forums
* **Deadline reminders** a few days before an assignment is due

Nothing is posted for a closed or hidden course. Learners' grades are never posted to a channel: each learner receives their own as a direct message, once the evaluation is visible.

## Choosing the channel of your course

By default, your course posts to the channel chosen by your administrator. You can give your course a channel of its own:

1. Enter your course and click the **Settings** <img src="../../.gitbook/assets/icons/mdi-cog.svg" alt="Settings" data-size="line"> icon.
2. Open the **Slack** section.
3. In **Slack channel**, enter the ID of the channel, for example `C0123456789`.
4. Save the settings.

To go back to the platform channel, empty the field and save.

{% hint style="info" %}
The **Slack** section only appears when your administrator has configured the plugin with a bot token. If you do not see it, the platform uses a single channel for every course: ask your administrator.
{% endhint %}

### Finding the channel ID

In Slack, open the channel, click its name at the top to open the channel details, and copy the **Channel ID** at the bottom. Then invite the Chamilo app to the channel by typing `/invite @` followed by the name of the app: it cannot post to a channel it has not been invited to.

## Tips

* **Check the first message** — after changing the channel, publish a test announcement to everyone in the course and make sure it arrives. If it does not, the app has most likely not been invited to the channel yet
* **Choose a channel your learners belong to** — the messages carry links to your course, and are visible to everyone who can read the channel
* **Private channels too** — the app has to be invited to a private channel in the same way before it can post there
