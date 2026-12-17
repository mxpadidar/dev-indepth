---
name: dev-indepth-hero
description: Use only on explicit requests to plan, generate, regenerate or edit a Dev Indepth post hero. Covers art direction, image quality and Astro asset placement.
---

# Dev Indepth hero illustrations

## Determine the deliverable

- For a concept or prompt, return the selected brief only. Offer alternatives when requested. A topic and clear angle can be enough for a concept.
- For generation, read the finished post and create one illustration. If the post is unavailable, ask for the text or path. For an edit, inspect the existing image and preserve everything outside the requested change.
- In the project, resolve the frontmatter path relative to the Markdown file. Confirm it points to `src/assets/hero-images/{slug}.png` inside the repository. Flag mismatches before writing. Keep other posts and assets untouched.
- Design for 640 × 360 px. Check the actual article and card layouts when available, including any cropping. Keep essential details inside the shared visible area.

## Find the visual idea

Read the whole post. Identify the main topic, the technical problem or design decision, the relevant tools, and one concrete result. Pick the detail that distinguishes this article from another post about the same technology.

Privately complete this sentence in physical terms. “The reader should see ___ doing ___ while ___.” Use a visible action or relationship, such as two operations overlapping, one value surviving a change, or a boundary dividing a group. For a static concept, describe what the viewer should compare.

Choose the visual subject to suit the piece. For an investigation, show the instant something goes wrong. For a retrospective, show what changed while keeping the task recognizable. For an opinion, show the tradeoff that explains the preference. For a guide, consider showing the finished result.

Consider two different compositions. Choose the one that communicates the idea with fewer labels and a stronger silhouette. If both would work unchanged for several other posts, return to the article for a more specific detail.

When available, inspect two or three existing illustrations in `src/assets/hero-images/`. Match their line weight, shapes, surface treatment, and use of space. Vary the arrangement to suit the subject. Use a prior hero as a style reference when the image tool supports it. Borrow its rendering style only. Compare the new silhouette with nearby covers so the archive stays varied. If no samples exist, use the palette and style below.

## Compose the scene

- Give the viewer one clear place to look first. Use two to four concrete cues from the post when useful. A single object with two meaningful details can be enough.
- Choose a composition that explains the relationship. Align comparable states, overlap intervals to show concurrency, or enlarge a small boundary where the outcome changes. Keep the rest quiet.
- If a flow matters, preserve its direction and the order of the relevant steps. Show the shortest part that explains the result. Avoid turning every article into a row of connected boxes.
- Give orange one meaning within the image. Use it for the item, path, or change that carries the argument. Reinforce that emphasis through shape, position, or contrast so the idea survives without color.
- Keep essential shapes and labels comfortably inside the frame. Leave deliberate empty space around the main action. Use depth only to clarify order, overlap, or containment.
- Check the technical meaning. A line implies a connection, an arrow implies direction, and a shared enclosure implies a group. Remove any mark that suggests a false relationship.

## Keep the existing visual style

Use a clean, minimal, high-contrast technical illustration. Keep the mood calm, precise, professional, and contemporary. Use crisp contours, simple silhouettes, restrained depth, and matte surfaces. Preserve this palette across the series.

| Role | Color | Use |
| --- | --- | --- |
| Background | `hsl(0, 9%, 7%)` | Dominant field and negative space |
| Surface | `hsl(0, 6%, 10%)` | Quiet fills and grouped objects |
| Structure | `hsl(0, 4%, 23%)` | Secondary boundaries and supporting lines |
| Primary detail | `hsl(0, 15%, 94%)` | Key contours and readable details |
| Muted detail | `hsl(0, 4%, 71%)` | Context and secondary information |
| Accent | `#f86105` | Small, deliberate focal highlight |

The dark surface and background are close in value. Give essential shapes a readable contour. Reserve subtle borders for details the viewer can afford to miss.

Default to no text. If a label resolves ambiguity, use the exact technical term from the post. Keep all text within six words total, large enough to read at 640 px. Omit headlines, captions, watermarks, fake code, and tiny UI. Use a logo only if the article names the tool and its identity matters to the illustration.

Avoid stock photography, decorative circuitry, unrelated icons, floating objects, particles, heavy gradients, glossy 3D effects, and excessive glow. Do not add a laptop, server, lock, or database symbol just to signal the topic.

## Examples of choosing a subject

Use these examples to judge specificity. Choose fresh imagery for each post.

- **Why a JWT can still work after logout.** Show a logout marker crossing two aligned bands. The session ends at the marker. The orange access-token band extends past it to its own expiry. Keep the interval after logout easy to see.
- **When a timestamp is insufficient for pagination.** Show a page boundary cutting through a group of rows with matching time marks. Highlight the one row left outside the first page that a strict time filter skips. Avoid a generic database icon.
- **When identical code represents different rules.** Show two matching threshold scales for shipping and discounts. Keep one marker fixed and show the other moving independently. Use the article's actual values only if they remain legible.

- **How Python tooling changed.** Show two open tool rolls with the same working ends. On the left, separate handles for formatting, import sorting and linting. On the right, those three ends fold into one orange handle. Keep the type checker separate on both sides. This emphasizes consolidation without implying that Ruff checks types.

## Generate and check

Write a short, concrete image brief for the chosen scene. Specify the main object, its position, the visible relationship, the exact orange detail, and any permitted text. Include the palette and visual style above. Use the local agent’s configured image generator for the selected concept. If local generation is unavailable, return the brief and report the limitation. Do not switch to an external service without permission. Keep unrelated examples and alternative layouts out of the generation request.

Inspect the result at 640 × 360 px when possible. Check that the main action reads immediately, the labels are correct, and the illustration agrees with the article. If the image feels crowded, remove a secondary element before shrinking anything. If it looks generic, change the central relationship. Correct visible errors before delivery.

Check at thumbnail size as well. Can you identify the subject and the important difference without reading the title? For comparison scenes, check that unchanged elements still match. For diagrams, inspect counts, directions and endpoints. Regenerate or edit the specific defect. If generation is unavailable, provide the brief and report the missing asset.

Stage the candidate separately. Verify that it decodes as PNG, is at least 1280 × 720 and satisfies `width * 9 == height * 16`. Use existing project tools where available. If the generator returns another ratio, crop only spare background when possible or recompose. Never stretch the artwork or change a file extension to simulate conversion.

After visual and file checks pass, save the candidate at the verified path. Replace existing work only for an authorized edit or replacement. Reopen the saved file and report its path and dimensions. If project access is unavailable, deliver the PNG with its intended path. Suggest short alt text when useful, without adding unsupported frontmatter fields.
