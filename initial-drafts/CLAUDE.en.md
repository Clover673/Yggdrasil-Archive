# Yggdrasil Archive

## Functional and Technical Specification

| | |
|---|---|
| **Version** | 1.0 (draft for review) |
| **Status** | Under definition |
| **Languages** | English (this document · `CLAUDE.en.md`) · Français : `CLAUDE.fr.md` |
| **Audience** | Development team and AI coding agents (Claude Code) |

> **Using this with Claude Code**: copy this file to `CLAUDE.md` at the repository root. Claude Code reads it at the start of every session. To proceed step by step: "Implement Phase 1, module by module, checking off items as you go."

## Table of contents

1. [Vision and principles](#1-vision-and-principles)
2. [Content policy](#2-content-policy)
3. [Classification system (fandoms and tags)](#3-classification-system-fandoms-and-tags)
4. [Working rules for coding agents](#4-working-rules-for-coding-agents)
5. [Architecture, stack and controlled costs](#5-architecture-stack-and-controlled-costs)
6. [Cross-cutting requirements](#6-cross-cutting-requirements)
7. [Roadmap and features](#7-roadmap-and-features)
8. [Technical decision log](#8-technical-decision-log)
9. [Global acceptance criteria](#9-global-acceptance-criteria)
10. [Appendix: glossary](#10-appendix-glossary)

---

## 1. Vision and principles

**Yggdrasil Archive** is a fanfiction platform dedicated to stories of **plot, worldbuilding and power systems**: AUs, crossovers, fusion fics and what ifs. Romance is welcome as a subplot, never as the core of the story. It covers everything fanfiction.net does, fixes its flaws (dated interface, bots, weak security, intrusive ads, archaic messaging) and avoids the tag overload of AO3.

Guiding principles:

1. **Relevance**: closed classification vocabulary, capped crossovers, no free-form tags.
2. **Security and privacy by design**: identity/pseudonym separation, closed editor, zero-knowledge by default.
3. **Native accessibility**: dark mode, adapted fonts, simplified display, screen readers, braille, DAISY.
4. **Proactive moderation**: blocking tools, prioritized report triage, an active team.
5. **No intrusive commercial friction**: no ads inside chapters, strictly cosmetic subscription.

---

## 2. Content policy

### 2.1 Accepted content

Yggdrasil Archive hosts stories whose **core plot is not romance**. People come here for plot, worldbuilding and power systems, in particular:

- **AUs** (alternate universes);
- **crossovers** (see section 3.2);
- **fusion fics**;
- **what ifs** (alternate history and canon divergences).

### 2.2 Prohibited content

| Category | Description |
|---|---|
| **NSFW** | Sexually explicit or pornographic content in any form (text, cover, image, profile). |
| **Lemons** | Sexual or erotic scenes, explicit or suggestive. |
| **Romance-centered fics** | Stories whose **core plot** is a romance, regardless of the characters' orientation or the subgenre (slash, femslash, het, romance-premise AUs such as coffee shop AUs, etc.). The "Romance" genre and couple tags ("A/B") do not exist on the site. |
| **Ship wars** | Aggressive promotion, bashing or confrontational comparison of ships in comments, forums, public messages and author notes. |
| **Individual monetization** | Any link or call for personal funding (Patreon, Ko-fi, PayPal, Tipeee, online shops, paid commissions) in chapters, author notes, summaries or profiles. Fanfiction is strictly part of a free-gift culture. |
| **Commercialization of derivative works (*Filing off the serial numbers*)** | Any attempt to remove a fanfiction in order to republish it commercially (self-publishing, Amazon KDP, bookstores) or to use the platform as a promotional springboard toward a paid version. Any violation results in immediate removal of the work and a permanent ban of the account. |
| **Quests and vote-driven stories** | Interactive stories whose plot depends on reader votes or bids between chapters. The author must provide a built narrative structure. |

### 2.3 Tolerance zones

- **Canon or non-canon** romances may be developed and dramatized as a **subplot**, for main and secondary characters alike, **provided the core of the story remains plot, worldbuilding or power systems**.
- **Moderation criterion** (removal test): if the romantic thread is removed, the main plot must still stand. The rule applies **identically regardless of the characters' orientation**.
- Romantic scenes (confessions, kisses, life as a couple) are accepted; **sexual** scenes remain prohibited (section 2.2).
- **Non-romantic** relationships (friendship, family, rivalry, found family) are accepted and encouraged.
- **Violence** is allowed according to the rating and content warnings (section 3.4).
- Cosmetic subscriptions and donations **to the platform itself** (section 7, Phase 4) are not the prohibited individual monetization.

### 2.4 Enforcement

- [ ] **Strictly limited automatic publication check** covering only: (1) any **sexually explicit (NSFW)** content in texts, summaries, author notes and images; (2) **explicit couple mentions** ("A/B", "A x B") in metadata and summaries. High confidence: publication blocked with an explanation. Medium confidence: routed to a human review queue. Authors can appeal.
- [ ] **"Non-romantic main plot" rule** (removal test, section 2.3): assessed **exclusively by human moderation, on report**, and never through automatic blocking, to avoid false positives on stories of strong friendship or found family.
- [ ] **Dedicated report categories**: "Prohibited content (NSFW / romance-centered fic)", "Ship war", "Monetization or commercialization" and "Vote-driven story".
- [ ] **Comment and forum rule**: pressure on an author to adopt a relationship and ship bashing are removed and sanctionable.
- [ ] **Graduated sanctions**: warning, removal, temporary suspension, ban, with an appeal procedure.
- [ ] **Moderation guide** documented in `docs/moderation-guidelines.md`, with edge-case examples (definition of "core plot" and the removal test).
- [ ] **Technical consequences**: no "Romance" genre, no couple tags, no rating level allowing sexual content (the 16+ level is strictly free of sexual content). The "Romantic subplot" warning (section 3.4) lets readers filter such stories.

---

## 3. Classification system (fandoms and tags)

### 3.1 Principles

- The system works like **folders of smart, pre-sorted bricks**: light, logical, intuitive.
- The **vocabulary is closed**. Users **never create free-form tags**: they choose among the fandoms, characters and tags provided by the site.
- A **box** (folder) groups **bricks** (fandoms or tags) under rules: single or multiple choice, cap, exclusions, implications.
- Users can **suggest** a missing brick through a form; only moderators create it.
- Interface: collapsible folder navigation **and** instant search, fully usable with keyboard and screen reader.

### 3.2 Parent and child fandoms

**Definition of a crossover:**

> **A crossover is a fanfiction involving two or more fandoms from different universes. Works that combine several iterations or licenses of the same universe (e.g., Batman and Arrow from DC Comics) are not counted as such.**

Every fandom belongs to a tree:

- **Root fandom** (or "parent fandom"): represents a **universe**.
- **Sub-fandom** (or "child fandom"): an installment, game, season, adaptation or license belonging to the same universe.

| Root | Sub-fandoms (examples) |
|---|---|
| Xenoblade Chronicles | Xenoblade Chronicles 1, 2, 3, X |
| DC Comics | Batman, Superman, Arrow, The Flash, Justice League, etc. |
| Dragon Ball | Dragon Ball Z, Dragon Ball Super, etc. |
| RWBY | (none) |

#### Normalization rules

When a work is saved, the fandom selection is **normalized**:

1. **R1.** Group the selected fandoms by root.
2. **R2.** If a group contains **at least two distinct bricks** (two sub-fandoms, or the root and one of its sub-fandoms), it is **replaced by the root**.
3. **R3.** If a group contains **a single brick**, it is **kept as is** (sub-fandom or root).
4. **R4.** The work is a **crossover** if and only if the result contains **at least two distinct roots**. The "Crossover" tag is assigned automatically.
5. **R5.** After normalization, a work has **at most 1 to 4 root fandoms** (2 to 3 recommended in the interface). Beyond that, input is rejected with a clear message. **No "Multi-Crossover" tag** or equivalent may circumvent this limit.
6. **R6.** The interface **informs** the author of the normalization ("Xenoblade Chronicles 1 and 2 were grouped under Xenoblade Chronicles").
7. **R7. Search**: choosing a root returns all works of its sub-fandoms; choosing a sub-fandom returns works carrying it, plus works whose author declared it before grouping (kept in the database but not displayed).
8. **R8. Characters**: each character is attached to its most precise sub-fandom; pickers and filters display them **grouped by fandom**.
9. **R9. Character cap**: a work declares **at most 4 to 6 main characters** (hard cap: 6; 4 suggested by the interface), following the FanFiction.net model, to avoid polluting the search index.

#### Mandatory test cases

| Author's selection | Displayed fandoms | Crossover? |
|---|---|---|
| Xenoblade Chronicles 2 + Dragon Ball | Xenoblade Chronicles 2 × Dragon Ball | Yes |
| Xenoblade Chronicles 2 + Xenoblade Chronicles 3 | Xenoblade Chronicles | No |
| Xenoblade Chronicles 1 + 2 + RWBY | Xenoblade Chronicles × RWBY | Yes |
| Xenoblade Chronicles + Xenoblade Chronicles 2 | Xenoblade Chronicles | No |
| Xenoblade Chronicles 2 alone | Xenoblade Chronicles 2 | No |
| Batman + Arrow | DC Comics | No |
| Batman + Arrow + Star Wars | DC Comics × Star Wars | Yes |
| Five different roots | Rejected (maximum 4) | N/A |

#### Data model (excerpt)

```sql
CREATE TABLE fandom (
  id         BIGSERIAL PRIMARY KEY,
  slug       TEXT   NOT NULL UNIQUE,
  name       JSONB  NOT NULL,                       -- {"fr": "...", "en": "..."}
  parent_id  BIGINT REFERENCES fandom(id),
  root_id    BIGINT NOT NULL REFERENCES fandom(id), -- equals id for a root
  path       LTREE  NOT NULL,
  status     TEXT   NOT NULL DEFAULT 'active'
);

CREATE TABLE work_fandom (
  work_id    BIGINT NOT NULL,
  fandom_id  BIGINT NOT NULL REFERENCES fandom(id),
  kind       TEXT   NOT NULL CHECK (kind IN ('declared', 'displayed')),
  PRIMARY KEY (work_id, fandom_id, kind)
);
```

```text
normalize(selection):
    groups    = group_by(selection, node -> node.root)
    displayed = []
    for root, nodes in groups:
        distinct = unique(nodes)
        displayed.add(distinct[0] if len(distinct) == 1 else root)
    assert 1 <= len(displayed) <= 4
    is_crossover = len(displayed) >= 2
```

Validation happens in the **API and in the database** (constraint or trigger), never only in the UI.

### 3.3 Tree management

- [ ] Creating, merging, moving and archiving fandoms is restricted to moderators, with an audit log.
- [ ] Maximum depth of 3 levels (root, sub-fandom, optional sub-sub-fandom).
- [ ] Merging a fandom redirects its works, characters and subscriptions.
- [ ] Aliases and alternative names (translations, abbreviations: "XC2", "DBZ") for instant search.

### 3.4 Tags: boxes and rules

| Box | Choice | Cap | Examples |
|---|---|---|---|
| **Story type** | Multiple | 3 | AU, Fusion fic, What if, Canon Divergence, Self-Insert (SI), Original Character (OC-centric) ("Crossover" is assigned automatically) |
| **Genre** | Multiple | 3 | Adventure, Drama, Humor, Mystery, Fantasy, Science fiction |
| **Tropes** (tree) | Multiple | 5 | Time Travel → Peggy Sue; Reincarnation → Isekai; Found Family; Progression / Power System; Rational / Competent Protagonist |
| **Tone** | Single | 1 | Lighthearted, Dark, Epic |
| **Content warnings** | Multiple | None | Graphic violence, Major character death, Sensitive themes, **Romantic subplot** |

Tag engine rules:

- [ ] **Global cap**: about 10 bricks excluding warnings.
- [ ] **Implications**: choosing "Peggy Sue" automatically adds "Time Travel" (not displayed twice).
- [ ] **Exclusions**: some bricks are mutually exclusive (configurable by moderators).
- [ ] **Spoiler-free**: vocabulary describes the premise, never the outcome. Spoiler-prone bricks live in the "Warnings" box, collapsed by default for readers.
- [ ] **Rating**: three official levels: **General audiences**, **13+** and **16+** (Mature: violence and dark themes only, **strictly free of sexual content**).
- [ ] **Status** and **length** are work fields, not tags.

---

## 4. Working rules for coding agents

1. **Work in phases** (section 7). Do not start a phase until the previous one's tests pass.
2. **Tests** for every module (unit and integration). Security, privacy and fandom normalization rules have dedicated tests.
3. **Secure by default**: no input is displayed without validation and sanitization; parameterized SQL only; no secrets in the repository (environment variables and `.env.example`).
4. **Accessibility**: every component meets WCAG 2.2 AA.
5. **Internationalization**: every UI string goes through the i18n system (French default, English next).
6. **Small commits** with clear messages; architecture decisions in `docs/adr/`.
7. **Never fake** a security feature. If it is impossible as stated (section 8), implement the documented alternative and record the limitation.
8. **Dependencies**: verify they are maintained and free of known vulnerabilities before adding them.

---

## 5. Architecture, stack and controlled costs

| Layer | Recommended choice |
|---|---|
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS (server rendering for SEO and Reader Mode) |
| Backend | NestJS (TypeScript) or Django; REST API and WebSocket |
| Database | PostgreSQL (`ltree`, `pg_trgm`); **two separate databases or schemas: identity and public** |
| Search | **Native PostgreSQL Full-Text Search** (`tsvector` and `pg_trgm`) with integer (`BIGINT`) indexing for the MVP and the first hundreds of thousands of works; no separate search server to maintain |
| Rich editor | TipTap (structured JSON content, no raw HTML) |
| Realtime | WebSocket (or Matrix) and Web Push (VAPID) |
| Files | S3-compatible storage (Cloudflare R2); image processing with `sharp` |
| Authentication | WebAuthn / Passkeys (SimpleWebAuthn) and TOTP |
| CDN and protection | Cloudflare (Free or Pro), Turnstile, WAF rules |
| Async jobs | BullMQ (Redis) or Celery |
| Deployment and hosting | **Modular monolith** under Docker Compose (VPS + Cloudflare R2); GitHub Actions for CI/CD |

**Edge caching and compression**
- [ ] Chapters and indexes: `Cache-Control: public, s-maxage=86400, stale-while-revalidate=3600`.
- [ ] **Targeted purge** through the Cloudflare API whenever a chapter or work is edited.
- [ ] **Zstd** and **Brotli** compression.
- [ ] Personalized content (library, messages, drafts) is never publicly cached (`Cache-Control: private, no-store`).

---

## 6. Cross-cutting requirements

### 6.1 Security and privacy

- **Identity / pseudonym separation**: the "identity" database (email, passkey, 2FA, billing) is physically separate from the public database (pseudonym, works). Only an opaque identifier (HMAC, key stored outside the database) links them. A SQL injection against the public database must never reveal an email address.
- **Zero-knowledge by default**: reading history and progress stay in the browser (IndexedDB); they are sent to the server only on explicit activation.
- **Never raw HTML**: content is stored as JSON (TipTap schema) and rendered through components; any HTML passes through a strict allowlist sanitizer. No custom CSS.
- **Security headers**: strict CSP, HSTS, `X-Content-Type-Options`, `Referrer-Policy`; cookies are `HttpOnly`, `Secure`, `SameSite`.
- **Logging** of moderation and administrative actions, without unnecessary personal data.
- **Age**: minimum signup age per jurisdiction (13 for COPPA; 15 for GDPR consent in France), by **declaration** at signup, with no identity document. Since the site hosts no sexual content, the age declaration is used for GDPR/COPPA consent and to hide **16+** content by default for accounts declaring an age under 16 *(assumption to validate)*.

### 6.2 Accessibility

See section 7, Phase 1 ("Reading and accessibility") and Phase 4 ("Accessible formats"). Target: WCAG 2.2 AA minimum.

---

## 7. Roadmap and features

### Phase 0: Foundations

- [ ] Monorepo, CI, linting, formatting, tests, Docker Compose.
- [ ] Two PostgreSQL databases (identity / public) and migrations.
- [ ] Authentication: email, Passkeys, TOTP.
- [ ] Secure sessions, CSRF protection, basic rate limiting.
- [ ] Cloudflare Turnstile on signup, login and comments.
- [ ] Design system: light and dark themes, typography, accessible components.

### Phase 1: Publishing and reading MVP

**Classification** (full specification in section 3)
- [ ] Fandom tree, normalization R1 to R9 and the test suite from section 3.2.
- [ ] Characters attached to their fandom and grouped by fandom in filters.
- [ ] Tag boxes, implication and exclusion rules, caps, no free-form creation.
- [ ] Brick suggestion form and moderator validation queue.

**Writing and import**
- [ ] TipTap chapter editor, autosave, version history.
- [ ] **Copy-paste from Google Docs and Word** preserving formatting (bold, italics, headings, lists, separators). No "Document Manager".
- [ ] **Closed** rich editor: no raw HTML, CSS or JS.
- [ ] Series, chapter order, author notes, status (in progress, complete, abandoned).
- [ ] **Drag-and-drop import** of `.docx`, `.odt` and `.md` files.
- [ ] **"True reader preview"** button before publishing (Dark Mode, Chrome Reader Mode, Mobile, Simplified Display).
- [ ] **Scheduled publishing** (programmed date and time).

**Compliance checks**
- [ ] Publication check (section 2.4).
- [ ] Automatic **EXIF** stripping on every uploaded image (GPS, date, camera model).
- [ ] **Link safety alert**: if an author note or profile contains a potentially identifying link (wishlist, LinkedIn, personal network), publication is blocked with a private warning.

**Reading and accessibility**
- [ ] **Native dark mode** (system preference and manual toggle).
- [ ] Font options: size, line height, column width; **Luciole** and **OpenDyslexic** bundled (self-hosted).
- [ ] **Chrome Reader Mode** compatibility: semantic markup, server rendering, no noise injected in the text.
- [ ] Full keyboard navigation.

**Reading comfort ("The Sanctuary")**
- [ ] **Progress bar** and **remaining reading time** at the top of each chapter.
- [ ] **Author notes** in distinct boxes, automatically collapsed beyond 4 lines.
- [ ] **"Paragraph Focus Mode"** option (dims adjacent paragraphs).
- [ ] **Keyboard navigation** (left and right arrows) and **mobile gestures** between chapters.

**Simplified display, screen readers and braille**
- [ ] **"Simplified display"** mode in one click: single column, no decorative images or animations, reduced navigation (previous, table of contents, next), touch targets of at least 44 × 44 px, plain interface language. Reading a chapter **works without JavaScript**.
- [ ] Support for `prefers-reduced-motion`, `prefers-contrast`, `prefers-color-scheme`; zoom up to 400%; adjustable text spacing (WCAG 1.4.12).
- [ ] **Screen readers**: landmarks, consistent heading hierarchy (the chapter title is the `h1`), skip link, navigable table of contents, no keyboard traps, `aria-live` for notifications and errors, explicit labels, scene breaks with `role="separator"`.
- [ ] **Mandatory alt text** for covers and images, with writing help.
- [ ] **Braille displays**: no ASCII art, no emojis or decorative symbols as separators without a text equivalent, short accessible names, reading order identical to visual order.
- [ ] Testing: axe-core in CI, automated keyboard flows (Playwright), manual tests with NVDA, VoiceOver and TalkBack (JAWS if possible).
- [ ] Public **accessibility statement** and dedicated contact.

**Low vision**
- [ ] **Predefined clinical palettes**: pure inverted contrast (`#FFFFFF` on `#000000`), soft sepia, amber yellow (`#FFD700`) on midnight blue (`#0A1128`).
- [ ] **Separate** settings: text size (up to **300%**), line height, letter and word spacing, column width.
- [ ] **Reading Ruler** option.
- [ ] Global top-bar button **"Hide all decorations"**.

**Screen readers (additions)**
- [ ] **Quick skip links** at the start of a chapter: Text, Notes, Next chapter, Comments.
- [ ] **Automatic conversion in TipTap** of separators (`***`, `---`) into `<hr role="separator" aria-label="Scene change">`, label customizable by the author.
- [ ] `aria-live="polite"` announcements for actions.
- [ ] **DOM order of story cards** optimized for speech synthesis: summary read before tags, the latter placed in a collapsible `<details>` block.

**Built-in text-to-speech**
- [ ] Minimal audio player at the top of a chapter, based on the native **Web Speech API** (no server cost), speed adjustable from 0.8x to 2.5x, highlighting of the paragraph being read.

**Low-vision and blind authors**
- [ ] **TipTap toolbar** fully operable by keyboard (*roving tabindex*), with state announcements.
- [ ] **Classification pickers** (fandoms, characters, tags) following the **WAI-ARIA Combobox** pattern.
- [ ] **Pre-publication accessibility checker**: missing alt text, all-caps paragraphs, non-semantic separators.
- [ ] Full keyboard shortcuts for beta suggestion mode (see Phase 3).

**Exploration and Search (inspired by the Minkly UX)**
- [ ] **Quick navigation strip**: keyboard-accessible horizontal bar listing story types (`AU`, `Crossover`, `Fusion fic`, `What if`) and main genres (`Action`, `Adventure`, `Fantasy`, `Sci-Fi`, `Mystery`) for one-click filtering.
- [ ] **Structural tabs** at the top of the list: `All`, `One-Shots`, `Long series`, `Crossovers`, `With Codex`.
- [ ] **Editorial showcase ("Fictions of the Month")** at the top of the Explore page, highlighting award-winning works and their commissioned fanart (hideable through "Hide all decorations" and disabled in Simplified Display).
- [ ] **Dual display mode** with a persistent toggle:
  - **Poster view (grid)**: `2:3` cover ratio (or an automatically generated typographic cover by default, based on the fandom), title, normalized fandoms, 2 genres max, rating badge (`General audiences`, `13+`, `16+`).
  - **Detailed view (archive)**: (1) title and normalized fandoms; (2) status, total words, words-per-chapter ratio, reading time, rating; (3) summary truncated to 4 lines with "Read more"; (4) bricks color-coded by category, **warnings hidden by default**.
- [ ] **Explicit sorting** (no passive popularity metric): *Last updated*, *New releases*, *Word count*, *Constructive comments*.
- [ ] **Advanced filter panel**: fandom (parents/children), character, story type, genre, tropes, tone, length, status, language, rating, words-per-chapter ratio, update freshness and regularity, and exclusion filters (tags, warnings).

**SEO and canonical URLs**
- [ ] **Canonical crossover routes**: `/crossovers/[slugA]-x-[slugB]`, slugs in **strict alphabetical order**; **permanent 301 redirect** if the order is reversed. Any work with 3 or 4 fandoms automatically appears on the pages of all matching pairs.
- [ ] **Server-side rendering** (Next.js App Router) with calibrated `<title>` and `<h1>`: `[Fandom A] × [Fandom B] Crossovers — Yggdrasil Archive`.
- [ ] **JSON-LD** structured data (Schema.org `Book` / `CreativeWork`).
- [ ] **Dynamic, split XML sitemaps**, excluding pairs with no published work.

**Advertising**
- [ ] No banners inside chapter text.

### Phase 2: Community, moderation, statistics

**Comments and blocking**
- [ ] Comments (guests and members), limited nested replies.
- [ ] **Hard Block**: a blocked user can no longer comment, send messages, cite the author in public lists or (when logged in) read their works. Documented limit: a public work remains readable logged out, unless the "members-only reading" option is enabled.
- [ ] One-click **Shield Mode**: guest comments closed, mandatory approval for accounts under 30 days old.
- [ ] **Per-chapter comment partitioning** ("Where I am so far"): a reader only sees comments on chapters they have already read, to prevent spoilers in long works (computed client-side from local progress).

**Codex / Lore / Glossary**
- [ ] A **"Codex" tab** per story: the author creates entries (characters, factions, world rules).
- [ ] Each entry is **indexed by unlock chapter**: automatic spoiler protection based on the reader's progress (computed client-side from local progress).
- [ ] Optional **side tooltips** in the text linking to unlocked entries.

**Encouraging feedback to authors**
- [ ] **Gentle reminder**: after 30 days without commenting, a discreet **non-blocking** banner at the end of a chapter, never during reading; at most once per session and once per week; accessible "Close" and "Don't remind me again" buttons.
- [ ] **Quick comment** at the end of a chapter, with optional prompts ("What I liked", "My favorite scene", "A question").
- [ ] **Reader Pact (opt-in)**: a goal chosen by the reader (for example one comment per month), with reminders on their preferred channel. A comment of **150 characters or more** counts toward the Pact; this threshold never conditions posting.
- [ ] **Free rewards**: "Generous Reader" badge, free cosmetics, indicator in the author's statistics.
- [ ] **Anti-gaming**: filler comments (repeated, copied, random) do not count.
- [ ] **Absolute rules**: never block reading, the library, messages, settings or account deletion; no blocking modals; no keyboard traps; no reminder for readers who cannot comment (comments closed, Shield Mode, blocked user).
- [ ] **Author option**: custom feedback request message at the end of each chapter.

**Moderation**
- [ ] Report categories: threats, doxxing, non-consensual content, harassment, spam, **prohibited content (NSFW / romance-centered fic)**, **ship war**, **monetization or commercialization**, **vote-driven story**.
- [ ] **AI-assisted triage**: urgency classification; critical cases (death threats, doxxing, non-consensual content) go to a priority queue with a **human response target under 2 hours**. The AI never sanctions on its own.
- [ ] Moderation dashboard: queues, history, decisions, appeals.
- [ ] **Kill Switch**: on an abnormal spike (for example +500% negative comments or reports within one hour), comments are temporarily frozen, the work is removed from trending and **moderators are alerted** (no automatic permanent hiding).
- [ ] **Multi-account detection**: stylistic similarity, reasonable technical fingerprints, clustering; blocking is **proposed, then validated by a human**, with recourse.

**Real-time statistics**
- [ ] Author dashboard: views per chapter, country, monthly trend, unique readers, drop-off per chapter.
- [ ] Near real-time aggregation, no individual data.

**Forum and community**
- [ ] Modern Reddit- or Discord-style discussion space (threads, replies, reactions), reachable from the home page and comments. The old FFN "Forums" are not carried over.

### Phase 3: Beta readers

**Directory**
- [ ] Beta profile: mastered fandoms, review types (spelling, consistency, lore, combat), availability.
- [ ] **Cross-skill filters**: for a crossover, the beta must master **all root fandoms** of the work (AND operation).
- [ ] **Sensitivity filters**: the beta lists what they refuse (graphic violence, character death, romantic subplot, etc.) and what they look for (time travel, combat scenes).
- [ ] **Activity badge**: average response time and activity rate over 90 days; an inactive beta is **automatically hidden** (they can reactivate).

**Reliability**
- [ ] **Moral commitment contract**: on acceptance, the beta confirms a deadline (for example 7 days).
- [ ] **Invisible internal reliability score**: drops after repeated silence without cancellation; reduces directory visibility; gradual reset and recourse available.

**Draft collaboration**
- [ ] **One-way suggestion mode**: highlights, margin comments and proposed corrections; **no direct edits** to the text; the author accepts or rejects each suggestion.
- [ ] **Full keyboard shortcuts** for suggestion mode: `Alt+N` next suggestion, `Alt+A` accept, `Alt+R` reject, with state announcements for screen readers.
- [ ] **Anonymization**: pseudonyms only, no email address or personal data in the document.
- [ ] **Draft encryption**: AES-256-GCM at rest, KMS-managed keys, separate storage, **not indexed**.
- [ ] **Per-beta traceability** (see section 8): a copy uniquely marked through **standard typographic micro-variations** (for example non-breaking spaces) and detailed **access logs**, copy-paste limits in the interface, traceability evidence in case of a leak. **No invisible Unicode characters are inserted** (they break screen readers, braille displays and Ctrl+F). Sanctions are validated by a moderator.
- [ ] **One-click revocation**: the author removes access at any time; share tokens and sessions are invalidated immediately.
- [ ] **Credit on publication**: the author can credit their beta; a "Beta-read by [Pseudonym]" link appears at the top of the story and boosts the beta's profile.

### Phase 4: Messaging, library, recommendations

**Messaging and notifications**
- [ ] Modern chat (conversations, read receipts, limited attachments).
- [ ] **Web Push** notifications (and mobile push later): messages, comments, new chapters, beta requests.
- [ ] **Private messages encrypted in transit (TLS) and at rest** (database encryption); moderation only accesses reported messages, with every access logged (section 8).

**Library, Shelves and Discovery (replacing "Favorites")**
- [ ] Default shelves: *To read*, *Reading*, *Completed*, *On hold*, *Dropped*; unlimited custom shelves (name, color, description, reorderable with a **keyboard alternative**).
- [ ] A story can sit on several shelves; one-click add from the work page, search and recommendations.
- [ ] Shelves are **private by default**; optional public sharing by link; Hard Block is enforced.
- [ ] Sorting and filters: last update, progress, fandom, status, unread chapters.
- [ ] Import and export (JSON, CSV), including import of favorites lists provided from FFN or AO3.
- [ ] **Private passage bookmarks**: highlighted quotes saved **locally** (IndexedDB) with a direct link back to the passage.
- [ ] **Saved Searches** with a badge for new results.
- [ ] **Public collections** curated by readers (Hard Block enforced, moderation applies).

**Reading progress tracking**
- [ ] Remember the **last chapter read** and the **exact position**; "Resume reading" button.
- [ ] **Visual indicator**: progress bar, per-chapter marker (*unread, in progress, read*), "N new chapters" badge.
- [ ] **Equivalent text indicator**, never relying on color alone: "Chapter 7 of 12 read, you are at chapter 8 (40%)", exposed to screen readers (`role="progressbar"`, `aria-valuetext`).
- [ ] Manual *read / unread* marking and "mark all as read".
- [ ] **Local storage by default**; encrypted multi-device sync as **opt-in**. Only notification subscriptions live server-side.

**Update notifications**
- [ ] Subscriptions per story, per author and per shelf.
- [ ] Channels: notification center, Web Push, email (daily or weekly digest); preferences per channel, frequency and quiet hours.
- [ ] Clear message with a direct link to the chapter; grouping of multiple updates; optional story-completed notification.
- [ ] One-click unsubscribe; Hard Block enforced.

**Accessible formats: EPUB, DAISY, braille**
- [ ] Export to **accessible EPUB 3** (semantic markup, table of contents, language, accessibility metadata), the pivot format.
- [ ] **DAISY** export (DAISY 3, ANSI/NISO Z39.86) by conversion with **DAISY Pipeline 2**; DAISY 2.02 optional.
- [ ] **Braille** export: **BRF** and Unicode braille via **liblouis**, French tables (uncontracted or contracted), adjustable line width and lines per page.
- [ ] Additional formats: plain text and simplified HTML.
- [ ] **Export by story arc** (compilation of selected chapters) in addition to the complete work, for every format.
- [ ] Quality control: EPUBCheck and Ace by DAISY in CI.
- [ ] Asynchronous generation, caching, rate limiting; **beta-reading drafts are never exportable**.

**Recommendations**
- [ ] Personalized suggestions complementing the Library.
- [ ] **Local computation by default** (history in the browser); server mode only on explicit opt-in, deletable at any time.
- [ ] Signals: fandoms, characters, tags, length, followed authors, completed reads.

**Optional cosmetic subscription (Discord Nitro style)**
- [ ] Optional subscription (working name: "Yggdrasil Plus"), monthly or annual, via Stripe, **strictly cosmetic**: interface themes, avatar frames, profile banners, badges, shelf colors and icons, custom reactions.
- [ ] **No essential feature is paid**: reading, publishing, beta-reading, statistics, exports, security, moderation and **all accessibility features** remain free.
- [ ] **No pay-to-win**: no influence on ranking, recommendations, visibility or moderation priority.
- [ ] **No custom CSS**: presets built by the team, compliant with WCAG contrast; no cosmetic alters chapter text.
- [ ] Each user can **hide other people's cosmetics** (enabled by default in Simplified display).
- [ ] **Privacy**: billing lives in the "identity" database, no card data stored, no public link between pseudonym and payment; anonymous donation possible.
- [ ] One-click cancellation, refunds per applicable law, downloadable invoices.
- [ ] Purchases restricted to adults, or through store parental-control mechanisms.
- [ ] Subscription gifting (optional); part of the cosmetics remains **earnable for free**.

**Compliance**
- [ ] GDPR: cookie consent, access, export and deletion rights, record of processing.
- [ ] Age declaration at signup (section 6.1); no identity document stored.

### Phase 5: Hardening, resilience, backups

- [ ] **Cloudflare**: WAF rules, adaptive rate limiting, Turnstile everywhere, basic behavioral analysis, "Under Attack" procedure.
- [ ] **AI crawler blocking**: `robots.txt` (GPTBot, ClaudeBot, CCBot, Google-Extended, etc.) **and** firewall rules. **No noise injected in the text.**
- [ ] **Legitimate crawler verification**: cryptographic validation through **rDNS** (with forward-confirming resolution) and **ASN** (for example AS15169 for Googlebot), to let legitimate search engines through without friction and **block (HTTP 403)** User-Agent spoofers.
- [ ] **Asymmetric rate limiting** on chapters (for example at most 15 chapters per 10 minutes per unverified IP); verified crawlers are exempt.
- [ ] Invisible **honeypot traps**, excluded through `robots.txt`.
- [ ] **Export protection** for EPUB, DAISY and braille: `rel="nofollow"`, `X-Robots-Tag: noindex` header, Turnstile token and daily quotas.
- [ ] Optional **"Cold Storage" backup** for authors: Google Drive, Dropbox or IPFS, with client-side encryption before upload.
- [ ] **Resilient read-only mode**: static snapshots served by a global CDN during outages; status page.
- [ ] Penetration testing, dependency audit, incident response plan.
- [ ] Encrypted database backups and restore drills.

---

## 8. Technical decision log

Some original requirements are impossible or risky as stated. The following alternatives **must** be implemented instead.

| Original requirement | Adopted implementation | Rationale |
|---|---|---|
| Block beta copy-paste and watermark the clipboard | Unique per-beta marking through standard typographic micro-variations (**no invisible Unicode**), access logs and copy-paste limits in the interface | No browser can guarantee blocking; marking allows **tracing**, not prevention; invisible characters break screen readers, braille and Ctrl+F |
| Automatic instant ban on leak | Alert and moderator decision | Avoid false positives |
| End-to-end encryption of private messages | Encryption in transit (TLS) and at rest; moderator access limited to reported messages and logged | End-to-end encryption would prevent handling serious reports (threats, doxxing) |
| Anti-AI digital noise in text | `robots.txt`, rDNS and ASN verification of legitimate crawlers (403 for spoofers), WAF, asymmetric rate limiting, honeypots, export protection | Noise harms accessibility and Reader Mode; crawler verification preserves SEO; no method is watertight |
| Total Hard Block | All interactions blocked; reading blocked when logged in; "members-only reading" option | A public work remains readable in private browsing |
| Kill Switch hiding the work | Temporary comment freeze, removal from trending, human alert | A spike can be positive or a coordinated attack |
| Decentralized cryptographic age estimation | Age declaration at signup | No mature solution without ID; no sexual content to protect |
| Cloudflare Enterprise | Cloudflare Free or Pro, Turnstile, WAF | Sufficient at launch |
| Zero server-side history and recommendations | Local history and recommendations, server opt-in | Reconcile privacy and personalization |
| Progress available everywhere and zero-knowledge | Local progress, encrypted sync opt-in; only notification subscriptions server-side | Notifications require knowing followed stories, not what was read |
| Automatic blocking of multi-account clusters | Automatic detection, human validation | Avoid unfair blocks |
| Annoying pop-ups and access blocked without a 150-character comment | Non-blocking reminders and opt-in Reader Pact; 150 characters only to validate the Pact | Forced comments produce filler; blocking access contradicts WCAG 2.2 and excludes blocked readers or those facing closed comments |
| "Perfect" DAISY and braille exports | Automatic conversion (EPUB 3, DAISY Pipeline, liblouis), to validate with braille users | Automatic conversion does not replace professional transcription |
| Sub-fandom search after grouping | Original selections kept (`declared`) but not displayed | Avoid losing results without reintroducing over-tagging |
| Content rating | Three levels: General audiences, 13+ and 16+ (violence and dark themes, no sexual content) | The site excludes all sexual content but accepts violence and dark themes |
| Ban on all romance | Romance allowed as a subplot; romance-centered fics prohibited; filterable warning, no couple tags *(assumption to validate)* | Preserve the site's identity (plot, worldbuilding) without censoring relationships; limit ship wars |
| Automatic blocking of romance-dominant fics | Automatic blocking limited to NSFW and explicit couple mentions; removal test handled by human moderation on report | Avoid false positives on stories of strong friendship or found family |
| Dedicated search engine (Meilisearch or Typesense) | Native PostgreSQL Full-Text Search (`tsvector`, `pg_trgm`) | No extra server to maintain; sufficient for the MVP and the first hundreds of thousands of works; migration possible later |

---

## 9. Global acceptance criteria

- Every checkbox of the phase is ticked and automated tests pass.
- The **fandom normalization test cases** (section 3.2) pass at the API, database and UI levels.
- Accessibility audit (axe, Lighthouse) with no critical errors; main flows (reading, library, publishing) validated with at least one screen reader (NVDA or VoiceOver).
- EPUB, DAISY and braille exports validated by EPUBCheck and Ace by DAISY, and tested on at least one real reader or braille display.
- No personal data (email, IP) exposed by the public API or application logs.
- No content, tag or genre contrary to the content policy (section 2) can be created through the UI or API.
- The `/crossovers/[slugA]-x-[slugB]` routes follow alphabetical order (301 redirect tested) and sitemaps exclude empty pairs.
- Legitimate crawlers verified by rDNS and ASN are never rate limited; User-Agent spoofers receive a 403.
- Up-to-date documentation: `README.md`, `docs/adr/`, database schema, moderation guide.

---

## 10. Appendix: glossary

| Term | Definition |
|---|---|
| **Fandom** | The source work or universe of a fanfiction. |
| **Root / parent fandom** | A fandom representing a universe; parent of its sub-fandoms. |
| **Sub-fandom / child** | An installment, license, game or adaptation attached to a root fandom. |
| **Crossover** | A fanfiction of 2 or more root fandoms (section 3.2). |
| **Genfic** (as used on the site) | A story whose core plot is not romance; a romantic subplot is possible. |
| **AU** | *Alternate Universe*: a universe diverging from canon. |
| **Fusion fic** | A story merging elements of several universes into one world. |
| **What if** | A story exploring a canon divergence. |
| **Box** | A classification folder grouping bricks and their rules. |
| **Brick** | A classification element: fandom, character or tag. |
| **Ship** | A romantic pairing championed by fans. Romance-centered fics and ship wars are prohibited. |
| **Beta reader** | A volunteer reviewer of a draft. |
| **Constructive comment** | A comment of at least 150 characters that is not filler (see "Reader Pact", Phase 2). |
| **Quest** | An interactive story whose plot depends on reader votes or bids (prohibited on the site). |
| **Filing off the serial numbers** | Removing a fanfiction from its source universe in order to republish it commercially (prohibited on the site). |
