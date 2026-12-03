# Astro Migration Plan

Drafted 2026-12-01, at the end of the fall semester, for work starting about a month later, before the next semester begins in mid-January 2027. Everything decided in the planning conversation is recorded here, so this document should be enough to start from without that conversation.

## What this plan does

This plan replaces the course site's custom build pipeline with [Astro](https://astro.build). The pipeline today is the hand-written code in `site/` and `scripts/lib/` that discovers weeks, validates their metadata, renders the landing, weekly, and Canvas pages from HTML templates, renders the exercises, runs a live-reload development server, and calls Slidev. The equivalent modules are about 3,800 lines.

The slides do not change. Slidev still builds every deck and exports every PDF, the `slidev-theme-it230` package stays where it is, and the recordings, command files, and lab tooling are unaffected. Astro replaces only the site around the decks: the pages, the catalog, the validation, and the development server. No site framework can render a Slidev deck itself, because each deck is its own Vite app, so the decks remain separate builds that land inside the finished site.

Keeping the public URLs the same is a nice to have, not a hard requirement.

- `/` for the course home
- `/weeks/<id>/` for a week overview
- `/weeks/<id>/slides/` for the deck, with `#/<routeAlias>` deep links
- `/weeks/<id>/resources/<name>-exercise.html` for an exercise
- `/weeks/<id>/resources/SCC-IT-230-<id>.pdf` for the slide PDF
- `/weeks/<id>/canvas/` for the unlinked Canvas-authoring page

The repository, the GitHub Pages workflow, and the custom domain stay as they are. The workflow already uploads `dist/`, which is Astro's default output folder, and the domain is configured in the Pages settings rather than in the build.

The new semester starts with zero weeks published. Phase 0 builds the platform; then each week is ported to the new format the week before it is taught, with a skill written and refined along the way, much as `week-porting` was this semester.

## How the decision was made

Two prototypes were built for weeks w01 to w03, each complete with exercises, decks, PDFs, and Canvas pages:

- `/source/SCC-IT-230-Astro` (Astro 7.4.13, `@astrojs/vue` 7.1.6, `@astrojs/mdx` 8.1.6)
- `/source/SCC-IT-230-VitePress` (VitePress 2.0.0-alpha.21)

Neither prototype is a Git repository. The Astro prototype is kept as a frozen reference: it will not be updated after this plan was written, so where this plan and the prototype differ, the plan wins. Its `README.md` explains its layout, and its `tools/` folder holds the exercise converter and the browser verification script described below. Several Phase 0 items are not in the prototype at all: the framework-free catalog module, the curriculum data, the automatic `components` map, the step-wrapping build step for exercises, recordings on exercise pages, one-command development with decks proxied through Astro, the rewritten checks, and the zero-week landing page.

Astro was chosen over VitePress, and over keeping the custom build, for these reasons:

- Pages are static HTML with no JavaScript unless a page asks for it. Week and home pages ship none; an exercise page ships one small inline script for its copy buttons. Everything, including the PDF download link, works with JavaScript off. VitePress pages work without JavaScript too, but load 86 to 106 KB of it.
- Content collections validate the course metadata with schemas, which replaces most of the hand-written validation in `scripts/lib/presentations.mjs`.
- Live reload of an exercise edit took about 0.2 seconds in Astro and about 5 seconds in VitePress.
- The slides' own Vue components (such as `Callout`) render inside exercises as static HTML, with no client-side Vue.
- VitePress 2.0 was still an alpha release with breaking changes between alphas.

Moving to Astro will not make `pnpm check` faster. Slidev deck builds, PDF exports, and the click-by-click rendered review in `check-slides` were most of the time in every prototype build, and they stay.

## Expected benefits

**Exercises written in Markdown.** Each exercise becomes an MDX file: a title in frontmatter, a task paragraph, a requirement list, and one `##` heading per step, which the page numbers automatically. The 20 exercises in w01 to w03 went from 12,192 lines of HTML to 2,010 lines of MDX, because every HTML exercise carried its own copy of a roughly 430-line stylesheet. Exercises become something you can write and edit by hand instead of something only an AI tool can maintain. A converted example:

```mdx
---
title: "Searching Log Files with grep Exercise"
---

In this hands-on exercise, investigate the SSH service with `grep` by searching authentication logs, checking service status, and refining command output.

- **Target host:** `servera`
- **Privileges:** `sudo` access to read `/var/log/secure` and inspect `sshd`

## Find matching log entries

Connect to `servera` and find SSH events in the root-only authentication log.

    ssh student@servera
    sudo grep 'sshd' /var/log/secure

<Callout title="Counting lines">

`-A3` and `-B2` are short forms of `--after-context=3` and `--before-context=2`.

</Callout>
```

(The real file uses a fenced `bash` code block where this example shows an indented one.)

**One design system for slides and site.** The theme's fonts and color tokens move into `packages/slidev-theme-it230/styles/tokens.css`, which the slides and the site both import. Code blocks on the site use the theme's own Shiki theme and `bash-session` grammar. Each week's accent color applies to its overview and its exercises.

**Theme components in exercises.** `Callout`, `AccentText`, and the other colored-text components can be used directly in exercise MDX. `TerminalWindow` and the icon grid need site support first; see the `exercises` section.

**Validation with precise errors.** A mistake fails the build with the field's YAML path and the file it is in. Verified in the prototype:

- A bad `routeAlias` in `scp.md` reports `topics.2.routeAlias: Invalid string…` and `Topic file: course/chapters/rh134-ch08-transferring-files/scp.md`.
- An unpadded chapter reports `topics.2.topicInfo.alignments.redHatAcademy.0.chapter: chapter must be a quoted two-digit string` and the topic file.
- A missing exercise reports `course/chapters/rh134-ch08-transferring-files/scp.md: exercise ./exercises/missing-exercise.mdx does not exist (week w02).`
- `theme: default` in a week reports `theme: Invalid input: expected "it230"`.

**Adding a page is adding a file.** Any `.astro`, `.md`, or `.mdx` file under `src/pages/` becomes a page at the matching URL. A new week still needs only `course/wNN.md`.

**Editor support.** Astro generates types from the schemas, so the VS Code Astro extension autocompletes week and exercise data and flags mistakes before a build. `astro check` runs the same checks from the command line.

**Less custom code.** The prototype's site and build code is about 1,150 lines, against about 3,800 for the equivalent modules today, though the prototype does not yet include all of today's checks (see Phase 0).

**Small fixes that came along.** Agenda titles such as `` `scp` `` now render as code instead of showing literal backticks, and the Canvas page's text area has an accessible label.

**Easier Dark/Light Toggle.** Astro should make it easier to implement a dark/light toggle. Following the system setting is an optional Phase 0 step; a toggle remains a later enhancement.

## Content model

### `exercises`

Every exercise MDX file, loaded with Astro's built-in `glob` loader from `course/chapters/*/exercises/*-exercise.mdx`. The entry ID is the filename without `.mdx` (for example `grep-exercise`), which is also the URL slug. A filename used in two chapters must fail the build: Astro's `glob` loader only warns about a duplicate ID by default and keeps one of the files. Check uniqueness explicitly in the catalog module, with a message naming both files. (In Astro 7.4.13 the `glob` loader also throws on a duplicate when `prerenderConflictBehavior` is `"error"`, but that option is named and documented for conflicting page output, so do not rely on it for content IDs.) The schema requires a `title`. Exercises stay beside their topics, as today, along with their `.cast` recordings and `.sh` command files.

MDX exercises are rendered with a `components` map, which tells MDX which component to use for a tag such as `<Callout>`, so exercise files need no import lines. Build the map automatically from the theme's `components/*.vue` with `import.meta.glob`, so a new theme component is usable in every exercise without another edit. Exclude the components that do not belong in an exercise:

- `AsciinemaPlayer`: the exercise page template places the recording itself, so authors never write it.
- `SequenceEndCue`: it reads the slide's click state through `useSlideContext` from `@slidev/client`, which has no meaning on a static page.
- `TextExplainer`: it resolves Slidev's global `VSwitch` component, which does not exist on the site.
- `AuthoringError`: the error box other components display; it is not an authoring component.
- `TerminalWindow`, for now: its body styles target Slidev's code-block markup (`.slidev-code`, `.slidev-code-copy`, `--slidev-code-padding`), which Astro's code blocks do not have. When an exercise first needs it, add `.astro-code` selectors beside the `.slidev-code` ones, and confirm with the clearance diff that no slide moved.
- `IconGrid` and `IconGridItem`, for now: they do not depend on Slidev, but `IconGridItem` loads the 1.1 MB Carbon icon set with a dynamic `import()` and draws its icon when that finishes, so Astro's build-time render would produce empty icon boxes, and `IconGrid`'s child-count check runs only in the browser (`onMounted`). When an exercise first needs an icon grid, write site versions, `IconGrid.astro` and `IconGridItem.astro`, that resolve icons at build time with the framework-free `resolveItemIcon` from `setup/icon-grid.ts` and the Carbon icon set, and register them in the map in place of the Vue components. That leaves the slides' on-demand loading untouched and ships no JavaScript for icons. The same approach serves if icons are wanted elsewhere on the site.

The fixture exercise renders every component in the map once (see the testing principle in Phase 0), so a component that only works in Slidev fails there rather than in the first real exercise that uses it. Keep the map in one shared module if a second page type ever renders MDX.

### `weeks`

A small custom loader reads every canonical `course/wNN.md` with Slidev's own parser (`parser.load` from `@slidev/cli`, as `presentations.mjs` does today), so the site and the decks always agree on what a week contains. The loader is a thin wrapper around a framework-free catalog module (Phase 0, "Collections and pages"), which the command-line checks and the deck build also use, because standalone scripts cannot import Astro's `astro:content` module. Drafts such as `w02-draft.md` are never loaded, which is how unpublished weeks stay off the site.

Each week is stored as written: its headmatter as-is, plus, for every imported topic slide with `topicInfo`, the slide's title (Slidev's rule: frontmatter `title`, else the first heading), its source file, its `routeAlias`, and its `topicInfo` as-is. The schema therefore doubles as documentation of both formats, and it requires `theme: it230` and `routerMode: hash` as today. When validation fails on a topic, the loader appends that topic's file to the error message (the "error-location fix").

The week ID comes from the filename (`w02.md` becomes `w02`), and the dynamic page `src/pages/weeks/[id]/index.astro` lists every week in `getStaticPaths`, which is where the `id` in the URL comes from.

### `curriculum`

New in this plan, not yet in the prototype. Today the topics hold 166 chapter references (88 Red Hat Academy and 78 RHCSA Cert Guide) that repeat the titles of only 47 chapters, and the build has merge-and-conflict code to keep the repeated titles consistent. Instead, each chapter is defined once in data files such as:

```yaml
# src/data/curriculum/rha.yaml
- id: rh134-02
  course: RH134
  chapter: "02"
  title: Using Regular Expressions for Practical Applications
```

with a matching `cert-guide.yaml`. Topics then reference chapters by ID:

```yaml
topicInfo:
  alignments:
    redHatAcademy: [rh134-02]
    rhcsaCertGuide: [cert-04]
```

The framework-free catalog module reads the two files and validates every alignment against their IDs (for example with `z.enum()` built from the IDs), so a misspelled ID fails in the Astro build and in the standalone checks alike, and the merge and conflict code goes away. Astro's `reference()` cannot do this job, because it comes from `astro:content`, which only exists inside an Astro build. Optionally, `src/content.config.ts` can also load the files as collections with Astro's `file()` loader (for example `rhaChapters` and `certGuideChapters`) and layer `reference()` on the alignments, purely for editor autocomplete. Generate both data files once in Phase 0 from the existing topics; topics switch to IDs as their weeks are ported.

### Exercise declarations

A topic declares its exercises as a list of paths. The exercise's own frontmatter supplies the title, so the declaration no longer repeats it:

```yaml
topicInfo:
  exercises:
    - ./exercises/determining-host-status-exercise.mdx
    - ./exercises/item-inspector-exercise.mdx
```

The declaration is what publishes an exercise and places it in the agenda. These alternatives were considered and rejected:

- **Inferring exercises from their folder.** A folder only identifies a chapter, and chapters hold many topics. It also breaks for `it230-exams`, whose folder holds both study guides while w08 imports the midterm topic and w16 imports the final topic.
- **The exercise naming its topic (`topic: grep`).** Without a topics collection, a misspelled topic looks the same as a topic in an unpublished week, so the build cannot tell a mistake from a draft.
- **The exercise naming its week.** That hard-codes course structure into reusable content.

Keeping the list on the topic also keeps it beside the slides that must teach every command the exercise uses. The list's order is the order on the week page.

### Considered and deferred

- **A `topics` collection** (one entry per topic file, with weeks referencing topics). Its main benefit was sharing topics with a second course. RHCSA 10 will be a separate project, so the extra structure is not worth it now. The error-location fix covers its other main benefit. All 92 topic files do hold exactly one topic each, with `topicInfo` in their first frontmatter block, so it remains possible later.
- **A `courses` collection** for per-course text, such as the "Before class" wording. Dropped for the same reason.
- **A `hosts` collection** so an exercise could declare `hosts: [servera]` and have it checked against `docs/lab-environments.md`. Worth revisiting once exercises are in MDX.
- **Generating each week's deck from a data file.** Rejected: a week deck has its own slides (the cover, the "Start `workstation` and `servera`" slide), and you present and edit it as a deck.

## Porting approach

Phase 0 builds the whole platform before any week is published. After that, each week is ported in the week before it is taught: its exercises are converted to MDX and improved, its topics switch to chapter IDs and path-only exercise declarations, its commands are verified against the lab, and the draft is renamed to its canonical name to publish it.

Porting week by week works cleanly because the site loads only canonical weeks and only `.mdx` exercises. A draft week's topics, with HTML exercises and old-style declarations, are never seen by the site build, so old and new formats never meet. Every topic belongs to a single week, and no exercise is shared between weeks, so converting one week touches only that week's files.

Converting exercises week by week, rather than all at once, is deliberate. Every exercise can be improved in its own way, and that is best done while preparing to teach it.

Publication happens from a pushed commit. Nothing is deployed until it is pushed, so no separate draft-preview mode is planned.

## Phase 0: platform

Expected to take hours of work across one or two sessions, not weeks. The prototype is a reference, not a starting point.

### Setup

1. **Update dependencies first, on the current pipeline, before any Astro work.** Doing it as its own step means a failure can be traced to the upgrade rather than to the migration. Run `pnpm outdated` and update the root and theme dependencies, keeping exact versions and the single root lockfile. On 2026-12-01 these were already behind: `@slidev/cli` and `@slidev/types` (52.18.0, with 52.19.0 out), `playwright-chromium` (1.62.0, with 1.62.1 out), `shiki` (4.3.1, with 4.4.2 out), and `vue` (3.5.40, with 3.5.46 out). Also check `axe-core`, `prettier`, `@playwright/mcp`, the theme package's `asciinema-player`, `mermaid`, and `@iconify-json/carbon`, and the `packageManager` pnpm release. For Slidev, follow the rule in `AGENTS.md`:
    - Refresh `.agents/skills/slidev/` from the skill bundled with the new `@slidev/cli` release.
    - Confirm Slidev still passes through the custom `courseInfo` and `topicInfo` frontmatter, which the catalog reads.
    - Rename the patch under `patches/` for the new version, update its entry in `pnpm-workspace.yaml`, and confirm it still applies. Check first whether upstream Slidev now includes either fix, in which case that part of the patch can go.
    - Confirm that repeated `pnpm run build:site` runs still succeed, since parallel deck builds and exports depend on the patch.
    - Confirm `check-slides` still recognizes Slidev's navigation controls. It measures them by matching Slidev's internal markup, which a release can change.
    - Keep `shiki` on a release compatible with the one Slidev uses, because the theme's `bash-session` grammar loads Shiki's bundled bash language.

    Then run `pnpm check` and commit the upgrade on its own, before the migration starts.
2. Add `astro`, `@astrojs/vue`, and `@astrojs/mdx` to the root `package.json` at exact versions, using their latest releases at the time. Keep the single root lockfile and the pinned Slidev patch. In the prototype, Astro and Slidev share Vite 8 (one copy in the install); confirm that still holds for the versions chosen, since two Vite major versions in one install would make sharing theme code and plugins harder.
3. Split the theme's fonts and `:root` tokens out of `styles/theme.css` into `styles/tokens.css`, and import both from `styles/index.ts`. Run the theme's own checks and confirm no slide moved, using the clearance-diff method from the theme work.
4. Write `astro.config.mjs` as in the prototype: `build.format: "preserve"` (so `[exercise].astro` produces `…-exercise.html` and `[id]/index.astro` produces `…/index.html`), `publicDir` set to the theme's `public/` (for the shared favicon), `site` from `IT230_PUBLIC_ORIGIN`, `base` from `IT230_SITE_BASE`, and the theme's Shiki theme and `bash-session` grammar under `markdown.shikiConfig`. Validate the environment variables with the existing `scripts/lib/config.mjs`, so one framework-free validator serves `astro.config.mjs`, the deck build, and the checks; add `IT230_COURSE_ROOT` there for the fixture course. (Astro's `astro:env` was considered and rejected, because the deck build and the checks run outside Astro and would need a second validator.)
5. Add the tooling Astro files need, or `pnpm check` fails on the first `.astro` file (the repository's Prettier cannot parse it, and there is no root `tsconfig.json`): a root `tsconfig.json` extending `astro/tsconfigs/strict`; `typescript`, `@astrojs/check`, and `prettier-plugin-astro` as exact-version development dependencies; and `astro check` in `pnpm check`. Confirm that Prettier's formatting of an MDX exercise keeps the blank lines inside component tags that MDX needs. Add approval rules for any new commands in all three harnesses.
6. Move the Shiki setup into one plain module that returns the theme's Shiki theme and languages, used by both the theme's `setup/shiki.ts` and `astro.config.mjs`. `shiki.ts` also loads Shiki's bundled bash grammar alongside `bash-session`, and keeping the combination in one place stops the slides and the site from drifting.

### Collections and pages

7. Build a framework-free catalog module, for example `src/lib/catalog/`, holding Slidev parsing, the Zod schemas, and the checks a schema cannot express, ported from the prototype's `src/content.config.ts` and `src/lib/weeks.ts`. The Astro content loader becomes a thin wrapper around it, and `check:entry` and the deck build import it too. The schemas need `zod` as a direct dependency on the same major version as `astro/zod`; check that the two stay compatible. Keep everything in this module free of `astro:content`, including `reference()`; the Astro-only layer belongs in `src/content.config.ts`. That applies to exercises too: the prototype checks that a declared exercise exists with `reference("exercises")`, so the module must instead check that each declared `.mdx` file exists. Add the curriculum data and switch the `topicInfo.alignments` schema to chapter IDs validated against it, generating `rha.yaml` and `cert-guide.yaml` from the current topics with a script. The module also checks every written-exercise link in a published week's slides: each `../resources/<name>-exercise.html` must point at an exercise declared in that week, and its `aria-label` must contain the exercise's title. (The slides held 89 such links when this plan was written.)
8. Account for today's validation. List every `throw new Error` in `scripts/lib/presentations.mjs`, `paths.mjs`, and `exercise-resource.mjs` (47 when this plan was written), and record whether the schemas, the catalog module, or nothing covers each one, with a reason for anything dropped. They include symlink rejection, `topicInfo` placed on an import block instead of the imported topic, `routeAlias` format and uniqueness on every slide (not only topic slides), at least one topic per week, an exercise declared twice in one week, and per-week exercise slug uniqueness. Give the fixture tests a malformed case for each check that is kept, as `tests/` does today.
9. Port the pages: `src/pages/index.astro`, `weeks/[id]/index.astro`, `weeks/[id]/resources/[exercise].astro`, and `weeks/[id]/canvas/index.astro`, with `src/layouts/Base.astro` and `src/styles/site.css`. The look may change from today's site. Port a shared weekly view model from `scripts/lib/weekly-view.mjs` that both the week page and the Canvas fragment use for their wording, link order, and URLs (relative on the site, absolute for Canvas), so the two cannot drift. The prototype repeats the wording in both places.
10. Keep the site ready for dark mode, even if the optional dark-mode step below is skipped, so adding it later costs only new token values:
    - **No literal colors outside `tokens.css`.** Every color in `site.css` and the page templates comes from a token. The prototype's `site.css` has four literals (`#ffffff` three times and `#f5f6f8`) to replace.
    - **`AccentText` hues as CSS variables.** The component sets its hue as an inline style computed from the light palette in `accent.ts`, which a dark stylesheet cannot override. Give each hue a CSS variable in `tokens.css` and have the component use it. This changes the slides too, so confirm with the clearance diff that no slide moved.
    - **Both code themes configured.** The shared Shiki module (task "Move the Shiki setup" above) returns the light theme and the dark one the slides already use (`github-dark-high-contrast`), and the site is configured with both, so code blocks carry their dark colors even before any dark styles exist.
11. Replace the hand-written `components` map with the `import.meta.glob` version and its exclusions.
12. Add a small rehype plugin, applied only to exercise MDX, that wraps the content before the first `##` in an overview section and each `##` section in `<ol class="steps"><li class="step">`. That keeps today's list structure for screen readers and print styles while authors write plain headings. The plugin also rejects a `#` heading in an exercise body, since the page supplies the title. Optional in the same plugin: turn the requirement list into a `<dl>`, and emit the code blocks' copy-button markup at build time so the script shrinks to one click handler.
13. Keep the Canvas fragment as `src/components/CanvasFragment.astro`, rendered to a string with Astro's container API. It uses inline styles only, with no classes or `<style>` blocks, because the Canvas editor strips them. The API is still named `experimental_AstroContainer` in Astro 7.4; check whether that has changed.
14. Add the exercise's screen recording at the bottom of its page, after the last step, so students reach it only after working through the exercise themselves. (The same recordings already play in the slides, so this exposes nothing new.) Details:
    - **Find the recording by filename.** `grep-exercise.cast` beside `grep-exercise.mdx` belongs to it, so no frontmatter is needed. The pairing is one-to-one, unlike exercises and topics. Exercises without a recording, such as the study guides, simply show no player. There were 87 recordings when this plan was written.
    - **Render it in `[exercise].astro`,** not in each MDX file. Use the theme's `AsciinemaPlayer.vue` as an Astro island with `client:visible`, so its script downloads only when the reader scrolls to it. The component has no Slidev dependency; without a provided speed it plays in real time. Because `[exercise].astro` is a single route, Astro bundles the player's 19 KB stylesheet on every exercise page, including those without a recording. Accept that; if page weight ever matters, a small site-only wrapper can import the stylesheet when the player mounts, leaving the theme component unchanged for the slides.
    - **Get each recording's URL from Vite** with `import.meta.glob("…/exercises/*.cast", { query: "?url", import: "default" })`, the build-time equivalent of the `?url` imports the slides use. This publishes every recording as a hashed asset, including those for weeks not yet published, which is acceptable because the repository is public. A static endpoint that served only published weeks' recordings at stable URLs was considered and not adopted, because its benefits were minor. It would be the way to remove the duplicate copy of each recording inside the deck assets (slides could point at `../resources/<name>-exercise.cast` instead of bundling their own), but `slidev export` serves a deck from its own temporary server, where that path does not exist, so the PDF's poster frames would be empty.
    - **Give the player definite dimensions** in `site.css`, such as a fixed aspect ratio. The component's comments explain that `fit: "both"` measures its container and collapses inside a flex layout.
    - **Pass a `label`** built from the exercise title, for assistive technology, and add a short fallback for readers with JavaScript off, saying the recording needs JavaScript, so they don't see an empty box.
    - **Check it once.** Every player is the same component with the same options, so test it on the fixture exercise rather than on every page (see "Testing principle" below): give the fixture a recording, scroll to its player, wait for it to load, and run axe. On ordinary pages, axe sees only the player's empty, labeled container before it loads, which passes.


### Decks

15. Port `lib/build-decks.mjs` as a separate step: `pnpm build` runs `astro build` and then `scripts/build-decks.mjs`, while site tests, fixture tests, and page work run `astro build` alone, so they do not wait for every deck and PDF. (The prototype ran it from an `astro:build:done` hook with an `IT230_SKIP_DECKS` switch; a separate step is simpler.) It discovers canonical weeks on its own and runs `slidev build` and `slidev export` through a bounded pool. Keep its fix for `NODE_ENV`: a framework build sets `NODE_ENV=production`, and a Slidev export started with it inherited times out with a hidden `<body>`, so each Slidev process starts without it. Because `astro build` empties `dist/` first, the decks must be rebuilt after every `astro build` that is meant to be deployed.
16. Add one-command development, which the prototype does not have: an Astro integration that uses `astro:server:setup` to catch requests for `/weeks/<id>/slides/`, starts a Slidev dev server for that week the first time it is requested, with `--base /weeks/<id>/slides/` on an internal port, and proxies both HTTP requests and WebSocket upgrades (Vite's live-reload connection) for that path through Astro's dev server. Everything stays on one origin, which matters for two reasons: the slides' written-exercise links are relative (`../resources/<name>-exercise.html`) and would return 404 on Slidev's own port, and browser storage such as a future dark-mode setting is kept per origin, so a separate port would not share it. (An earlier version of this plan redirected to Slidev's port instead; that was wrong for both reasons.) Start decks on demand rather than all at once, to limit memory use, and track every Slidev process the integration starts, stopping it when the dev server closes and on `SIGINT` and `SIGTERM`. Use reserved ports and `strictPort`, and remember that the instructor runs the development server, not the agent.

### Checks, commands, and CI

**Testing principle.** Test once, on the fixture week, anything that comes entirely from a template or a component and cannot change with content. Test on every page anything an author can affect. The slow checks (Slidev builds, PDF exports, `check-slides`) depend on content, so this principle saves little time; its value is clarity about what each check is for, and better coverage of variants that no published week happens to use yet.

- **Test once:**
    - the Canvas page, since only the text inside its read-only box changes between weeks;
    - behavior with JavaScript off, on one page of each type (home, week, exercise, Canvas);
    - deck deep links landing on the right slide (the catalog separately checks that each `routeAlias` exists);
    - the theme components, through a fixture exercise that renders every component in the MDX map, including every callout type and every `AccentText` hue;
    - the recording player;
    - all nine accent colors, by rendering the fixture week in each accent, as the theme's `test:accents` does for slides, so a contrast problem cannot first appear when a week using that accent is published;
    - the code-block colors, with a unit test of each token color in the theme's Shiki palette against the background.
- **Test on every page:**
    - axe and reflow on every exercise and week page, because an overlong title, an unbreakable command, or a skipped heading level appears only on the page that has it;
    - the link crawl, because every link is content;
    - `check-slides`, because overflow depends on each slide and each click.

17. Keep the command names where possible, so the permission rules and skills change less: `pnpm dev`, `pnpm build`, `pnpm check`, `pnpm run check:entry`, `pnpm run check:slides`, and `pnpm run check:exercises`.
18. Decide the fate of each remaining `package.json` command: keep, rename, or remove `build:deck`, `export:pdf`, `review`, `preview`, and `capture:course`, and the showcase commands depending on the showcase decision below.
19. `check-slides` runs against Slidev and should need no change.
20. Rewrite `check-exercises` for the MDX output: axe-core WCAG 2.1 A and AA, reflow at 320 and 1920 CSS pixels, and whatever document contract still applies, on every exercise page. Fail a page that contains the theme's authoring-error box (`.it230-authoring-error`), because the theme's `guardAuthoring` shows a component's error on the page instead of stopping the build, so a misused component could otherwise ship. Add the once-only checks from the testing principle as a separate pass over the fixture.
21. Keep a link checker over `dist/`, because Astro does not check internal links. The prototype's `tools/verify.mjs` is a starting point: it crawls every internal link, loads every page with JavaScript off and on (the testing principle reduces that to one page of each type), runs axe, checks horizontal overflow at 320 pixels, and confirms a deck deep link lands on the right slide. It imports Playwright and axe-core by absolute paths into the prototype and the main repository, so fix those paths.
22. Rewrite `check:entry` on top of the catalog module, so it validates any entry, draft or canonical, with no Astro build involved. The site build ignores drafts, so this is how the weekly skill checks a converted draft before publishing it. Whether a draft's rendered exercises can also be checked before publication is an open decision (below).
23. Decide what to keep from `tests/site.test.mjs`, `check-site.mjs`, and `check-toolchain.mjs`, and update the synthetic fixture week in `tests/fixtures/course/` to the new formats: MDX exercise, chapter IDs, and path-only declarations. The fixture week proves the platform without publishing a real week, and it carries the once-only checks from the testing principle: its exercise has a recording and renders every component in the MDX map, and the week is rendered in all nine accents.
24. CI: `.github/workflows/validate.yml` should need only the build and check commands updated; it already uploads `dist/`.

### Content and cleanup

25. Rename all canonical weeks to drafts (`git mv course/w01.md course/w01-draft.md`, and so on for the 15 files from w01 to w16; there is no w09), so the site publishes with zero weeks. The landing page must handle zero weeks gracefully.
26. Remove the old site code: `site/`, and the now-unused modules in `scripts/` and `scripts/lib/`. Keep `casts.mjs`, `process-casts.mjs`, `lab-ssh.mjs`, the browser helper, and anything the checks still use.
27. Update the documentation and agent configuration together, as `AGENTS.md` requires: `AGENTS.md`, `docs/architecture.md`, `docs/course-authoring.md`, `docs/publishing.md`, and `docs/design-system.md`; the command-approval rules in `.codex/rules/default.rules`, `.claude/settings.json`, and `.agents/settings.json`; and the `lab-verification` and `week-porting` skills, which name today's commands. In `docs/architecture.md`, drop the guarantee that a failed build leaves the previous `dist/` intact: today's pipeline renders everything in memory before removing `dist/`, but Astro empties `dist/` at the start of a build. That matters only locally, since CI always builds from scratch. Replace `week-porting` with the new weekly skill when it is written in Phase 1.
28. The exercise converter, `tools/convert-exercise.mjs` in the prototype, needs `node-html-parser` 7. Install it as a development dependency, or keep the converter outside the repository.

### Optional: follow the system's dark or light setting

Do this only if w01 is on track; otherwise it moves to "Later enhancements". The site and slides follow the reader's operating-system setting. There is no toggle.

- **Dark tokens.** Add dark values for every token in `tokens.css`, applied with `@media (prefers-color-scheme: dark)`. That needs pure CSS only, so it works with JavaScript off.
- **Accents.** Choose dark variants of the nine accent colors and verify their contrast. Adwaita publishes dark variants, but `accent.ts` had to darken yellow, teal, and green to meet the theme's contrast floors in light mode, and the dark variants need the same verification and adjustment.
- **Code blocks.** Switch code blocks to their dark colors in the same media query; the dark theme is already configured by the dark-mode-ready task.
- **Slides.** Change the theme's `colorSchema` from `"light"` to `"auto"` in `packages/slidev-theme-it230/package.json`, so decks follow the system setting. With `"auto"`, Slidev shows its own light/dark button in the deck's navigation controls, so confirm that `check-slides`' measurement of those controls still passes. Review images, screenshots, and Mermaid diagrams that assume a white background.
- **Stays light:** the PDFs (`slidev export` produces dark output only with `--dark`) and the Canvas fragment, whose inline colors are Canvas's concern.
- **Checks.** Run `check-slides` and the site's axe and reflow checks in both modes (Playwright can emulate the setting), and the theme's accent checks for all nine accents in both modes.

### Decisions to make during Phase 0

- **The showcase page** (`/showcase/`, `docs/showcase.md`) is built from the old pipeline's capture scripts and preview components. Port it in Phase 0, or remove it until later. If it is deferred, remove its landing-page link, `check:showcase` from `pnpm check`, its scripts, and its documentation in Phase 0, so nothing refers to it.
- **Checking a draft's rendered exercises.** `check:entry` validates a draft's metadata without rendering anything. Running axe and reflow on a draft's exercises before publication would need a local-only build that includes one named draft, written to a scratch folder and never deployed. That is narrower than the draft-preview mode rejected earlier, but it is still a draft mode. The alternative is to rely on `check:entry` for drafts and run the rendered checks after publishing.
- **Last semester's links.** Publishing zero weeks makes every link in last semester's Canvas course return 404, and a copied Canvas course will link to weeks that are not published yet. Confirm that is acceptable before deploying.
- **Fallback.** The old pipeline stays in Git history. If Phase 0 is not working about a week before the first class, revert and publish the first week with the old pipeline.

### Done when

- `pnpm check` passes with zero weeks published and with the fixture week.
- A deployed site with zero weeks loads on the custom domain.
- `pnpm dev` serves the site, a deck link starts and opens that week's deck on the same origin, and a slide's written-exercise link opens the exercise.
- `astro check` and Prettier pass as part of `pnpm check`.
- The documentation and the three harness configurations describe the new commands.

## Phase 1: weekly porting skill

Write the skill while porting w01, then refine it each week, as `week-porting` was refined this semester. Per week:

1. **Exercises.** Convert each of the week's HTML exercises with the converter, then improve each by hand. Extend the converter when a week brings something new. The remaining weeks' exercises use two features the first 20 did not: plain bulleted and numbered lists inside steps (82 list items), and colored spans (`hue-slate`, `hue-teal`, `hue-blue`; 46 in all), which should become `<AccentText hue="…">`. The w08 and w16 study guides also put a requirement list and a callout inside each step; extend the converter for that when porting those weeks. Study guides are ordinary exercises, with no special fields. Remove the HTML file once its MDX replaces it.
2. **Topics.** Switch each topic's alignments to chapter IDs and its exercise declarations to paths.
3. **Slides.** The usual preparation: verify commands and output against the lab with the `lab-verification` skill, and polish the slides. Several topics hard-code an exercise's title in their "Written exercise" link labels, for example `aria-label="Read the written Synchronizing Directories with rsync exercise in a new tab"` in `rsync.md`. The catalog checks those links and labels against the declared exercises, so a renamed exercise is caught.
4. **Checks.** Run the focused checks on the draft.
5. **Publish.** Rename the draft to its canonical name. The instructor stages, commits, and pushes.

## Things to know when writing exercises

- MDX treats `{`, `}`, and `<` in ordinary text as code, so escape them there with a backslash. Inside backticks and code blocks they need no escaping. The converter escapes them automatically.
- Put a component tag on its own line, with blank lines around its content. (A `<Callout>` written in the middle of a paragraph failed to build in VitePress; MDX has the same expectation.)
- Each `##` heading is a numbered step. Content before the first `##` is the overview: usually a task paragraph and a requirement list, but callouts and code may appear there too, and anything may appear inside a step.
- Do not use a `#` heading; the page supplies the title from the frontmatter.
- Write comments as `{/* … */}`, not `<!-- … -->`, and self-close void tags in hand-written HTML (`<br />`).
- Long commands wrap instead of scrolling sideways, as the current exercises do.

## Later enhancements already thought through

These are not part of this plan, but the design choices above leave room for them.

**A dark/light toggle.** Following the system setting is an optional Phase 0 step (if it was skipped, do it first, as described there). A toggle on top of it needs a small inline script in `Base.astro` to avoid a flash of the wrong mode, and should be hidden when JavaScript is off. Slidev stores its mode in the browser under the `slidev-color-schema` key (`auto`, `light`, or `dark`); the decks are on the same domain as the site, so if the site's toggle writes that key, the decks follow.

**An Adwaita/Breeze toggle.** Another set of token values, selected by an attribute such as `<html data-desktop="breeze">`. Two hard parts. First, code highlighting: Slidev accepts only one light and one dark Shiki theme, so use Shiki's CSS-variables theme, which also suits dark mode. Second, components that copy GNOME window decorations, such as `TerminalWindow`'s header bar, would need a Breeze layout. If Breeze also changed fonts, every slide's line breaks would change, so keep one font for both. Decks could follow the setting by reading it in a Slidev app-setup file.

**Caching deck builds.** Rebuilding every published deck and PDF on each run grows with the semester. Key each deck on a hash of its resolved source files and the theme package, skip unchanged decks locally, and consider `actions/cache` in CI, which otherwise starts from a clean checkout on every push.

**RHCSA 10.** A separate project, because a YouTube video is a different format from a 2.5-hour class and the content will drift. To share the theme with it, the theme package will need to be published or installed from Git, and the `it230` naming (`it230Accent`, the `it230-*` CSS classes) may be worth generalizing. Do that after this migration settles.
