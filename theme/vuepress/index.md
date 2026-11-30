---
title: Home
order: 1
icon: phosphor-duotone:house
summary: bxSites is the AI-first static site generator. It turns Markdown into fast, themed, searchable websites for documentation, blogs, marketing sites, and knowledge bases. Host them anywhere.
toc: false
layout: home
ogImage: assets/og-image.png
seoTitle: "bxSites: The AI-first static site generator for Markdown"
description: "Turn Markdown into fast, themed, searchable sites that AI agents can read. Docs, blogs and knowledge bases. Host it anywhere. Free and open source."
---

<!--
	This page renders through docs/.overrides/bootstrap/home.bxm (the
	`layout: home` above), which hardcodes the whole page and never
	includes this file's own rendered body. The body below is still used:
	it is what llms.txt, the search index and "Copy page as Markdown" read,
	so it is kept short and current.
-->

# bxSites

bxSites is the AI-first static site generator for BoxLang. It turns Markdown
into fast, themed, searchable sites for documentation, blogs, marketing
sites and knowledge bases, and builds machine-readable context (`llms.txt`,
an MCP manifest) alongside the human-readable site. Host it anywhere.

This very site is built by bxSites, from the Markdown files in this
repository's own `docs/` folder. Content lives in `docs/` by default, or
`src/`, or any folder you choose - see [Content Source](guides/content-source.md).

## Quick start

```bash
bx-module install bx-sites
bxSites new
bxSites serve
```

## What you get

- **Markdown in, static HTML out.** Folder structure is the navigation.
- **[Ten built-in themes](guides/themes.md)**, all overridable with your own.
- **[Static, client-side search](guides/search.md)** with a Cmd/Ctrl+K command palette.
- **[A blog](guides/blog.md)** with authors, categories, archives and RSS.
- **Air-gapped by default:** a built site needs zero outbound requests.
- **[Plugins](guides/plugins.md) and themes** installed from ForgeBox.
- **[Migration](guides/migrating-from-gitbook.md)** from GitBook, mkdocs, a Markdown zip or Notion.
- **[Deployment](guides/deployment.md)** to S3, Azure, GCS, Firebase, FTP/SFTP, rsync, Cloudflare Pages or GitHub Pages.
- **[Variables and magic functions](guides/variables-and-functions.md)** and **[rich content blocks](guides/content-blocks.md)**.
- **[Gradle](guides/gradle-plugin.md) and [Maven](guides/maven-plugin.md) plugins** to build docs with your project.

## Where to go next

- [Getting Started](getting-started.md)
- [CLI Reference](cli-reference.md)
- [Configuration](configuration.md)
- [Markdown Extensions](guides/markdown.md)
- [Releases](releases/index.md)

## Need a hand building your site?

BxSites is free and open source. If you would rather have the team who
builds it do the work, [Ortus Solutions](https://www.ortussolutions.com)
offers professional services and consulting. See
[Consulting & Professional Services](services.md), or email
consulting@ortussolutions.com.
