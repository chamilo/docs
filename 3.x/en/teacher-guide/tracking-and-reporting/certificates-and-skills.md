# Certificates and Skills

Chamilo allows you to award certificates to learners who meet specific achievement criteria, and to validate skills associated with those achievements.

## How Certificates Work

Certificates are linked to the **Assessments** (also called Gradebook). When a learner's grade meets or exceeds the minimum threshold you define, a certificate becomes available for them to download.

The workflow is:

1. Set up the [Assessments](../assessing-learners/gradebook.md) with your exercises, assignments, and other graded activities
2. Define a **minimum certification score** (e.g., 70%)
3. When a learner reaches that score, they can download their certificate (either within the Assessments tool itself, or from a learning path if you've configured the final step for that). As a teacher, you can also use the **Generate certificates** action in the gradebook to create the PDFs in batch for all eligible learners.

### Automatic certificates on SCORM completion

When a SCORM learning path is the sole certifying activity in a course or session, Chamilo can generate the certificate as soon as the enrolled learner reaches 100% progress, without requiring a page reload or a separate certificate step (from v3.1).

To configure this workflow, open the course's root assessment category, enable **Generate certificates**, set the minimum certification score and add the SCORM learning path as its only linked activity. The activity link must be visible and have a positive weight. The root category itself may be hidden.

This automatic issuance applies to a simple root category without other activities, manual evaluations, subcategories, a grade model or category dependencies. All applicable certification and course completion requirements still have to be met. Completing a SCORM path alone does not override those requirements, and it does not generate duplicate certificates. For more complex assessment configurations, continue using the usual Gradebook certificate workflow.

## Certificate Templates

Certificates use templates defined by the platform administrator. The template typically includes:

* The learner's name
* The course name
* The date of completion
* The score achieved
* A QR code or URL for online verification

The first time you open the certificate template manager for a course's Assessments (the **Attach certificate** icon in the gradebook), Chamilo automatically duplicates the platform's default certificate template into the course, so you never land on an empty page — the copy is yours to customize freely from there. If you later detach it (**Use the system default certificate instead**), reopening the manager does not recreate it a second time; only a course that has genuinely never had a certificate document attached gets one generated automatically.

### Course tracking placeholders in templates

Certificate templates can include tracking placeholders in addition to the learner, course and grade fields. The following placeholders are populated when Chamilo generates a certificate:

| Placeholder | Value |
|-------------|-------|
| `((time_in_course))` | Time the learner spent in the course for the current course/session context, formatted as elapsed time. |
| `((time_in_course_in_all_sessions))` | Sum of the learner's tracked time for this course **across its sessions**. It is a session aggregate, not necessarily the same as the current context's time. |
| `((start_date_and_end_date))` | First and last course connection dates for the current context. If both fall on one day, the label is the localized equivalent of **The [date]**; otherwise it is **From [first date] to [last date]**. |

These values come from learner tracking and represent **recorded activity**, not the course's planned duration or academic credit hours. The elapsed-time tags now use Chamilo's normal time formatting, without the previous abbreviated formatting. Preview the generated certificate with representative tracking data, especially when a course is reused in several sessions.

## Certificate Validity and Expiry

Certificates can be set to expire after a given number of days. In the [Assessments](../assessing-learners/gradebook.md) settings for the root category, once **Generate certificates** is enabled, a **Certificate validity (days)** field appears. Leave it at `0` (the default) for certificates that never expire, or set a number of days for a certificate to expire that many days after it was issued.

Each certificate's own expiry date is computed automatically from that setting when it is generated (or regenerated) — you do not set it certificate by certificate. The **Certificates** list shows an **Expiry date** column for each learner, reading **Never expires** when no validity period applies.

If the category has no validity period configured, you can still set (or change) an individual learner's expiry date by hand: click the pencil **Edit expiry date** button next to their entry and pick a date. This button is only available when the category itself has no validity period — once a validity period is set, expiry dates are managed automatically and can no longer be edited certificate by certificate.

![The Certificate list showing the Expiry date column for three learners](../../.gitbook/assets/gradebook-certificates-expiry-dates.png)

### Reminding Learners of an Upcoming or Past Expiry

Open the **Certificates** list for your assessment and click the **Expiring certificates** <img src="../../.gitbook/assets/icons/mdi-calendar-clock.svg" alt="Expiring certificates" data-size="line"> button to see which learners' certificates have expired or are about to. The page shows, per learner: the certificate's **Expiry date**, its **Status** (**Expired** or **Expiring soon**), and when a reminder about it was **Last reminder sent** (or **Never**). Use **Days ahead** to widen or narrow how far into the future "expiring soon" looks.

![The Expiring certificates page listing one expired and one soon-to-expire certificate](../../.gitbook/assets/gradebook-certificate-expirations.png)

To notify learners yourself:

1. Select the learners you want to remind (or select all)
2. Click **Send notification**
3. Review the preview of the e-mail that will be sent — separate previews are shown for the "expiring soon" and "expired" wording, depending on which of your selected learners fall into each case
4. Confirm by clicking **Send notification** again in the dialog

![The Send notification confirmation dialog previewing the expiring and expired e-mail wording](../../.gitbook/assets/gradebook-certificate-expiry-notification.png)

Each learner is notified in their own configured language, both by e-mail and by an internal Chamilo message. Sending again for the same certificate and the same expiry date is safe — Chamilo tracks what was already sent per certificate and won't spam a learner with duplicate reminders unless you explicitly resend.

Administrators can also schedule these same reminders automatically, on a recurring basis, without a teacher having to trigger them by hand — see [Cron Jobs Settings](../../admin-guide/platform-settings/crons-settings.md#certificate-expiry-reminders).

## Signed Certificate Credentials (Optional)

When the administrator enables signed certificate verification, learners can approve or withdraw publication of a verifiable credential from **My Certificates**. After approval, an administrator may issue the signed credential and optionally anchor its fingerprint on the Sepolia testnet. A public verification link checks the credential's signature, current consent, revocation and underlying certificate status; Sepolia anchoring is optional and uses a test network.

See [Signed Certificate Verification](../../admin-guide/maintenance/signed-certificate-verification.md) for the administrator workflow and important consent limits.

## Importing certificate templates from ZIP files

You can upload a ZIP package containing an HTML certificate template and its images when attaching a certificate to a course assessment. In the certificate template upload view, choose an `.html` file or a `.zip` archive. Chamilo imports the HTML template and embeds supported image assets so the certificate can be previewed and generated without exposing the extracted images as public files.

The ZIP must contain at least one `.html` or `.htm` file. HTML templates may be inside subdirectories; supported image formats are PNG, JPEG, GIF and WebP. Other file types, unsafe archive paths, symbolic links and oversized archives are rejected. If a package contains multiple templates, inspect the imported documents and select the intended certificate template before generating certificates for learners.

Preview a certificate with a test learner before bulk generation, especially when the layout references relative image paths or course-tracking placeholders. See [certificate ZIP import PR #9371](https://github.com/chamilo/chamilo-lms/pull/9371).

## Platform report for expired certificates

Portal administrators have an **Expired certificates** report in Global Reporting. It supports filtering by keyword, session, course, month and year, and lists the expiry date of each matching certificate. This is distinct from the teacher's **Expiring certificates** reminder view described above. See [Global expired certificate report PR #9372](https://github.com/chamilo/chamilo-lms/pull/9372) and the [Global Statistics guide](../../admin-guide/analytics/global-statistics.md).

## Skills

Skills represent competencies that learners acquire. In Chamilo:

* Skills can be linked to gradebook achievements
* When a learner earns a certificate, any associated skills are automatically validated
* Skills accumulate on the learner's profile, creating a competency record
* Skills can be organized hierarchically (e.g., "Data Analysis" under "Research Methods")
* Skills can be further evaluated by peers (360° evaluation)

## Viewing Certificate and Skill Status

As a teacher, you can see:

* Which learners have earned certificates in your course
* Which skills have been validated
* Learners' progress toward the certification threshold
* Which certificates have expired or are expiring soon, and whether a reminder was already sent for them

Learners can view their own certificates and validated skills from their profile, and can access the Skills Wheel to check what skills are in demand in their organisation.

If your platform uses academic transcripts, every certificate a learner earns also becomes a row of their transcript, with the score and the letter of the grading scale — see [Academic Transcripts](../../admin-guide/users/academic-transcripts.md).

## Tips

* **Set clear expectations** — Tell learners at the start of the course what they need to achieve to earn a certificate
* **Use meaningful skill names** — Skills should describe what the learner can do, not just the course name
* **Combine with portfolios** — Encourage learners to add their certificates to their portfolio
* **Extend certificates** — Ask your admin to enable the [Custom Certificate](../plugins/custom-certificate.md) plugin to unleash even more certificate templating power
* **Set a validity period for compliance-driven certifications** — If a certification needs periodic renewal (e.g. safety training), set **Certificate validity (days)** so learners get reminded before it lapses
