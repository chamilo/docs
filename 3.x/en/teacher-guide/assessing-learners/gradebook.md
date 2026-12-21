# Assessments

The assessments (previously *gradebook*) aggregates scores from exercises, assignments, and other graded activities into a unified view of each learner's performance. It also controls certificate generation.

## How the Assessments Work

The assessments are weighted scoring systems. You define:

1. **Which activities** contribute to the grade (exercises, assignments, attendance, etc.)
2. **The weight** of each activity (how much it counts toward the final grade)
3. **The minimum certification score** (the threshold for earning a certificate)
4. **A minimum score per activity** — Each activity in the gradebook can have its own **Minimum score**. Learners who score below that minimum on a key activity can be prevented from achieving the objectives and earning the certificate, even if their overall weighted total is otherwise high enough.

Activities can be of 2 types:
* **Classroom activity** (or in-person activity), where grades have to be imported from some other source
* **Online activity** selected from the course, where grades are obtained through the fulfilling of the activity in the course

Chamilo calculates each learner's overall grade based on these weights.

## Setting Up the Assessment

1. Open the **Assessments** <img src="../../.gitbook/assets/icons/mdi-certificate.svg" alt="Gradebook" data-size="line"> tool from the course homepage
2. You will see the assessments overview, initially empty

### Adding Activities

1. Click **Add online activity**
2. Choose the type:
   * **Test** — Link a specific exercise from the course
   * **Assignment** — Link a student publication folder
   * **Learning path** — Link learning path completion
   * **Attendance** — Link an attendance sheet
   * **Forum thread** — Link a forum thread (which has to be graded manually)
   * **Survey** — Link a survey
3. Select the specific activity within the chosen type
4. Set the **Weight** for this activity (e.g., 30% for the midterm exam, 40% for the final project)
5. Set the **Minimum score** if applicable
6. Save

The total weight of all activities should add up to 100%.

### Sub-Categories

For complex grading schemes, you can create **sub-categories** to group related activities:

* **Example**: A "Homework" sub-category (weight: 30%) containing five individual assignments each worth 20% of the sub-category
* Sub-categories let you organize the assessment hierarchically while keeping the overall calculation simple

## Viewing Grades

![The gradebook overview table showing learner names, activity scores, and weighted totals](../../.gitbook/assets/gradebook-overview.png)

The assessment shows a table with:

* Each learner's name
* Scores for each activity
* The weighted total
* Whether the learner qualifies for a certificate

You can sort by any column to quickly identify top performers or struggling learners.

In the **list view**, learners who reached the minimum certification score are highlighted in green. When your administrator enables `gradebook_highlight_manual_validation`, learners who clicked **I have completed this step** in at least one [manual validation item](../adding-content/learning-paths.md#manual-validation-items) of a learning path of the course (and of the session, when the course is viewed in a session) are highlighted in yellow instead, and a legend above the table explains it. All attempts count, and the highlight does not depend on the score.

### Score Distribution Charts

Below the table, and on the **Graphical view** page, the assessment draws one bar
chart per activity plus one for the total. Each chart is a column chart: the
horizontal axis lists your score ranges from the lowest to the highest, and the
height of each bar is the number of learners in that range.

The **Total** chart also marks the class average. A red point sits on the range
that holds the average, and the legend gives the exact percentage.

These charts appear only when the score display rules are set. If you see the
message *To view graph score rule must be enabled*, define your ranges first
under the assessment's scoring settings.

## Certificates

To enable certificate generation:

1. In the assessment settings, set a **minimum certification score** (e.g., 70%)
2. When a learner's weighted total meets or exceeds this threshold (and they have not failed any per-activity minimum score), they can download their certificate
3. The certificate is generated from a template configured by the platform administrator

Once **Generate certificates** is enabled on the root category, a **Certificate validity (days)** field appears. Leave it at `0` for certificates that never expire, or set a number of days after which the certificate expires — Chamilo can then remind learners as that expiry date approaches, either automatically (cron, admin-configured) or manually from the certificates list.

![The category edit dialog with Generate certificates enabled and the Certificate validity (days) field set to 365](../../.gitbook/assets/gradebook-certificate-validity-field.png)

See [Certificates and Skills](../tracking-and-reporting/certificates-and-skills.md#certificate-validity-and-expiry) for more details.

## Linking to Skills

You can associate **skills** with the assessment. When a learner reaches the set objectives to complete the assessment, they can either get a certificate, get a skill or both. Skills are visible on their profile in the social network space. This builds a competency record over time.

## Exporting Grades

Click the **Export** <img src="../../.gitbook/assets/icons/mdi-export.svg" alt="Export" data-size="line"> button to download grades as a spreadsheet. This is useful for:

* Sharing grades with administrative systems
* Performing additional analysis outside Chamilo
* Keeping offline records

### Excel list export: numeric results

In the **list view**, the Excel (`.xls`) export writes each assessed activity and the total into three separate columns: **Percentage**, **Score** and **Max score**. The values are numbers, not a combined text such as `18 / 20 (90%)`, so you can calculate totals, averages and charts in a spreadsheet.

For example, an activity result of 18 out of 20 is exported as a percentage-formatted numeric cell (shown as **90.00%**), **18** in the score column and **20** in the maximum-score column. A learner with no recorded result has blank score cells, not zeroes. This applies specifically to the Excel export of the assessment list; it does not imply the same column structure for CSV, PDF or other export formats.

## Security Token on Action Links

Some links that used to change data on a plain GET now carry a per-session security token, so a link copied from an old page, a bookmark, or a link opened from another site no longer performs the action: the user is shown the "not allowed" page (or, for certificates, a "Security token expired, reload the page" message). Reload the page and use the button again. Users who click the buttons normally notice no change.

* Gradebook (course and "my gradebook" pages): delete or show/hide a category, evaluation or link; move a category or evaluation; create the missing categories; delete a learner's result or one attempt of it.
* Gradebook certificates list: **Generate certificates**.
* Session > Scheduled announcements: **Send pending announcements manually**. The scheduled sending done by cron (`app:send-scheduled-announcements` / `main/cron/scheduled_announcement.php`) is unaffected.

## Keeping learner names visible in the flat view

In the Assessments **flat view**, the learner's first-name and last-name columns remain frozen while the evaluation columns scroll horizontally. This makes wide score tables easier to inspect without losing track of the learner attached to each row. The change is visual only; it does not alter grades, weights, calculations or exports. See [frozen learner columns PR #9429](https://github.com/chamilo/chamilo-lms/pull/9429).

## Tips

* **Plan your weights early** — Define the grading scheme at the start of the course so learners know what to expect
* **Use sub-categories for complex courses** — Group assignments, quizzes, and participation into clear categories
* **Set meaningful pass thresholds** — The certification score should reflect actual competency, not just participation
* **Check regularly** — Review the gradebook periodically to ensure all activities are properly linked and scores are being recorded
