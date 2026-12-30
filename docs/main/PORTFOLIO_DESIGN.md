# Furqan Ramadhan · THE DIGITAL FOLIO

> A personal space for work, ideas, and everything in between.

**Design specification v1.5** · 30 December 2026 · Revision of the 26 December blueprint

The book format, contemporary editorial direction, five personal objects,
Interests chapter and professional content are approved. The page order,
layouts and working copy below are proposed for review before major UI changes.

Professional details follow Furqan's November 2026 CV and his clarifications
on ZonaPETIK, the thesis implementation and his final GPA. The original
brief supplies the five internship responsibilities. Portfolio-only
entries are labeled separately below.

## 1. Project overview

Open directly to Furqan's book. A visitor can read his name, see what he
builds and open a real project on the first screen. The next few pages explain
his contributions, experience and skills. A camera opens **Interests**,
where visitors can explore Furqan's taste in music and movies alongside
his photography. A separate photo strip opens his **Personal Gallery**.

Use [Ade Purnama's portfolio](https://adepurnama.me/) for one interaction
idea only. Familiar objects can invite exploration. Give Furqan his own
composition, navigation, photography, writing and artwork. Leave out the
cutting mat, cover-opening step and studio desk arrangement.

Combine the fold and paper edges of a bound book with the direct controls
of a tablet. Use a two-page spread on wide screens and one readable page
on mobile. Every chapter has a direct link. Page turns are optional, and
longer details can scroll naturally.

## 2. Audience and positioning

Recruiters and engineering teams should be able to move from a project
screenshot to Furqan's role, implementation and evidence. Collaborators
and clients should find the résumé and contact options on any page.
Peers and returning visitors can go straight to Interests or Personal Gallery.

### Proposed opening copy

**Furqan Ramadhan**

> I'm an Informatics graduate who builds web applications and REST APIs.
> For my thesis on ZonaPETIK, I automated the processing and smoothing
> of climate data from NASA POWER and BMKG.

**Explore projects** leads to selected work. **View experience** opens the
timeline. Keep **Résumé** and **Contact** in the global navigation.

Use the project pages to explain a specific problem Furqan solved and how
he solved it. Use first person for his own contributions and credit the
team for shared work. Reserve AI and machine learning claims for work
Furqan can demonstrate. Lead with backend development and data processing.
Connect his mapping internship to the geospatial work in ZonaPETIK.

## 3. Visual direction

### Camera and Personal Gallery

Use **Camera** as the object name and **Interests** as its visible
destination. The first choice is the **Fujifilm X-T30**, a digital
camera with retro styling. Show the silver-and-black body at a
three-quarter angle with a compact lens, raised viewfinder and top
dials. Follow the [X-T30 manual](https://fujifilm-dsc.com/en/manual/x-t30/about_this_camera/parts/index.html)
for control placement. Let a short denim-blue strap lead the eye to
the **Interests** label.

If an approved X-T30 asset is unavailable, use a **35mm analog film camera**
in the same position. Use an original illustration or a photo
Furqan has permission to use. Neither choice implies ownership or tells
visitors which camera took a particular photo. Keep the **Interests**
link usable even if the image fails to load.

Show **Personal Gallery** as a slim denim-blue photo strip with numbered
frames. Use **Personal Gallery** consistently in labels and controls.
On the opening spread, pair a candid portrait with a screenshot of something
Furqan helped build. Use the same caption style on project figures and
personal photos. **Work 01 · Read case study** opens the project and
**Photo 01 · Personal Gallery** opens the photograph. Keep the frame numbers
beside the images so they stay distinct from the chapter counter.

Use **NewJeans** as a mood reference for contemporary Korean youth culture,
natural light, candid crops, relaxed styling and understated typography.
Let a small digital clock, frame counter and translucent sky-blue tabs
supply the subtle Y2K detail. Keep the rest of the page quiet.

Create original graphics. Exclude official logos, promotional material,
member photos, album art, fandom controls and repeated bunny motifs.
Choose everyday objects and Furqan's own photos for the setting. Keep
the background a plain cool gray. Limit decorative imagery to personal
objects, people and close observations of nature.

### Photo candidates for review

| Opening portrait | Work preview | Interests · Photography |
| --- | --- | --- |
| <img src="../../public/assets/image/selected%20portofolio/personal/personal4.webp" alt="Outdoor portrait with outstretched arms against a blue sky and green hills" width="144"> | <img src="../../public/assets/image/projects/project1.webp" alt="ZonaPETIK dashboard showing Aceh Besar, a rice field and a calendar" width="256"> | <img src="../../public/assets/image/selected%20portofolio/view/view16.webp" alt="Bright green rows of plants fading into mist" width="144"> |
| Keep the sky and the full gesture in the frame. | Show the full dashboard in the case study so readers can inspect the calendar. | Echo the green in a small frame marker on the Interests page. |

These are layout candidates from the repository. Confirm ownership, permission
and captions before publication. Use natural colors and avoid heavy filters.
Keep text on paper. Never imply that a personal photograph documents a
specific project, location or event without confirmation.

### Color system

| Token | Suggested value | Use |
| --- | --- | --- |
| Paper white | `#FAFCFF` | Reading surfaces and text on denim |
| Denim blue | `#2556A3` | Primary accent, binding, links, active tab and primary action |
| Sky blue | `#BDDFFF` | Selected rows and translucent tab backgrounds |
| Deep navy | `#132749` | Headings, body text and labels on light colors |
| Soft gray | `#E9EEF4` | Surround and page edges |
| Slate | `#53647B` | Secondary copy on paper |
| Fresh lime | `#C8F36A` | Selected photo frame marker, with navy text |
| Warm neutral | `#EFE7DB` | Envelope lining or photo backing |

Blue should be the recognizable accent. Keep lime and warm tones local to
objects and avoid a pink-dominant palette. On paper, navy gives about
14.45∶1 contrast, denim 6.95∶1 and slate 5.88∶1. Use navy for captions on
sky blue. Check final colors again after applying transparency and shadows.

### Typography

Keep the original type roles. Use **Manrope** for the name, interface and
body, **Instrument Serif** for an occasional chapter title or interest heading
and **IBM Plex Mono** for dates, frame numbers and the clock. Start body text
at 16 px with 1.5 line height and captions at 14 px. Keep the name legible
at narrow widths and let headings wrap. Avoid terminal styling and long
passages in monospace.

## 4. Proposed information architecture

Give each chapter one number on every device. Reuse the existing App Router
paths so a visitor can bookmark a chapter or open it from a search result.

| Chapter | Direct path | Left page | Right page |
| --- | --- | --- | --- |
| 01 · Home | `/` | Name, introduction, portrait and actions | Featured project with role, screenshot and case study link |
| 02 · Projects | `/projects` | Selected Projects index with role and year | Selected case study, image and evidence links |
| 03 · Experience | `/journey` | Professional Experience timeline | Selected role, Education, Programs & Achievements |
| 04 · Expertise | `/skills` | Technical Skills grouped by task | Example project or experience for the selected skill |
| 05 · Interests | `/about` | Music & K-pop and Movies with short captions | Photography, a featured image and the Personal Gallery button |
| 06 · Contact | `/contact` | Letter addressed to Furqan and direct contact links | Open correspondence form |

### Navigation and direct links

- **Interests** is the navigation label, chapter title and page heading.
  Name the component `InterestsPage` in `src/app/about/page.tsx`. Keep
  `/about` for existing bookmarks. Both the camera and the navigation
  link use that path.
- **Index** lists all chapters plus **Education** (`/journey#education`)
  and **Programs & Achievements** (`/journey#programs`). Expand the
  target before positioning its heading below the header. Apply the
  same behavior on a direct visit, reload and browser history change.
- **Projects** uses `?project=` for the selected case study and a fragment
  for the section. For `/projects?project=zonapetik#thesis`, select
  ZonaPETIK first, reveal the thesis, then focus its visible heading.
  Preserve both parts through refresh, Back and Forward. Apply the same
  behavior to `#kkp`.
- **Résumé** opens the proposed public PDF at `/resume.pdf` directly.
  Use that URL for every résumé link. Keep the six chapters unchanged.
- **Contact** and **Letter** both open the form at `/contact`.
- **Personal Gallery** opens a lightbox on the current page. Keep the
  open state and selected photo in local component state only. Preserve
  the path, query, fragment, scroll position and browser history.

### Desktop opening spread

```text
Index   Home   Projects   Experience   Expertise   Interests   Résumé   Contact

       ┌────────────────────────────┬────────────────────────────┐
       │ Furqan Ramadhan            │ Selected Projects          │
       │                            │                            │
       │ Portrait     Introduction  │ Featured screenshot        │
       │              and role      │                            │
       │                            │ ZonaPETIK · Thesis         │
       │ Explore projects           │ Work 01 · Read case study  │
       │ View experience            │                            │
       └────────────────────────────┴────────────────────────────┘
       Your local time   Interests   Personal Gallery   Spotify   Contact
                       01 / 06    Next · Projects →
```

The book occupies most of the width. A narrow center fold and layered
paper edges suggest depth. Keep text clear of the fold. Align the portrait
and screenshot on one baseline with denim frame labels. Place five objects
along the lower edge. In reading order, the clock, camera, photo strip,
AirPods and letter sit above the destination labels shown here. Keep the
camera and photo strip separate so each has a clear click target.

### Mobile opening page

```text
Index                 Résumé    Contact
01 / 06               Your local time

Furqan Ramadhan
Professional introduction
Explore projects     View experience

Portrait and featured project preview
Read case study

Objects               Next · Projects →
```

Lead with the name and project action. Below them, stack the portrait
and preview in reading order. **Index** lists every chapter and the two
timeline shortcuts. Keep the clock visible outside the menu. **Objects** opens
a touch menu with the camera, photo strip, AirPods and letter labeled
**Interests**, **Personal Gallery**, **Spotify** and **Contact** respectively.
Label **Previous** and **Next** with destination names. Omit a direction
when there is no page in that direction.

## 5. Chapter content

### 5.1 Home

Show the introduction immediately. Give one project enough room for a
recognizable screenshot, its purpose, Furqan's role and a case study link.
Use the same project record here and in Projects so the two descriptions
stay consistent. Lead with **ZonaPETIK**. Pair the dashboard in Section 3
with the thesis results. **Read case study** opens the thesis section.

> **ZonaPETIK · Automated Climate Data Processing and Smoothing**
>
> I processed **90,936** NASA POWER records and turned **7,876** raw BMKG
> records into **7,565** cleaned records.

### 5.2 Selected Projects

#### Featured case study · ZonaPETIK

**Platform** — ZonaPETIK, a climate and agricultural data platform at
TDMRC, Syiah Kuala University.

**English case study title** — Automated Climate Data Processing and Smoothing

**Original thesis title** — Otomasi Sistem Pemrosesan Data Iklim Menggunakan Metode Smoothing (Studi Kasus: Kabupaten Aceh Besar)

Use one project with two directly linked sections. Lead with the thesis
on desktop and mobile. Give the KKP contribution a shorter section below
it. The two implementations shared core tools and served different purposes.

##### Thesis · Automated Climate Data Processing and Smoothing

Open `/projects?project=zonapetik#thesis` with the two data sources and
their results. Put the record counts beside the dashboard on desktop
and directly below the thesis heading on mobile.

> I used Hono for the thesis REST API and node-cron to schedule climate
> data processing. I automated preprocessing and smoothing for climate
> time series in Kabupaten Aceh Besar.

| Dataset | Result of the thesis work |
| --- | --- |
| NASA POWER | Processed **90,936** climate records. |
| BMKG | Transformed **7,876** raw records into **7,565** cleaned records. |

Keep the two sources distinct. Show the before-and-after counts for BMKG
only. Describe the volume processed without inferring forecast accuracy,
reasons for record removal or agricultural impact.

##### KKP · GeoJSON for Indeks Ketahanan Pangan

**July 2025 – January 2026** · `/projects?project=zonapetik#kkp`

> I prepared GeoJSON for the Indeks Ketahanan Pangan (Food Security
> Index) using preprocessed rice production data for each kabupaten
> (regency).

Limit the KKP contribution to producing that GeoJSON output. Avoid
crediting Furqan with calculating the index, building the entire dashboard
or deploying the platform as part of KKP.

##### Platform implementation

Group technologies by responsibility. Describe the thesis and KKP
outputs separately even where they share tools.

| Responsibility | Technology | Scope |
| --- | --- | --- |
| Frontend | Next.js | ZonaPETIK dashboard |
| Database | MongoDB | Platform data storage and integration |
| Backend and APIs | Flask | Platform REST APIs integrated with the frontend and database |
| Backend and APIs | Hono | REST API for the climate data thesis |
| Automation | node-cron | Scheduled climate data processing for the thesis |
| Deployment | Linux VPS, SSH, domain setup, Nginx, Tailscale and Vercel | Platform configuration and deployment |

Describe Flask and Hono separately. Avoid implying a single backend
service, a particular request flow between them or a specific schedule
unless Furqan confirms those details.

Link to the [ZonaPETIK dashboard](https://zonapetik.site/). The landing
page loaded during review. Verify the data and interactive features before
making broader availability claims.

#### Other selected projects

- **[SignMate](https://github.com/furqanramadhan/SignMate-C241-PS262) · Mobile Developer · 2024** — Furqan contributed to a Kotlin
  Android app for learning sign language as part of the Bangkit Academy
  capstone. Identify the features he owned before describing the team's
  camera, machine learning or cloud work as his.
- **[CapyType](https://github.com/EKIZAMANI/CapyDEV_final_project) · Backend Developer · 2023** — Furqan implemented authentication,
  typing result storage and a leaderboard based on words per minute,
  characters per minute and accuracy using Laravel and MySQL.

#### Project presentation

Each preview needs a title, purpose, category, year, role, relevant tools and
a legible image. Link to the case study, demo or public repository where
available. Omit unavailable destinations.

Each case study should answer four questions.

1. **What problem did the project address?** Give the context, goals and constraints.
2. **What did Furqan implement?** Separate individual work from team decisions.
3. **How did it work?** Show the system design, tools and one implementation detail alongside a figure.
4. **What happened?** State the verified result or current status and link to evidence. Use numbers only when supported.

### 5.3 Professional Experience, Education and Achievements

Put the latest role first. Keep organization, role, location and dates
visible when an entry is collapsed. Let readers expand responsibilities
in place or select an entry for the facing page.

#### Technical Intern – Surveying and Mapping

**September 2026 – Present**

**Kantor Pertanahan Kabupaten Aceh Tengah** · Takengon, Indonesia

- Performed spatial parcel digitization and data processing using AutoCAD.
- Supported validation of 50 land ownership records (Hak Milik) by checking spatial and administrative data consistency.
- Conducted validation of land parcel geometry and area against supporting land documents.
- Used ATR/BPN digital systems, including SITATA and Dokumen Tekstual, to support spatial and document data validation.
- Assisted in organizing and validating land-related digital records across multiple villages.

Use “Present” only while the internship is active. When it ends, replace
it with the confirmed end month and year in the timeline and public CV.
Keep the September 2026 start date.

Keep these five responsibilities as supplied. Do not publish land records,
identifiers, internal screenshots or parcel documents as supporting images.

#### Software Project Laboratory Assistant

**January 2025 – June 2025**

**Department of Informatics, Syiah Kuala University** · Banda Aceh, Aceh

- Mentored 30+ students in backend development using Node.js, Django and TypeScript.
- Guided students through REST API implementation, database operations and frontend integration.
- Reviewed implementation decisions and helped students debug their applications.

#### Education

**Bachelor of Informatics · Syiah Kuala University**

July 2021 – July 2026 · GPA 3.73/4.00

Use “Informatics graduate” throughout the portfolio. Keep the confirmed
final GPA in the education entry. Retain the **Pertukaran Mahasiswa
Merdeka** exchange at ITENAS in Bandung from [Journey](../../src/app/journey/page.tsx).
It appears only in the existing portfolio. Check its dates separately.

#### Programs & Achievements

- **AI-SE Winter School 2025** at the University of Doha for Science and Technology (UDST), Qatar.
- **TDMRC podcast guest speaker** sharing insights from the 2025 winter school. Keep this distinct from participation at the school.
- **Bangkit Academy 2024** in the Mobile Development Program. Link to SignMate.
- **SOLID Principles** certificate of completion from Dicoding in 2024.

### 5.4 Technical Skills and Expertise

Group skills by the work they support. Keep the supporting example on the
facing page and link to its project or role. Omit proficiency bars.

- **Software engineering and web development** — Connect Next.js and
  React to frontend integration, and Kotlin to SignMate.
- **Backend and APIs** — Link Flask to the ZonaPETIK platform and Hono
  to the thesis REST API. Use CapyType for Laravel and MySQL, and the
  laboratory assistant role for Node.js, Django and TypeScript.
- **Data processing and automation** — Link to the ZonaPETIK thesis for
  node-cron scheduling, NASA POWER processing, BMKG cleaning and smoothing.
- **GIS and geospatial workflows** — Link to the KKP GeoJSON output
  based on rice production by kabupaten. Separately show AutoCAD parcel
  digitization and validation during the internship.
- **Deployment and tools** — Explain the Linux VPS and Vercel work.
  List Git, GitHub, Docker and Postman as supporting tools without
  assigning them to a project unless confirmed.

### 5.5 Interests

The **Camera** and the **Interests** navigation link both open
`/about` at the chapter heading. Show the three interests together
before a visitor chooses a photo or playlist. Keep the existing path so
bookmarks continue to work.

On desktop, pair two short features on the left with one of Furqan's
photographs on the right. On mobile, stack the features in the same
reading order. Use short captions in Furqan's voice.

1. **Music & K-pop** — Share Furqan's music taste, including his interest
   in K-pop and other genres. Once the playlist is confirmed, **Listen
   on Spotify** opens the same music panel as the AirPods.
2. **Movies** — Showcase films Furqan enjoys, with selected titles and
   short personal reflections when available. Keep the category general
   until Furqan chooses the films and supplies any commentary.
3. **Photography** — Pair an everyday scene with Furqan's line “I also
   love taking photos of things around me.” **Personal Gallery**
   opens the photo collection at the featured image.

Keep the chapter useful on its own. A visitor can read it without
starting music or opening the gallery. Add other interests only when
Furqan supplies them. Use dates, locations and a personal Instagram
link only when confirmed.

### 5.6 Contact

**Contact** and the envelope open the same form at `/contact`. Address the
letter to **Furqan Ramadhan**. Keep [email](mailto:furqan2682@gmail.com),
[LinkedIn](https://www.linkedin.com/in/furqan-ramadhan-a86808179) and
[GitHub](https://github.com/furqanramadhan) visible alongside it.

| Field in order | Input and behavior |
| --- | --- |
| Your Name | Required text with name autocomplete |
| Your Email | Required email with email autocomplete |
| Inquiry Option | Required select with a neutral prompt. Suggested options are Employment, Collaboration and Other. |
| Additional details (optional) | Short supplementary text |
| Message | Required multiline text |

Submit directly to Web3Forms with `POST https://api.web3forms.com/submit`.
This is the existing form's only submission endpoint. The portfolio's
Hono API exposes `GET /api/hello` for testing and has no contact handler.

Validate on the client and at the receiving service. Provide spam protection,
inline errors and an accessible submission status. Disable duplicate sends
while pending. Confirm success only after the service accepts the submission.
On failure, preserve the draft, offer retry and keep the direct email link
available. Do not require an animation to finish before typing.

## 6. Interactive objects and motion

### Five required interactions

Use visible labels and recognizable, original artwork. Use links for
destinations and buttons for actions. Every object must work by touch,
mouse and keyboard.

| Object | Activation | Return or fallback |
| --- | --- | --- |
| Letter · Contact | Open the envelope and reveal the form at `/contact`. | The global Contact link reaches the same form. Direct email stays visible. |
| Digital Clock · Your local time | Use the visitor's device time zone. Show hours and minutes. Activate to reveal the date and zone. | Activate again or dismiss to collapse. Update once a minute without repeated screen reader announcements. |
| Camera · Interests | Open `/about` and focus the Interests heading. Show music, movies and photography together. | The Interests link reaches the same page. Back restores the previous chapter. |
| Personal Gallery | Open the selected photo in a lightbox with a caption, position, Previous and Next. | Close or Escape returns focus to the trigger. Keep the current chapter and photo order intact. |
| AirPods · Spotify | Open the confirmed playlist link or a user-initiated embed in the music panel. | Keep a direct Spotify link if embedding fails. Disable autoplay. Unmount the embed on close or navigation to stop playback. |

Until Furqan confirms the Spotify URL, show a brief unavailable state
in the panel. Omit the embed and playlist links. Never substitute a
sample playlist. Check the real URL before launch.

### Personal Gallery behavior

- Opening, browsing and closing photos do not write to the URL or create
  history entries. Individual photo selections have no shareable URL.
- Refresh loads the current chapter with the lightbox closed. Back and
  Forward navigate the existing page history. Close the lightbox on
  navigation and clear the selection.
- Support visible Previous, Next and Close buttons, Left and Right Arrow
  keys, and Escape. Keep focus in the open dialog. On dismissal, return
  focus to the opener or to **Objects** if its mobile menu has closed.

### Feedback and accessibility

- Use a 150–220 ms underline, lift or focus change on a control. Move the
  selected chapter indicator as the route changes.
- On camera hover or keyboard focus, highlight the **Interests** label
  and bring a small focus frame into view. Activation opens the chapter
  immediately, without a flash, shutter sound or device camera access.
- Use 200–300 ms for the envelope flap and gallery transitions.
  A page turn can take 300–450 ms. Skip intervening pages
  when the visitor jumps directly to a chapter.
- Under `prefers-reduced-motion: reduce`, replace page turns, object
  movement and animated navigation with immediate state changes.
- Keep native scrolling. Avoid scroll-jacking, large parallax effects,
  constant movement, entry sequences and background audio.
- Mark the current chapter with `aria-current="page"` and a visible label
  or underline. Keep focus visible and follow the reading order. Announce
  route changes through the chapter title and heading.
- Provide named dialogs, move focus inside on open, contain focus while
  modal and restore it on dismissal. Support Escape, visible Close buttons
  and meaningful image descriptions. Decorative duplicates get empty alt text.

## 7. Responsive behavior

- **Desktop** uses a spread while both pages can fit readable text, a
  useful project image and controls. Keep page turns available at each
  outer edge through labeled buttons.
- **Tablet** switches to the single-page layout when the fold would
  squeeze either page. Keep the current chapter, selected item and form
  values through rotation or resizing.
- **Mobile** uses one page at a time. Show summaries before details and
  allow normal vertical scrolling for case studies, timelines and forms.
  Offer a visible way back to the list. Keep controls at least 44 × 44 CSS
  pixels and clear of the software keyboard. Swiping is always optional.

Use one reading order across devices. Avoid fixed-height clipping, nested
scroll regions and horizontal page overflow. Never shrink a desktop
spread to fit a phone.

## 8. Implementation and reuse

Keep Next.js App Router, React, TypeScript, Tailwind CSS and the existing
deployment setup. The current [package manifest](../../package.json)
declares Next.js 16. The redesign requires no framework migration.

| Existing source | Preserve | Adapt during implementation |
| --- | --- | --- |
| [Home](../../src/app/page.tsx), [layout](../../src/app/layout.tsx) and [header](../../src/components/header.tsx) | Route structure, mobile menu behavior and theme preference handling | Share a folio layout across routes. Replace the splash screen, simulated terminal, typing loop and long stack of imported pages with the opening spread. |
| [SmoothScroll](../../src/components/smoothScroll.tsx) | The idea of an active navigation indicator | Derive it from the route. Remove duplicated scroll handling from Home and the root layout. Content should render without waiting for scroll observers. |
| [Projects](../../src/app/projects/page.tsx) and [ProjectModal](../../src/components/projectModal.tsx) | Project records, screenshot paths, code and demo links | Separate data from presentation. Use a linked index and a readable detail view with keyboard access. |
| [Skills](../../src/app/skills/page.tsx) and [Journey](../../src/app/journey/page.tsx) | Tool inventory, roles, programs and associated photos | Connect skills to examples. Replace drag-dependent browsing with selectable timeline entries and direct anchors. |
| [Interests route](../../src/app/about/page.tsx) and [photo components](../../src/components/flashcardImage) | Existing `/about` path, responsive images and photo collections | Rename the page component to `InterestsPage`. Link the camera to the page. Use a separate button and local state for Personal Gallery. |
| [Contact](../../src/app/contact/page.tsx), [footer](../../src/components/footer.tsx) and [portfolio API](../../src/app/api/%5B%5B...route%5D%5D/route.ts) | Existing contact links, direct Web3Forms submission and response handling | Add Inquiry Option and Additional details (optional). Verify validation and delivery through Web3Forms. Keep the portfolio's Hono test route separate. |

Render headings, navigation and chapter content in the initial HTML.
Use client-side state for the clock, forms, gallery and other controls.
Prefer CSS and existing motion utilities for page feedback. Load the
opening image first, reserve media dimensions, serve responsive images
and defer other chapters' media and Spotify until needed. Limit font
weights and keep third-party scripts out of the critical reading path.

Set page titles, canonical URLs, Open Graph previews and structured data
from the same verified content. Retain a saved theme preference only with
a legible equivalent for each surface, focus state and interactive object.
Paper white is the reference treatment for the proposed layouts.

## 9. Content and asset checks before launch

### Public résumé

The November 2026 CV is a content source. Furqan wants a separate
public PDF. The original opens without signing in, so keep its URL
out of the portfolio and preserve the original file.

- [x] Prepare a separate, searchable PDF for review at
  `output/pdf/Furqan-Ramadhan-Public-CV.pdf`. Remove the phone number,
  transcript label, PDF link annotation and destination. Retain the
  degree, GPA and professional contact links.
- [x] Verify the rendered page, text, embedded links and metadata. The
  local draft preserves the other nine link destinations.
- [x] Lead the ZonaPETIK entry with the thesis record counts and
  describe the KKP GeoJSON output separately.
- [ ] Check access to the remaining links before publication, including
  both certificates.
- [ ] Once the public version is approved, copy it to `public/resume.pdf`.
  Replace the obsolete Drive link and use `/resume.pdf` for every
  **Résumé** action. Check that it opens directly while signed out on
  mobile and desktop. Keep the draft outside the published site until then.

### Professional details

- [x] Verify the degree, final GPA, laboratory assistant role, internship,
  project record counts and certificates against the supplied CV.
- [ ] Apply graduate wording in Home, Interests, Journey and metadata.
  Update both the GPA value and its tag in Journey to the confirmed
  3.73/4.00. Check availability and internship status at launch.
- [ ] Align the README, canonical URL and social metadata with
  [furqanramadhan.xyz](https://furqanramadhan.xyz). The CV and app
  metadata agree, and the site loaded during review.
- [ ] Reconcile the project descriptions with Section 5.2, confirm
  publication rights for the screenshots and retest public links.
- [ ] The email, GitHub and LinkedIn destinations match the CV. Test the
  five contact fields and verify that a submission reaches Furqan.

### Personal details and media

- [ ] Confirm whether the Instagram URL in Contact belongs to the personal
  account Furqan wants to share. Obtain the exact public Spotify playlist
  URL and test access while signed out.
- [ ] Approve short captions for Music & K-pop, Movies and Photography.
  Keep the Interests chapter and the gallery accessible independently.
- [ ] Build Personal Gallery from a curated list of approved files with
  rights, captions and alt text. The repository contains `personal1.webp`
  through `personal10.webp`. Remove the generated eleventh path and never
  request `personal11.webp`. Review the 29 `view` images individually.
- [ ] Source an approved X-T30 asset or use the 35mm analog fallback.
  Prepare the letter, digital clock, Personal Gallery strip and AirPods.
  Check legibility at mobile sizes. Verify font usage rights, the favicon
  and the social preview.

## 10. Review sequence

1. Review the chapter map, desktop spread, mobile page and photo
   candidates in Sections 3 and 4 before changing the website.
2. Prototype Home and one project detail using the existing routes. Check
   direct access, reading order, page-turn feedback and reduced motion.
3. Apply the reviewed layout to the remaining chapters, connect all five
   objects and verify professional and personal materials.
4. Run the checks below against the finished interface before launch.

## 11. Design guardrails

Keep the professional path visible even when every object is untouched.
A visitor should never have to solve a puzzle, wait through an intro,
hear audio, drag a page or browse a gallery to evaluate Furqan's work.
Every personal detail must come from Furqan or material he has approved.

## 12. Acceptance criteria

- [ ] A first-time visitor can identify Furqan's professional focus and
  open a selected project from the opening page.
- [ ] Each chapter loads directly. Check `/journey#education` and
  `/journey#programs` with the header visible. Verify the selected
  project and section survive reload, Back and Forward at
  `/projects?project=zonapetik#thesis` and `/projects?project=zonapetik#kkp`.
- [ ] Every résumé action opens the same public PDF. Letter and Contact
  open the same form. Verify one submission goes directly to Web3Forms.
- [ ] Project pages explain individual contributions. Experience includes
  the supplied internship, all five responsibilities and the verified
  professional, academic and program history.
- [ ] The ZonaPETIK preview opens the thesis first. The NASA POWER and
  BMKG counts appear under the thesis. The KKP link opens the GeoJSON
  description for the Food Security Index.
- [ ] All five objects work by pointer, keyboard and touch. Verify the
  clock uses the visitor's time zone and stays visible on mobile.
  Verify embedded Spotify playback starts only on request and stops
  on panel close or navigation.
- [ ] The camera opens Interests. Personal Gallery opens the lightbox
  directly. On desktop and mobile, verify the URL stays unchanged while
  browsing photos, Escape restores focus and refresh closes the lightbox.
- [ ] The form has all five labels in order. Test invalid input, pending,
  failure, retry and confirmed success. Verify the direct email fallback.
- [ ] Check wide desktop, tablet in both orientations, a 320 CSS pixel
  mobile viewport and 200% zoom. No content is clipped or hidden by
  controls. Verify focus order, contrast, reduced motion and screen
  reader labels.
- [ ] Check image paths, public links, social previews, accessibility and
  Core Web Vitals. A slow image or blocked embed must leave navigation
  and text usable.
- [ ] The final review confirms an original blue editorial folio, authentic
  photos and captions, and evidence for every professional claim.

## 13. Final design principle

**THE DIGITAL FOLIO — A personal space for work, ideas, and everything in between.**
