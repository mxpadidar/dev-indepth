# Dev Indepth blog repository

## When to use the blog skill

Whenever the user asks you to brainstorm, outline, write or update a blog post, read and follow [the blog skill](.agents/skills/blog/SKILL.md) before drafting or editing. This includes changes to individual parts such as the title, description, introduction, or examples. Use the same skill for editorial reviews. A review alone does not authorize edits.

The skill guides editorial decisions. This file covers repository conventions, and publication checks. Apply these instructions to blog posts only. Skip the skill for unrelated Markdown files, site changes, and purely mechanical checks.

## Working on posts

- Read `src/content.config.ts` and relevant posts in `src/content/` before choosing a location or tags. Prefer published posts as references.
- Follow the current Astro schema and routes. Flag a conflict with these conventions before changing any site code. Use the supplied material and stay within the requested scope. Ask only when missing information would materially change the argument or scope.
- Create new posts at `src/content/{slug}.md`. When edits are requested, update the file directly and summarize the changes. Avoid returning the entire post in a code fence.
- Keep new and unfinished posts at `draft: true`. Preserve the status of published posts during ordinary edits.
- Check the writing, filename, frontmatter, and Markdown before handing over a draft. Reserve publication verification for publication preparation or an explicit request.

## Filename and URL

Use a descriptive kebab-case filename such as `rest-resources-vs-actions.md`. The filename without `.md` is the slug. Confirm the URL is `/posts/{slug}` before publication. When renaming a post, check incoming links, related post IDs, image paths, and redirect requirements.

## Frontmatter

Replace the example values with the post's actual details.

```yaml
---
title: "When a timestamp is not enough for pagination"
description: >-
  Several rows can share a timestamp. A cursor that stores only that
  timestamp can skip rows at the page boundary.
tags: [databases, postgresql]
relatedPosts: []
draft: true
author: mxpadidar
publishedAt: YYYY-MM-DD
heroImage: ../assets/hero-images/{slug}.png
---
```

- Quote the title. Use folded YAML (`>-`) for the description.
- Use lowercase, hyphen-separated tags without spaces or underscores. Each tag generates a `/topics/{tag}` page.
- Set `author` to `mxpadidar` and use a valid calendar date in `YYYY-MM-DD` format for `publishedAt`.
- Always include `heroImage`, even before the image exists. Its basename must match the slug exactly.
- Use `relatedPosts` for closing recommendations. List existing post IDs without paths or extensions, for example `[python-asyncio-guide]`. The site displays published targets in the specified order using their titles and descriptions. Omit the field or use `[]` when there are no recommendations. Keep contextual links in the body.

## Markdown

- Put the title in frontmatter. Start the body with the opening paragraph and omit a second H1.
- Use descriptive H2 headings and H3 headings for subdivisions. Leave blank lines after headings, before lists, and between paragraphs.
- Preserve code indentation. Label fences with the actual language, such as `python`, `sql`, `json`, or `http`. Use `text` for standalone URLs and plain-text diagrams.
- Use prose for explanations, lists for steps or parallel items, and tables for comparisons. Use bold sparingly.

## Hero image generation

Only when the user explicitly asks to design a concept for, generate, regenerate, or edit a post’s hero image, read and follow [the hero image skill](.agents/skills/dev-indepth-hero/SKILL.md). If the request also includes writing or editing the post, finish the Markdown first. A concept request returns a brief only.

Writing, reviewing, or preparing a post for publication does not authorize image generation. If the hero PNG is missing during publication checks, report it as a build blocker.

## Publication verification

Run these checks on the version intended for publication. Drafts may be absent from listings, search, and RSS.

1. Check the writing, filename, frontmatter, Markdown, and referenced hero PNG. Stop before changing draft status if any prerequisite fails.
2. When preparing a draft for publication, set `draft: false` locally. For a review alone, leave the source unchanged and report checks that require a published version as not run if necessary.
3. Run `npm run build`. Use the documented preview or generated output to verify the site. Use a browser for interactive checks.
4. If any required check fails or cannot run, restore a newly prepared draft to `draft: true` and report the blocker. Leave it at `draft: false` only if all checks pass. Preserve the status of previously published posts.
5. Deploy only when the user explicitly requests deployment.

Report each check as **passed**, **failed**, or **not run**. Explain failures and skipped checks briefly. Separate verified results from assumptions.

- The referenced hero PNG exists.
- `npm run build` succeeds.
- The canonical post route opens at `/posts/{slug}` and the post appears on `/posts` in descending publication date order.
- The homepage includes the post in “Latest posts” if its date places it within the list limit.
- Each tag links to the correct topic page, and that page includes the post.
- Search opened with Ctrl+K finds the post.
- RSS includes the post.
