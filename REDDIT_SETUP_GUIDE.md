# Reddit API Setup Guide (2 Minutes, NO Personal Login)

## What You Need

Reddit API credentials are **app credentials**, NOT your personal Reddit password. Think of it like creating an "API key" for your research tool.

## Step-by-Step Setup

### 1. Go to Reddit Apps Page
Open: https://www.reddit.com/prefs/apps

*(You may need to log in to Reddit if you aren't already - this is just to create the app, not for the API)*

### 2. Create a New App

Scroll to the bottom and click **"create another app..."** or **"are you a developer? create an app..."**

### 3. Fill in the Form

```
Name: My Research Tool
App type: ○ web app  ● script  ○ installed app  (SELECT "script")
Description: (leave blank or write "Reddit research tool")
About url: (leave blank)
Redirect uri: http://localhost:8080
```

### 4. Click "create app"

### 5. Copy Your Credentials

After creating, you'll see:

```
My Research Tool                          [edit] [delete]
personal use script
<--- THIS IS YOUR CLIENT_ID (14 characters)
secret: <--- THIS IS YOUR CLIENT_SECRET (27 characters) [show]
```

**CLIENT_ID**: The string directly under your app name (looks like: `a1B2c3D4e5F6g7`)

**CLIENT_SECRET**: Click "show" to reveal it (looks like: `A1b2C3d4E5f6G7h8I9j0K1l2M3n`)

### 6. Add to Your .env File

Edit `/Users/dmytrolevin/Documents/reddit_prplx/.env` and add:

```bash
# Reddit API Credentials (NOT your Reddit password!)
REDDIT_CLIENT_ID=YOUR_CLIENT_ID_HERE
REDDIT_CLIENT_SECRET=YOUR_SECRET_HERE
REDDIT_USER_AGENT=RedditPerplexityResearch/1.0
```

**Example:**
```bash
REDDIT_CLIENT_ID=a1B2c3D4e5F6g7
REDDIT_CLIENT_SECRET=A1b2C3d4E5f6G7h8I9j0K1l2M3n
REDDIT_USER_AGENT=RedditPerplexityResearch/1.0
```

### 7. You're Done!

That's it! Now run:

```bash
source venv/bin/activate
python reddit_perplexity_hybrid.py
```

## Important Notes

✅ **This is NOT your Reddit password** - it's app credentials for API access

✅ **No personal login needed for the tool** - PRAW uses these credentials, not your account

✅ **Free tier is sufficient** - Reddit API has generous free limits

✅ **Safe to use** - You're just reading public Reddit posts

## Troubleshooting

**Error: "invalid_client_id"**
- Make sure you copied the CLIENT_ID correctly (14 characters under your app name)
- No spaces or extra characters

**Error: "invalid_secret"**
- Click "show" next to "secret:" to reveal it
- Copy the full 27-character secret

**Error: "Received 403 HTTP response"**
- Check your USER_AGENT is set
- Make sure it's descriptive (e.g., "RedditResearch/1.0")

## Rate Limits

Reddit API free tier allows:
- 60 requests per minute
- Our tool is well within this limit

## Privacy & Security

- **Your credentials are stored in .env** (not committed to git)
- **The tool only reads public posts** (no private data)
- **No personal Reddit login required** to run the tool
- **App credentials != Your password**

## What the Tool Does

1. ✅ Fetches real Reddit posts from specified subreddits
2. ✅ Filters by date (last X days)
3. ✅ Uses Perplexity to analyze and rank posts
4. ✅ Exports to CSV/JSON with real URLs
5. ✅ NO mocks, NO hallucinations - all real data

---

**Once you've added your credentials to .env, run the tool and you'll get REAL Reddit research data!**
