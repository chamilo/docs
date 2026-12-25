# Forums

The forum tool allows you to host structured discussions within your course. Learners can post messages, reply to each other, and engage in threaded conversations.

## Forum Structure

![The forum category list showing categories, forums, and topic counts](../../.gitbook/assets/forum-category-list.png)

Forums in Chamilo are organized in three levels:

1. **Forum categories** — Top-level groupings (e.g., "General Discussions", "Module 1 Questions")
2. **Forums** — Individual discussion boards within a category
3. **Topics (threads)** — Individual discussion topics within a forum, each with a chain of replies

## Creating a Forum Category

1. Open the **Forums** <img src="../../.gitbook/assets/icons/mdi-comment-quote.svg" alt="Forums" data-size="line"> tool from your course homepage
2. Click **Add a forum category**
3. Enter a **Category name** and optional description
4. Save

## Creating a Forum

You can only add a forum once at least one category exists.

1. Within a category, click **Add a forum**
2. Fill in the basic details:
   * **Title** — The name of this discussion board
   * **Description** — An optional description of the forum's purpose
   * **Create in category** — The category this forum belongs to
3. Open **Advanced settings** to configure:
   * **Publication date** / **Closing date** — Optional time window during which the forum is open
   * **Moderated forum** — Require new posts to be approved by a teacher before they become visible
   * **Can learners edit their own posts?** — Allow or prevent learners from editing posts after submitting
   * **Allow users to start new threads** — When set to No, learners can only reply to existing threads
   * **Default view type** — Choose how posts are displayed: **Flat**, **Threaded**, or **Nested**
   * **For Group** — Attach this forum to a course group
   * **Public access / Private access** — For group forums, decide whether any course member can read it or only group members
4. Save

If the course visibility is set to "Open to the world", the form also shows an **Allow anonymous posts?** option. This option is hidden in courses with restricted visibility.

## Question and answer forums (Chamilo 3.1)

Use this forum mode when you want learners to formulate their own answers before reading their classmates' contributions.

1. Create or edit a forum and open **Advanced settings**.
2. Enable **Question and answer forum**. Learners cannot start their own threads in this mode.
3. Enable **Can learners edit their own posts?** if learners should be allowed to revise their own answers during the first 30 minutes.
4. Set publication and closing dates if needed, save the forum, then create a topic containing the question you want learners to answer.

Learners can read the opening question and their own contributions, but other learners' replies become available only 30 minutes after their first answer to that topic. The page displays the time when replies become available. Additional posts do not restart the timer. Learners can use **Refresh** when the waiting period has elapsed. After that point, learners can no longer edit their posts in the topic, even when editing is enabled; only teachers can delete posts in this mode. Normal forum availability, moderation and access restrictions still apply.

Teachers can review contributions without waiting for the learner's timer. This is a per-forum option, distinct from the course or platform participation setting described below, which normally unlocks replies immediately after participation.

## Managing Topics

Learners (and you) can create new topics within a forum. As a teacher, you can:

* **Pin a topic (sticky message)** — Mark a thread as sticky when you create or edit it so it always appears at the top
* **Lock a topic** — Prevent further replies
* **Edit or delete posts** — Moderate the discussion
* **Move a topic** — Transfer a topic to a different forum
* **List the posts from the newest** — A thread lists its posts from the oldest. The arrows button of the thread's toolbar (**Newest first**) lists them from the newest, to follow the latest activity of a long thread; click it again (**Oldest first**) to go back. In the threaded and nested views, the replies of each post are listed from the newest. Learners always read the thread from the oldest post, and inside a learning path everyone sees the newest posts first.

On very long threads, your platform may only show part of the posts of each thread to everyone except platform administrators — you included — when the administrator sets **Maximum posts shown in a forum thread** (`thread_max_posts_for_non_admins`, see [Forums Settings](../../admin-guide/platform-settings/forum-settings.md)). In the threaded and nested views, the limit applies to the replies of each post: you see the first replies in the Forums tool, and the latest ones inside a learning path, where the limit applies to administrators too. Listing the posts from the newest shows you the latest ones instead. Ask an administrator if you need to read the other posts of such a thread.

## Forum Scoring

When creating a new thread as a teacher, you can enable **Grade this thread** under Advanced settings. You then set a maximum score, a column header for the gradebook, and a weight in the report. You can also enable **Thread scored by peers**, which requires each learner to qualify at least two other learners before their own score counts.

To grade, click **Grade thread** on the thread in the forum's thread list. The window lists the learners who posted in the thread, with a score field for each. Click a learner's name to open their participation before scoring it: the number of course users, the number of posts in the thread, how many of them are the learner's and their share of the thread, then each post the learner wrote, with its attachments. You can save the learner's score from this window too. A red bin next to each post deletes it after confirmation, for example to remove an off-topic or duplicate message before grading; the counts are updated, and a learner left without any post disappears from the list. The bin is not shown once the gradebook has locked the thread's score.

## Participation Requirements and Category Information

Administrators can optionally enable three forum-wide behaviors under **Administration > Configuration settings > Forums**:

* **Show thread replies only after participating** (`show_thread_replies_after_participation`) — A learner sees the thread's opening message, but not other people's replies until they have contributed a post. Teachers, administrators, session coaches and group tutors are not subject to this restriction. A learner's post waiting for moderation still counts as participation, although normal moderation rules still apply.
* **Show the forum category description in threads** (`show_category_description_in_thread`) — The category title and an excerpt of its description appear above the discussion. **Read more** expands long descriptions.
* **Posts required to complete a forum thread** (`thread_participation_progress_posts`) — When greater than `0`, a progress bar shows a learner's post count against the configured target. Posts awaiting moderation count. Setting it to `0` hides the bar.

The progress target is an informational indicator, **not** the threshold for unlocking replies: in an ordinary participation-gated forum, posting once is sufficient to lift that restriction. A [question and answer forum](#question-and-answer-forums-chamilo-31) retains its separate 30-minute waiting period (from v3.1). These settings are disabled by default. See [Forums Settings](../../admin-guide/platform-settings/forum-settings.md).

These three settings apply to every course of the platform, unless the administrator also enables **Forum participation settings can be changed by course** (`forum_participation_can_be_modified_in_course`). Each course then chooses its own values in the **Forum Settings** section of its [course settings](../creating-your-course/course-settings.md#forum-settings) — for example to hide replies until learners post in some courses only, while the platform settings stay disabled. A course that keeps **Use the platform setting** follows the platform value.

## Administrator-managed forum access (Chamilo 3.1)

A platform administrator can restrict the Forum tool in a specific course using private, administrator-managed user extra fields. These restrictions apply to teachers as well as learners unless they are platform administrators. Affected users may not see the tool in the course navigation and cannot use a direct link to bypass the covered access checks.

This is separate from group privacy, question and answer forums and participation requirements. Matching the administrator's rules does not grant new course or forum permissions. If an expected participant cannot access the forum, ask your administrator to check the course tool access policy and the user's assigned field values. See [Course Settings](../../admin-guide/platform-settings/course-settings.md).

## Forum discussions inside a learning path

When learners open a forum discussion **from a Learning Path step**, its replies are displayed **newest first**. In the threaded and nested views, the opening post stays at the top and the latest replies come right under it, each reply followed by its own replies, also newest first — so learners see their reply right after posting it. A post without parent in the thread is shown as a reply to the opening post. Ordinary forum navigation outside the learning path retains its normal ordering. The forum page hides redundant **Back to threads** and **Back to learning path** actions in this embedded context; learners should use the learning path player's navigation to move to another step.

A learning path of the base course used in a session can open threads of the base course. Learners of the session can only read them when the administrator enables **Show the base course forum threads in sessions** (`share_forums_in_sessions`, see [Forums Settings](../../admin-guide/platform-settings/forum-settings.md)). Their replies are then only seen in their session, and you manage these threads from the base course only. (from v3.1)

If learners open the same discussion from the regular **Forums** tool, they use the normal forum navigation and chronological post order. This contextual behavior was corrected in [PR #9163](https://github.com/chamilo/chamilo-lms/pull/9163).

## Notifications

Each forum and thread has a **Notify me** toggle that you and your learners can use to subscribe to email notifications about new posts. Notifications are a per-user subscription and are not configured when creating the forum.
