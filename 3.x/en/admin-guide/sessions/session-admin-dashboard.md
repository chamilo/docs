# Session Admin Dashboard

The session admin dashboard, at `/admin-dashboard`, lists every course of the current URL as cards. Each card has a **Register student** action: you select the learner on the next page and, when you validate, Chamilo creates a new session with that course and that learner, and sends the learner a subscription notification.

The dashboard is available to platform administrators and session administrators. Other users cannot open it.

## Finding a course

On a portal with many courses, use the search panel above the course cards. It is open when the page loads; **Hide search** closes it and **Advanced search** opens it again.

* **Search by title** — the list updates while you type. The search matches any part of the course title and ignores case and accents: `cari` finds "Cariste", and `elevation` finds "Élévation".
* **Category** — shows the courses of the selected category and of all the categories below it, however deep: selecting a parent category shows the courses of its sub-categories, of their own sub-categories, and so on. Selecting a sub-category does not show the courses of its parent. Each category appears with its path (for example "Logistics / Warehouse / Forklift"), and the list offers only the categories used by the courses of this URL, along with their parent categories. Clear the selector to see every category again.

The two filters combine: with a title and a category, a course must match both to stay in the list. **Matching courses** shows how many courses are left out of the total. When no course matches, the page shows **No results found**.
