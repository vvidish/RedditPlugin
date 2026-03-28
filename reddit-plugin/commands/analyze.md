# /reddit:analyze

Deep-dive analysis of what Reddit thinks about a topic — aggregating insights across multiple posts and subreddits.

## Usage

`/reddit:analyze [topic]` — Analyze community sentiment and insights on a topic

## Workflow

1. Search for the topic across 2-4 relevant subreddits
2. Fetch the top 5-10 most relevant and upvoted posts
3. Read through top comments on each post
4. Synthesize into a structured analysis:
   - **Summary** — 2-3 sentence overview
   - **Positive sentiment** — what people consistently like or praise
   - **Negative sentiment** — recurring complaints and criticisms
   - **Common recommendations** — frequently suggested alternatives or solutions
   - **Expert vs. popular opinion** — note if knowledgeable users differ from majority
   - **Confidence level** — how much data supports these conclusions
5. Provide links to the most insightful threads

## Example

User: `/reddit:analyze Notion vs Obsidian for note-taking`

Returns a comprehensive comparison based on real user discussions, highlighting what each tool does well and where each falls short according to the community.
