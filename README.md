# Oded Goldberg — Portfolio

The public site is the static index.html in the repository root. Edit it on main together with the project SVGs and agent-harness/ images. Run `python3 -m http.server 8000` and open http://localhost:8000/ to check the public version.

GitHub Pages serves gh-pages at the root. The main publishing job copies the static site while preserving previews. The Markdown app below is a separate preview of an earlier design. Its content differs from the current portfolio. Migrate both interactive case studies and verify the existing links before switching the public entry point.

## Markdown preview

```bash
npm install
npm run dev
```

## Edit content
- Biography: `content/home.md`
- Projects: `content/projects/*.md`
- Posts: `content/posts/*.md` (create the folder when publishing the first post)

Each Markdown file uses YAML front matter. Add a new project with a unique `slug`; static pages are generated during build.


Pull requests from this repository build the Markdown preview under /previews/pr-N/ on gh-pages. The preview is separate from the public homepage.
