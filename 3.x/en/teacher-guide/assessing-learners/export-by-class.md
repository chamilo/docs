# Exporting several surveys by class **v3.1**

The **Surveys** tool can export the answers of several surveys at once as a single Excel workbook with one worksheet per class (user group) of the course. It is meant for peer evaluations, where each learner answers the same questions about every member of a class.

## Before you start

* The surveys must contain template questions with the `{{student_full_name}}` placeholder (and optionally `{{class_name}}`), and the template questions must have been multiplied with the **Multiply questions** action, which generates one question per member of each class of the course.
* The course must have at least one class (user group) subscribed to it. Without a class the workbook holds a single "No classes" sheet.
* You must be a teacher of the course or an administrator. A coach can export only when the platform setting `survey.extend_rights_for_coach_on_survey` is enabled.
* The export is refused when the platform hides survey reporting, or when the results of the survey are hidden from teachers (administrators are not affected).

## Exporting

1. Open the **Surveys** tool of the course.
2. Tick the checkbox of each survey to export. Only the surveys you can delete are offered a checkbox. A bar showing how many surveys are selected appears above the list.
3. Click **Export by class**. The browser downloads `Report.xlsx`.

At most 50 surveys can be exported at once. A survey that does not belong to the current course (or session) makes the whole export fail.

## What the workbook contains

* One worksheet per class of the course. The sheet title is the class name (shortened to 31 characters, the Excel limit).
* Columns A and B hold the last name and first name of each member of the class, sorted by last name. Only members subscribed to the course (or to it in the current session) are listed; deleted users are left out.
* For every selected survey and every user who answered it, a header in row 1 reads `<survey group> - <user name>` and spans that user's columns. The survey group is the course group the survey is linked to (the `group_id` extra field); when there is none, the survey title is used. For an anonymous survey the user name is replaced by "Anonymous 1", "Anonymous 2", and so on.
* Row 2 repeats the template question of each column.
* From row 3 on, each row holds, for the class member of that row, the answer the user gave to the question about that member. Answers to multiple-response questions are separated by commas.

Cells whose text starts with `=` are stored as text, so an answer can never run as a formula when the file is opened.

Exporting one survey from its own reporting page (**Export by class** next to **Export Excel**) is unchanged: it keeps producing the per-class results sheet of that survey.
