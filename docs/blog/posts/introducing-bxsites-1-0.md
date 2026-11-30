---
title: "Introducing bxSites 1.0: Every Site You Run, From One Folder of Markdown"
date: 2026-11-30
authors: [lmajano]
categories: [Releases]
tags: [release, "1.0", docs, websites, ai, open-source]
summary: bxSites 1.0 turns plain Markdown into documentation, blogs, marketing sites, courses and knowledge bases that load fast, rank well, read well for AI, and ship to any host you already trust.
description: bxSites 1.0 is a free, open source static site generator. One tool for product docs, multi-language and multi-version sites, blogs, courses and knowledge bases, with built-in search, ten themes, AI-ready output and one-command deploys to ten targets.
image: assets/blog/introducing-bxsites-1-0-cover.png
---

Every company I talk to has the same quiet problem. The product documentation lives in one tool. The marketing site lives in another. The blog is a third system with its own logins. The internal knowledge base is a wiki nobody trusts. Each one has a different editor, a different bill, a different look, and a different person who "knows how it works."

Then someone leaves, a vendor raises prices, or a customer asks for the docs in German, and the whole stack wobbles.

Today we are shipping bxSites 1.0 to fix that, and it starts with a very small idea: **write in Markdown, keep it in a folder, and get a finished website out.**

<!-- more -->

## One source of truth, many kinds of sites

Markdown is the plainest format there is. Your product managers can write it, your support team can write it, your engineers already do, and AI assistants write it fluently. bxSites takes that folder of text and turns it into a complete, branded, fast website.

The same tool, with the same workflow, covers everything you publish:

- **Product and developer documentation** with navigation, a table of contents on every page, and search.
- **Marketing sites and landing pages** with a custom home page, cards, columns, buttons and contact forms.
- **A blog** with authors, categories, archives, an RSS feed and a social preview image for every post.
- **Training courses** with numbered lessons and progress tracking, so readers pick up where they left off.
- **Internal knowledge bases** that live next to your code, behind your own network if you need them to.

One team. One review process. One look and feel. Instead of five tools to buy, secure, train people on and eventually migrate away from.

## Built for the complicated sites, not just the simple ones

A single docs site is easy. Real organizations are not single docs sites. bxSites 1.0 was built for the messy version of the problem.

**Many versions at once.** Customers on version 3 should not be reading the docs for version 5. Add a versions folder and readers get a version switcher automatically, with the right default and a clean URL for each.

**Many languages.** Add a language folder and the site grows a language switcher. Pages you have not translated yet fall back gracefully, so you can launch in a new market on day one and fill in the translations over time.

**Many sites, one repository.** A marketing site, a docs site and a partner portal can live side by side in one repo, each built and deployed on its own domain. One place to review changes, one place to manage access.

**Reference docs that write themselves.** Point bxSites at an OpenAPI file, at BoxLang or CFML source, at a ColdBox application, or at a Java project, and the API reference is generated from the code. The docs stop drifting away from the product because they come from the product.

**Moving in without starting over.** Already on GitBook, MkDocs or Notion, or sitting on a zip of Markdown? One migration command brings the content across, including the images, so the project is days of review rather than months of rewriting.

## Look like your brand, not like your tooling

Ten built-in themes ship with 1.0, from a clean documentation look to something closer to a product site, and every one has light and dark mode. They all share the same features, so choosing a theme is a design decision, not a trade-off.

When you need more than a theme, you can override a layout or a section of one without forking anything. Your customizations survive upgrades, which means the site you launch this quarter does not become the legacy project nobody dares touch next year.

Every page also gets what it needs to look right when it is shared: a proper title and description, a canonical link, and a generated social preview image. The link your sales team pastes into Slack or LinkedIn looks intentional.

## Found by people, trusted by search engines, readable by AI

Great content that nobody can find is just a cost. bxSites builds the discoverability in.

- **Instant search** with a Ctrl+K command palette, built into the site itself. No search subscription, no third-party service, no data leaving your pages. Algolia and Pagefind are there too if you already use them.
- **The SEO basics, done properly:** sitemaps, canonical links, Open Graph and social card tags, structured data on the home page, and an RSS feed for the blog.
- **AI-ready by default.** Every build also produces the files AI assistants look for, including an `llms.txt` and machine-readable indexes of your content, so the assistants your customers already use can read your documentation accurately instead of guessing. bxSites can also keep the instruction files for coding assistants in sync, and an official skills pack teaches Claude Code, Cursor and others how to build and maintain a bxSites site.

If your customers increasingly ask an AI before they ask your support team, your documentation is now part of your product's front door. bxSites treats it that way.

## You own it, and it runs anywhere

This is the part the finance and security teams care about.

bxSites produces plain static files. There is no application server to patch, no database to back up, and nothing to scale when a launch day brings a traffic spike. A static site is the cheapest and most resilient thing you can host.

- **Deploy where you already are.** One command ships the site to Amazon S3, Azure, Google Cloud Storage, Firebase, Cloudflare Pages, GitHub Pages, FTP or SFTP, or any server over rsync. Ten deploy targets in all, and no lock-in to any of them.
- **No Node.js required.** One less runtime to install, patch and review.
- **Zero outbound requests.** A built site can run fully air-gapped. For regulated industries, government, defense and anyone who simply does not want their readers tracked, that is the difference between "possible" and "approved."
- **Your content stays yours.** It is Markdown in your Git repository. If you ever decide to leave, you take your content with you, because it never lived anywhere else.
- **Free and open source** under the Apache 2.0 license.

## It fits the way your team already works

Because the whole site is a folder of text in Git, you get the workflow your engineers already trust, and the rest of the company can use it too:

- Every change is a reviewable pull request with a clear history of who changed what and why.
- Drafts, approvals and rollbacks are just branches and reverts.
- Writers can preview with a local server that rebuilds as they type.
- Pipelines build and publish automatically, so shipping a doc fix takes minutes instead of a ticket.

Java shop? There are official **Maven and Gradle plugins**, released alongside 1.0, so documentation becomes a normal step in the build you already run.

## Who is it for?

If any of these sound like you, bxSites 1.0 was built with you in mind:

- **A software company** that wants product documentation, a changelog, a blog and a marketing site that look like one brand.
- **An agency** that builds many client sites and wants one proven, repeatable pipeline instead of a different stack each time.
- **A platform team** that needs versioned, multilingual documentation for customers on different releases and in different countries.
- **A regulated or security-minded organization** that needs sites it can host itself, audit completely and run with no outside calls.
- **A training or enablement team** that wants structured courses without buying another learning platform.
- **An open source project** that wants beautiful docs, free hosting and contributions through pull requests.

## Get started in ten minutes

If you have BoxLang installed, you are three commands away from a real site:

```bash
bx-module install bx-sites
bxSites new
bxSites serve
```

From there, read the [Getting Started guide](../../getting-started.md), pick a [theme](../../guides/themes.md), and when you are ready, `bxSites deploy` puts it on the host of your choice. If you use an AI coding assistant, add the official skills pack so it knows bxSites from the first prompt:

```bash
npx skills add ortus-boxlang/bx-sites-skills
```

## What 1.0 means

1.0 is our first stable release. It is the point where we stop experimenting in public and start treating the commands, the configuration and the build output as things you can build a business on. The site you publish this week should still be easy to maintain in three years.

bxSites is built by the team behind BoxLang, ColdBox and CommandBox, who have spent two decades building tools businesses depend on for the long run. If you want a hand, whether that is a migration, a custom theme, an architecture review or a full site build, Ortus offers [professional services and support](../../services.md).

Documentation, marketing, support content, training. It is all just words, and your words deserve to be fast, findable, beautiful and yours.

Go build something. I cannot wait to see it.

*Luis*
