# Gemini for editable workflows, translation, and PDFs

Grace described using Gemini to translate documents and propose guest-type changes from natural language. The target experience is fewer manual clicks and a configuration admins can inspect and correct. Verkada publicly announced signed document fields and healthcare workflow translation. The model choice and implementation examples are from the meeting. [Verkada May 2026 product updates](https://www.verkada.com/updates/may-2026-product-updates/)

The chat entrypoint can also help users find features. A question such as “Where can I add a document for contractors?” can return a link to the relevant settings screen. A request such as “Attach the staged document to the contractor flow” can propose a draft change for review.

## From chat request to a draft

1. The user asks for a change, such as “Ask contractors whether they have a host and send unanswered cases to reception.”
2. The application provides allowed operation schemas such as `add_question`, `lookup_reviewer_group`, and `attach_staged_document`. With function calling, the model proposes tool names and arguments. The application decides whether to execute them.
3. Validate types, size, references, site scope, user permissions, and workflow invariants on the server. Treat uploaded files and their contents as untrusted input. If a user names an ambiguous team or asks for an unsupported action, show a clarification.
4. Apply valid edits to a draft and show the change in the regular form. Keep publish as an explicit, authorized action with a version check. The live workflow engine evaluates the published rules.
5. Evaluate the result against a small set of expected drafts and corrections. Track schema validity, task completion, number of required edits, latency, and cost per useful draft. Keep sample prompts and documents synthetic.

Use structured output when you need one typed draft, and tool calling when the model needs to propose a specific app operation or lookup. Both need server validation. Keep the provider adapter narrow and version the prompt and evaluation set so a model or prompt change can be tested against task outcomes. [Gemini function calling](https://ai.google.dev/gemini-api/docs/function-calling) · [Gemini structured output](https://ai.google.dev/gemini-api/docs/structured-output) · [OWASP GenAI project](https://genai.owasp.org/)

## PDF workflows

| Task | What to check |
| --- | --- |
| Translate visible text | Preserve placeholders, names, dates, and meaning. Review reading order, bidirectional text, font support, and layout overflow. |
| Locate fillable fields | Track page number, page dimensions, rotation, box origin, and coordinate units. Convert the model output to the preview renderer's coordinate space, reject boxes outside the page, and let the admin move boxes. |
| Turn a draft into a signable document | Use the approved source version, field schema, and localization. Preserve the signing workflow's association between a signed result and the version presented. |
| Handle poor input | Cover image-only pages, cropped or rotated pages, missing labels, and models that return fields outside page bounds. Route uncertain results to a human. |

Gemini can process PDFs with visual page structure. Test the actual coordinate format you choose and use a deterministic PDF library to render previews and place fields. [Gemini document processing](https://ai.google.dev/gemini-api/docs/document-processing)

## Exercise

Prepare five synthetic prompts covering a valid request, ambiguity, an unauthorized site, an unsupported step, and a previously created question. Mock the model response first. Confirm that the draft can be edited, that failed operations leave it consistent, and that preview never changes the published workflow. Then try a two-page fictional form with one rotated page and place three fields in a reviewable preview.
