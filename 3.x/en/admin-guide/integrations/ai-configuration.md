# AI Configuration

Chamilo 3.x includes AI-powered features that require configuration before they become available to teachers and learners.

## Supported AI Providers

Chamilo supports multiple AI providers:

| Provider | Capabilities |
|----------|-------------|
| **Claude (Anthropic)** | Text generation, document analysis |
| **DeepSeek** | Text generation |
| **Google Gemini** | Text, image, video, audio generation (from v3.1) |
| **Grok** | Text, image, video, audio generation (from v3.1) |
| **Mistral** | Text generation |
| **OpenAI** | Text, image, video, audio generation (from v3.1) |

Each provider can be configured for different types of AI tasks:

* **Text** — Used for exercise generation, learning path generation, AI grading, and the AI tutor
* **Image** — Used for AI image generation
* **Video** — Used for AI video generation (where supported)
* **Document** — Used for AI document analysis
* **Audio** — Used for AI-generated learning path narration in Chamilo 3.1

## Configuration Steps

### 1. Obtain API Keys

Register for an account with your chosen AI provider and obtain an API key:

* **Claude (Anthropic)**: [console.anthropic.com](https://console.anthropic.com/)
* **DeepSeek**: [platform.deepseek.com](https://platform.deepseek.com/)
* **Google Gemini**: Google AI Studio or Google Cloud
* **Grok**: [console.x.ai](https://console.x.ai/)
* **Mistral**: [console.mistral.ai](https://console.mistral.ai/)
* **OpenAI**: [platform.openai.com](https://platform.openai.com/)

### 2. Configure Providers in Chamilo

![The AI helpers configuration page showing provider settings with API key, model, and endpoint fields](../../.gitbook/assets/admin-ai-helpers-config.png)

In the platform settings, navigate to the **AI Helpers** section:

1. **Enable AI helpers** — Turn on the AI features globally
2. **Configure AI providers** — Add one or more providers with:
   * **Provider name** (`claude`, `deepseek`, `gemini`, `grok`, `mistral`, `openai`). `anthropic` is accepted as an alias of `claude`
   * **API key** — Your API key for the provider
   * **Model** — The specific model to use (e.g., `gpt-4o`, `claude-sonnet-4-6`, `gemini-pro`, `mistral-large`)
   * **API URL** — The endpoint URL (pre-configured for standard providers)

You can configure multiple providers. The first provider in the configuration becomes the default.

#### Reading PDF documents **v3.1**

Features that work from a PDF (such as **Test from document**) can read it in three ways: through the provider's document service (add a `document_process` block to the provider — OpenAI, Grok and DeepSeek), through the provider's text service with the PDF attached (Claude, Gemini and Mistral, no extra configuration), or by extracting the text on the Chamilo server (any provider, no extra software). The order in which these are tried is the **PDF processing order** setting of the AI Helpers section.

### 3. Enable Features Per Course

Depending on the platform settings, teachers can enable or disable AI features at the course level, such as:
* **Assignment grader** — AI-generated grading recommendation
* **Exercise generator** — AI-generated quiz questions
* **Learning path generator** — AI-generated learning sequences
* **Image/Video generator** — AI-generated images and videos in documents

This allows different courses to use different AI configurations based on their needs.

### AI Tutor chatbot

The AI Tutor has its own availability rules. In **Administration > Configuration settings > AI Helpers**, enable AI helpers and configure a text provider. In **Chat**, enable **Allow global chat** (`chat.allow_global_chat`), which is off by default. The AI Tutor appears in the floating chat's contact list.

Set `ai_helpers.tutor_chatbot` to the desired mode:

* **Enabled** (`true`): available in all courses and outside courses. Teachers do not have a separate course-level toggle.
* **Disabled** (`false`): unavailable.
* **Plugin defined** (`plugin_defined`): available in eligible BuyCourses courses only, when BuyCourses is active with services included, the AI Tutor feature is active for the course, and the course setting is enabled. The outside-course tutor is not available in this mode.

If the AI Tutor entry does not appear, check the global chat setting, AI helpers, text provider and tutor mode. See [AI Helpers Settings](../platform-settings/ai-helpers-settings.md#tutor_chatbot), [Chat Settings](../platform-settings/chat-settings.md#allow_global_chat) and the [teacher's AI Tutor guide](../../teacher-guide/ai-tools/ai-tutor.md).

## Using Any Compatible Model or Endpoint

**You are not limited to the providers listed above.** Chamilo talks to each provider through a standard API *interface*, and the endpoint URL is configurable. Any model or service that is compatible with one of these interfaces can be used simply by choosing the matching provider and changing the **API URL** (endpoint), the **API key** and the **model** name.

| If your model/service is compatible with... | Use this provider | Typical endpoint path |
|---|---|---|
| The **OpenAI API** (Chat Completions) | `openai` | `.../chat/completions` |
| The **Anthropic (Claude) Messages API** | `claude` | `.../v1/messages` |
| The **Gemini API** | `gemini` | provider-specific |
| The **Mistral**, **DeepSeek** or **Grok** APIs | `mistral`, `deepseek`, `grok` | provider-specific |

The OpenAI-compatible interface is by far the most widely implemented one. It is used, among others, by GLM (Z.ai / Zhipu), Qwen, Kimi, Together AI, Groq, OpenRouter, Perplexity, and by self-hosted servers such as Ollama, vLLM, LM Studio or LiteLLM. All of them can be plugged into Chamilo through the `openai` provider.

### Example: using GLM (Z.ai) through the OpenAI provider

GLM models from Z.ai expose an OpenAI-compatible endpoint, so no dedicated GLM provider is needed:

1. Get an API key from your Z.ai account.
2. In the **AI Helpers** settings, add (or edit) the `openai` provider.
3. Set the **API URL** of the text service to the GLM endpoint, set the **model** to a GLM model, and paste the Z.ai key as the **API key**.

```json
{
  "openai": {
    "api_key": "YOUR_ZAI_API_KEY",
    "text": {
      "url": "https://api.z.ai/api/paas/v4/chat/completions",
      "model": "glm-4.6",
      "temperature": 0.7,
      "max_tokens": 1000
    }
  }
}
```

The same approach works for a local model served by Ollama (`"url": "http://localhost:11434/v1/chat/completions"`, `"model": "llama3.1"`), or for any other service: check the vendor's documentation for its OpenAI-compatible base URL and exact model names.

{% hint style="info" %}
The endpoint must implement the full request/response format of the interface you pick, and the model must support the capability being used (for example, image generation will only work if the endpoint also implements the OpenAI image API). Model names, endpoint URLs and availability are defined by the vendor and may change: always check their documentation. If a feature does not work, test with a text-only configuration first.
{% endhint %}

The same principle applies to the Claude provider: any Anthropic-compatible gateway or proxy can be used by changing the API URL.

## AI Toolbox generation timeouts

For **AI Toolbox** text generation, a provider's `text.timeout` setting controls how long that provider request can run. The Grok text provider uses a **180-second default** when no numeric timeout is configured (see [PR #9198](https://github.com/chamilo/chamilo-lms/pull/9198)). This is not a guarantee that the browser request can run for 180 seconds: reverse proxies, the web server or another gateway may impose a shorter limit.

If the Toolbox form displays **HTTP 504**, check the reverse-proxy/gateway request timeout as well as PHP and application logs; increasing only `text.timeout` may not resolve it. When the error names the AI provider, review that provider's `text.timeout`, credentials, model availability and request limits. Avoid raising timeouts without considering server capacity and concurrent requests.

## Audio narration for learning paths

Chamilo 3.1 supports speech generation through the `openai`, `gemini` and `grok` audio adapters. Enable the learning path generator and configure a text provider as usual. Add an `audio` configuration to a supported provider in `ai_helpers.ai_providers`, preserving its existing configuration and API key.

For example, the following is an excerpt of the OpenAI provider configuration (merge the `audio` object into the existing provider rather than replacing its text or other settings):

```json
{
  "audio": {
    "model": "gpt-4o-mini-tts",
    "voice": "alloy",
    "token_cost": 2000
  }
}
```

OpenAI and Gemini require a supported speech model and voice. Grok uses its speech endpoint and a configured voice (for example `eve`); its optional `language` value defaults to `auto`, and it does not send a model field to the speech API. The adapters use their dedicated speech endpoints; compatibility with arbitrary text-generation endpoints does not imply audio compatibility. Verify model and voice availability with the provider.

Each audio configuration requires a valid provider API key, a voice and a positive `token_cost`. This cost is the local usage-accounting value for a speech request, not a monetary price or necessarily the provider's measured token count. Existing provider quotas apply to audio calls. The generated audio is saved as a course document and attached to the corresponding learning path item, rather than requested again whenever a learner plays it.

Teachers can select a separate audio provider for up to five generated pages, each containing at most 4096 characters of readable text. The page text is sent to that provider, so review the institution's data-sharing policy before enabling the service. See [Learning Path Generator](../../teacher-guide/ai-tools/learning-path-generator.md#generating-audio-narration).

## Learner self-service Student Success Coach

The initial Chamilo 3.1 learner mode is separate from the existing teacher-oriented coach. Enable it explicitly in each participating portal and course:

1. In **AI Helpers**, enable AI helpers, **Course analyser** and **Enable learner self-service analysis**. Configure at least one text provider.
2. Review the [learner self-service settings](../platform-settings/ai-helpers-settings.md#student_success_self_service), particularly request limits, cooldown, monthly token budget, audience, sharing and retention. Self-service and teacher sharing are disabled by default.
3. In a test course, enable the Course analyser and **Allow learners to request their own Student Success analysis** under AI Helpers in course settings. An authorized teacher must prepare the course before learners can request an analysis.
4. As an enrolled learner, verify the privacy notice, request an analysis, review history and delete a result. Verify that deletion does not reset the quota. If sharing is enabled, check the authorized teacher's reporting view as well.

See the [teacher workflow](../../teacher-guide/ai-tools/student-success.md#learner-requested-analyses) and [learner workflow](../../student-guide/my-progress.md#my-learning-coach).

The learner analysis sends a bounded sample of aggregate activity counts and learning path progress, not individual scores, answers, names, files or teacher instructions. Preparing the course uses the existing teacher-oriented course analysis, which has its own data-sharing considerations. The learner mode uses an audience-appropriate prompt and the learner's language where recognized, falling back to the course language and then English. The privacy notice must be acknowledged; a change to the sharing or retention configuration requires acknowledgement of the updated notice.

### Usage monitoring and retention

The administrator-only **Learner analysis usage** view reports daily counts for the current portal, grouped by course in UTC. Its admin route is `/admin/ai/student-success-usage`. Select a date range to inspect requests, completed, failed, rejected and pending analyses, learners and token usage. Shorten the range if the result is truncated. Pending or unreported usage can include conservative estimates. A monthly learner-coach token budget is separate from provider limits; the implementation does not calculate monetary costs.

The configured retention period only becomes automatic when the cleanup command is scheduled. Run from the LMS repository root, replacing `PORTAL_ID` with the intended access URL identifier:

```bash
php bin/console chamilo:student-success:purge-learner-analyses --access-url=PORTAL_ID --dry-run
```

After reviewing the counts and retention policy, use the following command for actual cleanup:

```bash
php bin/console chamilo:student-success:purge-learner-analyses --access-url=PORTAL_ID --execute
```

Without `--access-url`, the command covers all portals. Without `--execute` it only previews; `--dry-run` takes precedence if both flags are present. Actual cleanup permanently removes expired analysis content and eligible old quota and failure records, while retaining counters required for current quota windows and leaving in-flight reservations untouched. Test the command before scheduling it.

The initial implementation does not provide plugin-defined learner-mode activation, personalized resource links or monetary cost estimation. Extended multi-URL, authorization and concurrency testing and full browser-driven coverage remain pending in the original feature PR ([PR #9720](https://github.com/chamilo/chamilo-lms/pull/9720)). Validate the workflow in your own environment before broad deployment.

## Data protection and external AI providers

Every AI feature sends content to a third-party company, outside your servers and often outside your country. Before enabling AI helpers, decide with your data-protection officer what may be sent, to which provider, and under which contract.

* **What leaves the platform** — The prompt and whatever the feature attaches: topics, course text, learner answers, assignment files, PDFs, page text for audio narration. Chamilo does not anonymize free text, and course content can contain personal data. Each feature's page in the Teacher guide says what it sends.
* **Retention is decided by the provider** — Providers may keep requests for abuse monitoring or other purposes, and some use data for training unless you opt out or use a business or API plan that excludes it. Read the provider's terms and data-processing agreement; Chamilo cannot enforce them.
* **Where the data is processed** — Check the provider's regions and sub-processors against your legal requirements (GDPR transfers, sector rules, contracts with your own clients).
* **Keep the keys safe** — API keys sit in the `ai_providers` setting. Use a key dedicated to Chamilo, set spending limits at the provider, and rotate it if it may have leaked.
* **Provider errors are not shown to users** — Chamilo logs the provider's error text in the server log and shows users only a category (quota, rate limit, document too long, and so on). Check the log when a feature keeps failing. (from v3.1)

### Uploaded documents **v3.1**

When a PDF is read through a provider's **document API**, the whole file is uploaded to the provider, not only its text. What happens to the copy afterwards depends on the provider:

| Provider | Method | Copy kept by the provider |
| --- | --- | --- |
| OpenAI | Document API (`/v1/files`, purpose `user_data`) | Chamilo deletes the file right after the answer. If that call fails, the file expires on its own after one hour (OpenAI's minimum). |
| Grok (xAI) | Document API (`/v1/files`) | Chamilo deletes the file right after the answer is received. |
| DeepSeek | Document API (`/files`) | DeepSeek documents **no delete call**. Parsed files stay stored and listed in your account, and Chamilo cannot remove them. |
| Claude, Gemini, Mistral | Provider text API | The PDF travels inside the request. Chamilo uploads no separate file, so there is nothing to clean up, but the provider's request retention policy still applies. |

For OpenAI and Grok, Chamilo also asks the provider not to store the response (`store: false`), because their Responses APIs otherwise keep the prompt and the answer, which quote the document, for about 30 days. This does not switch off the provider's own abuse-monitoring logs; those follow its data-retention terms.

If you do not want course documents to remain with a provider, set the **PDF processing order** (AI Helpers settings) so that the **Local PDF parser** comes first: only the extracted text is sent, and no file is uploaded. The local parser cannot read images, charts or scanned pages. You can also leave the `document_process` block out of the configuration of providers that keep uploaded files (today only DeepSeek), so Chamilo never uses their document API.

## Cost Considerations

AI API calls have costs associated with them. Consider:

* **Setting usage limits** — Monitor and limit AI API usage to control costs
* **Choosing models wisely** — Smaller, less expensive models may be sufficient for many educational tasks
* **Tracking usage** — Chamilo logs AI requests to help you monitor consumption

## Tips

* **Start with one provider** — Configure and test one provider before adding more
* **Test with a course** — Enable AI features in a test course first to verify they work as expected
* **Communicate with teachers** — Let teachers know which AI features are available and how to use them
* **Monitor quality** — Regularly review AI-generated content to ensure it meets your educational standards
