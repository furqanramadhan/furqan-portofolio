# PORTFOLIO_DESIGN.md

## Furqan Ramadhan --- BLUE HOUR: A Personal Digital Journal

**Version:** 1.0\
**Status:** Final design direction / implementation blueprint\
**Date:** 26 December 2026\
**Website:** https://furqanramadhan.xyz/

------------------------------------------------------------------------

## 1. Project Overview

### Purpose

Redesign the existing portfolio into a distinctive personal website that
communicates Furqan Ramadhan's professional identity, presents credible
evidence of technical work, and gives visitors a compelling reason to
explore.

The result should feel like an art-directed digital publication:
contemporary, youthful, editorial, personal, and technically credible.
It must not look like a generic developer template, terminal interface,
K-pop fan page, or replica of another portfolio.

### Concept

**BLUE HOUR --- A Personal Digital Journal**

A digital journal documenting things Furqan has built, explored, and
experienced. The concept combines contemporary Korean editorial
aesthetics, polished youthful photography, and a personal-journal
approach to interests and life outside work.

### Design statement

> A contemporary editorial journal documenting the work, ideas, and
> experiences of a computer science graduate interested in building
> practical software and technology solutions.

### Product goals

1.  Establish a recognizable identity immediately.
2.  Encourage exploration rather than passive scrolling.
3.  Make selected projects the strongest proof of technical ability.
4.  Present professional experience and education clearly.
5.  Reveal personality through photography, music, interests, and
    journal entries.
6.  Make the CV and contact options easy to access.
7.  Remain accessible, responsive, and performant.

------------------------------------------------------------------------

## 2. Audience and Positioning

### Primary audiences

-   Recruiters and hiring managers.
-   Engineering teams and potential collaborators.
-   Clients or organizations evaluating project collaboration.
-   Developers, students, and peers interested in the work.

### Positioning

Present Furqan as a Computer Science graduate with interests and
practical experience across:

-   Software engineering and web application development.
-   Backend systems, REST APIs, and application integration.
-   Data processing and workflow automation.
-   Applied technology and multidisciplinary problem-solving.
-   GIS and geospatial data workflows.

AI can appear as an area of interest or exploration where supported by
actual work. Do not position the owner as an AI specialist without
evidence.

### Working hero copy

**Headline**

> Building software that makes complex workflows simpler.

**Supporting copy**

> I'm Furqan Ramadhan, a Computer Science graduate interested in
> software engineering, data-driven applications, and practical
> technology solutions.

**Primary CTA:** Explore selected work\
**Secondary CTA:** Get in touch\
**Optional utility link:** View résumé

Refine this copy against the latest CV and the projects selected for
publication.

### Content principles

-   Specific beats generic.
-   Demonstrated work beats unsupported claims.
-   Explain the problem and contribution, not only the technology stack.
-   Use measurable outcomes only when verifiable.
-   Distinguish individual contributions from team outcomes.
-   Avoid inflated expertise labels.

------------------------------------------------------------------------

## 3. Visual Direction

### Overall aesthetic

**Contemporary Korean editorial --- not K-pop fan-page design.**

Hearts2Hearts is the chosen mood reference. Use its contemporary,
youthful, polished visual sensibility as inspiration for mood, image
treatment, composition, and editorial rhythm. Do not copy the group's
identity.

**Use:** contemporary editorial photography, clean art direction,
youthful energy, carefully composed image crops, subtle nostalgic or
dreamy undertones, restrained graphic details, generous negative space,
and confident typography.

**Do not use:** group logos, member images, official assets, album
artwork, merchandise, fan-page conventions, pink as the dominant
palette, or unrelated Korean cultural symbols used only as decoration.

Historical Korean architecture and the Joseon/Japanese-occupation visual
direction are explicitly excluded.

### Visual keywords

`Contemporary` · `Editorial` · `Youthful` · `Photographic` · `Calm` ·
`Polished` · `Personal` · `Precise`

### Color system

Use a cool, muted palette with warm paper neutrals. Pink is not a
primary or required accent.

  Token           Suggested value   Role
  --------------- ----------------- -------------------------------------
  Cloud Paper     `#E9EEF0`         Main light background
  Soft White      `#F7F8F6`         Cards and content surfaces
  Powder Blue     `#B9D0DC`         Large visual accents and highlights
  Slate Blue      `#7895A6`         Links, selected states, buttons
  Soft Sage       `#AEBEAD`         Secondary accent
  Muted Butter    `#D9C99D`         Small highlights and labels
  Deep Charcoal   `#222B30`         Main text and dark sections
  Muted Ink       `#65727A`         Secondary text

Guidelines: - Keep backgrounds mostly Cloud Paper or Soft White. - Use
Deep Charcoal for readable body text. - Reserve Slate Blue for
interactive elements and emphasis. - Use Soft Sage and Muted Butter
sparingly. - Verify contrast rather than relying on color appearance
alone. - Do not use all accent colors at equal intensity on one screen.

### Typography

  -----------------------------------------------------------------------
  Role                    Typeface                Use
  ----------------------- ----------------------- -----------------------
  Display                 Instrument Serif        Large editorial
                                                  headlines and selected
                                                  titles

  Interface and body      Manrope                 Navigation, body copy,
                                                  labels, buttons

  Metadata                IBM Plex Mono           Dates, categories,
                                                  project metadata,
                                                  technical labels
  -----------------------------------------------------------------------

Rules: - Use serif display type selectively. - Use Manrope for readable
paragraphs and interface text. - Use monospace only for metadata and
technical annotations. - Establish a consistent scale for H1, H2, H3,
body, caption, and labels. - Avoid tiny low-contrast text.

### Photography

Photography is a major part of the identity.

Use a strong portrait or editorial photograph for the hero, real project
screenshots for case studies, and personal photographs for the journal.
Maintain consistent crop ratios and deliberate art direction. Use subtle
borders, captions, or image metadata only where useful.

Avoid generic stock photos presented as personal experiences, excessive
filters, inconsistent image treatments, and low-resolution screenshots
used as large visuals.

**Hero treatment:** a large editorial photograph with the headline and
introduction arranged beside it or layered carefully over a legible
portion. The portrait does not have to dominate the composition.

------------------------------------------------------------------------

## 4. Experience and Information Architecture

### Primary experience

An editorial website with a personal-journal sensibility, not an
object-based desk simulation. Visitors explore through photography,
typography, curated project previews, and journal entries.

The experience should be distinctive without hiding essential portfolio
information behind unexplained interactions.

### Recommended structure

1.  Landing / Editorial Hero
2.  Selected Work
3.  Expertise
4.  Experience & Education
5.  Personal Journal
6.  Contact

Use compact global navigation linking directly to each section.
Projects, experience, and contact must be reachable without completing
animations or discovering hidden controls.

### Visitor journey

**Attract → Explore → Understand → Trust → Connect**

-   **Attract:** the hero communicates identity and visual character.
-   **Explore:** selected projects create curiosity.
-   **Understand:** case studies explain problem, role, process, and
    outcome.
-   **Trust:** experience, education, skills, and evidence support the
    claims.
-   **Connect:** clear contact options make the next step easy.

The visual experience may prioritize exploration, but professional
information must remain easy to find.

------------------------------------------------------------------------

## 5. Section Specifications

### 5.1 Landing --- Editorial Hero

**Purpose:** establish identity, communicate the value proposition, and
create the first reason to explore.

Required content: - Name: Furqan Ramadhan. - Concise professional
positioning. - One or two lines of supporting introduction. - Primary
CTA to selected work. - Secondary CTA to contact. - Optional résumé
link. - Large editorial photograph.

Layout: - Use an asymmetrical editorial composition. - Give the
photograph substantial visual weight. - Place headline and supporting
text in a clear reading order. - Avoid a crowded hero with many badges,
technology logos, or decorative UI elements. - Include a subtle scroll
cue only if it improves discoverability.

Interaction: - Gentle image reveal or crop transition on entry. -
Underline or color transition on CTA hover. - Small text entrance
transitions; respect reduced-motion preferences.

### 5.2 Selected Work --- Project Showcase

**Purpose:** make real work the strongest evidence of technical ability.

Prioritize a small number of well-documented projects rather than many
shallow cards.

Potential projects to review: - **Climate data processing system:**
Next.js, MongoDB, Hono REST API, Flask, and node-cron. The thesis scope
is data processing and smoothing, not forecasting. - **SignMate:**
Android project associated with Bangkit Academy 2024. - **ZonaPetaIK and
other geospatial/mapping work:** include only after confirming public
presentation rights and the owner's contribution. - Other current
projects from the latest CV or existing portfolio.

Do not assume every project is ready for publication. Confirm
repository, demo availability, ownership, screenshots, and contribution
first.

Each project preview should contain: - Project title. - One-sentence
purpose. - Category and year. - Role or contribution. - A small number
of relevant technologies. - Project image or screenshot. - Link to a
case study, live demo, or repository where available.

Each case study should contain: 1. Overview. 2. Context or problem. 3.
Goals and constraints. 4. Solution and system design. 5. Individual
contribution. 6. Technology and tools. 7. Important implementation
details. 8. Result or current status. 9. Demo, repository, or supporting
media.

Do not fabricate performance metrics, user counts, business outcomes, or
project status. Describe qualitative results honestly.

Interaction: - Image crop or scale transition on hover. - Small metadata
reveal. - Clear clickable area and visible focus state. - Case studies
must remain keyboard navigable.

### 5.3 Expertise --- Technical Capabilities

**Purpose:** summarize technical strengths without creating a wall of
logos.

Suggested categories: - Software Engineering. - Frontend & Web
Development. - Backend & API Development. - Data Processing &
Automation. - GIS & Geospatial Workflows. - Tools and Development
Environment.

Only list technologies supported by projects, coursework, work
experience, or demonstrable practice. Explain briefly what the tools are
used for. Avoid arbitrary skill percentages and progress bars.

### 5.4 Experience & Education

**Purpose:** provide a credible professional timeline.

Preserve relevant education, programs, awards, and experience from the
current portfolio and latest CV. Verify dates, titles, and descriptions
before publishing.

**New experience entry**

**Technical Intern --- Surveying and Mapping**\
September 2026 -- Present\
Kantor Pertanahan Kabupaten Aceh Tengah · Takengon, Indonesia

Draft responsibilities: - Performed spatial parcel digitization and data
processing using AutoCAD. - Supported validation of 50 land ownership
records (Hak Milik) by checking spatial and administrative data
consistency. - Conducted validation of land parcel geometry and area
against supporting land documents. - Used ATR/BPN digital systems,
including SITATA and Dokumen Tekstual, to support spatial and document
data validation. - Assisted in organizing and validating land-related
digital records across multiple villages.

Editorial treatment: - Use a readable timeline or stacked experience
entries. - Display organization, role, location, and dates clearly. -
Keep descriptions concise but specific. - Do not imply responsibility
beyond the work actually performed. - Retain the "50 records" figure
only if it remains accurate and explainable.

### 5.5 Personal Journal --- Beyond the Screen

**Purpose:** show personality through a curated journal, not a generic
"fun facts" section.

The visual approach should resemble a personal photographic journal: -
Selected personal photographs. - Short captions or dated entries. -
Interests such as music, K-pop, matcha, photography, movies, or other
confirmed hobbies. - Occasional notes about places, experiences, or
things being explored.

Content should feel personal but intentional, not like a random image
dump.

Suggested layout: - Asymmetric photo grid or editorial sequence. - One
featured journal entry with a larger image. - Smaller entries with date,
short caption, and optional category. - Optional dedicated journal
detail view.

Music can appear as a personal-interest detail or playlist link. Do not
promise unrestricted Spotify playback. If a player is implemented,
choose a supported integration such as an official Spotify embed or
properly licensed audio source.

### 5.6 Contact --- Let's Connect

**Purpose:** make contact easy and reduce friction.

Required: - Email address. - LinkedIn. - GitHub. - Optional Instagram. -
Contact form if a reliable submission service is configured.

Suggested fields: - Name. - Email. - Inquiry type (optional). - Message.

Form requirements: - Client-side and server-side validation. - Clear
sending, success, and error states. - Appropriate spam protection. - Do
not show success until submission is confirmed. - Provide a direct email
fallback.

------------------------------------------------------------------------

## 6. Interaction and Motion Design

### Motion direction

The selected motion style is **micro-interactions**, not cinematic
background animation.

Use motion to provide feedback, hierarchy, and continuity.

Approved patterns: - Underline reveal on navigation and text links. -
Subtle image crop or scale on project hover. - Small opacity and
vertical transitions when sections enter view. - Button color or
position feedback. - Gentle card elevation or border change. - Active
navigation indicator. - Small transitions between journal entries.

Avoid: - Constantly moving backgrounds. - Large cursor-following
effects. - Excessive parallax. - Scroll-jacking. - Long intro animations
that delay access to content. - Animations that make text difficult to
read.

Suggested starting durations: - Micro hover: 150--220 ms. - Standard
interface transition: 200--300 ms. - Section reveal: 300--450 ms.

Use restrained easing. These values are starting points, not rigid
requirements.

### Accessibility

-   Respect `prefers-reduced-motion`.
-   Support keyboard navigation.
-   Provide visible focus states.
-   Do not rely on hover alone to reveal essential information.
-   Maintain adequate text contrast.
-   Use semantic HTML and accessible form labels.
-   Supply useful alt text for meaningful images and empty alt text for
    decorative images.

------------------------------------------------------------------------

## 7. Responsive Design

Design for desktop and mobile, not merely compress the desktop layout.

**Desktop** - Full editorial composition. - Large photography and
asymmetric layouts. - Compact visible navigation. - Readable line
lengths.

**Tablet** - Reduce columns. - Rebalance image and text proportions. -
Keep project previews distinct.

**Mobile** - Use a single-column reading flow where appropriate. - Keep
the hero photograph prominent without pushing the headline too far
down. - Use compact navigation. - Convert hover interactions into
tap-compatible feedback. - Use comfortable touch targets. - Avoid
horizontal overflow and tiny metadata. - Keep case studies readable
without complex side-by-side layouts.

------------------------------------------------------------------------

## 8. Technical and Performance Requirements

Audit the current framework and implementation before deciding whether
to retain or replace the stack. A visual redesign alone does not justify
a framework migration.

Priorities: - Semantic, maintainable component architecture. - Reusable
design tokens and components. - Responsive image delivery and modern
image formats. - Lazy loading for below-the-fold imagery. - Optimized
font loading and limited font weights. - Minimal JavaScript for
interactions. - Stable layout to avoid cumulative layout shift. -
Metadata, Open Graph previews, and meaningful page titles. - Search
engine crawlability. - Secure contact form handling. - Transparent
analytics configuration, if analytics are needed.

Suggested component groups: - `GlobalHeader` / `Navigation` -
`EditorialHero` - `SectionHeading` - `ProjectCard` -
`ProjectCaseStudy` - `ExpertiseGroup` - `ExperienceTimeline` -
`JournalEntry` / `JournalGrid` - `ContactForm` - `GlobalFooter`

Choose the final stack after reviewing the current repository, hosting,
and integration requirements.

Use Core Web Vitals and accessibility audits as measurable checks. Avoid
unnecessary large video or animation assets. Verify keyboard operation,
responsive behavior, links, images, and form states.

------------------------------------------------------------------------

## 9. Content and Asset Checklist

### Professional

-   Latest CV.
-   Correct education and graduation details.
-   Accurate dates for programs and work experience.
-   Confirmed technical skills.
-   Verified résumé PDF.
-   Correct public contact and social links.

### Projects

-   Final project shortlist.
-   Descriptions and individual contributions.
-   Screenshots or approved product images.
-   Live demo URLs where available.
-   Repository URLs where public.
-   Verified outcomes and metrics, if any.
-   Permission to publish organizational or client work.

### Personal journal

-   Selected personal photographs.
-   Captions or short journal notes.
-   Confirmed interests to include.
-   Instagram or playlist links if desired.
-   Confirmation that each image can be published.

### Visual assets

-   Hero photograph.
-   Consistent project image ratios.
-   Optimized thumbnails.
-   Favicon and social preview image.
-   Font licenses and image usage rights.

------------------------------------------------------------------------

## 10. Preserve, Replace, and Verify

### Preserve from the current portfolio

-   Relevant project information and real project evidence.
-   Accurate education, experience, and achievements.
-   Useful technical details.
-   Personal photographs that fit the new direction.
-   Existing public links and contact information.
-   Strong project-specific content.

### Replace or substantially redesign

-   Terminal-inspired visual identity.
-   Current hero headline and generic introduction.
-   Section hierarchy and visual rhythm.
-   Project presentation where screenshots and explanations are too
    small or shallow.
-   Overuse of monospace typography.
-   Low-contrast metadata.
-   Decorative UI that does not support content or navigation.

Do not discard valuable content simply because its current presentation
is weak.

### Verify before publishing

-   Dates and titles from the latest CV.
-   Project ownership and contribution.
-   Public demo and repository availability.
-   Permission to show internship or organizational material.
-   Accuracy of the 50-record validation figure.
-   Contact details and social links.

------------------------------------------------------------------------

## 11. Non-Goals and Design Guardrails

The website is not: - A Hearts2Hearts fan page. - A K-pop merchandise or
album-themed website. - A replica of Ade Purnama's desk-and-notebook
portfolio. - A Joseon historical setting or Japanese-occupation period
recreation. - A terminal or IDE-themed developer template. - A highly
animated experimental site that hides professional information. - A
collection of unsupported claims or invented metrics.

Do not sacrifice readability, accessibility, performance, or
professional credibility for visual novelty.

------------------------------------------------------------------------

## 12. Acceptance Criteria

The design is ready for implementation review when:

1.  The first screen communicates identity and professional direction.
2.  Contemporary Korean editorial influence is visible without
    resembling a fan page.
3.  The palette is cool and restrained, not pink-dominant.
4.  The hero uses a prominent editorial photograph.
5.  Selected projects are easy to discover and explain real technical
    contributions.
6.  Experience and education are easy to scan.
7.  The Aceh Tengah internship is represented accurately.
8.  Personal interests are presented as a curated journal.
9.  Contact options are obvious and functional.
10. Micro-interactions provide feedback without obstructing navigation.
11. The layout works on mobile, tablet, and desktop.
12. Reduced-motion and keyboard accessibility are respected.
13. No fabricated metrics, unsupported claims, or unlicensed assets are
    used.

------------------------------------------------------------------------

## 13. Final Design Summary

  -----------------------------------------------------------------------
  Dimension                           Decision
  ----------------------------------- -----------------------------------
  Concept                             BLUE HOUR --- A Personal Digital
                                      Journal

  Visual direction                    Contemporary Korean editorial

  Primary reference                   Hearts2Hearts visual mood,
                                      interpreted independently

  Color                               Cool neutrals, powder blue, slate
                                      blue, soft sage, muted butter,
                                      charcoal

  Typography                          Instrument Serif + Manrope + IBM
                                      Plex Mono

  Hero                                Large editorial photograph, concise
                                      positioning, clear CTAs

  Professional sections               Selected Work, Expertise,
                                      Experience & Education, Contact

  Personal section                    Curated photographic journal

  Motion                              Restrained micro-interactions

  Historical Korean architecture      Excluded

  Primary UX goal                     Encourage exploration while keeping
                                      professional evidence accessible

  Core principle                      Distinctive experience, credible
                                      substance, effortless navigation
  -----------------------------------------------------------------------

The portfolio should leave visitors with a clear impression: Furqan is a
technically capable builder with curiosity, a point of view, and real
work worth exploring.
