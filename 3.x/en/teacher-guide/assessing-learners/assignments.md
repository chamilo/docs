# Assignments

The assignments tool (also called "student publications") lets you collect work from learners — essays, projects, reports, or any file-based submission — and grade it.

## Creating an Assignment

1. Open the **Assignments** <img src="../../.gitbook/assets/icons/mdi-inbox-full.svg" alt="Assignments" data-size="line"> tool from the course homepage
2. Click **Create an assignment**
3. Fill in the details:
   * **Assignment name** — The name of the assignment (e.g., "Final Project Report")
   * **Description** — Instructions for learners, including what to submit and how it will be evaluated (supports rich text)
   * **Maximum score** — On what total will the assignment be graded
   * **Add to gradebook** — Add as an evaluated item in the assessment (gradebook) tool, so it can be part of reaching the course's goals
   * **Deadline** — The official (published) date and time after which submissions are flagged as late (uploads are still accepted)
   * **Ends at (completely closed)** — The hard cutoff date and time after which no upload is possible
   * **Add to calendar** — Create an event to reference this assignment submission date
   * **Submission type** — Choose between **Allow only text**, **Allow only files**, or **Allow files or online text**
4. Save

Once you have created an assignment, you can also:
* Upload template documents from inside the assignment detail page
* Assign the assignment to specific users (rather than all users of the course)

And once learners have submitted their assignments, you can:
* Export a PDF list of submissions
* Show a list of only the learners who have not submitted their assignment
* Download all assignments in a big ZIP
* Upload all corrections in a big ZIP
* Delete all corrections you submitted (this doesn't delete the learners' submissions)

### Multiple files and submission limits **v3.1**

In the assignment form, expand **Advanced settings** to configure how many files and submissions a learner may send:

* **Allow multiple files per submission** — Available when file submissions are allowed. Learners can select up to 10 files in the web submission form and submit them together. Chamilo packages two or more files as one ZIP archive; one selected file is stored as an individual file. Leave this option disabled for single-file uploads (the default).
* **Maximum number of submissions** — Enter a limit per learner for this assignment, or `0` for unlimited submissions (the default). The limit applies to file, batch and online text submissions. A ZIP batch counts as one submission, not one submission per file.

For example, enable multiple files and set the maximum to `3` to allow a learner to turn in an initial draft, a revised draft and a final version. Each submission can contain up to 10 files and receives its own grade and feedback. The learner sees the number of submissions used and cannot create another submission once the limit is reached.

The platform-wide single-submission setting (`work.allow_only_one_student_publication_per_user`) takes precedence over the assignment's limit. See [Assignment settings](../../admin-guide/platform-settings/work-settings.md). The limit is enforced on the server, including mobile and legacy submission flows; the multi-file selection interface described here is the web interface.

All original files must satisfy the assignment's file format restrictions and the platform's upload policy. Batch submissions also require ZIP support on the server and permission to store ZIP files. Use **Download** to retrieve the archive during grading; open its contents locally, then grade the submission once. Chamilo does not create a separate grade or individual in-platform preview for every file inside the generated archive.

See [PR #9680](https://github.com/chamilo/chamilo-lms/pull/9680).

## Assignments for Groups

When the course has groups, the assignment form can show **This is an assignment by groups**. Enable it to create one assignment that is shared across the groups in the selected **Group category**. If group categories are disabled, Chamilo can apply the assignment to all groups.

Configure the shared assignment from the normal Assignments tool, not from inside one particular group. Learners access the same assignment from their own group context, so the assignment does not need to be duplicated once per group.

If several group categories exist, select the category whose groups should receive the assignment. The option is not offered while you are already inside a specific group context.

## How Learners Submit

Learners open the assignment and:

1. Click **Upload file** or the submission button
2. Select a file from their computer, or select several files together if multiple-file submissions are enabled (from v3.1) (or write text directly, depending on configuration)
3. Add an optional comment
4. Submit

Learners can see whether they have already submitted and, if allowed, update their submission.

### File upload validation

Chamilo rejects empty uploaded files. A file named with the `.zip` extension must be a readable, consistent ZIP archive containing at least one non-directory entry with non-zero size. Archives containing only directories or empty files are rejected, as are invalid ZIP files; the server must have ZIP support for ZIP uploads.

If a submission fails, check that the original file is not empty, open or recreate the ZIP if necessary, and retry before the assignment deadline. These checks do not replace the course's file type and size restrictions or optional [antivirus scanning](../../admin-guide/security/antivirus-upload-scanning.md). They do not prohibit valid online text submissions. See [PR #9500](https://github.com/chamilo/chamilo-lms/pull/9500).

### Rich-Text (HTML) Submissions

When you configure **Allow only text** or **Allow files or online text**, learners can write a formatted answer in the online editor rather than upload a separate document. Chamilo sanitizes the submitted HTML and stores it as an `.html` submission file. It remains subject to the assignment's existing access and deadline rules.

In the teacher's submission list, use **Preview** to open an available HTML submission, or **Correct and rate** to see its content in the review dialog before adding feedback and a score. The HTML is presented safely rather than executed as a learner-supplied script. See [PR #9410](https://github.com/chamilo/chamilo-lms/pull/9410).

## Reviewing Submissions

![The assignment submissions list showing student names, dates, files, and grading status](../../.gitbook/assets/assignments-submissions-list.png)

As a teacher, open an assignment to see the list of all submissions:

* **Student name** — Who submitted
* **Submission date** — When the work was submitted
* **File** — Download the submitted file
* **Status** — Whether the submission has been graded
* **Comments** — Any comments left by the learner or by you

### Following an Assignment

Teachers and eligible session tutors can choose to follow an individual assignment and receive notifications when a learner comments on one of its submissions.

1. Open the assignment's detail page from the **Assignments** tool.
2. Select **Follow** (bell icon). The button changes to **Following**.
3. Select **Following** again to stop following that assignment.

The teacher who creates a new assignment follows it automatically and may unfollow it later. Following is personal to each teacher or tutor; it does not subscribe the whole course. Learners do not have this control. Notifications go only to active followers who still have the appropriate course or session role; the author of the comment does not receive a notification for their own comment.

**Important:** Notifications are sent only when the course setting `email_to_teachers_on_new_work_feedback` is enabled (value `1`, **Yes**). Following an assignment by itself does not override a disabled course setting. This concerns learner comments on submissions, not every assignment edit or file upload. Delivery also depends on the portal's messaging/email configuration.

### Grading a Submission

![The assignment grading view with score input, feedback field, and corrected file upload](../../.gitbook/assets/assignment-grading-view.png)

1. Click on a submission to open it
2. Review the submitted file
3. Enter a **score**
4. Write **feedback comments** for the learner
5. Optionally upload a **corrected file** as an attachment
6. Save

### Private Comments for Teachers **v3.1**

When you **Correct and rate** a submission, tick **Private (teachers only)** before you send a comment to keep it between the course staff. Use it for notes such as a suspected plagiarism case or a reminder for a colleague who will grade next. When this option is ticked, **Send mail to student** is disabled, and a hint reads **The learner will not see this comment and will not be notified.**

A private comment:

* Is shown with a lock badge labelled **Private (teachers only)** in the comments list
* Can be read and written by the course teachers and tutors, and by the general coaches and course coaches of the session
* Is never shown to the learner, and does not count in the comment total the learner sees
* Is never announced by e-mail or notification

A file attached to a private comment is private too. The score is not: if you change it while sending a private comment, the learner sees the new score.

When you export a PDF list of submissions, private comments are left out by default. If the assignment contains at least one private comment, the export dialog shows an **Include teacher-only comments** checkbox, which is unticked until you choose otherwise. Tick it to add those comments to the teacher's PDF, each labelled **Private (teachers only)**. If the assignment has no private comments, the checkbox is not shown and the export starts immediately. Learners never receive private comments in an export.

### AI-Assisted Grading

If AI tools are configured on your platform, you may see an **AI grading** option when reviewing submissions. This uses an AI model to suggest a score and feedback for open-ended work. See [AI Grading](../ai-tools/ai-grading.md) for details.

## Managing Submissions

Group actions:
* **Download assignments package** — Download all submissions as a single ZIP file for offline review
* **Upload corrections package** — If you downloaded all submissions in a single ZIP file, edited the files in place on your computer and zipped them again, you can send the zip as a package of corrections. Do not change filenames or it will not work.
* **Late submissions** — Submissions after the deadline are flagged but may still be accepted depending on your settings

Individual submission actions:
* **Upload correction** — Upload a correction for one learner 
* **Download** — Download the submission of one learner
* **Correct and grade** — Add a correction and a grade to the learner's submission 
* **Edit** — Edit the document title or the previous feedback on the submission
* **Move** — Transfer a submission between assignment folders (e.g. if the student submitted in the wrong assignment)
* **Visibility** — Control whether learners can see each other's submissions

## Duplicating an assignment into a session **v3.1**

Open the **Assignments** tool from a course within the target session. Teachers with the appropriate permissions can see eligible base-course assignments marked **Original assignment** in the session's assignment list. Use **Duplicate** on an eligible original and confirm the action to create its session-specific copy.

The session copy is the assignment to manage and grade in that session; the original is not edited or deleted from this list. Submissions and grades are independent of the original assignment and of copies in other sessions. Chamilo also preserves the assignment's multiple-file and submission-limit settings when duplicating it.

The action is not available for every original: assignments restricted to groups, or with additional resource links or a visibility schedule, are not eligible for this duplication workflow. If the learning path in a session references an eligible original assignment, Chamilo can create or reuse the session copy when the activity is accessed. The learning path's original reference does not have to be replaced manually.

See [PR #9622](https://github.com/chamilo/chamilo-lms/pull/9622) and [PR #9680](https://github.com/chamilo/chamilo-lms/pull/9680).

## Linking to the Gradebook

Assignment scores can be included in the course gradebook ("Assessments" tool). This allows assignment grades to contribute to the learner's overall course grade and certificate eligibility. See [Gradebook](gradebook.md) for details.

## Reviewing submissions grouped by learner

For teachers, the assignment detail now groups submissions by student. The initial table shows each learner and the **Number submitted**; open a learner's row to inspect their submissions and access the usual feedback and grading actions. This avoids repeating a learner's identity across the top-level list when multiple submissions are allowed.

The grouping is a presentation change, not a change to submission permissions, deadlines or grading. See [group submissions PR #9424](https://github.com/chamilo/chamilo-lms/pull/9424).

## Sending reminders only to selected learners

Open **Users without submission** from the assignment detail to review learners who have not yet submitted. Select the specific users you want to contact and choose **Remind all selected users**; confirm before sending. **Send email to all** remains available when every learner without a submission should receive a reminder.

A selection is required for the selective action. Check the recipient list before confirming; sending a reminder is an actual email operation, not just a preview. See [selective reminders PR #9386](https://github.com/chamilo/chamilo-lms/pull/9386).

## Pending assignments across your courses

**Pending assignments** lists, in one table, the work learners sent in all the courses you correct, so that you can see what is left to correct without opening each course (from v3.1). It shows the course, the assignment, the learner, the submission, its score, the date it was sent, whether it has been reviewed, and whether a correction was uploaded.

* Filter the list by **Course** and by **Status** (**All**, **Not reviewed**, **Reviewed**), then click **Search**. Click a column header to sort by it.
* **Highlighted in the gradebook** keeps only the work of the learners that the [list view of the gradebook](gradebook.md) of the course highlights in **Yellow** (at least one manual validation item completed) or in **Green** (minimum certification score reached, and not yellow), in the course and session of each work. The default, **None**, does not filter. The colours follow the root category of the gradebook, as its list view does by default; a course without a minimum certification score has no green learner, and no learner is yellow when `gradebook_highlight_manual_validation` is off.
* **Preview** opens the submitted file in a new tab. An HTML file is shown in the correction dialog instead, as in the assignment tool.
* **Correct and rate** opens the same correction dialog as in the assignment tool, without leaving the list: add a comment, a score or a corrected file, and choose whether to notify the learner. The list is refreshed when you send it.
* **Download** downloads the submitted file, when there is one.

The list holds the work of:

* the courses where you are a teacher: the work sent in the course itself and, when the administrator enabled `assignment_base_course_teacher_access_to_all_session`, the work sent in every session of the course;
* the course of a session where you are the course coach, and every course of a session where you are the general coach.

A course where you are only a learner never appears. Platform administrators see the work of every course of the portal. Learners cannot open the list.

Depending on how the administrator configured the portal, you reach the list in one of two ways. Either use the **Pending assignments** entry under **My courses** in the main menu, or use the **Pending assignments** button at the top of the **My courses** page. Both are hidden by default; see [Display settings](../../admin-guide/platform-settings/display-settings.md#show_tabs) and [Assignment settings](../../admin-guide/platform-settings/work-settings.md#my_courses_show_pending_work). The list replaces the former `main/work/pending.php` page, whose address now redirects to it.

## Tips

* **Be specific in instructions** — Clearly describe what learners should submit, the expected format, and evaluation criteria
* **Set realistic deadlines** — Use the Agenda tool to make deadlines visible in the course calendar
* **Use the corrected file feature** — Upload annotated versions of student work so they can see your specific corrections
* **Enable peer visibility carefully** — Allowing learners to see each other's work can encourage learning but may not be appropriate for all assignments
