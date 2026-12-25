# C-Studio Content Editor

C-Studio <img src="../../.gitbook/assets/icons/mdi-format-paint.svg" alt="C-Studio" data-size="line"> is a visual, drag-and-drop content editor for Learning Paths. It lets you build interactive pages — text blocks, quizzes, drag-and-drop activities, fill-in-the-blank, hotspot images, tables, audio, and video — without writing any HTML, and export the result as a SCORM package.

## Accessing the Editor

Once enabled, C-Studio appears as an additional content type when you add a new item to a **Learning Path**. Selecting it opens the visual editor instead of Chamilo's regular content forms.

## What You Can Do

* Design pages with drag-and-drop blocks and a visual theme/color picker
* Add interactive elements: quizzes, drag-and-drop, hotspot images, tables, audio and video
* Use built-in AI helpers to generate text, images, or quiz questions for a page
* Control navigation behavior for the page (hide menu, disable the top button, restart on each attempt)
* Export the finished content as a SCORM package, or publish it directly as a learning path item

## Reading aids in published content **v3.1**

The accessibility panel in the C-Studio player includes **Reading aids**. Learners can independently enable:

* **Colored lines** — Alternating green, red and blue text/background highlights follow the visual lines of supported text blocks, including wrapped lines. The highlights adapt when the text layout or window size changes.
* **Word spacing** — Adds space between words in supported text blocks.

These options change the display, not the content authored by the teacher. They do not insert extra markup into the lesson or modify the original learning material. The choices are saved in the learner's browser when local storage is available; they are not account-wide settings. In a browser that does not support custom text highlights, Colored lines is disabled but Word spacing is still available.

Preview the published page, open the accessibility panel and toggle both aids. Check the result at different screen widths and with different text sizes. The aids are also available in SCORM content that includes the updated C-Studio player; older exported packages do not automatically acquire the new player code. If browser storage is unavailable, the aids still work during the current view.

## Tips

* **Clean traces without losing content** — The editor's "Clean traces" action removes saved learner progress for a C-Studio page; it does not delete the page or its content
* **Preview before publishing** — Use the editor's preview to check interactive elements behave as expected before learners see them
* **Review AI-generated content** — Like other AI-assisted tools in Chamilo, generated text, images, and quiz questions are suggestions to review and edit, not final content
