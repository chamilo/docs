# Video Conferencing

Chamilo integrates with video conferencing platforms to enable live sessions within courses.

## Supported Platforms

### BigBlueButton

**BigBlueButton** (BBB) is an open-source web conferencing system designed for online learning. It is the most commonly used video conferencing solution with Chamilo.

#### Configuration

1. Install BigBlueButton on a separate server (see [BigBlueButton documentation](https://docs.bigbluebutton.org/))
2. Use bbb-conf --salt on the BBB server to get the integration details
3. In Chamilo platform settings, **Plugins**, install the Videoconference plugin and enter its config to set:
   * **BBB server URL** — The address of your BBB server
   * **BBB salt/secret** — The API secret from your BBB server
4. Save
5. **Enable** the Videoconference plugin
6. Some special features are available to admins, so make sure you enable it in the *admin_page* region

#### Advanced course settings

Open the Videoconference administration page from the administration dashboard and expand **Advanced course settings**. You can edit the portal defaults for: (from v3.1)

* Recording and storing sessions
* Allowing conferences in course groups
* Recording generation at the end of a meeting (the portal's regeneration option when course settings are disabled)
* Allowing students to start conferences in their own groups

Choose an **Action** before clicking **Save**:

* **Save defaults only** — Save the portal defaults without rewriting existing course settings.
* **Save and overwrite existing course settings** — Apply these values to courses linked exclusively to the current portal. Review the values before choosing this action: it replaces existing course-level choices for these options. The confirmation reports the number of eligible courses processed.

In a multi-URL installation, shared courses are not rewritten by this bulk action. When **Disable course settings** is enabled in the plugin configuration, the portal's effective settings apply immediately at runtime, including to shared courses in that portal, rather than using individual course choices. Platform course-setting policies still apply. Fields marked **Configured by deployment** are read-only here.

Allowing conferences in groups and allowing learners to start them are separate options. Enable both if learners should be able to start a meeting in their own group. Test the effective configuration with a teacher and a group member before relying on it in a live class.

#### Features Available in Chamilo

* Start/join meetings from within a course
* Automatic room creation per course
* Meeting recordings (if enabled)
* Screen sharing, whiteboard, breakout rooms
* Chat alongside video

#### Importing learning analytics **v3.1**

Chamilo can store an imported BigBlueButton post-events analytics report for a closed meeting. The plugin must be enabled and the platform database must be up to date (see [Upgrading Chamilo](../installation/upgrading.md)).

1. Open the Videoconference administration page and find the closed meeting in the meeting list (adjust the date range if necessary).
2. Open **Learning analytics** for that meeting. Check its BBB meeting ID and internal meeting ID against the original BBB post-events report.
3. Obtain the original analytics callback JSON from your BBB integration or server operator. Select the `.json` file and click **Import analytics JSON**.
4. Review the imported report, including its date range, duration, participants and available engagement metrics. Use **Download analytics JSON** to download the normalized report stored by Chamilo.

The importer accepts the post-events envelope version `1.0`, up to 5 MB and 5,000 attendee records. Both meeting identifiers must match the selected meeting. Older meetings without a stored internal identifier cannot be imported; breakout reports are not supported. Importing again replaces the previous report for that meeting. To remove it, select the confirmation checkbox and click **Remove imported report**.

Only a platform administrator can import or remove a report, from the administration view. Authorized course teachers and session coaches can view and download reports in the matching course, session and group context; learners cannot access other participants' analytics. See [Learning analytics for teachers](../../teacher-guide/collaboration-and-communication/video-conferencing.md#learning-analytics).

{% hint style="warning" %}
This is a manual import, not a live Learning Analytics Dashboard or a verified attendance record. Automatic retrieval, direct links to the original dashboard, integration with Chamilo reporting, and dedicated retention and personal data export support are not provided by this initial feature. Validate the import with your BBB installation before operational use, and handle the downloaded participant data according to your institution's privacy and retention policies.
{% endhint %}

### Zoom

Chamilo can also integrate with **Zoom** for video conferencing.

#### Configuration

1. Create a Zoom app in the Zoom Marketplace
2. In Chamilo, configure the Zoom API credentials
3. Enable the Zoom integration

#### How It Works

When Zoom is configured, teachers can create and launch Zoom meetings from within their course. Learners join through the Chamilo interface.

### Microsoft Teams

Chamilo 3.1 includes an optional Microsoft Teams plugin. It uses Microsoft Graph to create and manage online meetings on behalf of organizers. Course conferences are available when the course tool is enabled; personal and global conferences can be enabled separately.

#### Microsoft Entra application setup

1. Register an application in Microsoft Entra ID and obtain its tenant ID, application (client) ID and client secret.
2. Configure the following Microsoft Graph permissions:
   * Application: `OnlineMeetings.ReadWrite.All` and `User.Read.All`.
   * Delegated: `User.Read`.
3. Grant administrator consent for the application permissions. Configure a Microsoft Teams application access policy authorizing the application to manage online meetings for the intended organizer accounts.
4. Register a **Web** redirect URI for each Chamilo host using the plugin: `https://YOUR-CHAMILO-HOST/conference/teams-auth/callback`.

See [Microsoft's application access policy documentation](https://learn.microsoft.com/en-us/graph/cloud-communication-online-meeting-application-access-policy) for the policy setup. Keep the client secret on the server and do not include it in invitations or screenshots.

#### Chamilo configuration

1. Ensure that the platform database is up to date (see [Upgrading Chamilo](../installation/upgrading.md)).
2. In **Administration > Plugins**, install Microsoft Teams and open its configuration.
3. Enter the tenant ID, client ID and client secret. Choose whether to enable personal and global conferences and set the default visibility of the course tool.
4. Save the configuration and enable the plugin. Verify that the Microsoft Teams course tool and the enabled conference scopes are available to the intended users.
5. Before operational use, test creation, joining as an organizer and as an authorized learner, and cancellation on a test portal with your own Microsoft tenant.

Course teachers manage meetings in their authorized course context. Personal conferences are managed by their owner; global conferences are managed by platform administrators. Chamilo checks access to the relevant course, session, group and portal when processing meeting requests. Microsoft Teams applies its own guest, anonymous participation and lobby policies.

Application credentials are used for meeting management. Organizers complete a Microsoft sign-in when joining a meeting, and Chamilo verifies their identity. Other authorized participants are redirected to Teams, where the tenant's policies determine whether a Microsoft account is required. Chamilo does not persist delegated access or refresh tokens from the organizer join flow.

#### Calendar and lifecycle

The course Agenda integration is internal to Chamilo and does not require the `Calendars.ReadWrite` Graph permission. Invitations and exported ICS calendar files use a protected Chamilo meeting link. Editing and cancelling a meeting updates its linked course Agenda entry when one exists.

Disabling or uninstalling the plugin removes its course-tool links through the standard plugin lifecycle. Historical meeting records are retained. Recording import, transcripts and attendance artifact synchronization are not included in this initial integration.

See [Microsoft Teams for teachers](../../teacher-guide/collaboration-and-communication/video-conferencing.md#microsoft-teams) for the meeting workflow.

## Choosing Between BBB and Zoom

| Feature | BigBlueButton | Zoom |
|---------|--------------|------|
| Cost | Free (open-source), but requires your own server | Requires a Zoom subscription |
| Hosting | Self-hosted | Cloud-hosted by Zoom |
| Integration depth | Deep (built for LMS use) | Standard |
| Recording | Server-side, stored on your infrastructure | Zoom cloud or local |
| Whiteboard | Built-in | Built-in |
| Breakout rooms | Yes | Yes |

## Tips

* **Separate server for BBB** — BigBlueButton should run on its own dedicated server for best performance, not on the same server as Chamilo
* **Test before classes** — Always test the video conferencing setup before a live session
* **Check bandwidth** — Ensure your server and network can handle the expected number of concurrent users
