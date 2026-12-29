# Project Madhava website

Static site for [www.madhava.org.in](https://www.madhava.org.in/). Content is Markdown. A push to `main` rebuilds the live site.

## Edit content

| Section | Folder | Add a page by |
|---|---|---|
| Education | `content/education/` | Adding a Markdown file |
| Projects | `content/projects/` | Adding a Markdown file with `groups` |
| News | `content/news/` | Adding a Markdown file with a `date` and a `newskind` such as Talk, Event, or Article |
| People | `content/people/` | Adding a Markdown file; set `linkedin` when you have the URL |

The home page pulls the first items from those folders. Keep `summary` short; it is the text shown on cards.

Set `groups` on each project to `chip-design`, `hardware-design-with-ai`, or both. A project in both groups appears under each heading and keeps a single page. The groups themselves are defined in `content/projects/_index.md`.

```yaml
groups: [chip-design, hardware-design-with-ai]
```

To link connected pages, list them under `related` on both pages:

```yaml
related:
  - /education/computer-architecture
```

## Preview

```bash
hugo server
```

Then open `http://localhost:1313/`.
