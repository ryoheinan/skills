---
name: pr-description
description: Suggest or update GitHub PR titles and bilingual English/Japanese descriptions using the latest diff and related Linear or GitHub issues. Use for PR title or body requests and explicit pr-description invocations. Require approval before updating GitHub.
license: Apache-2.0
---

# pr-description

Draft or update PR metadata from source-of-truth context, not from memory or branch names alone.

## Workflow

1. Read the PR with GitHub CLI when available.
   - Use `gh pr view <url-or-number>` for title, body, base/head, and current metadata.
   - Use `gh pr diff <url-or-number>` for the latest diff.
   - Use GitHub MCP only when GitHub CLI is unavailable or the user explicitly asks for it.
2. Inspect related Linear and GitHub issues when available. Use `gh issue view <url>` for GitHub issues. Use issues to explain intent and the diff to establish what this PR actually delivers.
3. Draft the proposed title and description first.
   - Before showing the preview, use `$final-artifact-hygiene` to make the title and description understandable to reviewers who have not seen the conversation. Remove drafting instructions and irrelevant discussion.
   - Do not update GitHub before the user approves the exact proposed content.
   - Treat short confirmations such as `ok` as approval only after a concrete preview has been shown.
4. After approval, update the PR with GitHub CLI, preserving existing body comments.

## Title Rules

- Default to `[Ticket ID] PR Title` when the PR is tied to a Linear ticket.
- Omit the ticket prefix when the user says `ticket idはskip`, `ticketはskip`, or equivalent.
- Keep the title in English.
- Make the title describe the actual behavioral or structural change from the diff.
- Use plain, specific wording. Avoid promotional or abstract claims, and name the actual change shown in the diff.

## Writing for Reviewers

Follow the repository's PR template and reuse equivalent sections. For small changes, a short summary and the Issue section are enough. Add other sections only when they help a reviewer make a decision.

- `## Summary` — Lead with the problem and what changes for the user or developer. Describe the previous and new behavior when useful. If the PR covers only part of an issue, state what remains out of scope.
- `## Review focus` — Point to the specific file or function worth checking and explain the decision, edge case, or compatibility risk. For a large refactor, suggest a reading order and distinguish behavior changes from mechanical moves.
- `## Verification` — Report what was checked and the outcome, grounded in observed results, current PR checks, or the author's report. A test in the diff alone does not establish that it passed. For manual checks, give the action and expected result, clearly labeling unrun steps as suggested. Call out material gaps.

Example review focus:

> In `saveDraft`, check that a failed retry keeps the user's edits. / `saveDraft` では、再試行に失敗しても編集内容が残るか確認してください。

## Diagrams and Tables

Before adding a visual, identify the review question it answers and what a reviewer would have to trace or compare across several sentences. If a sentence or short list answers it just as clearly, skip the visual. PR size alone is never a reason to add one.

- Use a fenced `mermaid` diagram when following connections or order matters. For example, show where a failed request branches into retry or rollback, which service responds first, or which state transitions are allowed. Skip straight-line flows that merely restate a few steps.
- Use a Markdown table when reviewers need to compare multiple cases along the same dimensions. For example, compare read, edit, and delete permissions by role, or show previous and new outcomes by input. Skip file-by-file change lists, one-off before/after pairs, and tables with paragraphs in cells.
- Place the visual beside the relevant explanation. Keep labels and cells short, use a bilingual sentence to highlight the takeaway, and remove prose that repeats the visual. Use both formats only if they answer distinct questions.
- Check every path and value against the implementation. If removing the visual loses no useful comparison or relationship, leave it out.

## Issue Links

- Collect related issue URLs supplied by the user first, then those already in the PR body. For remaining ticket IDs supplied by the user or found in the PR title or branch, include only URLs confirmed by the issue tracker. Never guess a URL.
- Place `## Issue` immediately after `## Summary` unless the template specifies a different location. Use one bare URL per bullet, deduplicate by issue, and preserve existing closing references without repeating them. Add closing keywords such as `Closes` or `Fixes` only on explicit request.
- If no related issue is identified, write `N/A` on its own line under `## Issue` without prompting. Skipping the ticket prefix in the title does not remove issue links.

## Description Rules

- Write each line of descriptive prose in English and Japanese, separated by a slash with spaces around it.
  - Keep headings, commands, and URL-only bullets in a single copy.
- Write each language naturally instead of translating word for word. Keep the meaning aligned, but use wording that a developer would normally use in that language.
- Prefer plain, concrete descriptions of what changed and why it matters to reviewers. Name the affected behavior or structure instead of using vague claims.
- Avoid inflated, promotional, or stereotypically AI-generated wording in both languages. For example, do not reach for words such as `leverage`, `seamless`, `robust`, `comprehensive`, `streamline`, `enhance`, `活用`, `シームレス`, `堅牢`, `包括的`, or `強化` when a simpler, more specific description is available. Use such terms only when they are technically accurate and necessary.
- Remove filler that does not help a reviewer understand the change, such as generic claims that the implementation improves maintainability, reliability, or developer experience without evidence in the diff.
- If a sentence could apply to many unrelated PRs, rewrite it using concrete facts from the diff.
- Keep Japanese text in standard, straightforward Japanese. Avoid literal translations, unnecessary katakana, and repeated sentence endings that make the description sound mechanical.
- Keep English text concise and idiomatic. Prefer direct verbs and familiar technical terms over formal or abstract phrasing.
- Preserve existing HTML comments exactly, including markers such as:
  - `<!-- CURSOR_AGENT_PR_BODY_BEGIN -->`
  - `<!-- PRERELEASE_VERSION_START -->`
- If the existing PR body already has content, re-check the latest diff and revise only what is needed.

## Mutation Guard

Never run `gh pr edit`, GitHub MCP update calls, or other write operations until the user approves the previewed title/body.
