# Project Madhava website

Static site for [www.madhava.org.in](https://www.madhava.org.in/). Content is Markdown. A push to `main` rebuilds the live site.

## Edit content

| Section | Folder | Add a page by |
|---|---|---|
| Education | `content/education/` | Adding a Markdown file |
| Projects | `content/projects/` | Adding a Markdown file |
| Activities | `content/activities/` | Adding a Markdown file with a `date` |
| People | `content/people/` | Adding a Markdown file; set `linkedin` when you have the URL |
| Reading | `content/reading/` | Adding a Markdown file for a paper, article, or post |

The home page pulls the newest items from those folders. Keep `summary` short; it is the text shown on cards.

## Preview

```bash
hugo server
```

Then open `http://localhost:1313/`.
