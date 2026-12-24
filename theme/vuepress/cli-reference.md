---
title: CLI Reference
order: 3
icon: phosphor-duotone:terminal-window
summary: Every bxSites verb and its flags.
tags: [reference, cli]
---

# CLI Reference

```bash title="Usage"
bxSites <verb> [options]
```

`box install bx-sites` drops a standalone `bxSites` script on your `PATH`
(via `box.json`'s `boxlang.executable`), so every verb below can be run
either that short way, or as `boxlang bxSites <verb>` - both run the
exact same thing; use the longer form anywhere the `PATH` shim isn't set
up (a CI runner, a module registered by hand):

```bash title="Usage (no PATH shim)"
boxlang bxSites <verb> [options]
```

Every verb accepts `--projectRoot=<path>` (or a bare positional path) to
target a project other than the current directory, and the two global
flags below can appear before any verb.

Every `docs/` mentioned below applies equally to a project using `src/`
instead - see [Getting Started](getting-started.md#add-pages) for the
`docs/`-or-`src/` convention. `docs/` is the default source folder for new
projects.

## Global options

| Flag | Description |
|---|---|
| `-h`, `--help`, `help`, or no verb at all | Show usage and exit |
| `-v`, `--version` | Show the module version and exit |
| `--verbose` | On any verb, print the full stack trace when it fails. Without it, an error a verb raises on purpose (an existing project, a missing option, a page that already exists) prints one `Error:` line and exits `1`; an unexpected error always prints the trace |

Path flags (`--source`, `--path`, `--dest`, `--output`) take an absolute path, a `~/` path in your home folder, or a path relative to the project root.

Every verb below ships with core. An installed and activated addon module
can register further verbs of its own (e.g. a commercial deploy/hosting
addon adding `bxSites cloud publish`) - `help`/no-args lists whatever's
currently activated in your project alongside the verbs below. See
[CLI Providers](guides/cli-providers.md) if you're writing one.

## Tab completion

The module ships completion scripts for bash, fish and PowerShell in its `completions/` folder. They complete verbs (`page:new`, or written as `page new`), flags, and the values of flags with a fixed set (`--theme=`, `--target=`, `--from=`, ...).

| Shell | Install |
|---|---|
| bash | Automatic with `bx-module install bx-sites`, which reads `boxlang.completions` from the module's `box.json`. Otherwise add `source <module folder>/completions/bxSites.bash` to `~/.bashrc`. |
| fish | `cp <module folder>/completions/bxSites.fish ~/.config/fish/completions/` |
| PowerShell | Add `. <module folder>/completions/bxSites.ps1` to your `$PROFILE`. |

The scripts are generated from the verb table in `ModuleConfig.bx`. After changing a verb, regenerate them with `boxlang tools/generate-completions.bxs`; a spec fails when the committed scripts are stale.

## `new`

Scaffold a new project.

```bash title="Usage"
bxSites new [path] [--name=...] [--theme=<see guides/themes.md for all 10>] [--description=...] [--format=yaml|toml|json] [--source=docs|src] [--docs|--site] [--agents=agents,claude,cursor] [--force]
```

- `--name` - the site name written into the site config (defaults to the target directory's name)
- `--theme` - defaults to `bootstrap`
- `--description` - the site description written into the site config
- `--format` - `yaml` (default, scaffolds `bxsites.yaml`) or `json` (scaffolds `bxsites.json`) - see [Configuration](configuration.md)
- `--source` - `docs` (default) or `src`, the folder where pages and assets are scaffolded
- `--docs` - shortcut for `--source=docs`
- `--site` - shortcut for `--source=src`
- `--agents` - which AI coding-agent instruction file(s) to write: a comma
  list of `agents` (`AGENTS.md`), `claude` (`CLAUDE.md`), `cursor`
  (`.cursorrules`). Defaults to `agents` alone; `--agents=none` (or
  `--no-agents`) skips them all. See
  [AI Agent Instructions](guides/ai-agent-instructions.md).

- `--force` - when the folder already holds a project, replace it without
  asking (see below)

If the folder already has a `bxsites.yaml`, `.yml`, `.toml` or `.json`,
`new` asks `Replace it and regenerate the starter files? [y/N]` (default no)
instead of failing. Answering yes writes exactly what a brand new project
gets: the site config (the old config file is removed first, so changing
`--format` never leaves two), the starter `index.md`, `.markdownlint.json`
and the agent instruction files. Every other page, `theme/`, assets and
plugins are left alone. With no terminal to answer on (CI, a pipe), `new`
exits `1` and tells you to pass `--force`.

Use `--source=src` when the project is a general site rather than a
documentation site. The choice affects the initial folder only; all later
verbs resolve the existing `docs/` or `src/` source folder automatically.
Use only one of `--docs` or `--site`; build output is always written to `site/`.

`new` also creates `docs/includes/` (`src/includes/` with `--source=src`)
with a short `README.md`: the folder that `::: include src="notice.md"`
resolves against (see
[Reusable content](guides/content-blocks.md#reusable-content-includes)).
Nothing in it is ever built as a page.

`new` also writes a starter `functions.bxs` into the source folder
with a few basic [magic functions](guides/variables-and-functions.md#magic-functions)
(`$jsonAttr`, `$stars`, `$progress`, `$trend`). An existing `functions.bxs` is
kept - when a project is replaced after the prompt too - and only `--force`
replaces it as well, since it is code you wrote.

Also always writes `.markdownlint.json` - a project-wide markdownlint
ruleset tuned for bx-sites content (relaxes line-length, hard-tab, and
bare-URL rules that would otherwise flag normal Markdown here).

## `build`

Render Markdown pages from the project's source directory into a static site
in `site/`: `docs/**/*.md` when the project uses `docs/` (the default), or
`src/**/*.md` when it uses `src/`. Also builds the search index (unless
`search` is `false` in the site config, or `searchProvider` is set to a
provider - like `algolia`/`pagefind` - that doesn't use it, see
[Search](guides/search.md)), runs the `pagefind` CLI against the finished
`site/` when `searchProvider.provider` is `"pagefind"`, and copies the theme
and the source directory's `assets/**` into `site/`.

```bash frame="terminal" title="Terminal"
bxSites build
```

## `serve`

Build and serve the site locally with live reload.

```bash title="Usage"
bxSites serve [--port=8080] [--host=127.0.0.1]
```

`--port` and `--host` also accept space-separated values, for example
`bxSites serve --port 9191 --host 127.0.0.1`.

Runs in the foreground until interrupted (Ctrl+C). A native BoxLang file
watcher - not a poll loop - reacts to a saved change immediately. A burst of
saves collapses into one rebuild. Editor scratch files (`.swp`, `name~`,
`4913`, hidden files) are ignored.

`serve` rebuilds only what a change can affect:

| You change | `serve` does |
| --- | --- |
| The body of a Markdown page | Rebuilds that page only, usually in well under a second |
| The body of a blog post | Rebuilds that post, its search entry and the listing pages that show it (blog index, its category, year and author pages, stats); the feeds refresh on the next full rebuild (`serve` prints a note) |
| A page's front matter (title, order, tags, hidden, layout, icon, ...) | Full rebuild, because it can change the nav, neighbouring pages, tags and listings |
| A page is added, renamed or removed | Full rebuild |
| A page with `::: course` or page-link blocks, or a site with Pagefind search | Full rebuild |
| A theme, `.theme/` or `.overrides/` file, the site config, or any file that is not a Markdown page (images, CSS, JS, data, `functions.bxs`, includes) | Full rebuild |
| More than five pages at once (a branch switch, a bulk replace) | Full rebuild |

A page change prints how long it took:

```text
Page changed: /docs/versions/1.x/guides/setup.md; rebuilt in 85ms
```

Anything that needs a full rebuild prints that it was a major change and why,
naming the file that triggered it:

```text
Major change detected (non-page file changed): /docs/assets/site.css - full rebuild issued...
```

The reason is one of `theme file changed`, `theme asset changed`, `site config
changed`, `non-page file changed`, `front matter changed (<fields>)`, `not a page of the
main tree`, `page was removed`, `the Pagefind index
needs a full build`, `the page uses course or page-link blocks`, `previous
build failed`, `<N> pages changed`, or `single-page rebuild failed: <message>`.
Up to five files are listed, then `(+N more)`. A full rebuild still reuses the
converted Markdown and the social cards of pages that did not change, unless
the change was to the theme, the config or another non-page file, which
discards those caches first.

On a site with translated trees, a page change updates the main tree only and
says so; the translated trees pick it up on the next full rebuild.

<figure>
<img src="../assets/home/tour/serve-edit.png" width="2416" height="1148" loading="lazy" style="width:100%;height:auto;border-radius:12px" alt="A page rebuilt in 24 ms, then a full rebuild for a new CSS file">
<figcaption>A page edit rebuilds in milliseconds; a non-page file prints the reason and rebuilds everything.</figcaption>
</figure>

### Keys while serving

In a terminal, `serve` draws a row of keys on the last line and acts on a key
the moment you press it, no Enter needed (on Windows, press Enter after the
key). The row is colored, sits below a blank line, and redraws after any output so it stays at the bottom.

<figure>
<video width="2416" height="1148" poster="../assets/home/tour/serve-banner.png" controls muted loop playsinline preload="none" style="width:100%;height:auto;border-radius:12px" aria-label="bxSites serve with the BXSITES banner and the colored key row">
<source src="../assets/home/tour/serve-demo.webm" type="video/webm">
<source src="../assets/home/tour/serve-demo.mp4" type="video/mp4">
</video>
<figcaption>The banner and the key row, then a page edit, stats and a full rebuild.</figcaption>
</figure>

```text
 [ r ] rebuild  [ o ] open  [ c ] clear  [ e ] errors  [ s ] stats  [ v ] verbose off  [ p ] timings on  [ u ] url  [ h ] help  [ q ] quit
```

| Key | Does |
| --- | --- |
| `r` | Full rebuild with every cache cleared, without restarting the server |
| `o` | Opens the site in your browser |
| `c` | Clears the screen |
| `e` | Shows the last build error again |
| `s` | Prints the page count and how long the last build took |
| `v` | Toggles stack traces on build errors (the `--verbose` flag, live) |
| `p` | Toggles per-phase build progress and timings |
| `u` | Prints the site URL |
| `h` | Lists the keys |
| `q` | Stops the server (Ctrl+C works too) |

The row is not drawn, and no keys are read, when `serve` is not attached to a
terminal, such as in CI or when its output is piped.

In a terminal, `serve` also prints the bxSites banner before its first line of
output. Set `BXSITES_BANNER=off` to hide it; `NO_COLOR` keeps the banner and the
key row but drops the color.

A build that fails never stops `serve`, not even the first one. The terminal
shows `✖ Build failed: <message>` and `serve` keeps running and watching;
the browser shows a red "Build failed" banner on the page that is open (or an
error page at `/` when the failed build left no pages), and a later save that
builds cleanly clears it and reloads on its own. An error `serve` expects
(for example an unknown `{{ variable }}`) prints just that line; pass
`--verbose` to also print the stack trace.

## `search-index`

Rebuild `site/search-index.json` standalone, without re-rendering pages or
copying assets. `build` already runs this same step automatically - this
verb exists for when you only need to refresh the index. Only ever covers
the main `docs/` tree, even on a project with `docs/versions/`/`docs/i18n/`
- a real `build` writes each tree's own scoped index instead (see
[Versioning](guides/versioning.md#whats-out-of-scope-for-now)).

```bash frame="terminal" title="Terminal"
bxSites search-index
```

## `clean`

Remove `site/` and any build cache, leaving `docs/` and the site config alone.
It asks for confirmation first; pass `--force` to skip the prompt (required
in CI and scripts, where there's no one to answer it).

```bash frame="terminal" title="Terminal"
bxSites clean
bxSites clean --force
```

## `gh-deploy`

Builds the site, then force-pushes it to a `gh-pages`-style branch - one
commit per deploy, no accumulated history on that branch, matching mkdocs'
own `mkdocs gh-deploy` convention. Requires the project to be a git
repository with a configured remote; never touches your own current branch
or working tree (it does the push from a throwaway `git worktree`).

```bash title="Usage"
bxSites gh-deploy [--branch=gh-pages] [--remote=origin] [--message="..."]
```

- `--branch` - defaults to `gh-pages`
- `--remote` - defaults to `origin`
- `--message` - the branch's single commit message, defaults to `"Deploy site via bxSites gh-deploy"`

See [Deployment](guides/deployment.md) for the full GitHub Pages setup
(enabling Pages for the branch, `baseURL`, etc.).

## `deploy`

Builds the site, then ships it to a real deployment target - S3 (and any
S3-compatible service - DigitalOcean Spaces, Cloudflare R2, Backblaze B2,
MinIO), Azure Blob Storage, Google Cloud Storage, Firebase Hosting, FTP,
SFTP, rsync-over-SSH, Cloudflare Pages, a local directory,
or GitHub Pages (the same push `gh-deploy` does, just reachable from this
one unified command too).

```bash title="Usage"
bxSites deploy --entry=<name> [--verbose]
bxSites deploy [--target=local|github-pages] [target-specific flags] [--verbose]
bxSites deploy [--verbose]
```

Three ways to invoke it:

1. **`--entry=<name>`** - dispatches to whatever target a
   `deployments/<name>.yaml` file declares (see below). Every target
   except `local`/`github-pages` needs this - there's more configuration
   than a couple of flags can reasonably carry.
2. **`--target=<name>` with its own flags** - a flag-only shorthand for
   the two simplest targets, needing no `deployments/` folder at all:
   `local` (`--destination=<path>`) and `github-pages` (`[--branch]
   [--remote] [--message]`, every field optional, same defaults as
   `gh-deploy`).
3. **Neither flag - deploy everything.** Every `deployments/*` entry
   is deployed in turn, off a single shared build (the site is built once,
   not once per target). Requires at least one `deployments/*` entry
   to exist. One target failing doesn't stop the rest - every entry is
   attempted, and the command only exits non-zero if at least one of them
   failed; the final summary reports how many succeeded (e.g. `Deployed to
   2/3 target(s) (1 failed)`).

`--verbose` prints a progress line as the build starts/finishes and as each
target starts/finishes, instead of just the final one-line summary.

See [Deployment](guides/deployment.md) for every target's own config
shape and a real `deployments/*` example for each.

## `publish`

!!! note "bxSites Cloud is coming soon"
    bxSites Cloud is not available yet, so what this section describes will
    only work once it launches. Everything else in bxSites works on any host
    today.

Builds the site, then ships it to [bxSites Cloud](guides/deployment.md#the-publish-command)
- the hosting SaaS this module targets - over its publish API. Distinct
from `deploy`'s pluggable targets (which ship to infrastructure *you* own):
`publish` always ships to bxSites Cloud, identified by
[`cloud.siteId`/`cloud.apiUrl`](configuration.md#cloud) in `bxsites.yaml`.

```bash title="Usage"
bxSites publish [--token=<token>]
```

- `--token` - a bxSites Cloud API token, overriding the `BXSITES_CLOUD_TOKEN`
  environment variable when both are set. One of the two is required - the
  token is never read from `bxsites.yaml` itself.

On success, prints the published site's live URL. Fails with a clear error
(not a raw exception) when: the `[cloud]` block is missing/incomplete in
`bxsites.yaml`; no token is available from either source; the token is
rejected (401/403 - check it's valid and has access to this site); the
configured `[cloud.siteId]` isn't found (404 - check it's correct); or any
other server/network failure (the actual HTTP status and response body are
included).

See [Deployment](guides/deployment.md#the-publish-command) for the full
setup.

## `package`

Builds the site, then zips it into a single distributable archive - a
plain zip whose root is the built site's own contents (not a wrapping
`site/` folder), ready to attach to a release or hand to any host that
only accepts a zip upload.

```bash title="Usage"
bxSites package [--output=<path>]
```

`--output` defaults to `<projectRoot>/site.zip` (a relative value is
resolved against the project root); a nested destination's parent
directories are created automatically.

## `migrate`

Converts an existing docs project into this one - `--from` picks the
source format: `gitbook` (the default), `mkdocs`, `markdown-zip`, or `notion`.

```bash frame="terminal" title="Terminal" linenums="1"
bxSites migrate --source=/path/to/gitbook-export
bxSites migrate --source=/path/to/mkdocs-project --from=mkdocs
bxSites migrate --source=/path/to/export.zip --from=markdown-zip
bxSites migrate --source=/path/to/notion-export --from=notion
```

- `--source` (required) - path to the export/project's root directory (`SUMMARY.md` for `gitbook`, `mkdocs.yml` for `mkdocs`), or a `.zip` file (`markdown-zip`; `notion` accepts either a `.zip` or an already-extracted folder)
- `--from` - `gitbook` (default), `mkdocs`, `markdown-zip`, or `notion`
- `--force` - skip the prompt. When `docs/` already has files (or `bxsites.yaml` exists, for `mkdocs`), `migrate` asks before it may overwrite them

### `--from=gitbook` (default)

A GitBook export - a `SUMMARY.md` table of contents plus its `.md` files,
GitBook's own on-disk sync format - into this project's `docs/` tree:
`SUMMARY.md` becomes `docs/nav.json`, `{% block %}` syntax becomes its
bx-sites equivalent (`::: name` directives, or the native `=== "Title"`
tabs / `!!! type` admonition syntax where a closer match already exists -
see [Content Blocks](guides/content-blocks.md)),
`README.md` files become `index.md`, and `.gitbook/assets/**` is copied to
`docs/assets/gitbook/`.

### `--from=mkdocs`

An mkdocs project - `mkdocs.yml` plus its `docs/` folder - into a
complete bx-sites project: `mkdocs.yml` becomes `bxsites.yaml` +
`docs/nav.json`, and every page is copied across largely unchanged, since
mkdocs-material's own admonition/tabs/math/code-annotation syntax already
*is* bx-sites' own native syntax - see
[Migrating from mkdocs](guides/migrating-from-mkdocs.md). Non-`.md` assets
(images commonly sitting next to the page that uses them, mkdocs has no
single asset-folder convention) are relocated to `docs/assets/mkdocs/` and
their references rewritten.

### `--from=markdown-zip`

A plain `.zip` of Markdown files - no proprietary export format to
translate, since a folder's own nesting already *is* bx-sites' own nav
convention and a page-to-page relative `.md` link already resolves the
way bx-sites expects. Mostly a straight copy: every non-`.md` file (an
image, say) is relocated to `docs/assets/imported/` and every page's own
reference to it rewritten to match. No `bxsites.yaml`/`docs/nav.json` is
written - a plain zip carries no site name or nav structure of its own to
translate.

### `--from=notion`

A Notion "Export as Markdown & CSV" archive (a `.zip`, or an
already-extracted folder) - handles Notion's own two quirks nothing else
here migrates from has: every page/sub-page folder is suffixed with a
space and a 32-character id (disambiguating same-titled pages, never
meant to be read), and a page's title is repeated as a literal leading
`# Heading` rather than carried in frontmatter. Both are cleaned up: the
id suffix is stripped and the remaining name slugified for the output
filename, the leading heading becomes a real `title` frontmatter field
instead of a duplicate first line, and every link/image target (which
Notion writes URL-encoded, still pointing at the original id-suffixed
names) is rewritten to match. Non-`.md` files are relocated to
`docs/assets/imported/`, same as `markdown-zip` above.

### All four

Prints a summary of pages (and, for mkdocs/markdown-zip/notion, assets)
converted and, when anything couldn't be auto-converted, a list of
exactly what needs a manual look - nothing is silently dropped. A
destination file, `bxsites.yaml`, or `docs/nav.json` that already exists
is overwritten (also reported), so review the migrated output before
committing it.

## `audit`

A CI-grade content quality gate over an already-built `site/` - run `build`
first. Checks for:

- **Broken internal links/images** - any `<a href>`/`<img src>` pointing at
  a page or asset that doesn't exist in `site/`. Fails the check.
- **Missing alt text** - any `<img>` with no `alt` attribute at all. An
  empty `alt=""` (the correct markup for a purely decorative image) is not
  flagged. Fails the check.
- **Orphaned pages** - pages that exist in `site/` but aren't reachable by
  following links from any tree's own homepage (the main site's
  `index.html`, and each version's/locale's own). Informational only -
  never fails the check, since a page a project deliberately left out of
  its own nav (e.g. frontmatter `hidden: true`) is *supposed* to only be
  reachable by a direct link.

```bash frame="terminal" title="Terminal" linenums="1"
bxSites build
bxSites audit
```

Exits `1` when there are any broken links/images or missing-alt images,
`0` otherwise (orphaned pages never affect the exit code). Deliberately
internal-links-only - it does not make HTTP requests to check external
URLs, which belongs in a dedicated link-checking tool run as its own job.

## `stats`

A read-only summary report of an already-built `site/` - run `build`
first. Reports:

- **Pages and words** - total page count and a rough word count (tags
  stripped, same "good enough for an estimate" standard as the blog's own
  reading-time figure), plus a per-tree breakdown once there's more than
  one tree (a version, or a non-default locale).
- **Versions and locales** - names of every `docs/versions/`/non-default
  `docs/i18n/` folder.
- **Blog** - post/category/author/year-active counts, straight off
  `site/blog/`'s own folder shape (so it always matches what was actually
  published, drafts excluded) - `none` when there's no blog.
- **Tags** - the number of distinct tags across the whole site.
- **Search index** - entry count and file size of `search-index.json`, or
  `none` when search is off or a non-local provider is active.
- **Site output** - total file count and on-disk size of the built `site/`.

```bash
bxSites build
bxSites stats
```

Always exits `0` - purely informational, nothing here is a pass/fail gate
(that's `audit`'s job).

## `doctor`

A one-shot environment/config health check - the "run this before filing a
bug report" verb. Checks the JVM version, that `docs/` exists, that
`bxsites.yaml`/`.json` actually parses and validates, that the required
BoxLang modules (`bx-markdown`, `bx-esapi`, `bx-yaml`, `bx-image`) are
installed and activated, and - if a content-root `.theme/` override
exists - that it satisfies the two-required-file `layout.bxm`/`page.bxm`
contract.

```bash frame="terminal" title="Terminal"
bxSites doctor
```

Exits `1` if any check fails, `0` otherwise. Nothing here mutates a
project - purely diagnostic.

## `post:new`

`post:new` creates `blog/posts/<year>/<date>-<slug>.md` and writes `slug:` into the post, so the URL stays `/blog/<slug>/`. A slug already used by any post is refused. Change the layout with `blog.newPostPath` (default `{year}/{date}-{slug}`; `{slug}` is required).

```bash title="Usage"
bxSites post:new --title="My New Post" [--slug=...] [--date=...] [--authors=...] [--categories=...] [--tags=...] [--draft]
```

- `--title` (required) - also becomes the post's frontmatter `title`
- `--slug` - defaults to a slugified `--title`
- `--date` - defaults to today (`yyyy-MM-dd`)
- `--authors`, `--categories`, `--tags` - comma-separated
- `--draft` - defaults to `true` (pass `--!draft` to publish immediately)

See [Blog](guides/blog.md) for the full frontmatter reference.

## `version:new`

Snapshot the current `docs/` tree into `docs/versions/<name>/`, excluding
`assets/`, `versions/`, `i18n/`, and `blog/` (each is its own separately
loaded tree, not part of the snapshot).

```bash title="Usage"
bxSites version:new --name=1.0
```

- `--name` (required) - the version folder/label, e.g. `1.0`

Includes resolve per tree, so the new version gets its own `includes/`: the
current one is copied over, and a project without one gets an empty folder
with a short `README.md`.

See [Configuration's "Versioning" section](configuration.md#versioning).

## `i18n:status`

Reports per-locale translation coverage - for every configured locale,
how many of the default tree's pages exist (at the same relative path)
under `docs/i18n/<code>/`, and which ones are still missing.

```bash frame="terminal" title="Terminal"
bxSites i18n:status
```

Always exits `0` - purely informational.

## `i18n:new`

Scaffold a new `docs/i18n/<code>/` locale folder, seeding an `index.md`
copied from the default locale's own `index.md` when one exists.

```bash title="Usage"
bxSites i18n:new --code=es
```

- `--code` (required) - the locale code, e.g. `es`, `fr`, `pt-BR`

The new locale also gets its own `includes/` folder with a short
`README.md`, since each locale resolves `::: include` against its own
partials.

See [Internationalization](guides/i18n.md) for wiring the new locale into
`bxsites.yaml`'s `i18n.locales`.

## `page:new`

Scaffold a single docs page at an arbitrary path under `docs/`, with the
requested frontmatter already filled in.

```bash title="Usage"
bxSites page:new --path=guides/setup.md [--title=...] [--description=...] [--icon=...] [--tags=...] [--order=...]
```

- `--path` (required) - must end in `.md`. Usually `docs/`-relative
  (`guides/setup.md`), but these forms work too: an absolute path inside
  the docs folder (`C:\sites\mysite\docs\guides\setup.md` or
  `/home/me/site/docs/guides/setup.md`), a path relative to the project
  root (`docs/guides/setup.md`), and `\guides\setup.md` (a leading
  backslash means "from the docs folder", so Windows paths work as typed).
  Missing folders are created. A path outside the docs folder, a leading
  `/` that doesn't point inside it, or any `..` is refused with a clear
  message - on Linux and macOS a leading `/` is a real absolute path, so
  it is never read as docs-relative
- `--title`, `--description`, `--icon`, `--order` - written into frontmatter
- `--tags` - comma-separated

## `plugin:new`

Scaffold a plugin module skeleton (`box.json`, `ModuleConfig.bx`, a
`models/BxSitesPlugin.bx` with every hook stubbed out) mirroring
`examples/hello-plugin/`.

```bash title="Usage"
bxSites plugin:new --name=my-analytics-plugin [--dest=...]
```

- `--name` (required) - the plugin's module name/slug
- `--dest` - defaults to `<projectRoot>/<name>`

See [Plugins](guides/plugins.md) for the hook reference and how to wire the
finished plugin into `bxsites.yaml`'s `plugins` array.

## `install:plugin`

Download a published plugin from ForgeBox and drop it straight into the
project's own `boxlang_modules/` - BoxLang's own auto-loaded local-module
convention, so nothing beyond the `bxSites` binary itself is needed (no
`box`/CommandBox involved).

```bash title="Usage"
bxSites install:plugin --name=bx-sites-plugin-analytics [--version=1.2.0]
```

- `--name` (required) - the ForgeBox slug to install
- `--version` - a specific version; omit for the latest

Prints the module's real registered mapping name once loaded - add that
name to `bxsites.yaml`'s `plugins` array to activate it (installing alone
never activates a plugin - see [Plugins](guides/plugins.md)).

## `theme:new`

Eject one of the built-in themes into the project's own `.theme/` folder,
inside the content root (see
[Content Source](guides/content-source.md#where-a-theme-override-lives)),
for customizing - matching mkdocs' `--theme` eject workflow.

```bash title="Usage"
bxSites theme:new --theme=material
```

- `--theme` (required) - `bootstrap`, `material`, `tailwind`, `docsy`, `slate`, `docusaurus`, `justthedocs`, `vuepress`, `gitbook`, or `notion` - see [Themes](guides/themes.md#built-in)

Fails rather than overwriting an existing `.theme/`. See
[Themes](guides/themes.md) for the override contract (`layout.bxm` +
`page.bxm`).

## `layout:new`

Scaffold a named layout by copying a template of the active theme into the
project's `.overrides/<theme>/` folder, ready to edit and select with
`layout: <name>` in a page's frontmatter or a [`layouts:`
rule](guides/themes.md#implicit-layouts).

```bash title="Usage"
bxSites layout:new --name=landing [--from=layout] [--theme=bootstrap]
```

- `--name` (required) - the new layout's name, a bare template name such as `landing`
- `--from` - which template of the theme to copy, without extension; defaults to `layout` (the outer shell)
- `--theme` - the theme to copy from; defaults to the project's `theme.name`

Fails rather than overwriting an existing file, and lists the available
templates when `--from` names one the theme does not have. A project with a
complete flat `.theme/` gets the file there instead. See
[Project overrides](guides/themes.md#project-overrides).

## `install:theme`

Download a published theme from ForgeBox into the project's own
`.themes/<name>/`, inside the content root - nothing but the `bxSites`
binary needed, same as `install:plugin`.

```bash title="Usage"
bxSites install:theme --name=bx-sites-theme-blog1 [--version=1.0.0]
```

- `--name` (required) - the ForgeBox slug to install
- `--version` - a specific version; omit for the latest

Validates the downloaded package against the `ThemeProvider` contract
(`layout.bxm` + `page.bxm`) before finishing, so a broken package fails at
install time rather than at the next `build`. Set `bxsites.yaml`'s
`theme.name` to the installed name to use it - see
[Themes](guides/themes.md#installing-a-published-theme).

## `skills:install`

Install the [official AI agent skill pack](guides/ai-agent-skills.md)
(`ortus-boxlang/bx-sites-skills`) into every AI coding assistant this
project has configured - a thin wrapper over `npx skills add`, so a
freshly-scaffolded project's assistant knows bx-sites from the first
prompt. Also runnable as the two-word `bxSites skills install` - every
colon-joined verb doubles as its own space-separated form this way.

```bash title="Usage"
bxSites skills:install [--skill=<name>]
```

- `--skill` - install just this one skill (its bare name, e.g.
  `bx-sites-deployment`) instead of the full thirteen-skill set

Requires Node.js/`npx` on `PATH`. See
[AI Agent Skills](guides/ai-agent-skills.md) for what a skill is, the full
skill list, and the other two install paths (`npx skills add`/`coldbox ai
skills install`) that don't need `bxSites` at all.

## `agents:sync`

(Re)write the AI coding-agent instruction file(s) and `.markdownlint.json`
`new` scaffolds by default - for a project created before this feature
existed, or to refresh them after a bx-sites upgrade adds new content
block directives/frontmatter keys. Safe to re-run: only the marked
`<!-- bxsites:agents:start -->`/`<!-- bxsites:agents:end -->` block in each
instruction file is replaced, so anything you wrote above or below it is
preserved. A target file that exists without those markers (hand-authored
before this feature existed, or edited to opt out) is left alone and
reported as skipped, never overwritten.

```bash title="Usage"
bxSites agents:sync [--agents=agents,claude,cursor]
```

- `--agents` - same as `new`'s own flag: which instruction file(s) to sync
  (`agents`/`claude`/`cursor`, default `agents` alone; `--agents=none` or
  `--no-agents` skips them, still (re)writing `.markdownlint.json`)

See [AI Agent Instructions](guides/ai-agent-instructions.md).

## `theme:import`

Best-effort conversion of a theme from another static site generator's
ecosystem (`mkdocs`/`jekyll`/`hugo`) into a bx-sites theme scaffold under
`.themes/<name>/`, inside the content root - a starting point, not a
lossless one-command port.

```bash title="Usage"
bxSites theme:import --source=mkdocs --path=/path/to/theme --name=my-imported-theme [--force]
```

- `--source` (required) - `mkdocs`, `jekyll`, or `hugo`
- `--path` (required) - the source theme's own root folder
- `--name` (required) - the destination name, written to `.themes/<name>/`

- `--force` - skip the overwrite prompt

Re-running against the same `--name` asks first (or pass `--force`), then
`layout.bxm`/`page.bxm` are overwritten and any newly-found asset folders merged in. See
[Importing a theme](guides/theme-import.md) for exactly what does and
doesn't get translated, and what to check afterward.

## `page:rename`

Move a docs page from one path to another, rewriting every relative
Markdown link across `docs/**` that pointed at the old path - the same
file-relative link-rot problem the built HTML side already solves
(`audit`), applied to raw Markdown source at rename time instead.

```bash title="Usage"
bxSites page:rename --from=guides/old-name.md --to=guides/new-name.md
```

- `--from` (required) - the page's current `docs/`-relative path
- `--to` (required) - its new `docs/`-relative path

Only bare `[text](relative/path.md)`-style links are rewritten - absolute
URLs, `mailto:`, and pure in-page anchors are left alone. `docs/assets/**`
is never scanned.

Also stamps the moved page's own frontmatter `redirect_from` with its old
URL, so a build ([Redirects](guides/redirects.md)) keeps answering for it
instead of letting the rename 404 every outside link this project doesn't
control the source of.

## `blog:drafts`

Lists every blog post whose frontmatter sets `draft: true` - `build`
always skips drafts, so this is the only place their existence is
surfaced.

```bash frame="terminal" title="Terminal"
bxSites blog:drafts
```

Always exits `0`.

## `blog:find`

Filters blog posts by author/category/tag/date range, without running a
full `build`.

```bash title="Usage"
bxSites blog:find [--author=...] [--category=...] [--tag=...] [--since=...] [--until=...] [--drafts]
```

- `--author`, `--category`, `--tag` - case-insensitive exact match against any of the post's own values
- `--since`, `--until` - a date; only posts on/after `--since` and/or on/before `--until` match
- `--drafts` - include draft posts too (excluded by default)

Every filter is optional and independent - passing none lists every
published post.

## `search:query`

Runs a keyword query against an already-built `site/search-index.json` -
run `build` or `search-index` first. Ranks results using the same
relative field weighting the client-side search widget uses (title,
then tags, then headings, then body), so you can sanity-check what a
real visitor's search would surface without opening a browser.

```bash title="Usage"
bxSites search:query --query="getting started" [--limit=10]
```

- `--query` (required) - space-separated search terms
- `--limit` - maximum results to return, defaults to `10`

## `lint`

A pre-build content quality pass over raw `docs/` Markdown source,
distinct from `audit` (which only inspects an already-built `site/`).
Checks for:

- **Heading level skips** - a page body jumping straight from `##` to
  `####` with no `###` in between (confusing structure, and bad for
  accessibility). Lines inside a fenced code block are never mistaken for
  headings.
- **Blog post date issues** - a `docs/blog/posts/**` post with a
  missing or invalid frontmatter `date` (`build` itself throws on this the
  moment it loads posts - `lint` surfaces it as a finding instead).

```bash frame="terminal" title="Terminal"
bxSites lint
```

Exits `1` when either check finds anything, `0` otherwise.

## `docbox`

Generates a BoxLang/CFML API reference into the content directory from
[DocBox](https://docbox.ortusbooks.com)' own JSON output - the BoxLang
counterpart of the Java plugins' Javadoc generator. See
[DocBox API Reference](guides/docbox.md) for the full walkthrough and
[`docbox`](configuration.md#docbox) for the config block.

```bash frame="terminal" title="Terminal"
bxSites docbox
bxSites docbox --mappings:models=models --projectTitle="My API"
bxSites docbox --pagePathPrefix=api/classes --tags=api,classes
bxSites docbox --jsonDir=build/docbox-json
```

| Flag | Purpose |
|---|---|
| `--mappings:<name>=<path>` | A source tree to document, repeatable. Overrides `docbox.mappings` |
| `--projectTitle` | Title on the generated overview page |
| `--excludes` | A regex of paths for DocBox to skip |
| `--pagePathPrefix` | Where pages go, relative to the content dir |
| `--tags` | Comma-separated frontmatter tags for every generated page |
| `--jsonDir` | Keep DocBox's JSON output at this path instead of discarding it |

With no mappings configured or passed, it documents whichever conventional
folders the project has: `models`, `handlers`, `bifs`, `components`,
`interceptors`. Needs the `bx-docbox` module installed
(`bx-module install bx-docbox`), and says so plainly when it isn't.

## `coldbox`

Documents a ColdBox application from its conventions on disk - routes,
handlers, models and WireBox mappings, modules, interceptors and scheduled
tasks - without booting it. See
[ColdBox Applications](guides/coldbox.md) for the full walkthrough and
[`coldbox`](configuration.md#coldbox) for the config block.

```bash frame="terminal" title="Terminal"
bxSites coldbox
bxSites coldbox --appRoot=app
bxSites coldbox --include=routes,handlers
```

| Flag | Purpose |
|---|---|
| `--appRoot` | Where the ColdBox app lives, relative to the project root |
| `--pagePathPrefix` | Where pages go, relative to the content dir |
| `--tags` | Comma-separated frontmatter tags for every generated page |
| `--include` | Which page sets to generate: `routes`, `handlers`, `models`, `modules`, `interceptors`, `scheduler` |

Fails with `BxSites.NotAColdBoxApp` when the resolved root holds no
`handlers/`, `config/ColdBox`, `config/Router` or `modules_app/`.
Per-class detail (a handler's actions, a model's methods) comes from
DocBox, so `bx-docbox` makes those pages richer; without it every page is
still generated and says what's missing.
