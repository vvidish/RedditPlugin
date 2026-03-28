# /reddit:browse

Browse a subreddit's current posts — hot, new, top, or rising.

## Usage

`/reddit:browse r/[subreddit]` — Browse hot posts (default)
`/reddit:browse r/[subreddit] top` — Browse top posts
`/reddit:browse r/[subreddit] new` — Browse newest posts
`/reddit:browse r/[subreddit] rising` — Browse rising posts

## Workflow

1. Fetch the requested sort of posts from the subreddit
2. Return 5-10 posts with:
   - Post title and type (text/link/image)
   - Upvotes and comment count
   - Brief summary or first few lines of text posts
   - Post age
3. Offer to read the full post and comments for any item

## Example

User: `/reddit:browse r/startups top`

Returns the top posts from r/startups with key details and summaries.
