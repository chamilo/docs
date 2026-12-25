# Forums Settings

Behaviour of the course **Forums** tool.

Access these settings under **Administration > Configuration settings > Forums**. This category contains **17 settings**, listed below with the title and comment shipped in the platform's settings fixtures (`SettingsCurrentFixtures.php`).

> The variable name in code is shown in monospace. Use it when scripting via the API or when you need to change those settings at a global level by editing [`config/settings_override.yaml`](https://github.com/chamilo/chamilo-lms/wiki/Configurations#configsettings_overridesyaml).

## Settings

### `allow_forum_category_language_filter`

**Forum categories language filter**

Add a language filter to the forum view to only see categries configured in a specific language. Requires using the 'language' extra field on the 'forum_category' entity.

*Default: `false`*

### `allow_forum_post_revisions`

**Forum post review**

Enable this option to allow asking for a review or a translation to one's post in a forum. When extensively configured, can be used to collaborate with other users in a language-learning forum.

*Default: `false`*

### `community_managers_user_list`

**Community managers list**

Provide an array of user IDs that will be considered community managers in the special course designated as global forum. Community managers have additional privileges on the global forum.

### `default_forum_view`

**Default forum view**

What should be the default option when creating a new forum. Any trainer can however choose a different view for every individual forum

*Default: `flat`*

### `display_groups_forum_in_general_tool`

**Display group forums in general forum**

Display group forums in the forum tool at the course level. This option is enabled by default (in this case, group forum individual visibilities still act as an additional criteria). If disabled, group forums will only be visible through the group tool, be them public or not.

*Default: `true`*

### `first_reply_min_words`

**Minimum words for first forum reply**

Minimum reply length when the user has no previous post in the same forum thread. A shorter reply is refused with a message that gives this minimum and the number of words the reply contains. Only the words of the text count, not its formatting. It applies to every user replying to a thread, but not to the opening post of a new thread. Set to 0 to accept replies of any length.

*Default: `0`*

### `forum_fold_categories`

**Fold forum categories**

Visual effect to enable forum categories folding/unfolding.

*Default: `false`*

### `forum_participation_can_be_modified_in_course`

**Forum participation settings can be changed by course**

When enabled, teachers can choose in the Forum section of the course settings whether their course hides thread replies until the learner posts, shows the category description in threads and how many posts the participation progress bar expects, instead of following the platform settings.

*Default: `false`*

### `global_forums_course_id`

**Use course as global forum**

Set the course ID (numerical) of a course reserverd to use as a global forum. This replaces the 'Social groups' link in the social network by a link to the forum of that course.

*Default: `0`*

### `hide_forum_post_revision_language`

**Hide forum post review language**

Hide the possibility to assign a language to a forum post review.

*Default: `false`*

### `share_forums_in_sessions` **v3.1**

**Show the base course forum threads in sessions**

Inside a session, also show the threads of the base course forums and the messages posted in them from the base course. Learners can reply to them: a reply posted from a session is only seen in that session. Those threads can only be edited, deleted, locked, moved or graded from the base course.

Without this setting, a thread only shows in the context it was created in: the base course, or one session. Enable it when a learning path of the base course, used in sessions, contains steps that open threads of the base course: without it, learners of a session get an error on those steps.

With the setting enabled, from a session:

* The thread list shows the threads of the base course and the threads of the session, never those of other sessions.
* A thread of the base course shows its messages posted from the base course, and the messages posted from the current session. The base course and the other sessions do not see the replies of a session, and the reply count and last message of a thread only count the messages seen in the current context.
* Learners reply to the threads of the base course and subscribe to their notifications. Only the members of the session are notified of a reply posted from the session.
* Session coaches moderate the messages posted from their session (hide, approve, reject, move, edit, delete) but not those of the base course, which they do not see while hidden. The threads of the base course themselves are only managed from the base course.

This replaces the course setting **Share forums in sessions** of Chamilo 1.11, which also showed the threads and replies of every other session.

*Default: `false`*

### `show_category_description_in_thread`

**Show the forum category description in threads**

Display the category title and a shortened description above each thread, with **Read more** available for a long description.

*Default: `false`*

### `show_thread_replies_after_participation`

**Show thread replies only after participating**

For learners, return only the opening post of a thread until they contribute a post themselves. Administrators, teachers, session coaches and group tutors still see all posts; posts waiting for moderation count toward participation.

*Default: `false`*

### `subscribe_users_to_forum_notifications_also_in_base_course`

**Forum notifications from base course as well**

Enable this option to enable notifications coming from the base course forum, even if following the course through a session.

*Default: `false`*

### `subsequent_reply_min_words`

**Minimum words for subsequent forum replies**

Minimum reply length when the user already has a post in the same forum thread, to require for example a substantial first answer and allow shorter follow-up replies. A shorter reply is refused with a message that gives this minimum and the number of words the reply contains. Set to 0 to accept replies of any length.

*Default: `0`*

### `thread_max_posts_for_non_admins`

**Maximum posts shown in a forum thread**

Show only this number of posts of each forum thread to every user who is not a platform administrator, teachers included, and to everyone inside a learning path. In the threaded and nested views, the limit applies to the replies of each post. The posts are kept in the order of the view: the first ones, or the latest ones inside a learning path, where the latest posts come first. Set to 0 to show every post. The thread list and the forum search are not limited.

*Default: `0`*

### `thread_participation_progress_posts`

**Posts required to complete a forum thread**

Number of learner posts required for the progress bar to reach 100%. Moderated posts awaiting approval count. Set to `0` to hide the bar. This is separate from the single-post requirement for revealing other replies.

*Default: `0`*
