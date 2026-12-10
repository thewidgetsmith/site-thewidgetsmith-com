# The Widgetsmith Website and Blog

Source for [www.thewidgetsmith.com](https://www.thewidgetsmith.com/), a personal blog documenting my projects and the
things I learn along the way. It is built with [Hugo](https://gohugo.io/) and the
[PaperMod](https://github.com/adityatelange/hugo-PaperMod/) theme, published in English and Spanish, and deployed to
Firebase Hosting by GitHub Actions.

## Requirements

- [Distrobox](https://distrobox.it/) with Podman or Docker on the host
- Git

Hugo and Go are **not** installed on the host. All builds run inside a Distrobox container managed by `./site`.

## Quick Start

```bash
git clone --recurse-submodules git@github.com:thewidgetsmith/site-thewidgetsmith-com.git
cd site-thewidgetsmith-com
./site setup     # create the container and install the pinned Hugo version
./site server    # http://localhost:1313/ (English) and http://localhost:1313/es/ (Spanish)
```

Run `./site help` for every command.

## The `site` Script

| Command | What it does |
| --- | --- |
| `./site setup` | Create the `thewidgetsmith-hugo` Distrobox (Ubuntu 26.04) and install Hugo extended |
| `./site status` | Show container state and the installed Hugo version |
| `./site shell` | Open a shell inside the container |
| `./site server` | Live-reload dev server, including drafts and future-dated posts |
| `./site build` | Production build into `public/` using the same flags as CI |
| `./site check` | Production build into a temporary directory with i18n and path warnings |
| `./site new posts/2026-12-08-my-post.md` | Create a post from `archetypes/posts.md` |
| `./site hugo <args>` | Run any Hugo command inside the container |
| `./site upgrade-hugo <version>` | Pin a new Hugo version in `.hugo-version` and install it |
| `./site clean` | Remove `public/`, `resources/`, and build locks |
| `./site destroy` | Delete the container |

The Hugo version is pinned in [`.hugo-version`](.hugo-version). Downloads are verified against the release checksums.

## Project Layout

```
archetypes/      Front matter templates for `./site new`
content/         Pages and posts (`*.md` English, `*.es.md` Spanish)
data/{en,es}/    Per-language data (projects list)
i18n/            Site-specific UI strings
layouts/         Template overrides (projects page)
static/          Images, favicons, and other files copied as-is
themes/paper-mod PaperMod theme (git submodule)
imports/         Local source material; git-ignored and never deployed
```

See [WORKFLOW.md](WORKFLOW.md) for writing and publishing posts and [MULTILINGUAL.md](MULTILINGUAL.md) for translations.
