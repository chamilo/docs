# Learning Paths

Learning paths let you create structured sequences of learning activities. A learning path guides your learners through a specific order of documents, exercises, links, and other resources, with optional prerequisites and progress tracking.

This tool is arguably the most used course tool, because it acts as a composer for many other tools and can very much be the ***only*** tool facing learners.

## Why Use Learning Paths?

Learning paths are useful when you want to:

* **Control the order** of content consumption — ensure learners complete foundational material before advancing
* **Track progress** — see exactly where each learner is in the sequence
* **Set prerequisites** — require learners to pass an exercise before accessing the next section
* **Award completion** — link learning path completion to the gradebook and certificates
* **Package content** — create self-contained learning modules that learners can work through at their own pace

## Creating a Learning Path

1. Open the **Learning paths** <img src="../../.gitbook/assets/icons/mdi-map-marker-path.svg" alt="Learning paths" data-size="line"> tool from the course homepage
2. Click **Create a learning path**
3. Enter a **title** and optional description
4. Save — you will be taken to the learning path editor

## The Learning Path Editor

![The learning path editor with the item tree on the left and content preview on the right](../../.gitbook/assets/learning-path-editor.png)

The editor has two main areas:

* **Left panel** — The list of items (steps) in the learning path, shown as a tree structure
* **Right panel** — The content of the selected item

### Adding Items

Click **Add an item** and choose what to add:

| Item type | Description |
|-----------|-------------|
| **Section** | A heading that groups related items (like a chapter title). Sections do not contain content themselves. |
| **Document** | A file or web page from your course's Documents tool |
| **Exercise** | A quiz or test from the Exercises tool |
| **Link** | An external URL |
| **Assignment** | A student publication from the Assignments tool |
| **Forum** | A link to a course forum |
| **Survey** | A link to a survey |
| **Certificate** | A special page to trigger the generation of a completion certificate or the awarding of skills |

### Adding interactive GeoGebra materials **v3.1**

When editing a document item in the learning path builder, you can insert a public GeoGebra material using the **GeoGebra** toolbar button, if your administrator allows widgets and iframes. See [Interactive GeoGebra materials](math-formulas.md#interactive-geogebra-materials-chamilo-31) for the accepted link format and the steps to insert and test a material.

### Adding several tests at once **v3.1**

In the Learning Path Editor, choose the destination section (or the root of the learning path), then open **Tests**. Select the checkboxes next to the eligible tests, or use **Select all**. Click **Add** to insert them in the displayed resource order into the chosen section.

The editor shows the number selected and the progress of the additions. If an addition fails, review the refreshed learning path tree before retrying; tests already added before the error may remain in the tree. You can still add tests individually and reorder the resulting items as usual.

See [PR #9658](https://github.com/chamilo/chamilo-lms/pull/9658).

### Organizing Items

* **Drag and drop** items to reorder them
* **Nest items** under sections by dragging them to the right
* **Delete** items you no longer need

### Setting Prerequisites

Prerequisites ensure learners complete certain steps before accessing others:

1. Select an item in the learning path
2. Open its **prerequisites** settings
3. Choose which preceding item(s) must be completed first
4. For exercises, you can require a **minimum score** (e.g., "Must score at least 70% on Quiz 1 before accessing Module 2")

### Manual validation items

By default, a document step is marked as completed as soon as the learner opens it. When you want learners to confirm themselves that they have finished a step (for example, after reading a long text or doing an activity outside the platform), turn the document into a **manual validation** item (from v3.1):

1. In the **Learning Path Editor**, find the document in the left column.
2. Under its name, click **Turn into a manual validation item** (the icon with a person and a check mark). The same button is also available above the preview of the selected item.

The item keeps its document, position and prerequisites; only the way it is completed changes. Its icon in the tree becomes the person with a check mark. To make it a standard document again, click **Turn into a standard document** at the same place.

When learners open a manual validation item, they see the document with an **I have completed this step** button under it. Opening the item does not complete it: only the button does, and it updates the learner's progress like any other completed step. Once clicked, the button is replaced by a confirmation message and cannot be undone by the learner. An item that has prerequisites can only be validated once they are met.

Your administrator can also highlight in yellow, in the list view of the course assessments, the learners who validated at least one manual validation item (see [Assessments](../assessing-learners/gradebook.md)). (from v3.1)

### Editing existing items and older links

Use the **Learning Path Editor** (the Vue builder) to edit a step, adjust its prerequisites, move it in the tree, or remove it. Select an item and use **Edit** to open its form (for linked test items, editing can open the Exercises tool); use **Prerequisites** to change its access requirements, drag items to change their order, and use the delete action (with confirmation) to remove an item. These changes require permission to edit the learning path in its course.

Older bookmarks or integrations may still point to `public/main/lp/lp_controller.php` with an item action such as `edit_item`, `edit_item_prereq`, `move_item`, `delete_item` or `deleteitem`. These actions now **redirect to the Vue builder instead of modifying the item**. A valid item link can select the item and open the edit or prerequisite panel; a former move or delete link only opens the builder, so the teacher must complete that action there. If a link does not open the intended item, navigate to the learning path from its current course and select it manually.

## Learner Experience

When a learner opens a learning path:

* They see the list of items in the left panel
* Completed items are marked with a checkmark
* Items with unmet prerequisites are locked
* Progress is tracked automatically — if a learner leaves and comes back, they resume where they left off
* A progress bar shows overall completion percentage

### Resuming video playback **v3.1**

For native video items played by Chamilo in the Embedded and Impress players, the last saved playback position is restored when a learner reopens the same item in the same learning path attempt, even from another browser. Chamilo saves the position as the learner watches, pauses, seeks or navigates between items. Completing the video or restarting the learning path clears the bookmark. This position is independent of tracked learning time and does not apply to external video players (such as YouTube or Vimeo) or videos inside SCORM packages.

### Notifying teachers when all learning paths are complete **v3.1**

When the platform enables `lp.lp_minimum_time` and the **new tracking system** extra field (`new_tracking_system`) is enabled for the course (or its session), enrolled learners can use **I have finished the lessons, notify the teacher** above the learning path list. The button is available for the course-wide workflow, not a group view. It becomes usable when all learning paths relevant to the learner in that context have reached 100% progress and any configured minimum learning times have been met in the latest attempts.

Clicking the button sends an internal Chamilo message to the active course teachers or, in a session, to the active course coaches assigned to that course in the session. If no eligible recipient is available, Chamilo displays an error. This is a learner-initiated notification, not an automatic email sent whenever an individual learning path ends.

### External links that cannot be embedded

An external **Link** step normally opens inside the learning path when the destination website permits embedding. Some sites prevent being shown in an iframe with `X-Frame-Options` or a Content Security Policy (`frame-ancestors`); an HTTPS Chamilo page also cannot embed an insecure HTTP page in this flow.

When Chamilo detects that an external link cannot be embedded, the player shows **This link cannot be displayed inside the learning path** with an **Open in a new tab** link. The learner can use that link to view the page separately and return to the learning path afterwards. Do not attempt to bypass another site's embedding restrictions.

Whether a remote page can be embedded depends on its own response headers and network availability. This fallback was added in [PR #9164](https://github.com/chamilo/chamilo-lms/pull/9164).

### Forum steps and discussion navigation

When a learning path includes a **Forum** discussion, learners read its replies with the newest posts first while remaining in the learning path context. Forum-specific back buttons are hidden in that view, so use the learning path controls to continue to the next step. Outside the learning path, the same thread retains the standard Forums navigation and chronological display. See [Forums](../collaboration-and-communication/forums.md#forum-discussions-inside-a-learning-path) ([PR #9163](https://github.com/chamilo/chamilo-lms/pull/9163)).

## SCORM Content

Chamilo's learning path tool can import **SCORM 1.2** packages — the most widely used e-learning standard — and, with partial support, **SCORM 2004** packages. Upload a SCORM ZIP file and Chamilo will create a learning path from it, tracking progress and scores according to the SCORM specification.

{% hint style="info" %}
**SCORM 2004 support is partial.** Content, progress and score tracking work, but the SCORM 2004 *sequencing and navigation rules* (which control the order in which a learner may visit the content) are not applied. Learners can move through the learning path freely, as in any other learning path. Use Chamilo's own [prerequisites](#setting-prerequisites) if you need to enforce an order.
{% endhint %}

To import a SCORM package:

1. In the **Learning paths** tool, click the **⋮** (more actions) button at the top right of the page, then click **Import**

   ![The Learning paths page with the actions menu open, listing Create new learning path, AI learning path generator, Import and Add a category](../../.gitbook/assets/teacher-lp-scorm-import-menu.png)

2. Click **Choose file** and select the SCORM `.zip` file. Do not unzip it first — Chamilo expects the package exactly as exported by your authoring tool.
3. Optionally adjust the settings (see below), then click **Import**

   ![The Import form with a SCORM ZIP file selected and the advanced settings expanded](../../.gitbook/assets/teacher-lp-scorm-import-form.png)

4. Chamilo unpacks the package and creates the learning path automatically. It appears in the learning paths list, where you can edit its title, visibility and other settings like any other learning path.

| Setting | Effect |
| --- | --- |
| **Use default maximum score of 100** | Enabled by default. Leave it enabled unless you have a specific reason to change how the package's maximum score is handled. |
| **Content** (advanced) | **Local** is the default and means the package is stored on your Chamilo server. Leave it as is for a normal upload. |
| **Authoring** (advanced) | A label recording which tool created the package. The default (`Scorm`) is fine for most packages. |

For eligible SCORM-based certifications, Chamilo can issue a certificate automatically when the learner reaches 100% progress. See [Automatic certificates on SCORM completion](../tracking-and-reporting/certificates-and-skills.md#automatic-certificates-on-scorm-completion) for the required assessment configuration. (from v3.1)

### Exporting a SCORM package for offline preview (Chamilo 3.1)

If you have permission to export an imported SCORM learning path, open its actions in the **Learning paths** list and select **Export as SCORM (offline)**. This downloads a copy of the SCORM ZIP with an additional HTML navigation page based on the package manifest.

1. Extract the downloaded `-offline.zip` archive into a folder on your computer. Keep the folder structure intact.
2. Open the added `index.html` in your browser. If the original package already contains that filename, the added page is named `chamilo-offline.html` (or `chamilo-offline-2.html`, etc., if needed). Look for the page whose browser title ends in **Offline learning path**.
3. Select items in the table of contents to preview the local content. Nested chapters and local resources are retained where supported.

{% hint style="info" %}
This is a content preview, not an offline SCORM player. Scripts are disabled in the preview, so interactive activities, external resources and features requiring an LMS may not work. Progress, grades and certificates are not recorded or synchronized. Use the normal **Export as SCORM** action to download the original package for reuse in an LMS. The offline export does not modify the stored package and does not convert native Chamilo learning paths into SCORM.
{% endhint %}

### CMI5 / xAPI packages

CMI5 packages (the modern xAPI-based successor to SCORM) are supported through the **XApi** plugin. Once the plugin is enabled by your administrator, you can import a CMI5 package and learners can launch it from the course; their statements are forwarded to the configured Learning Record Store.

## Content Authoring with C-Studio

*Available if your administrator has enabled the C-Studio plugin.*

C-Studio adds a built-in, drag-and-drop visual editor for creating interactive content directly inside a learning path — an alternative to importing a SCORM package when you don't have (or don't want to learn) a separate authoring tool like Articulate or iSpring. You build the content page by page right in Chamilo, and it's stored and tracked like any other learning path item.

### Starting a C-Studio Project

When the plugin is active, the Learning Paths list shows an extra button next to the usual actions menu, marked with a "+" and a "Studio Tools" tooltip:

![The Learning paths list showing the C-Studio "Studio Tools" button next to the standard actions menu](../../.gitbook/assets/cstudio-lp-button.png)

Click it to start. You'll be asked to create a new project from scratch or import an existing one:

![The C-Studio start screen offering to create a new project or import an existing one](../../.gitbook/assets/cstudio-start-screen.png)

This particular screen is currently only available in French, regardless of your platform or course language — a known limitation of the plugin version in use. Give your project a title and it opens straight into the editor.

### The Editor

![The C-Studio visual editor, showing the page canvas, the tool palette on the right, and the project panel on the left](../../.gitbook/assets/cstudio-editor.png)

The editor is a page-by-page visual builder:

* **Left panel** — your project's pages, with a "+" to add more, and a **Tools** section at the bottom (Clean data, Preview, Colors, Options, Quit)
* **Center canvas** — the page you're building; click any element to edit it in place
* **Right panel** — the component palette, dragged onto the canvas

The palette covers basic building blocks (columns, images, audio, titles, text, buttons, cards) as well as several interactive exercise types: **Drag Drop**, **Fill text**, **Hotspot Img**, **Mark Words**, **Find Words**, and **Sort paragraphs**, plus an **iframe** block for embedding external content and a **Quiz** block.

### Language

C-Studio's own interface may default to French the first time you open it, independent of your Chamilo interface language or the course's language. If so, go to **File > UI language** and pick your language — the editor reloads immediately and remembers your choice afterward.

![The File menu open, showing the "UI language" option](../../.gitbook/assets/cstudio-file-menu.png)

### Saving and Exporting

Use **File > Save** as you work. **File > Export...** packages your project as a SCORM file you can download, back up, or reuse elsewhere via **Import...**. **File > Quit** returns you to the learning path list, where your C-Studio project now appears as a regular item.

## Learning Path Settings

Configure how the learning path behaves:

| Setting | Description |
|---------|-------------|
| **Visibility** | Hide or show the learning path to learners |
| **Prerequisites** | Require completion of other learning paths before this one |
| **Auto-launch** | Automatically open this learning path when learners enter the course |
| **Accumulated SCORM time** | Whether to accumulate time across multiple sessions |

## Linking to the Gradebook

You can include learning path completion as a graded activity in the Gradebook. This allows learning path progress to contribute to the learner's overall course grade and certificate eligibility.

## Using AI

If the administrator has enabled AI-assisted learning path generation, you will find an AI generator option in the drop-down actions menu. Give the AI as precise a context as you want your learning path, ask for a number of pages and an approximate number of words per page, then tell it if you want to populate it with tests and launch. A few minutes later, you are looking down at a complete, text-based learning path.

Edit the documents to generate illustrations with more AI and you only have some review to do before you can share it with your learners.

### AI study helper for learners

When the global `ai_helpers.enable_ai_helpers` setting is enabled, learners can use an **AI study helper** while reading a document item in the normal Learning Path player. They select a passage of text, open the small AI helper action that appears next to the selection, choose a **Learning technique**, and click **Generate**.

The available techniques include Mind mapping, the Feynman Technique, Elaborative interrogation, Spaced repetition, SQ3R, Analogies and metaphors, Dual coding, Storytelling, Thematic connections, Interleaved learning and Memory palaces. The generated explanation is based on the selected passage and uses the course/user language context.

The helper is available only for document items in the regular runtime; it is not shown in reporting or Impress mode.

## Tips

* **Start with an outline** — Plan your sections and items before building the path
* **Use sections as chapters** — Group related items under section headings for clarity
* **Set prerequisites for assessments** — Require learners to study the content before taking a quiz
* **Mix content types** — Combine reading materials, videos, interactive exercises, and external resources for an engaging learning experience
* **Check the learner view** — Use the Student View feature to experience the learning path as a learner would
* **Use SCORM for interactivity** — If you have access to SCORM authoring tools (like Articulate, iSpring, or similar), create rich interactive content and import it into Chamilo. If your administrator has enabled the C-Studio plugin, you can build similar interactive content directly in Chamilo instead — see [Content Authoring with C-Studio](#content-authoring-with-c-studio) above
