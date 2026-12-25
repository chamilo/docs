# Managing Sessions

## Creating a Session

![The session creation form with fields for name, dates, tutor, category, and visibility](../../.gitbook/assets/admin-session-create-form.png)

1. From the administration panel, click **Create a session**
2. Fill in the session details:
   * **Session name** — A descriptive name (e.g., "Spring 2026 Onboarding")
   * **Start and end dates** — When the session runs (optional — sessions can be open-ended). There are 3 sets of dates: Dates to display, dates to limit learners access and dates to limit tutors access
   * **Session tutor** — The person overseeing the entire session
   * **Category** — Assign to a session category for organization
   * **Visibility** — Control access and listing behavior
3. **Add courses** — Select one or more courses to include in the session
4. **Enroll learners** — Add individual users or classes of users
5. **Assign course tutors** — For each course, assign a teacher (course tutor)
6. Save

## Session Dates

Sessions support flexible date configuration:

| Date | Purpose |
|------|---------|
| **Display start/end** | When the session appears in learner listings |
| **Access start/end** | When learners can actually access the session content |
| **Tutor access start/end** | When tutors can access the session (often starts before and ends after learner access) |

This allows you to prepare the session before learners arrive and keep tutor access open after the session ends for grading and reporting.

## Session List

![The session list showing all sessions with name, dates, course count, learner count, and status](../../.gitbook/assets/admin-session-list.png)

The session list shows all sessions with:

* Session name
* Start and end dates
* Status (active, upcoming, past)

Use search and filters to find sessions by name, date, category, or status.

## Editing a Session

Click on a session to edit:

* Change dates, name, or category
* Add or remove courses
* Change course tutors
* Add or remove learners
* View tracking data for the session

## Scheduled Announcements

When the administrator enables `announcement.allow_scheduled_announcements`, administrators and authorized session managers can open **Scheduled announcements** from the session overview. Click **Add**, enter a subject and message, and choose a **Schedule type**:

* **Specific dispatch date** — Choose the date and time (in your browser's local time).
* **Dispatch based on the session's start/end dates** — Where the corresponding session access dates are defined, select a reference date and the number of days before or after it. This calculates a fixed dispatch date when you save.
* **Based on learner enrollment** — For a duration-based session, enter the number of days after each learner's registration. Use a value from zero to the session duration (zero means the enrollment date itself) (from v3.1).

For example, a rule with **Days after enrollment** set to 7 sends a welcome follow-up individually to learners as they reach seven days since enrolling. The reference is their enrollment in the session, not their first course access. Dates that fall before the announcement was created are skipped; the rule is not a catch-up mailing for all earlier enrollments. Only eligible current learners in the portal are considered, and expired session access is excluded (from v3.1).

Use **Tags** to personalize the message, and add an attachment if the corresponding extra field is configured. **Send to coaches** is available for fixed-date announcements when configured, not for enrollment-relative announcements. Save the rule. Its schedule type cannot be changed between fixed and enrollment-relative after creation; create a separate rule if needed.

The list shows sent counts and **Needs review** for enrollment-relative deliveries (from v3.1). **Send pending announcements** processes announcements that are already due for this session; it is not a preview or test-send action. Failed or uncertain individual deliveries are not automatically retried, to avoid duplicate messages. Review them before arranging any manual follow-up. Deleting an announcement also removes its delivery history.

For automatic processing, schedule the existing [scheduled announcements command](../platform-settings/crons-settings.md#scheduled-announcements).

## Recurring Training Follow-ups **v3.1**

Administrators can configure recurring plain-text reminders for eligible learners in sessions, based on incomplete learning paths or missing issued certificates. This portal-level job is disabled by default and must be scheduled separately from announcements. See [Recurring Training Follow-up Emails](../platform-settings/crons-settings.md#recurring-training-follow-up-emails) for settings, template placeholders and safe preview commands.

## Enrolling Users

![The session enrollment interface for adding individual users, classes, or importing via CSV](../../.gitbook/assets/admin-session-enrollment.png)

You can enroll users in a session by:

* **Individual enrollment** — Search for and add individual users
* **Class enrollment** — Add an entire class (group of pre-defined users) at once
* **CSV import** — Upload a file with user-session assignments

## Session Access

Learners access their sessions through **My sessions** in the sidebar. Sessions are organized into:

* **Current sessions** — Currently active
* **Past sessions** — Ended
* **Upcoming sessions** — Not yet started

## Enrollment via API

External systems can use the [Session Student Enrollment API](../../developer-guide/api/session-students.md) to list learner IDs, add selected learners or remove selected learners. These routes require platform administrator permissions and preserve other enrollments when a new list of IDs is submitted.

## Tips

* **Plan dates carefully** — Make sure tutor access dates extend beyond learner dates so tutors can set up and follow up
* **Use classes for recurring enrollment** — If you frequently enroll the same groups, create classes and assign them to sessions
* **Keep sessions organized** — Use categories and clear naming conventions for easy management
