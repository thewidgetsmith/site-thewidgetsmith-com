# Multilingual Setup

The site is published in **English** (default) and **Spanish**.

| Language | URL | Content files | Data files |
| --- | --- | --- | --- |
| English | `https://www.thewidgetsmith.com/` | `name.md` | `data/en/` |
| Spanish | `https://www.thewidgetsmith.com/es/` | `name.es.md` | `data/es/` |

Languages, menus, and the home page text for each language are configured under `[languages.en]` and `[languages.es]`
in `hugo.toml`. PaperMod adds a language switcher to the header automatically when a page has a translation.

## Content Pages and Posts

Translations are linked by sharing a filename and differing only by the language suffix:

```
content/
├── about.md                          ← English
├── about.es.md                       ← Spanish
└── posts/
    ├── 2026-12-08-my-post.md         ← English
    └── 2026-12-08-my-post.es.md      ← Spanish
```

```bash
./site new posts/2026-12-08-my-post.md
./site new posts/2026-12-08-my-post.es.md
```

A post does not need a translation; untranslated posts only appear in their own language. Taxonomy keys (`categories`,
`tags`, `series`) are the same in both languages, but the term values may be translated.

## Projects Data

The projects page reads `data/<lang>/projects.yml`. Keep both files in the same order with the same entries.

```yaml
# data/en/projects.yml
- name: My Project
  description: A short description of the project.
  status: development
  tech:
    - Python
    - Raspberry Pi
  image: /images/projects/my-project.png
  url: https://github.com/thewidgetsmith/my-project
```

```yaml
# data/es/projects.yml
- name: Mi Proyecto
  description: Una breve descripción del proyecto.
  status: development
  tech:
    - Python
    - Raspberry Pi
  image: /images/projects/my-project.png
  url: https://github.com/thewidgetsmith/my-project
```

Translate only `name` and `description`. Keep `status`, `tech`, `image`, and `url` identical.

Valid `status` values are `published`, `development`, `beta`, `ongoing`, and `archived`. Badge labels and the
"Visit Project" link text are translated in `i18n/en.yaml` and `i18n/es.yaml`.

## Testing Locally

```bash
./site server
# http://localhost:1313/      English
# http://localhost:1313/es/   Spanish

./site check   # reports missing i18n strings and path collisions
```

## Notes

- English has no URL prefix; Spanish lives under `/es/`.
- Files in `static/` are shared by both languages.
- PaperMod's own UI strings (dates, "Read more", and so on) come from the theme's `i18n/` folder.
