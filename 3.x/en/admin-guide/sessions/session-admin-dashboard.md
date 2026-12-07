# Session Admin Dashboard

The session admin dashboard, at `/admin-dashboard`, lists every course of the current URL as cards. Each card has a **Register student** action: you select the learner on the next page and, when you validate, Chamilo creates a new session with that course and that learner, and sends the learner a subscription notification.

The dashboard is available to platform administrators and session administrators. Other users cannot open it.

## Finding a course

On a portal with many courses, use the search panel above the course cards. It is open when the page loads; **Hide search** closes it and **Advanced search** opens it again.

* **Search by title** — the list updates while you type. The search matches any part of the course title and ignores case and accents: `cari` finds "Cariste", and `elevation` finds "Élévation".
* **Category** — shows the courses of the selected category and of all the categories below it, however deep: selecting a parent category shows the courses of its sub-categories, of their own sub-categories, and so on. Selecting a sub-category does not show the courses of its parent. Each category appears with its path (for example "Logistics / Warehouse / Forklift"), and the list offers only the categories used by the courses of this URL, along with their parent categories. Clear the selector to see every category again.

The two filters combine: with a title and a category, a course must match both to stay in the list. **Matching courses** shows how many courses are left out of the total. When no course matches, the page shows **No results found**.

## Sending an invitation again

On the **Register student** page, search for the learner, then use the button on their row:

* **Send course invitation** — the learner has no session with this course yet. Chamilo creates a new session with the course and the learner, open from now for one week, and sends the invitation e-mail.
* **Resend invitation** — the learner already follows this course in a session of this URL. Instead of creating another session, Chamilo restarts that session as if the invitation were sent now: it opens now and closes one week later (for learners, for the dates shown, and for coaches alike), and the invitation e-mail is sent again. When the learner has several such sessions, the most recent one is restarted.

Resending changes the dates of the whole session, for every user in it. Any session administrator who can open the dashboard can resend an invitation for any session of the URL, as with the other actions of the dashboard.
