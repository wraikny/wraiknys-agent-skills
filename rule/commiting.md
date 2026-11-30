# Committing

When committing changes created by an AI coding agent, include a co-author trailer identifying the agent and, when known, its model:
`Co-authored-by: {Agent Name} {Model Name} <{Co-author Email}>`

Use the agent's configured attribution identity or one provided by the user. Omit the model name if it is unknown. Do not invent a model name or email address; if no attribution email is available, ask the user to provide one before proposing the commit message.

For example, for Codex:
`Co-authored-by: Codex {Model Name} <codex@openai.com>`

The agent may execute `git commit` only after the user explicitly approves both:

1. The exact proposed commit message, including the required co-author trailer.
2. The complete staged changes to be included in that commit.

Before requesting approval, stage the intended changes and present the complete staged diff and the exact proposed commit message for review.
Approval applies only to the reviewed staged changes and commit message. If either changes after approval, obtain approval again before committing.
Do not execute `git commit` without this prior approval.
