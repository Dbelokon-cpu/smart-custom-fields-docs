# Smart Custom Fields — Documentation

Public documentation, privacy policy and security policy for the Smart Custom Fields Jira app by Vudia. The app's source lives in a separate, private repository; this one holds only the user-facing docs.

Planned address: https://fields.vudia.site/ (needs a Cloudflare CNAME `fields` → `dbelokon-cpu.github.io`, DNS only, then a `CNAME` file in this repo).

## How the site is made

```
src/*.html        content, one fragment per page (edit these)
tools/build.py    builds the pages (Python 3, standard library only)
assets/           style.css, site.js (search, nav), search-index.json (generated)
*.html in root    generated pages, committed because GitHub Pages serves the repo as-is
```

1. Edit or add a fragment in `src/`. It starts with one metadata line, then the body (no `<h1>`):
   `<!--meta {"title": "Lists and choices", "desc": "One-sentence summary."} -->`
2. A new page must also be added to `NAV` in `tools/build.py`.
3. Run `python3 tools/build.py` and commit the source and the generated pages.

The build fails on a link to a missing page or section.
