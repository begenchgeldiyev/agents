---
name: leaving-pr-comments
description: >-
  Use when drafting or posting a GitHub PR or GitLab MR comment, requesting
  review in a comment, leaving inline feedback, or replying to a review thread.
---

# PR and MR comments

Check the repository, request number, and intended thread. If the user asks
for a draft, return the text without posting. For inline feedback, confirm
the file and line still match the current diff.

Start with the finding, answer, or request. Support it with the relevant
code, test result, or reproduction. Separate observations from suggestions.
Skip routine thanks and progress updates. Preserve wording the user asks
to post verbatim.

Don't add AI signatures, model or tool credits, robot emojis, or “on behalf
of” notices. If the user explicitly requests attribution or the repository
requires it, include only the requested or required details.

Before posting, preview the Markdown and check the entire message, quoted
material, and attachments for secrets or private information.

Verify the published comment or review at its URL. If the result is unclear,
check the live discussion before retrying. A pending review isn't published.
Resolve a thread only when authorized and after verifying that the reply is
visible in that thread.
