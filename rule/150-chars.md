# How to Write Summaries (150-1/3 Rule)

Write one summary unit in stage 1 (150-1) and three summary units in stage 2 (150-3), each within the 150-character limit defined below.

Before writing a long text, such as a PR description, summarize its content in the following two stages and present the summaries to the user.
Write the full text after the user has reviewed the summaries.

## Stages

1. 150-1: Summarize the concern being addressed and the changes within the 150-character limit.
2. 150-3: Expand the summary into three more detailed units, each within the 150-character limit.
   1. Concern: The subject and its problem.
   2. Changes: What will be added or replaced, and the resulting behavior.
   3. Impact and scope: When behavior changes, when it stays the same, and what will remain unchanged.

## Writing Guidelines

- Include only information directly supported by the subject being summarized (for a PR, its diff).
  - Omit information outside that subject, such as other PRs, server-side behavior, or decisions made elsewhere.
  - If you retain information from outside the subject, identify the relevant line as external information separately from the summary.
- Include only as much information as necessary.
  - The limit is 150 characters, but do not add content just to fill the available space.
- Use bullet points to organize the content as needed.
- Keep the substance of stage 1 unchanged in stage 2. Stage 2 provides more detail about stage 1.

## Character Counting

- Apply the 150-character limit to each summary unit separately.
- Count each full-width character as one character.
- Half-width characters (such as digits, Latin letters, and symbols) may each count as half a character.
  - Count list markers (such as `-` and `1.`) as half-width characters as well.
- Exclude spaces and line breaks from the count.
- Include the character count for each unit when presenting it.
