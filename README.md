# Medium Auto-Publish

Automated article generation and publishing pipeline.

## Structure

```
articles/     - Markdown articles (YYYY-MM-DD-slug.md)
images/       - Featured images for each article
```

## Zapier Setup

1. Create Zap: **GitHub → Medium**
2. Trigger: New commit pushed to `main` branch
3. Filter: Only commits with files in `articles/` folder
4. Action: Create Medium story
   - Title: Extract from markdown H1
   - Content: Article body
   - Featured image: Match filename in `images/` folder
   - Status: Draft (review before publishing) or Published

## Manual Publishing

Copy-paste any `.md` file from `articles/` into Medium's editor.
