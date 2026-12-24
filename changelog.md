# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

* * *

## [Unreleased]

## [1.1.0] - 2026-12-24

### Changed

- **A blog post dated after today is no longer published** until that date. Set `blog.futurePosts: true` for the old behavior.
- **`post:new` creates `blog/posts/<year>/<date>-<slug>.md`** and writes `slug:` into the post, so URLs are unchanged. Set `blog.newPostPath: "{slug}"` for the old layout.

### Added

- `server.host` and `server.port` set the address `serve` listens on (contributed by @djcard).
- `canonical:` in front matter sets a page's canonical URL.
- Every theme emits `og:url`, a full `og:image` address and, for a blog, the RSS discovery link. A page titled like the site shows the name once.

### Fixed

- An image or asset path that starts with `/` (for example a post's `image: /assets/cover.png`) no longer renders as `//assets/...`, which broke the `og:image` address. Protocol-relative `//host/...` URLs are left alone.

- `bxSites post:new` writes the title in quotes, so a title such as `Release: 2.0` no longer produces invalid front matter.

- Blog author pages show a post's date without `12:00:00 AM`.

- `id="page-title"` is no longer used twice on a page.

- Canonical links and `sitemap.xml` use the clean address (`/about/`), not `/about/index.html`.

- `bxSites serve` no longer rebuilds the whole site for every edit when a plugin is configured. Plugins with per-page hooks (`onPageMarkdown`, `onPageHtml`) now take the single-page fast path; only a plugin with an `onBuildComplete` or `onSitemap` hook still forces a full rebuild, and the message names it. A "front matter changed" rebuild now lists which fields changed, for example `front matter changed (date, draft)`.

- `bxSites serve` now refreshes the blog listing pages when a blog post body changes. The main list, the post's category, year and author pages and the stats page are rebuilt along with the post (about 0.7 second on a 1000-post blog); the feeds still refresh on the next full rebuild.

## [1.0.0] - 2026-12-10

### AddedAdded

- First release
- `bxSites serve` rebuilds only what a change can affect. Editing the body of a Markdown page rebuilds just that page, usually in well under a second (a 1000-post blog edit that took 10 seconds now takes about 0.1 second; a docs page takes about 100 ms). A blog post body edit rebuilds that post and its search entry; the blog listing pages, archives and feeds refresh on the next full rebuild, and `serve` says so. Front matter, a new, renamed or removed page, a theme, config or any non-page file still rebuilds the whole site. Every full rebuild prints `Major change detected (<reason>): <file> - full rebuild issued...` and a page rebuild prints `Page changed: <file>; rebuilt in <time>`; up to five files are listed, then `(+N more)`. Editor scratch files (`.swp`, `name~`, `4913`, hidden files) no longer trigger a rebuild. See the fast-versus-full table in the CLI reference.
- `bxSites serve` shows a row of keys on the last line of the terminal and acts on a key as you press it: `r` full rebuild, `o` open the site, `c` clear, `e` last build error, `s` stats, `v` toggle verbose, `p` toggle timings, `u` URL, `h` help, `q` quit. The row is colored, sits below a blank line, and redraws after output; it is skipped when `serve` is not attached to a terminal. On Windows, press Enter after the key. In a terminal, `serve` also prints the bxSites banner first (`BXSITES_BANNER=off` hides it, `NO_COLOR` drops the color).
- `bxSites serve` now also checks the content folder every few seconds for changes the file watcher never reported, such as a file added in a folder created while `serve` was running, and rebuilds for them like for any other change.
- `bxSites serve` keeps rendered social cards between rebuilds. Generating the og:image cards was about 4 seconds per tree on every rebuild and is now done once per page; a warm full rebuild of this documentation site dropped from about 14 s to about 6 s.
- Docs versioning: `versions.next` (default `true`). Set it to `false` and a project with `versions.default` stops building the plain `docs/` tree at `/next/`, drops the "Next" entry from the version switcher, and leaves `/next/` out of `robots.txt` and the sitemap. For a project whose `docs/versions/<name>/` folder is the only authored tree until its next major version.
- Nav: an entry in `nav.json` can take `children` as an object, `{ "glob": "releases/v*.md", "sort": "semver-desc", "badgeLatest": "Latest" }`, to list every matching page. `sort` is `title` (default), `semver-desc` or `semver-asc`, read from the file name; `badgeLatest` puts a label on the highest stable version (never a pre-release). Any nav entry also takes a static `badge`. All ten themes render it as a small pill.
- The docs site has a Releases section with the Release Policy and a Release History page holding the complete changelog, with a page per release and the newest stable release badged "Latest".
- Home page SEO: a real title ("bxSites: The AI-first static site generator for Markdown") and a 160 character description set through the new `seoTitle` and `description` frontmatter (translated for de, es, it), a canonical URL without `index.html`, `og:url`, `og:locale`, absolute `og:image` plus alt text, a full Twitter card, and WebSite and SoftwareApplication JSON-LD. Before, the title was "Home - BxSites" and the OG image URL was relative.
- The Agent Skills guide documents installing the whole pack with `coldbox ai skills install ortus-boxlang/bx-sites-skills`.
- Every `mcp-index.json` entry now carries a `markdown` field: the page's rendered content converted to Markdown (ATX headings, fenced code with language, lists, tables, tab labels, admonitions as blockquotes, images with alt text), alongside the unchanged plain-text `body`. The guide also documents that each tree's entry `url` is relative to that tree's own root (manifest `path` + `url` is the page file).
- `imageGallery: true` now makes every content image click-to-enlarge (not only `::: image-gallery` items); arrows cycle through all images on the page, `class="no-zoom"` opts out
- `docbox` verb - generates a BoxLang/CFML API reference into the content
  directory from DocBox's own JSON output, with the class metadata DocBox's
  JSON strategy drops (declared properties, implemented interfaces,
  class annotations, per-function `@return` text) merged back in. Needs the
  `bx-docbox` module.
- `coldbox` verb - documents a ColdBox application from its conventions on
  disk without booting it: routes (including `resources()` expansion and
  module entry points), handlers with their actions and the routes that
  reach them, models with their WireBox injections and the binder's own
  mappings, modules, interceptors, and scheduled tasks.
- `docbox` and `coldbox` configuration blocks, with validation.
- `bxSitesDocBoxDoc` (Gradle) and `bxsites:docbox` (Maven) wrap the
  `docbox` verb for JVM projects whose sources include BoxLang/CFML
  classes. There is deliberately no ColdBox equivalent: a ColdBox
  application is built through CommandBox, not a Java build tool.

### Changed

- The docs site publishes a single `docs/versions/1.x/` tree at the root (`versions.default: "1.x"`, `versions.next: false`) with no `/next/` tree, so a minor release edits one tree instead of cutting a copy. Blog sits just under Home, the Tutorial Course lists its lessons as a sub-menu, and "Consulting & Professional Services" is now "Professional Services".

- A stable release (a push to `main`) now also publishes the Maven plugin to Maven Central and the Gradle plugin to the Gradle Plugin Portal, under the same version as the module. Pushing a `maven-plugin-v*` or `gradle-plugin-v*` tag still publishes one on its own.

- Home page ecosystem grid: BoxLang+ is replaced by BxAudio.

- Home page stat strip: each stat has an icon.

- The install command is now `bx-module install bx-sites` everywhere (docs, translations, versioned docs, CLI hints, `doctor`), replacing `install-bx-module`.

- Home page: the install command is click-to-copy, the Markdown card shows `src/`, the "coming soon" Cloud section and its links are removed, and Search plus Versions and languages join Themes, AI ready and Deploy in a tabbed tour.

- Home page, second pass: a calmer centered hero (rotating headline word, browser that cycles write, render, search and ship, and an animated pipeline with icons; motion pauses off screen and under reduced motion, no canvas), a ten stop tour with real screenshots of the rendered docs and an icon per stop, and install commands with copy buttons on the Agent Skills pack card (`npx skills add` and the ColdBox AI CLI).

- `bxSites new` in a folder that already holds a project now asks `[y/N]` before replacing it (`--force` skips the prompt; with no terminal it exits `1` with a `--force` hint) instead of failing. It rewrites only what a new project writes (config, starter `index.md`, `.markdownlint.json`, agent instruction files), removes the old config whatever its format, and leaves every other page alone.

- A verb that fails for a reason it raised on purpose (`BxSites.*`: an existing project, a missing option, a page that already exists) now prints one `Error:` line and exits `1` instead of also dumping a Java stack trace. Unexpected errors still print the trace, and `--verbose` prints it for any error.

- Generated social cards (`generateOgImages`) are redesigned: a brand-tinted background with glow and rings, the site logo and name, a section chip, the page title, the page description and its URL, and the accent gradient bar. Accent colors come from `theme.options.accentColor` and `accentColorDark`, the logo from `theme.logo` when it is a raster image, and the new optional `ogCard` object tunes colors, logo, font and which parts are drawn. The three-argument `SocialCardGenerator.generate()` call still works.

- Requires `bx-yaml` 1.1.0 or later, which fixed YAML lists coming back wrapped in an extra array. bx-sites no longer repairs them itself (the repair flattened a list holding exactly one inner list), and a clear `BxSites.UnsupportedYamlModule` error replaces silent double wrapped lists when an older `bx-yaml` is installed.

### Fixed

- A `Blog` entry placed in `nav.json` (`url: "blog/index.html"`) no longer shows in locale and version trees, where it linked to a blog that is only built for the main tree.
- `bxSites serve` no longer misses an edit made right after another one. The file watcher delivered the first change and silently dropped every other change for the next 250 ms, so a second save inside that window (a quick fix after an error, an editor saving twice) never triggered a rebuild and the preview stayed stale until the next save. The watcher debounce is now off; a burst of saves still collapses into one rebuild, because rebuilds run on a short fixed tick. This was also the cause of an intermittent failure in the `DevServerSpec` watcher test on CI.
- `page.toc` is now present on every page, as an empty list until the page's headings are built. A `{{ page.toc }}` or a magic function reading `page.toc` from Markdown used to fail with a missing key, because the heading list is only built after Markdown is converted. The guide now explains the three related names: `page.toc` (the headings list), `page.showToc` (the frontmatter `toc: true|false` switch, a boolean defaulting to `true`) and `page.frontmatter.toc` (the raw frontmatter value).
- `::: include src="x.md" :::` (the one-line form every other block accepts, with a closing `:::` on the same line) now splices the file in. Before, only the bare `::: include src="x.md"` line worked and the one-line form silently rendered nothing, so an include written that way disappeared from the page.
- A one-line block inside a Markdown table cell (`| primary | ::: button "Go" href="x" ::: |`) now renders. Before, the cell showed the literal `::: button ... :::` text, because a block was only recognised at the start of a line. Only blocks with no body of their own fit in a cell, the attributes cannot contain a `|`, and a `:::` inside backticks stays plain text.
- `bxSites migrate` now rewrites `.gitbook/assets/` references written as raw HTML, not just Markdown `![]()` links: the `src` of `<img>` (alone or inside `<figure>`/`<div>`, single or double quotes) and the `href` of `<a>` file links now point at `assets/gitbook/...`, where the file is copied. Before, the file was copied but the page still pointed at the old path, so the image was broken. External URLs and values outside `.gitbook/assets/` are left as written.
- `page.course` is now present on every page, as the guide says: an empty course (`id`, `courseTitle` and `indexUrl` blank, `lessonIndex`/`lessonTotal` 0) for a page outside every course. A magic function called from Markdown (`{{ $name() }}`) reading `page.course.id` on such a page used to fail with `The key [course] was not found in the struct`, because the course is only assigned after Markdown is converted. Called from Markdown the course is always this empty one, even on a lesson page; the real lesson data is in `page.bxm`. The guide now says so.
- A one-line directive whose closing `:::` touches the last attribute (`::: button "Go" href="x":::`) now closes itself, the same as with a space before it. Before, it was read as an open block and everything below it on the page silently disappeared.
- A directive that is never closed now prints a build warning naming the directive, its line and the page (`[bx-sites] Warning: ::: button opened on line 3 of [guides/buttons/] is never closed ...`), since everything after it is treated as its content and can vanish from the page.
- A blank frontmatter flag (`hidden:`, `toc:`, or `draft:` with nothing after it) no longer stops the build with `String [] cannot be cast to a boolean`. A blank or unusable value now means the default (`hidden` false, `toc` true, `draft` false); `true`/`false`, `yes`/`no` and `1`/`0` still work.
- `bxSites serve` now shows build errors. A failed build prints `✖ Build failed: <message>` in the terminal and never stops the server, not even the first build: the browser shows a red "Build failed" banner on the open page (or an error page at `/` when the failed build left no pages), and fixing the file and saving rebuilds and reloads on its own. Expected errors print one line; `--verbose` adds the stack trace.
- `bxSites new` now writes a starter `functions.bxs` into the source folder with a few basic magic functions: `$jsonAttr` (safe JSON for an HTML attribute, the helper the data-files and interactivity guides rely on) and the `$stars`, `$progress` and `$trend` visualizer helpers, so the examples in the docs work out of the box. An existing `functions.bxs` is kept (also when a project is replaced after the prompt); `new --force` replaces it too.
- `bxSites new` now creates `docs/includes/` (`src/includes/` with `--source=src`) with a short `README.md`, so the folder `::: include src="..."` resolves against exists from day one; `version:new` and `i18n:new` give each new tree its own `includes/` too. The `AGENTS.md` cheat sheet that `new` writes showed `::: include src="includes/notice.md" :::`, which resolved to `includes/includes/notice.md` and failed with `IncludeNotFound`; it now shows the working `src="notice.md"`.
- `page:new --path=` accepts an absolute path that points inside the docs folder (Windows `C:\...\docs\guides\x.md` or POSIX), a project-relative `docs/guides/x.md`, and a backslash path such as `\includes\third.md`, instead of gluing the path onto the docs folder (`docs/C:/...`) or failing on a mixed-separator path. Missing folders are always created. A path outside the docs folder, a leading `/` that doesn't point inside it, or any `..` is refused with a clear message.
- Bootstrap theme home page in dark mode: the "Get Started" button took the light page text color on the bright green gradient (about 1.2:1). It now uses the dark text (14:1), and the muted-2 text color passes 4.5:1 in both modes
- `build`/`serve` crashed on Windows with a `PatternSyntaxException` in any
  project with a blog post or with responsive images enabled -
  `BlogDiscoverer`, `ContentLinter` and `ImageVariantGenerator` derived a
  file's docs-relative path by handing an absolute directory straight to
  `reReplace()` as its _pattern_; a Windows path's backslashes (`\U`, `\d`,
  ...) are regex escapes, not literal separators. Fixed via a shared
  `PathRelativizer`, the same safe substring-based approach `DocsLoader`
  already used. `serve`'s live-reload watcher had the same root cause in a
  milder form - a mixed-separator prefix check that silently always missed
  on Windows, degrading every edit to a full cache-clearing rebuild instead
  of the fast single-page path.
- The Gradle/Maven plugins' subprocess launcher never found `java.home`'s
  own `java` launcher on Windows (only `java.exe` exists there), so every
  Windows invocation of `build`/`serve`/every other verb silently fell back
  to a bare `java` PATH lookup instead of guaranteed relaunching on the
  same JVM.
- The OpenAPI output example guide (and its four translations) linked to
  `../assets/openapi/example.yaml`, one directory level too shallow for the
  page's own built (clean-URL) location - broken since the guide was
  added.
- `coldbox` told a reader to install `bx-docbox` whenever class metadata was
  missing, including when the module was installed and the DocBox run had
  simply failed. The failure is now reported with its real cause, on the
  pages and in the verb's output, and the install advice is kept for the
  case that actually calls for it.
- Spring controller-scan pages emitted a raw table whose rows carried their
  own Alpine `x-show` attributes; those never worked, because
  `TableWrapProcessor` injects its own into every row of a table with ten
  or more rows and the Markdown renderer entity-escapes a `<tr>`'s
  attribute values. Those pages now use a plain pipe table, which picks up
  bx-sites' own table filter.

[unreleased]: https://github.com/ortus-boxlang/bx-sites/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/ortus-boxlang/bx-sites/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/ortus-boxlang/bx-sites/compare/a6af03dd9a4de6ab7ede21e4a77368f56a3b701e...v1.0.0
