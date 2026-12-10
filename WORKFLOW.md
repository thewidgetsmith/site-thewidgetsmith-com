# The Widgetsmith: Content Workflow

All commands run through `./site`, which executes Hugo inside the project's Distrobox container. Run `./site setup` once
before anything else.

## Creating a New Post

```bash
./site new posts/YYYY-MM-DD-title-in-kebab-case.md      # English
./site new posts/YYYY-MM-DD-title-in-kebab-case.es.md   # Spanish translation
```

The post is created in `content/posts/` from `archetypes/posts.md` with `draft: true`. The title and slug are derived
from the filename with the date prefix removed.

## Front Matter

```yaml
---
title: "Descriptive Title"
date: YYYY-MM-DDTHH:MM:SS-07:00
description: "A concise summary of the post for search results and preview text."
slug: "descriptive-title"
categories: []
tags: []
series: []
author: ["The Widgetsmith"]
# PaperMod options
showToc: true
TocOpen: false
draft: true
hidemeta: false
comments: true
disableHLJS: false
disableShare: false
hideSummary: false
searchHidden: false
cover:
  image: "images/posts/descriptive-title-cover.png"
  alt: ""
  caption: ""
  relative: false
---
```

## Images

- Store post images in `static/images/posts/`.
- Reference them as `![alt text](/images/posts/your-image.png)`.
- Cover images follow the pattern `<slug>-cover.png`.

## Local Development

```bash
./site server    # drafts and future posts included, live reload on http://localhost:1313/
./site check     # production build with warnings, nothing written to public/
./site build     # production build into public/
```

## Publishing

1. Write the post with `draft: true` and preview it with `./site server`.
2. Run `./site check` to confirm the production build succeeds.
3. Set `draft: false`.
4. Commit and push to `main`. GitHub Actions builds the site and deploys it to Firebase Hosting.

## Markdown Conventions

- Never use H1 (`#`) in a post body; the title comes from front matter.
- Use H2 (`##`) for major sections and H3 (`###`) for subsections.
- Always give fenced code blocks a language identifier (`bash`, `python`, `cpp`, `json`, `yaml`, and so on).
- Mark where visuals are still needed with `<!-- ASSET: Insert [screenshot / video] here to show X -->`.

## Troubleshooting

```bash
./site status                  # container and Hugo version
./site hugo config             # print the resolved configuration
./site clean && ./site build   # rebuild from scratch
./site install-hugo            # reinstall the pinned Hugo version
```
