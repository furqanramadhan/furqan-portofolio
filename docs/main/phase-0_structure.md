# Phase 0 · Digital Folio structure and migration plan

**Furqan Ramadhan** · 30 December 2026 · Based on [PORTFOLIO_DESIGN.md v1.5](./PORTFOLIO_DESIGN.md)

**Keep the current site working during preparation.** Build the folio in
the existing Next.js project on an implementation branch. Replace each
page at its current URL. Delete an old component only after its replacement
works, its last import is gone and the relevant checks pass. Git history
keeps the previous theme available for comparison and rollback.

Phase 0 covers documentation only. The tree below is a target. All install,
branch and migration commands are for later implementation. No new folder,
package, route or deployment is required to review this plan.

## 1. Starting point

| Current location | What matters for the migration |
| --- | --- |
| [Home](../../src/app/page.tsx) | A client component waits for a splash screen, manages theme state and imports the other five route pages as sections. Replacing one of those pages today can also change Home. |
| [Root layout](../../src/app/layout.tsx) and [SmoothScroll](../../src/components/smoothScroll.tsx) | The layout and Home both mount the Lenis wrapper. It intercepts fragment links, tracks visible sections and reveals content hidden by [global CSS](../../src/app/globals.css). Remove those dependencies together. |
| [Header](../../src/components/header.tsx) and [footer](../../src/components/footer.tsx) | Current navigation uses section IDs. Preserve useful links and mobile menu behavior. Build the new index and page controls from the chapter URLs. |
| [Project modal](../../src/components/projectModal.tsx), [Journey](../../src/app/journey/page.tsx) and [Skills](../../src/app/skills/page.tsx) | Content lives inside UI files. Extract typed records first so previews and detail views share the same facts. |
| [Interests source](../../src/app/about/page.tsx) and [photo components](../../src/components/flashcardImage) | Preserve approved images. Replace generated file ranges and automatic reshuffling with a curated, stable collection. |
| [Contact](../../src/app/contact/page.tsx) and [Hono route](../../src/app/api/%5B%5B...route%5D%5D/route.ts) | The form posts directly to Web3Forms. Hono serves `GET /api/hello`. Keep those responsibilities separate. |

### Baseline recorded before implementation

The inspected branch was `documentation_new_design_md` at `452416c`.
That commit identifies the tracked code at inspection time. Uncommitted
documentation and the CV draft are outside that snapshot.

- `pnpm list --depth=0` reported Next.js 16.2.7, React and React DOM
  19.2.1, TypeScript 5.9.3 and Tailwind CSS 3.4.19. Use the
  [manifest](../../package.json) and [lockfile](../../pnpm-lock.yaml)
  for setup. The README still describes Next.js 15.
- `pnpm exec tsc --noEmit --incremental false` passed.
- `pnpm lint` reported **22 errors and 15 warnings**. Existing issues
  include JSX text, explicit `any` types, ref access during render and
  effect-driven state updates. Recheck before editing. Keep new files
  clean and fix existing findings as each component is replaced.
- Production build and browser behavior remain to be checked on the
  implementation branch. These results describe the current source only.

## 2. Target directory structure

Keep the existing six route files. Colocate chapter-specific UI with its
page and put shared controls under `src/components/`. Create each file
when it has a consumer. The tree omits generated files and unchanged assets.

```text
furqan-portofolio/
├── docs/main/
│   ├── PORTFOLIO_DESIGN.md               Design and content decisions
│   └── phase-0_structure.md              This implementation plan
├── output/pdf/                           Review drafts outside the public web root
├── public/
│   ├── assets/
│   │   ├── image/
│   │   │   ├── home/                     Existing portraits
│   │   │   ├── logo/                     Existing identity assets
│   │   │   ├── projects/                 Existing project screenshots
│   │   │   └── selected portofolio/      Preserve this exact spelling
│   │   └── folio/                        New approved object artwork
│   └── resume.pdf                        Approved public copy at launch
├── src/
│   ├── app/
│   │   ├── layout.tsx                    Metadata, fonts, analytics, shared frame
│   │   ├── globals.css                   Tailwind layers and document defaults
│   │   ├── fonts.ts                      Manrope, Instrument Serif, IBM Plex Mono
│   │   ├── page.tsx                      Home and featured thesis preview
│   │   ├── projects/
│   │   │   ├── page.tsx                  Project index and selection
│   │   │   └── CaseStudy.tsx             Thesis, KKP and evidence
│   │   ├── journey/
│   │   │   ├── page.tsx                  Experience, education and programs
│   │   │   └── Timeline.tsx              Timeline and expandable detail
│   │   ├── skills/page.tsx               Expertise with linked examples
│   │   ├── about/page.tsx                InterestsPage
│   │   ├── contact/
│   │   │   ├── page.tsx                  Letter and contact links
│   │   │   └── ContactForm.tsx           Form state and Web3Forms request
│   │   └── api/[[...route]]/route.ts     Existing Hono handler
│   ├── components/
│   │   ├── folio/
│   │   │   ├── FolioFrame.tsx            Shared navigation, chapter and tray
│   │   │   ├── Spread.tsx                Responsive two-page composition
│   │   │   ├── ChapterNav.tsx            Index, current chapter, Previous and Next
│   │   │   ├── AnchorFocus.tsx           Reveal and focus a linked heading
│   │   │   └── Folio.module.css          Fold, edges, layout and page turns
│   │   └── objects/
│   │       ├── ObjectTray.tsx            Desktop objects and mobile menu
│   │       ├── DigitalClock.tsx          Visitor time and date disclosure
│   │       ├── ObjectPanels.tsx          Shared open/close state and triggers
│   │       ├── PersonalGallery.tsx       Manual lightbox and selection
│   │       └── MusicPanel.tsx            Spotify link or optional embed
│   ├── content/
│   │   ├── chapters.ts                   Ordered labels, paths and index shortcuts
│   │   ├── profile.ts                    Identity, public links and résumé path
│   │   ├── projects.ts                   Project records and featured project ID
│   │   ├── journey.ts                    Roles, dates, GPA and achievements
│   │   ├── skills.ts                     Capabilities and evidence references
│   │   ├── interests.ts                  Approved captions and optional playlist URL
│   │   └── gallery.ts                    Explicit image paths, alt text and captions
│   └── styles/folio.css                  Scoped color, type, spacing and motion tokens
├── tests/e2e/
│   ├── navigation.spec.ts
│   ├── objects.spec.ts
│   └── contact.spec.ts
├── playwright.config.ts                  Added with browser tests
├── package.json
├── pnpm-lock.yaml
├── next.config.ts
├── tsconfig.json
├── tailwind.config.ts
├── postcss.config.mjs
└── eslint.config.mjs
```

Keep `.npmrc` and its hoisted node linker. The current [TypeScript alias](../../tsconfig.json)
maps `@/*` to the repository root, so `@/src/content/projects` resolves
correctly. Leave `node_modules/`, `.next/` and `next-env.d.ts` to their tools.
Do not duplicate the old app under `src/legacy/` or `public/`.

### Ownership and rendering

- **Routes** own URLs, metadata and initial HTML. Home reads the featured
  record from `projects.ts`. It never imports another `page.tsx`.
- **Content** holds plain typed data. Keep types beside the records they
  describe. Reference projects by stable ID from the skills and timeline
  entries. Use the approved wording in the design spec when the old site
  conflicts with it.
- **Layout** renders one shared frame. Each chapter supplies the two sides
  of a spread in reading order. CSS stacks the same markup on narrow
  screens. Avoid separate desktop and mobile copies of the form or clock.
- **Client components** handle the current path, focus, menus, local time,
  dialogs and submissions. Wrap both the tray and chapter content in
  `ObjectPanels` so either can open the same gallery or music panel.
  Keep chapter content server-rendered through the children slot. See
  [Next.js Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components).
- **Styles** load `src/styles/folio.css` once from the root layout. Scope
  new variables under `[data-folio]` during migration. Apply the same
  variables to dialogs rendered outside the frame. Use paper white
  `#FAFCFF`, denim `#2556A3` and navy `#132749` from Section 3 of the
  design spec. Load the three fonts with `next/font` and apply them
  through CSS variables. Retire old font imports after the last consumer moves.

## 3. Route and interaction contracts

| URL | Page responsibility | Migration check |
| --- | --- | --- |
| `/` | Home | Render Furqan's name, introduction and ZonaPETIK thesis link immediately. |
| `/projects` | Projects | Read `?project=zonapetik` before resolving `#thesis` or `#kkp`. Keep the index usable for an unknown project ID. |
| `/journey` | Experience | Render headings for `#education` and `#programs`. Update the degree status and both GPA displays to 3.73/4.00. |
| `/skills` | Expertise | Connect each skill group to a project or role. Preserve links to the relevant chapter. |
| `/about` | Interests | Export `InterestsPage`. Show music, movies and photography without assuming specific habits or favorites. |
| `/contact` | Contact | Both the letter and navigation open the same five-field form. Keep direct email available on failure. |

In the Projects Server Component, await the
[page's `searchParams`](https://nextjs.org/docs/app/api-reference/file-conventions/page)
and render the selected case study with stable section IDs. The browser
handles the fragment. Use native anchors and `scroll-margin-top` first.
Use `AnchorFocus` where a collapsed section needs to open before focus
moves. Check direct loads, refresh, Back and Forward with both parts of
`/projects?project=zonapetik#thesis` preserved.

### Five personal objects

| Object | Behavior and state |
| --- | --- |
| Letter | Link to `/contact`. The contact page owns the form. |
| Digital Clock | Display **Your local time** in the visitor's time zone. Keep it visible outside the mobile Objects menu. |
| Camera | Link to `/about` with the visible label **Interests**. Prefer the Fujifilm X-T30, with a 35mm analog camera as the fallback. |
| Personal Gallery | Open the selected photo in local state. Preserve the URL, history and scroll position. Restore focus on close and clear state on navigation or refresh. |
| AirPods | Use the confirmed Spotify URL only. Keep the player unloaded until requested. Unmount it on close or navigation. Never autoplay. |

The tray and a chapter can both open a panel. Track the actual opener
for focus restoration. If the mobile menu has closed, return focus to
**Objects**. Keep only one dialog active at a time.

### Data and public files

- Reuse `public/assets/image/projects/project1.webp` for the proposed
  ZonaPETIK preview. Keep program photos separate from Personal Gallery.
  Review the 10 personal photos and 29 view images individually. Avoid
  generating filenames from a count.
- Give the thesis and KKP separate headings in one project record. Keep
  NASA POWER and BMKG figures under the thesis and rice-production
  GeoJSON under KKP. Hono and `node-cron` describe thesis work. The
  portfolio needs no scheduler or application database for this content.
- Send the form directly to `POST https://api.web3forms.com/submit`.
  Reuse the response handling. Add Inquiry Option and Additional details
  (optional). Preserve the draft on failure. Keep `/api/hello` independent.
- Keep `output/pdf/Furqan-Ramadhan-Public-CV.pdf` under review. After
  approval, put the public copy at `public/resume.pdf` and use
  `/resume.pdf` everywhere. Check that the phone number and transcript
  destination are absent. Leave the original Drive URL out of the folio.

## 4. Package decisions

### Reuse the installed stack

| Packages or tools | Plan |
| --- | --- |
| `next`, `react`, `react-dom`, `typescript` | Retain the App Router, `next/link`, `next/image` and `next/font`. Keep strict TypeScript. |
| `tailwindcss`, `postcss`, `autoprefixer` | Keep Tailwind 3 and the existing [PostCSS configuration](../../postcss.config.mjs). The [Tailwind content paths](../../tailwind.config.ts) include `src/`. |
| `lucide-react` and `framer-motion` | Already installed. Use Lucide for interface controls and CSS for simple feedback. Use Framer Motion only where the page turn benefits from it. Honor reduced motion throughout. |
| `hono` and `@vercel/analytics` | Preserve the current API handler and analytics integration. Keep analytics mounted once. |
| ESLint, `eslint-config-next` and type declarations | Retain the current checks. Keep unrelated version upgrades separate from the visual migration. |

### Proposed additions for implementation

| Package | When to add | Reason |
| --- | --- | --- |
| [`@radix-ui/react-dialog`](https://www.radix-ui.com/primitives/docs/components/dialog) | Runtime, with the first shared modal | Reuse modal focus handling and Escape behavior across the index, mobile menu, gallery and music panel. Supply titles and restore focus to the correct opener. |
| [`@playwright/test`](https://playwright.dev/docs/browsers) | Development, with the first route tests | Exercise real browser navigation, viewport changes, focus and reduced motion. |
| [`@axe-core/playwright`](https://playwright.dev/docs/accessibility-testing) | Development, alongside Playwright | Scan the rendered pages and open dialogs for accessibility issues. Pair scans with manual keyboard checks. |

Start with these three additions across the implementation phases. Use
the existing stack for typography, native scrolling, local state and form
submission. A dedicated page-flip engine, Spotify SDK and global state
library would duplicate work already covered by this design.

### Candidates for later removal

| Candidate | Evidence to check before removal |
| --- | --- |
| `lenis` | Both `SmoothScroll` mounts and their listeners are gone. All routes and fragment links work with native scrolling. |
| `@tailwindcss/postcss` | The installed v4 plugin is unused by the active v3 configuration. Confirm the CSS build still works without it. |
| `@use-gesture/react`, `canvas-confetti`, `howler`, `@types/canvas-confetti` and `@types/howler` | No direct imports were found in the current source. Check dynamic imports and verify the final controls need none of them. |
| `devicon` and external icon stylesheets | Skills uses Devicon class names and the layout loads icon styles from CDNs. Replace those consumers before removing their stylesheets. Check the npm dependency separately. |
| `framer-motion` or `lucide-react` | Keep only the packages actually used by the completed interface. |

Review `public/backsound.mp3`, placeholder SVGs, old theme colors and custom
keyframes separately. Check references in CSS, metadata, generated paths
and external bookmarks before deleting assets. Never remove a file only
because its name looks old.

## 5. Setup commands for the implementation branch

Run from the repository root. Use the existing pnpm workflow. The installed
Next.js version declares [Node.js 20.9 or later](https://nextjs.org/docs/app/getting-started/installation).
The inspection used Node.js 26.2.0 and pnpm 10.33.4.

### Start from a reviewed checkpoint

Save the intended documentation changes separately from unrelated local
files. Record the starting commit and check the working tree before switching
branches. The branch name below is a suggestion.

```bash
git status --short --branch
git rev-parse HEAD
git switch -c feat/digital-folio
node --version
pnpm --version
pnpm install --frozen-lockfile
pnpm list --depth=0
pnpm exec tsc --noEmit --incremental false
pnpm lint
pnpm dev
```

Use [frozen installation](https://pnpm.io/cli/install) to reproduce the lockfile.
Capture the baseline at `http://localhost:3000` on desktop and mobile.
Stop the manual development server before Playwright starts its own.
Review changes to `package.json` and `pnpm-lock.yaml` together after each
package addition.

### Prepare directories as each phase starts

The route folders already exist. Create only the shared directories
needed for the work in progress. Add real files with their consumers.

```bash
mkdir -p src/content src/styles tests/e2e
mkdir -p src/components/folio
mkdir -p src/components/objects public/assets/folio
```

### Add the browser checks

```bash
pnpm add -D @playwright/test @axe-core/playwright
pnpm exec playwright install chromium
```

Set `testDir` to `./tests/e2e` in `playwright.config.ts`. Configure
`webServer.command` as `pnpm dev` and use `http://localhost:3000` for
the server URL and `use.baseURL`. Use a Chromium desktop viewport and
a narrow touch viewport. Keep reports and test results out of Git.
Mock the Web3Forms request for automated success and failure tests.

### Add the shared dialog when its first consumer is ready

```bash
pnpm add @radix-ui/react-dialog
```

### Verify each integrated change

Run browser tests once the config and specs exist. Stop the development
server before running a production build. Use `pnpm start` after a
successful build to inspect the production output locally.

```bash
pnpm exec tsc --noEmit --incremental false
pnpm lint
pnpm exec playwright test
pnpm build
pnpm start
```

For cleanup, search tracked source and configuration for each candidate,
then use `pnpm why` to inspect dependency relationships. For example,
check Lenis after replacing both scroll wrappers.

```bash
git grep -n -E 'SmoothScroll|smoothScroll|lenis|section:active|animate-on-scroll' -- src
pnpm why lenis
```

Only after the last consumer is gone, use `pnpm remove lenis` on the
implementation branch and rerun the checks. Apply the same review to
each other candidate individually.

## 6. Migration order and retirement of old code

Keep the current production deployment available during development.
Use small commits on the implementation branch and review a preview
before merging. Avoid creating parallel `/folio` routes or a permanent
theme switch just to keep the old site accessible.

| Phase | Change | Check before moving on |
| --- | --- | --- |
| **0 · Document** | Review this structure, package list and the two opening layouts in the [design spec](./PORTFOLIO_DESIGN.md). | No application, dependency or asset changes. |
| **1 · Establish the baseline** | Capture the existing six routes, links and assets. Add the first browser tests. Extract content records and introduce scoped folio styles. | Old UI still renders. Project previews and detail views reference the same records. Record existing failures separately. |
| **2 · Switch navigation and Home** | Replace Home's page imports with the opening spread. Move navigation to the shared frame. Add the shared dialog with the index. Remove the splash gate and terminal effects. Detach the scroll system as described below. | All six routes open directly, including the five chapters still using their earlier UI. No blank sections, double headers or hidden links. |
| **3 · Prove the project flow** | Migrate Projects and the ZonaPETIK thesis first. Replace the project modal with the linked case study. Test a wide spread and mobile page. | Both thesis and KKP links survive reload, Back and Forward. Heading focus and reduced motion work. |
| **4 · Migrate the remaining chapters** | Move Journey and Skills to the shared records. Build Interests, Contact and the object controls. Reuse the dialog for the mobile menu, gallery and Spotify. | All five objects work. Gallery state stays local. Spotify stops on close. Contact handles pending, success, retry and failure. |
| **5 · Retire and release** | Resolve outstanding lint findings. Remove unreferenced code, assets and dependencies in isolated commits. Verify the public PDF, metadata and links. Update the README. | Type check, lint, browser tests and production build pass. Review the preview against Section 12 of the design spec before merging. |

### Safely detach the old scrolling behavior

1. Make content visible by default. Check all remaining
   `.animate-on-scroll` elements with the observer disabled. Skip page
   turns and entrance effects when reduced motion is requested.
2. Replace the header's `section:active` listener and hash-only links
   with chapter links and a route-based active indicator. Stop importing
   sibling route files into Home before converting any of those pages
   into async Server Components.
3. Remove `SmoothScroll` from **both** `src/app/layout.tsx` and
   `src/app/page.tsx`. Verify native scrolling and heading offsets.
   Test the old Home fragments `#featured`, `#journey`, `#skills`,
   `#about` and `#contact`. If preserving old inbound links, translate
   those fragments on Home only. Leave project and timeline anchors intact.
4. Retire `src/components/smoothScroll.tsx` and Lenis after the last
   consumer is gone. Check each still-unmigrated route on a fresh load.

### File-by-file decisions

| Existing file or folder | Keep during migration | Retire when verified |
| --- | --- | --- |
| `src/app/layout.tsx` and six `page.tsx` entries | Preserve route ownership. Replace their contents in place. | Old page imports, boot state, inline theme objects and scroll listeners. |
| `src/components/header.tsx` and `footer.tsx` | Carry forward useful menu behavior, approved public links and accessible theme preferences. | Old components after the shared frame covers every route and any retained theme passes contrast checks. |
| `src/components/splashSreen.tsx` and `SpotlightCard.tsx` | Check imports and visual dependencies. | Splash after direct entry works. Remove the spotlight component only after confirming it has no consumers. |
| `src/components/projectModal.tsx` | Extract project data, roles, images and evidence links first. | Old modal after project URLs and the new case study pass navigation tests. |
| `src/components/flashcardImage/` | Keep `flashAbout.tsx`, `flashView.tsx` and `flashJourney.tsx` while their routes still use them. | Remove each after its associated photo presentation is replaced. Retain approved photographs. |
| `src/app/globals.css` and `tailwind.config.ts` | Keep the active Tailwind pipeline and needed utilities. | Remove terminal effects, unused animation rules and outdated colors after checking all six chapters. |

### Recovery and final review

Record the last working commit before each phase. If a change breaks a
route, compare it with that commit and revert the affected migration
commit on the implementation branch. Keep unrelated work intact. If a
release has already gone live, restore the previous working deployment
while investigating. Retain the Git history after removing the old UI.

Before release, inspect desktop, tablet, a 320 CSS pixel viewport and
200% zoom. Verify keyboard-only use, reduced motion, image loading,
color contrast, focus restoration and readable content before hydration.
Check the gallery from a project URL with both query and fragment present.
Confirm that the production build exposes only approved public assets.
