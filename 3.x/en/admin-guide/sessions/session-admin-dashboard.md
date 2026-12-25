# Session Admin Dashboard

The session admin dashboard, at `/admin-dashboard`, lists every course of the current URL as cards. Each card has a **Register student** action: you select the learner on the next page and, when you validate, Chamilo creates a new session with that course and that learner, and sends the learner a subscription notification.

The dashboard is available to platform administrators and session administrators. Other users cannot open it.

## Finding a course **v3.1**

On a portal with many courses, use the search panel above the course cards. It is open when the page loads; **Hide search** closes it and **Advanced search** opens it again.

* **Search by title** — the list updates while you type. The search matches any part of the course title and ignores case and accents: `cari` finds "Cariste", and `elevation` finds "Élévation".
* **Category** — shows the courses of the selected category and of all the categories below it, however deep: selecting a parent category shows the courses of its sub-categories, of their own sub-categories, and so on. Selecting a sub-category does not show the courses of its parent. Each category appears with its path (for example "Logistics / Warehouse / Forklift"), and the list offers only the categories used by the courses of this URL, along with their parent categories. Clear the selector to see every category again.

The two filters combine: with a title and a category, a course must match both to stay in the list. **Matching courses** shows how many courses are left out of the total. When no course matches, the page shows **No results found**.

## Sending an invitation again

On the **Register student** page, search for the learner, then use the button on their row:

* **Send course invitation** — the learner has no session with this course yet. Chamilo creates a new session with the course and the learner, open from now for one week, and sends the invitation e-mail. The session is named after the learner's last name and first name, followed by the course title (for example *Doe John Introduction to safety*). If a session with that title already exists, a number is added, such as *#1* (from v3.1).
* **Resend invitation** — the learner already follows this course in a session of this URL. Instead of creating another session, Chamilo restarts that session as if the invitation were sent now: it opens now and closes one week later (for learners, for the dates shown, and for coaches alike), and the invitation e-mail is sent again. When the learner has several such sessions, the most recent one is restarted (from v3.1).

Resending changes the dates of the whole session, for every user in it. Any session administrator who can open the dashboard can resend an invitation for any session of the URL, as with the other actions of the dashboard (from v3.1).

## Giving a learner a temporary password

When a learner cannot log in (they forgot their password, or never received it), you can give them a temporary password from the **Register student** page. Enable **Temporary passwords** (`registration.user_temp_password`) in **Administration > Settings > Registration** first; it is off by default (from v3.1).

The search results then have a **Temporary password** column after **Local user**. Click **Generate** on the learner's row: Chamilo generates an 8-character code, such as `W4Q2V7B4`, and shows it in place of the button. Codes use only capital letters and digits that are easy to tell apart, without `0`, `1`, `I`, `J`, `L` and `O`. Give the code to the learner, who logs in on the login page with their username (shown in the **Username** column, not their e-mail address) and the code in the **Password** field.

* The code works **once**: after the learner has logged in with it, it is deleted and the button comes back.
* It expires after **Temporary password lifetime (seconds)** (`registration.user_temp_password_limit`), 1800 (30 minutes) by default or when the setting is empty. When you search again later, the row shows the code while it is still valid, and the button again once it has expired.
* Clicking **Generate** again is only possible once the previous code has expired or been used; a new code always replaces the previous one.
* The learner's own password does not change and keeps working.
* Only learners can get a code: the button does not appear for teachers, session administrators or platform administrators, nor for an inactive account. A session administrator only gets codes for the learners their search can show (the current URL, or every URL with `session_admin_access_to_all_users_on_all_urls`).
* A code does not log in an account that uses two-factor authentication.

Every login made with a code is listed under **Logins with a temporary password** in [Login Attempts](../security/login-attempts.md).
