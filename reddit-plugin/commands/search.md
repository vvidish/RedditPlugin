# /reddit:search

Search Reddit for posts matching a query across all subreddits or within a specific community.

## Usage

`/reddit:search [query]` — Search across all of Reddit
`/reddit:search [query] in r/[subreddit]` — Search within a specific subreddit

## Workflow

1. Parse the user's query and optional subreddit filter
2. Use the Reddit MCP search tool to find matching posts
3. Return the top 5-10 most relevant results with:
   - Post title
   - Subreddit
   - Upvote count
   - Comment count
   - A brief excerpt or summary
   - Link to the post
4. Ask if the user wants to dive deeper into any specific post

## Example

User: `/reddit:search best budget mechanical keyboard`

Response should include top posts from r/MechanicalKeyboards, r/BudgetKeebs, etc. with summaries of the recommendations.
