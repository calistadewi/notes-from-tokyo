# Notes from Tokyo — blog site

A GitHub Pages blog. Eight entries, each its own Markdown file in `_posts/`.

## Putting it online (about 10 minutes, no command line needed)

1. Go to **github.com** → sign in → click **+** (top right) → **New repository**.
2. Name it **exactly** `notes-from-tokyo`. Set it to **Public**. Do **not** tick "Add a README". Click **Create repository**.

   > You can use a different name, but if you do, open `_config.yml` and change the
   > `baseurl` line to match (`baseurl: "/your-repo-name"`). If the name and the
   > baseurl disagree, the site loads as unstyled plain text.

3. On the empty repo page, click **uploading an existing file**.
4. Open this folder on your computer, select **everything inside it** (`_config.yml`, `index.html`, `_layouts`, `_posts`, `assets`), and drag it all into the browser window. Wait for the uploads to finish, then click **Commit changes**.
5. Go to the repo's **Settings** → **Pages** (left sidebar).
6. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**. Click **Save**.
7. Wait 1–3 minutes, then refresh the Settings → Pages screen. Your URL appears at the top:
   `https://<your-username>.github.io/notes-from-tokyo/`

That URL is what you submit.

> If the page loads but looks unstyled, wait another minute — the first build sometimes
> serves before the CSS is deployed. Hard-refresh with Cmd+Shift+R.

## Editing a post after it's live

In the repo, open `_posts/`, click the file, click the pencil icon, edit, click **Commit changes**.
The site rebuilds itself in about a minute.

## Adding a photo

1. Upload the image into `assets/img/` (Add file → Upload files).
2. In the post, add a line where you want it:

```markdown
![Description of the photo](/notes-from-tokyo/assets/img/your-photo.jpg)
```

Replace `notes-from-tokyo` with your actual repo name.

## Post file format

Filename must be `YYYY-MM-DD-some-title.md`. Jekyll ignores files that don't match this.

```markdown
---
title: "Your Title"
date: 2026-06-05
number: 2
location: Tokyo
summary: "One or two sentences shown on the homepage."
---

Your text here. Blank line between paragraphs.
```

## Changing the site title

Edit `_config.yml` — `title`, `subtitle`, `author`, `description`.

## Local preview (optional)

`preview.html` is a single self-contained file showing all eight entries. Open it in
any browser. It is not part of the site — you don't need to upload it. `build_preview.py`
regenerates it (`pip install markdown pyyaml` first).
