# Prompt Board

Static page that renders saved AI-prompt tweets from `tweets.json`, grouped by category.

## Add a tweet

Paste the tweet link in chat with the agent:

> https://x.com/someone/status/123456

The agent fetches the tweet, picks a category + tags, and appends an entry to `tweets.json`. Then:

```
git add tweets.json
git commit -m "add tweet"
git push
```

Manual entry format:

```json
{
  "url": "https://x.com/someone/status/123456",
  "author": "@someone",
  "text": "the tweet text",
  "category": "Agents",
  "tags": ["tool-use", "memory"],
  "added": "2026-12-08"
}
```

Categories so far: Prompt engineering, Agents, RAG/Context, Tools, Models, Hot takes, Other.

## Preview locally

```
bunx serve .
```

or `python -m http.server`.

Opening `index.html` directly won't work in Chrome (it blocks fetching `tweets.json`).

## Deploy (GitHub Pages)

```
git init -b main
git add .
git commit -m "prompt board"
gh repo create prompt-board --public --source=. --push
```

Then on GitHub: repo → Settings → Pages → Source: "Deploy from a branch" → `main` / root.
Site: `https://<your-user>.github.io/prompt-board/`