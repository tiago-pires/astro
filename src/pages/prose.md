---
layout: ../layouts/ProseLayout.astro
title: Tailwind Prose Showcase
---

# Tailwind Typography Showcase

The `@tailwindcss/typography` plugin applies beautiful typographic defaults to plain HTML via the `prose` class. Everything below is unstyled HTML rendered inside an `<article class="prose">` wrapper.

---

## Headings

# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6

---

## Paragraphs

A paragraph with **bold text**, *italic text*, ***bold italic***, ~~strikethrough~~, and `inline code`. Prose sets comfortable line-heights, font sizes, and spacing so reading long passages stays effortless.

A second paragraph to show the vertical rhythm between consecutive blocks of body copy. The spacing is intentional — tight enough to feel related, loose enough to breathe.

---

## Blockquote

> Typography is the art and technique of arranging type to make written language legible, readable, and appealing when displayed.
>
> — Robert Bringhurst, *The Elements of Typographic Style*

---

## Inline Code and Code Blocks

Use `astro add tailwind` to integrate Tailwind into an Astro project.

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  vite: {
    plugins: [tailwindcss()],
  },
});
```

```css
/* src/styles/global.css */
@import "tailwindcss";
@plugin "@tailwindcss/typography";
```

---

## Horizontal Rule

Above and below this line are `<hr>` elements handled by prose.

---

## Links

Visit the [Tailwind Typography docs](https://tailwindcss.com/docs/typography-plugin) and the [Astro styling guide](https://docs.astro.build/en/guides/styling/) to learn more.

---

## Images

![A placeholder landscape](https://placehold.co/800x400?text=prose+image)

*Figure: prose styles images and their optional captions.*

---

## Tables

| Element     | Tag        | Prose style                        |
|-------------|------------|------------------------------------|
| Paragraph   | `<p>`      | Readable font size and line height |
| Heading 1   | `<h1>`     | Large, bold, tight tracking        |
| Blockquote  | `<blockquote>` | Left border, muted text        |
| Code block  | `<pre>`    | Monospace, background fill         |
| Table       | `<table>`  | Striped rows, bordered cells       |

---

## Unordered List

- First top-level item with a short label
- Second top-level item with a much longer description to demonstrate how prose handles wrapping text inside list items across multiple lines without losing readability or indentation consistency
- Third item
  - Nested item A
  - Nested item B — a longer entry that wraps and tests the indentation on the second line of a nested list element inside an unordered list
  - Nested item C
    - Deeply nested item i
    - Deeply nested item ii with extra text to verify multi-line behavior at depth three
- Fourth item back at the top level

---

## Ordered List — 4 Levels Deep

<div class="legal">

1. First top-level step: set up the project by running `pnpm create astro` and following the interactive prompts to choose a template, TypeScript settings, and whether to initialize a git repository
2. Second top-level step: install dependencies
   1. Add Tailwind via `npx astro add tailwind --yes` — this patches `astro.config.mjs` and scaffolds `global.css` automatically without manual configuration
   2. Add the typography plugin with `pnpm add @tailwindcss/typography`
      1. Open `src/styles/global.css` and append `@plugin "@tailwindcss/typography";` on a new line directly below the Tailwind import directive so the plugin is registered in the CSS layer cascade
      2. Verify the plugin loads by starting the dev server and inspecting that `.prose` generates scoped typographic rules in the browser DevTools styles panel
         1. Open DevTools with ⌥⌘I
         2. Click the Elements panel and select any element inside `.prose` to confirm that prose base styles appear in the Styles sidebar — look for `--tw-prose-body`, `font-size`, and `line-height` custom property declarations
         3. If styles are missing, check that `global.css` is imported in your layout and that the Vite plugin is listed under `vite.plugins` in the config
         4. Restart the dev server with `astro dev stop && astro dev --background` if hot-reload does not pick up the new CSS plugin entry
      3. Short nested item
      4. Another short nested item at level three
   3. Import `global.css` in every layout that needs prose styles
   4. Short second-level item
3. Third top-level step: wrap content in the prose class by adding `class="prose"` to the containing `<article>` element, then optionally extend with modifiers such as `prose-lg`, `prose-slate`, or `prose-invert` for dark backgrounds
4. Fourth top-level step: customize the prose theme inside your CSS using the `@plugin` configuration API or Tailwind's `theme` extension to override colors, font sizes, and spacing tokens at a global level
5. Fifth top-level step: ship it

</div>

---

## Definition-style paragraphs

**prose** — The CSS class provided by `@tailwindcss/typography` that applies a curated set of typographic styles to raw HTML elements inside a container, removing the need to manually style every `<p>`, `<h1>`, `<code>`, and `<blockquote>`.

**prose-invert** — A modifier class that switches the prose color palette to work on dark backgrounds by replacing dark text tokens with light equivalents.

**prose-lg / prose-xl** — Size modifier classes that scale the base font size and spacing up from the default `prose` values for larger reading contexts such as editorial pages or documentation.
