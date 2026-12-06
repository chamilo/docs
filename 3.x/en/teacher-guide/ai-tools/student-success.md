# Student Success AI Coach

The **Student Success AI Coach** helps a teacher turn course activity into practical recommendations for one learner. It is available from the learner list in the course reporting area when AI helpers and the **Course analyser** feature are enabled for that course.

> The platform must have at least one text AI provider configured. See [AI Configuration](../../admin-guide/integrations/ai-configuration.md). The relevant platform settings are `ai_helpers.enable_ai_helpers` and `ai_helpers.course_analyser` under **Administration > Configuration settings > AI Helpers**.

## Generating a Recommendation

1. Open the course reporting area and display the **Learner list**.
2. Find the learner and click the **Student Success AI Coach** action.
3. If several AI providers are available, select one.
4. Optionally enter **Additional instructions for the AI coach**. These let you add teaching context or ask the coach to focus on a specific difficulty.
5. Click **Analyze user's learning**.

Chamilo first prepares or reuses a course analysis, then analyzes the learner's activity in the current course or course-session context.

## What the Recommendation Contains

The result can include:

* a concise overall summary;
* **Priority actions**;
* suggested **Additional activities**;
* recommendations about **Rhythm** and pacing;
* alternative **Learning methodologies**;
* other recommendations when relevant;
* **Evidence** links from the approved pedagogical source catalogue for the course language.

The recommendation is stored in Chamilo for that learner and course context. Chamilo also saves a copy in the teacher's own Inbox when message creation succeeds, so it can be reviewed later.

## Privacy

Before the analysis starts, Chamilo displays a privacy warning. Direct profile identifiers are omitted from the learner payload sent to the AI provider, and the AI is instructed not to identify the learner or infer sensitive traits. However, learning activity and course content can still contain information that might indirectly identify somebody. Follow your organization's AI and privacy policy before using the feature.

The same Student Success analysis is also available to authorized MCP clients through the `generate_student_success_feedback` tool; it reuses the same privacy-filtered analysis flow.

## Learner-Requested Analyses

Chamilo 3.1 also offers a separate self-service mode, **My learning coach**, that lets enrolled learners request advice about their own activity. It does not replace the teacher-oriented coach described above.

1. Ask the administrator to enable AI helpers, Course analyser and learner self-service analysis for the portal.
2. In the course's **AI Helpers Settings**, enable Course analyser and **Allow learners to request their own Student Success analysis**.
3. On the course homepage, click **Prepare this course for learner analyses**. Once preparation succeeds (or a course analysis already exists), the page confirms that the course is prepared. Preparation is in the current course/session context.
4. Learners can then open **My learning coach**, acknowledge the privacy notice and request an analysis when their quota permits.

When the administrator has enabled teacher sharing, open the course reporting learner list and use **Learner-requested analyses** for an eligible learner. Only analyses created with sharing enabled are available through this action; previously private analyses are not exposed by enabling sharing later. Turning sharing off removes this reporting access. Learners can delete their analyses.

The advice is based on a sample of aggregate activity, not a complete grade report. Individual answers, grades and teacher instructions are not sent in the learner analysis payload. Do not interpret recommendations as a diagnosis, a ranking, a prediction of success or evidence of a particular knowledge gap. Review the advice with the learner when needed.

See [Learner self-service Student Success Coach](../../admin-guide/integrations/ai-configuration.md#learner-self-service-student-success-coach) for policy settings and limits, and [My Progress](../../student-guide/my-progress.md#my-learning-coach) for the learner workflow.
