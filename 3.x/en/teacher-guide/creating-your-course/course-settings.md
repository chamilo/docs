# Course Settings

Course settings allow you to control how your course behaves — who can access it, how it appears, and what features are enabled.

To access course settings, enter your course and click the **Settings** <img src="../../.gitbook/assets/icons/mdi-cog.svg" alt="Settings" data-size="line"> icon next to the **Switch to student view** button.

## General Settings

### Course Information

* **Course title** — The display name of your course
* **Course language** — The primary language for the course interface
* **Course category** — The category under which the course appears in the catalog
* **Course picture** — Upload a thumbnail that represents your course in course listings (will be resized depending on context)

The course code (the short unique identifier) is set when the course is created and is not editable from this page.

By default, all users entering your course will see the whole Chamilo interface in the language of your course. This is an immersive feature. Administrators can change this behaviour, but you can also change it with one of the first options: **Show course in user's language** (set to No by default) if you believe this makes it too hard for your users.

The department and department URL are deprecated fields. They are only maintained for legacy support reasons.

If enabled, you can switch the style inside your course with the **Style sheets** option, using existing stylesheets on your portal. This option is often disabled by admins, for a more integrated global design.

### Disk Quota

Each course has a storage limit (disk quota) for uploaded files. The quota is set by the platform administrator. You can see your current limit in the course settings, and the current usage in the **Documents** tool.

> If you are running out of space, contact your platform administrator to request a quota increase, or remove unused files from the Documents tool.

### Course Visibility

![The course visibility settings showing public, open, registered, and closed options](../../.gitbook/assets/course-settings-visibility.png)

Control who can access your course:

| Setting | Description |
|---------|-------------|
| **Public** | Anyone, including anonymous visitors, can access the course |
| **Open to platform** | All registered users on the platform can access the course |
| **Private — access granted by privileged users** | Only users explicitly enrolled in the course can access it |
| **Closed** | The course is locked; no one can access it except the teacher |

#### Enrollment Settings

Depending on your platform configuration, you may be able to control:

* **Allow self-enrollment** — Whether learners can subscribe themselves through the course catalog
* **Allow self-unsubscription** — Whether learners can leave the course on their own
* **Enrollment password** — Require a password for self-enrollment (useful for restricting access to a specific group) but the security level is low as the same course-access password is shared between all users.

These settings only cover self-enrollment. For the full picture — including enrolling an existing user yourself, or inviting someone who doesn't have a platform account yet — see [Subscribing Users](../assessing-learners/subscribing-users.md).

### Document Settings

Choose whether to show or hide the system folders in the **Documents** tool (hidden by default, you don't really need them in most cases and showing them might cause issues with hidden content and learners).

* **Default visibility for new documents** — Decide whether the documents, folders and files you create or upload are visible to learners straight away, or invisible until you publish them. This option only appears when the platform administrator allows each course to choose; otherwise the platform default applies (visible, unless changed).

### E-mail Notification Settings

Configure how course activity triggers notifications:

* **Email notifications for new content** — Notify enrolled users when you add new documents, announcements, or other content

### Chat Settings

Control how the **Chat** tool will show.

### Learning path Settings

* **Enable course themes** — Allow learning paths to change appearance (not recommended for integrated user experience)
* **Learning path return link** — Decide where users land when they click the **Home** icon in a learning path: the learning paths list, the course home, *My courses*, *My sessions*, or the portal home
* **Default visibility for new learning paths** — Decide whether a learning path you create (or import from a SCORM package) is visible to learners straight away, or invisible until you publish it. This option only appears when the platform administrator allows each course to choose; otherwise the platform default applies (invisible, unless changed).

### Test Settings

* **Default visibility for new tests** — Decide whether a test you create (or import) is visible to learners straight away, or invisible until you publish it. This section only appears when the platform administrator allows each course to choose; otherwise the platform default applies (visible, unless changed).

### Course Homepage **v3.1**

* **Course introduction position** — Choose whether the course introduction appears above, below, to the left or to the right of the tools on the course homepage. The default is above the tools. On smaller screens, the left and right options are shown above the tools. If the course sequence column is also shown, a right-hand introduction is displayed above the tools so the two columns do not overlap.

You can also change this position from the introduction block on the [course homepage](course-homepage.md) itself.

### Thematic Advance Settings

Configure how the thematic advance messages will appear on the course homepage.

### Forum Settings

Control behaviour in the forum tool of this course.

When the platform administrator allows each course to choose them (`forum_participation_can_be_modified_in_course`), this section also shows the forum participation options. Otherwise the platform settings apply to every course, as described in [Forums](../collaboration-and-communication/forums.md#participation-requirements-and-category-information).

* **Show thread replies only after participating** — **Yes** to show learners only the opening post of a thread until they have posted in it, **No** to always show every reply, or **Use the platform setting**
* **Show the forum category description in threads** — **Yes** to show the title and a shortened description of the forum category at the top of each thread, **No** to hide them, or **Use the platform setting**
* **Posts required to complete a forum thread** — The number of posts a learner has to write in a thread for its participation progress bar to reach 100%. Set `0` to hide the bar, or leave empty to use the platform setting

### Assignment Settings

* **Default setting for the visibility of newly posted files** — Decide whether new documents uploaded by learners in the **Assignments** tool are shared with all other learners (No by default)
* **Allow learners to delete their own publications** — Allow learners to delete the assignments they have already uploaded (in case they want to upload a correction).

### Time Spent in the Course

When the platform administrator allows each course to choose it (`show_clock_time_spent_can_be_modified_in_course`), this section lets you decide whether learners see, on every page of the course including the learning paths, a clock with the total time they have spent in the course. Otherwise the platform setting (`show_clock_time_spent_on_all_course_page_for_learner`) applies to every course.

* **Show learners the time spent in the course** — **Yes** to show the clock to the learners of this course, **No** to hide it, or **Use the platform setting**

The clock appears at the bottom left of the page. It shows the time recorded by the course tracking, the same as in the course reports, and stops counting when the learner has been inactive for longer than the platform allows. Teachers never see it, even in the learner view.

### Autolaunch Settings

A course can be set to have an auto-launch behaviour, which will shorten the path of learners to get to the important parts of your course. If enabled, the learners entering your course will be sent directly to the selected tool and will not see the course homepage as an intermediate step. You can even select specific learning paths or exercises to launch on arrival to the course. In this case, you need to select the option here, then go to the learning paths or exercises list and clic the rocket <img src="../../.gitbook/assets/icons/mdi-rocket-launch.svg" alt="Auto-launch" data-size="line"> icon on the selected item.

### AI Helpers Settings

This section only appears if your administrator has enabled AI tools on the platform. It allows you to refine the selection of AI helper services available through different tools of your Chamilo platform. Disable them if you don't want to use them, but that would probably be a bad idea as these are very powerful.

These features are explained in the **AI Tools** section of this guide.

### Videoconference

This section appears when the BigBlueButton plugin is enabled on your platform, unless your administrator has disabled the course settings of the plugin (in which case the portal settings apply to every course). It contains the options of the videoconference for this course (from v3.1):

* **Record and store sessions** — Record the conferences of this course and list the recordings in the course
* **Allow conference in groups** — Give each group of the course its own conference room. Only shown if the administrator allows conferences in course groups
* **Force record generation at the end of the meeting** — Generate the recording when the meeting ends. Only shown if the administrator allows the regeneration of recordings
* **Allow students to start conference in their groups.** — Let the learners start the conference of a group they are a member of, instead of waiting for a teacher. This only has an effect when conferences in groups are allowed

As long as you have not saved an option for this course, it follows the default value set by the administrator, and the box shows that value. See [Group conferences](../collaboration-and-communication/video-conferencing.md#group-conferences) for what learners see.

### Slack **v3.1**

This section appears when the Slack plugin is enabled on your platform with a bot token. **Slack channel** is the ID of the channel your course's announcements, assignments, forum posts and deadline reminders are posted to. Leave it empty to use the platform's channel. See [Slack](../plugins/slack.md).

### External Tools (LTI)

If enabled on your platform, Learning Tools Integration allows you to integrate external, compatible activities to this course, as individual icons on the course homepage. Discussing LTI is out of the scope of this guide, but this is a powerful integration system for teachers.

### Others

Additional sections or options might appear on this page depending on options and versions of Chamilo.
