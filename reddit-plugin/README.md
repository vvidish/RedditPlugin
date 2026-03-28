# Reddit Plugin for Claude Cowork

Browse, search, and analyze Reddit content directly from Claude Cowork. Research topics, explore communities, read discussions, and extract insights — all without leaving your workflow.

## Features

### Skills (activate automatically)
- **Reddit Research & Discovery** — searches and synthesizes Reddit discussions when you ask about any topic
- **Subreddit Discovery** — helps you find the right communities for your research
- **Trend & Sentiment Analysis** — analyzes community opinions, praise, complaints, and recommendations

### Slash Commands
| Command | What it does |
|---|---|
| `/reddit:search [query]` | Search for posts across Reddit or within a specific subreddit |
| `/reddit:browse r/[subreddit]` | Browse hot, new, top, or rising posts in a community |
| `/reddit:read [url or id]` | Read the full content and comments of a specific post |
| `/reddit:analyze [topic]` | Deep-dive sentiment and insight analysis across multiple threads |

## Setup

### Option A: Zero-Config (Read-Only, No API Key)

The plugin comes pre-configured with `reddit-no-auth-mcp-server` which requires **no Reddit API credentials**. Just install and go. This option supports:
- Searching Reddit
- Browsing subreddits
- Reading posts and comments
- User profile lookups

### Option B: Authenticated (Full Access)

For additional features like accessing saved posts or creating content, set up Reddit API credentials:

1. Go to [reddit.com/prefs/apps](https://www.reddit.com/prefs/apps)
2. Click "Create App" → select "script"
3. Note the **client ID** (under the app name) and **client secret**
4. Edit `.mcp.json` and fill in your credentials in the `reddit-authenticated` server config

## Installation

### From Cowork
Install from [claude.com/plugins](https://claude.com/plugins/) or upload the plugin folder.

### From Claude Code
```bash
claude plugin install reddit
```

## Customization Ideas

- Add company-specific subreddits to the discovery skill for market research
- Customize the analysis template to match your team's reporting format
- Add new commands for specific workflows (e.g., `/reddit:competitors` to track competitor mentions)
- Extend skills with industry-specific terminology and subreddit mappings

## License

Apache-2.0
