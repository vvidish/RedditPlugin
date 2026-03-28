# /reddit:read

Read the full content and comments of a specific Reddit post.

## Usage

`/reddit:read [reddit_url]` — Read a specific post by URL
`/reddit:read [post_id]` — Read a specific post by ID

## Workflow

1. Fetch the full post content using the Reddit MCP tools
2. Present:
   - **Post details** — title, author, subreddit, upvotes, post age
   - **Full content** — the complete text of the post (or link/media description)
   - **Top comments** — the most upvoted comments with their replies
3. Summarize the key discussion points from the comments
4. Offer to analyze sentiment or extract specific information

## Example

User: `/reddit:read https://reddit.com/r/technology/comments/abc123/...`

Returns the full post and a synthesized summary of the comment discussion.
