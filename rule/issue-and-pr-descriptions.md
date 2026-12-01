# Issue and Pull Request Descriptions

Apply these rules when creating or updating issue or pull request descriptions on GitHub or similar platforms.

## AI Attribution

- If an AI agent writes or updates any part of the description, place an attribution notice at the very beginning, before all headings and other content.
- Identify the agent and its model, following the identity conventions in [Committing](commiting.md). For example:

  `NOTE: This description was written or updated with Codex (model: GPT-6).`

- Use the actual agent and model names. Do not copy the example identity unless it is accurate.
- If the model name is unavailable, explicitly write `model: unknown`; do not guess it or silently omit the model field.
- When updating a description, keep the opening notice accurate and preserve attribution for earlier AI contributions that remain in the text.

## Closing Issues from a Pull Request

- If a pull request resolves an issue and that issue can be closed, add `Closes #ref` at the beginning of the description, immediately after the AI attribution notice when present and before any headings or summaries.
- Replace `#ref` with the actual issue reference, such as `#123`. For an issue in another repository, use a qualified reference such as `owner/repository#123`.
- Use a separate closing line for each issue the pull request resolves. Keep these issues in the related-item list as well.
- Do not add a closing line for issues that the pull request only partially addresses or merely relates to.

## Required Summaries

- Include summaries following the [150-1/3 rule](150-chars.md).
- For issues, distinguish reported behavior, proposed work, and completed work. For pull requests, base claims about implemented changes on the actual diff.

## Related Issues and Pull Requests

- Include a **Related Issues and Pull Requests** section.
- List each related issue or pull request separately with a direct link, its title or identifier, and a brief explanation of the relationship.
- Include relevant cross-repository and cross-platform items. Use full URLs so the links remain unambiguous.
- Use a neutral relationship such as "Related to" unless a stronger relationship is established. For issues resolved by a pull request, follow the closing-line rule above.
- If no related items are known, write `None known.` Do not invent references.
- Treat linked items as external context; a link alone does not establish what the current issue or pull request implements.

## Updating an Existing Description

- Revise the description to reflect the current scope and state of the issue or pull request.
- Refresh both summary stages and the related-item list when their content changes.
- Preserve relevant user-authored information and attribution. Remove or revise outdated claims rather than leaving contradictory descriptions.
- Add further sections, such as background, implementation details, or verification, when they help explain the work. Clearly distinguish completed verification from planned checks.
