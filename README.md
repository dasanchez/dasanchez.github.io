# dasanchez.github.io

You can see what keeps me busy outside of work hours [here](https://dasanchez.github.io).

## Local development

```sh
script/bootstrap    # Ruby version comes from .ruby-version
script/server       # http://localhost:4000
```

`script/server` clones [dasanchez/small-sites](https://github.com/dasanchez/small-sites) into `../small-sites` if it is missing (set `SMALL_SITES_DIR` to use another checkout), copies its sites in with `script/fetch-small-sites`, then runs `jekyll serve --livereload`. Extra arguments go to `jekyll serve`; pass `--no-small-sites` first to skip the copy.

The sites are copied, not linked, so after changing or pulling `../small-sites`, restart `script/server` (or run `script/fetch-small-sites`).
