# Video Conferencing

Chamilo integrates with video conferencing platforms to let you run live sessions directly from your course. Supported platforms include **BigBlueButton**, **Zoom** and **Microsoft Teams** (from v3.1).

For a direct call between two individual users in the **floating platform chat**, see [One-to-One Video Calls](../../student-guide/video-calls.md). That WebRTC feature is separate from scheduled course meetings and does not require a BigBlueButton, Zoom or Microsoft Teams meeting.

> Video conferencing must be configured by your platform administrator. If you do not see the video conferencing tool in your course, contact your administrator.

## Starting a Video Session

1. Open the **Video conference** <img src="../../.gitbook/assets/icons/mdi-video.svg" alt="Video" data-size="line"> tool from the course homepage (or from the sidebar)
2. Click **Start a meeting** (or a similar button depending on the configured platform)
3. A new video conferencing room will open in a new browser tab

## Inviting Learners

Once a meeting is running, enrolled learners can join it by:

* Clicking the same **Video conference** tool in their course homepage
* Clicking the join link in an announcement or message you send them

## BigBlueButton

If your platform uses the BigBlueButton plugin, the meeting itself runs in BigBlueButton, where the usual conference features (audio/video, screen sharing, whiteboard, in-meeting chat, breakout rooms) are available. The Chamilo plugin specifically adds:

* **Recording management** — If recording is enabled by the administrator, recordings made during the session are listed inside the course so learners can replay them
* **Pre-upload presentation documents** — Attach a presentation file to a meeting so it is loaded into BigBlueButton when the room opens
* **Calendar integration** — Scheduled meetings are surfaced in the course agenda
* **Course / group / global rooms** — Run a single course-wide room, separate group rooms, or a platform-wide room

### Group conferences

If group conferences are enabled for your course, a separate option controls whether learners may start conferences in their own groups. Learners cannot start a group meeting simply because group conferences exist. If course settings are disabled by your administrator, the portal settings control these options. See [BigBlueButton configuration](../../admin-guide/integrations/video-conferencing.md#advanced-course-settings).

You set both options in the **Videoconference** section of the [course settings](../creating-your-course/course-settings.md#videoconference): **Allow conference in groups** and **Allow students to start conference in their groups.** (from v3.1)

When both are enabled, a learner opens the videoconference tool of the course and selects one of their groups in the **Groups** list. The **Enter the videoconference** button appears below the list, and starts the conference of that group if it is not running yet. The list only shows the groups the learner is a member of. This also works in a session: a learner of the course in a session enters the conference of their group from inside that session. (from v3.1)

### Learning analytics

After a BigBlueButton meeting has ended, open **Learning analytics** from its entry in the Video conference tool (from v3.1). The report becomes available after a platform administrator imports the original post-events JSON for that meeting.

The report shows meeting dates and duration, attendee names as reported by BBB, moderator status, and participant duration. Depending on the data supplied by BBB, it also shows messages, talk events, raised hands, reactions, poll votes and talk time. A dash means the metric was not available; it is not the same as zero.

Use **Download analytics JSON** to save the normalized report. Only administrators can import or remove reports. Access is limited to authorized teachers and session coaches in the matching course, session and group context. Starting a group conference as a learner does not give access to analytics.

The report is a snapshot of manually imported BBB data, not a live dashboard or a substitute for the Attendance tool. If no report is available, ask your administrator to check the meeting identifiers and import the report.

## Zoom Integration

If your platform uses Zoom, meetings are created and managed through Zoom's interface. Chamilo provides the integration point for launching and joining meetings from within the course.

## Microsoft Teams

If your administrator has enabled the Microsoft Teams plugin, open **Microsoft Teams** from the course homepage or the course navigation (from v3.1). The meeting list shows upcoming and past conferences, including cancelled meetings.

### Create a course meeting

1. Select **Start meeting** for an immediate meeting or **Schedule meeting** for a future session.
2. Enter a title. For a scheduled conference, also enter its start and end dates and times. An immediate meeting is created with a one-hour duration.
3. Optionally select **Create a course announcement for this meeting** to notify learners or **Add to calendar** to create an entry in the Chamilo course Agenda.
4. Select **Start meeting** or **Schedule meeting** to create the conference.

The meeting list and details page provide actions according to your permissions and the meeting status. Use **Join meeting** to enter the conference, **Copy meeting link** to share its protected Chamilo link, or **Add to calendar** to download an ICS file. You can edit or cancel eligible meetings. The linked course Agenda entry is updated when the meeting changes; cancellation retains the historical entry but removes its join action.

### Join a meeting

The organizer signs in to Microsoft using the same account used to organize the meeting. Authorized learners can follow the Chamilo meeting link without needing an account in the organizer's Microsoft tenant, subject to Microsoft Teams guest, anonymous participation and lobby policies. Chamilo checks access before redirecting the participant to Teams.

Share the protected Chamilo link, rather than the raw Microsoft Teams meeting URL, so that Chamilo can perform its access checks. If a participant cannot join, check their course or session access and ask the administrator to review the Teams tenant configuration.

### Personal and global conferences

When enabled by the administrator, the platform videoconference menu provides access to Microsoft Teams outside a course. Use **Personal conferences** to manage your own meetings or **Global conferences** to view platform-wide meetings. Only platform administrators manage global meetings.

Microsoft Teams recordings, transcripts and attendance artifacts are not imported by this initial integration. For configuration details, see [Microsoft Teams administration](../../admin-guide/integrations/video-conferencing.md#microsoft-teams).

## Tips

* **Schedule in advance** — Use the Agenda tool to schedule video sessions and send reminders
* **Test your setup** — Check your microphone and camera before the session
* **Record for absent learners** — If recording is enabled, share the recording link after the session for learners who could not attend
* **Combine with other tools** — Share presentation files in Documents before the session, and follow up with a Forum discussion afterward
