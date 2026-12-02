# Managing Courses

As an administrator, you can manage all courses on the platform regardless of who created them.

## Course List

![The course list showing all courses with title, code, category, enrolled users, and visibility status](../../.gitbook/assets/admin-course-list.png)

From the administration panel, click **Course list** to see all courses. The list shows:

* Course title and code
* Language
* Categories
* Visibility status

Use the **Advanced search** tool to find specific courses.

## Creating a Course

As an administrator, you can create courses and assign them to any teacher:

1. Click **Add course** from the administration panel
2. Fill in the course details (title, code, category, language)
3. Assign a teacher to the course
4. Save

Note: In Chamilo 1.11.x, the course code was shown as part of the course URL, and was impossible to change after the creation of the course. This behaviour changed starting in 2.x. The course code is not visible in the URL anymore, and future versions might allow teachers to modify the course code afterwards as it become less essential to the platform.

## Course creation and approval

Administrators can allow eligible non-administrators to create courses using `workflows.allow_users_to_create_courses` and, for roles other than teachers, the explicit `course:create` permission. See [User Roles](../users/user-roles.md#delegating-course-creation).

When `course.course_validation` is enabled, the modern creation form becomes **Create a course request** for eligible non-administrators. No course is created at submission time. If a terms and conditions URL is configured, the requester must accept those terms before submitting. The administrator uses the course request management workflow to review, approve or reject the request. Configure outgoing mail for notifications and verify approval with a dedicated test request. Administrator-created courses are not subject to this approval requirement.

The policy also prevents direct course creation through the API from bypassing required approval. Existing creation limits and other restrictions still apply. See [Course Settings](../platform-settings/course-settings.md) and [PR #9555](https://github.com/chamilo/chamilo-lms/pull/9555).

## Managing an Existing Course

Find a course in the list to access management options in the *Actions* column:

* **Information** — Show information about the course 
* **Course home** — Sends you directly to the course's homepage 
* **Reporting** — See engagement and performance data
* **Edit** — Change course title, category, visibility, and other settings
* **Create a backup** — Go to the maintenance section of the course, where you can create copies and do other things
* **Add to catalogue** — Add this course to the course catalogue
* **Delete** — Permanently remove the course and all its content

> Deleting a course removes all content, learner data, grades, and tracking information permanently. Consider exporting the course first as a backup.

After a course is deleted, its code stays reserved: no new course can use it. If you create a course with the same title, it gets another code, for example `MYCOURSE1` instead of `MYCOURSE`. Chamilo keeps a hidden record of the deleted course, so its internal ID is never given to a new course and the platform logs that mention it never point to the wrong course. The deleted course doesn't appear in the course list, the catalogue, statistics, searches or the API. Its address returns a "not found" error.

## Administrator integrations

Administrators can also synchronize selected course metadata using `PATCH /api/courses/{id}`, or request course deletion with `DELETE /api/courses/{id}`. These API operations require a platform administrator; a teacher cannot use them to bypass the course settings interface. Course deletion through the API may behave differently in multi-URL installations and does not use the maintenance screen's optional deletion of exclusive documents. See [Course Administration API](../../developer-guide/api/course-administration.md) before automating destructive operations.

## Bulk Operations

Select multiple courses in the list to perform batch actions such as deleting them. To export a course, enter the course and use the **Maintenance** tool — there is no bulk export action on the admin course list.

## Course Visibility Settings

Administrators can override the visibility set by teachers:

| Visibility | Effect |
|-----------|--------|
| **Public** | Accessible to everyone, including anonymous visitors |
| **Open** | Accessible to all logged-in users |
| **Private** | Only enrolled users can access the course |
| **Closed** | No one can access the course (except the teacher and admins) |
| **Hidden** | No one can view or access the course (except the admins) |
