# Org Docs Template

Reusable stylesheet and starter template for exporting technical `.org` runbooks to clean, standalone HTML with Pandoc.

## Preview

![Rendered example runbook](assets/preview.png)

## Build

```sh
pandoc docs.org -s --toc --embed-resources --css=style.css -M date="$(date -r docs.org +%Y-%m-%d)" -o docs.html
```

- `-s` (`--standalone`) outputs a complete HTML document with header metadata.
- `--toc` generates a table of contents (add `--toc-depth=2` to keep long level-3 task lists out of it).
- `--embed-resources` inlines `style.css` into `docs.html` so the result can be shared as a single file.
- `-M date=...` sets the document date from the file's last-modified timestamp. *(Uses GNU `date`, typical on Linux; on macOS/BSD, substitute `$(stat -f %Sm -t %Y-%m-%d docs.org)`.)*

## Files

- `docs.org` — example runbook demonstrating headings, `TODO`/`DONE` tracking, callout blocks, tables, definition lists, code blocks, and footnotes.
- `style.css` — GitHub-inspired stylesheet targeting both Pandoc and Emacs `ox-html` output (includes print styles).

## Notes for New Documents

Keep `#+OPTIONS: ^:nil H:6 toc:3` at the top of each `.org` file so:

- Underscores in filenames (e.g., `app_config_prod.yaml`) are not converted to subscripts.
- Headings down to level 6 render as real `<hN>` elements instead of falling back to numbered lists.
