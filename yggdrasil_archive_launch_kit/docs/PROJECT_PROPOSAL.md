# Yggdrasil Archive — Product proposal

**Document status:** early concept for discussion  
**Audience:** fanfiction readers and writers, developers, accessibility specialists, moderators, and potential project collaborators  
**Non-technical note:** this document describes desired outcomes. It is not a validated software specification.

## 1. One-sentence summary

Yggdrasil Archive is a proposal for a fanfiction platform with a story-first editorial focus and a strong commitment to accessibility, reader privacy, useful discovery, and accountable moderation.

## 2. The problem to investigate

The proposal is based on several hypotheses. They must be tested with actual users rather than treated as established facts.

1. Some readers want discovery tools that better reflect fandom relationships, sub-fandoms, adaptations, and crossovers.
2. Some writers and readers want a space whose editorial identity emphasizes plot, worldbuilding, character development, and speculative storytelling.
3. Accessibility is often treated as a collection of optional enhancements; this project proposes treating it as a core product requirement.
4. Readers may prefer reading-history and recommendation features that collect as little server-side personal data as practical.
5. A platform needs moderation and copyright processes that are understandable, adequately staffed, and open to appeal.

## 3. Intended audience

Potential users include:
- Fanfiction writers and readers interested in plot-driven stories, worldbuilding, alternate universes, crossovers, and complex fictional settings.
- Readers who rely on keyboard navigation, screen readers, magnification, or other assistive technologies.
- People who want more control over reading progress, libraries, and personal data.
- Volunteers interested in beta-reading and constructive feedback.

This is not intended to define who is a “real” fanfiction writer or to suggest that other genres are less legitimate.

## 4. Editorial identity: a question, not a decree

The initial concept gives priority to stories whose central purpose is not romance. Romance could appear as a subplot, and relationships of any orientation would be treated under the same rules.

This is a sensitive product decision and must be discussed with potential users before adoption. The platform should not infer a story's genre from the gender or orientation of characters, nor automatically reject a work based on simple keyword matching.

Before any policy is adopted, the project should publish:
- Clear examples of what is and is not in scope.
- A transparent review and appeal process.
- Rules that apply consistently regardless of the identities or orientations represented.
- A process for revisiting the policy based on community feedback.

## 5. Product principles

### 5.1 Accessibility is a baseline

The main reading, publishing, account, and discovery journeys should be usable with keyboard-only navigation and tested with screen readers. Colour must not be the only way information is conveyed. Motion should be controllable. Accessibility should be tested with disabled users, not inferred from automated scores alone.

### 5.2 Privacy by design

Collect only data needed to operate the service. Explain what is stored, why, for how long, and with whom it is shared. Local-first reading progress is a proposed default, but features such as notifications, cross-device synchronization, moderation, and abuse prevention may require limited server-side data. The design must describe these trade-offs honestly.

“Local-first” must not be advertised as “zero knowledge” unless a qualified security review confirms that the term is accurate for a specific feature.

### 5.3 Safety and moderation

Provide clear rules, accessible reporting, trained human review, documented enforcement levels, and an appeal path. Automated systems may help prioritize reports but should not be the sole basis for serious sanctions.

A moderation policy is only credible if the project can explain who will perform the work, what response times are realistic, and how moderator access is audited.

### 5.4 Authors retain control of their work

Authors should retain ownership of their original contributions, subject to the rights in source material they do not own. Any hosting licence should be narrow, non-exclusive, and clearly explained. Users should be able to understand how to edit, export, or delete their own content, subject to legitimate legal and safety obligations.

### 5.5 No paid advantage

Reading, writing, accessibility, safety, and basic discovery should not require payment. If a cosmetic membership or donation model is ever considered, it must not affect search ranking, recommendations, moderation priority, or access to essential features.

## 6. A possible first version (MVP)

The MVP should be small enough for a modest team to build, test, secure, and operate.

Proposed scope:
- Account registration, login, and account recovery.
- Basic author profile and privacy controls.
- Create, edit, publish, and unpublish a story.
- Add, edit, order, and publish chapters.
- Read stories on desktop and mobile.
- Basic fandom and tag metadata.
- Search with a small set of useful filters.
- Comments with user controls.
- Reporting and a documented moderation workflow.
- Accessible core journeys.
- Automated backups and tested restoration.
- Basic operational monitoring and incident response.

The MVP should not attempt to launch every advanced feature in the original concept. Beta collaboration, complex recommendation systems, advanced spoiler controls, messaging, extensive export formats, and cosmetic subscriptions can be evaluated later.

## 7. Features to consider after the MVP

These are candidates, not commitments:
- A structured fandom taxonomy and advanced crossover discovery.
- Personal shelves and saved searches.
- Reading progress and optional synchronization.
- Spoiler-aware comments and reference pages.
- Beta-reader directory and suggestion workflow.
- EPUB and accessible export improvements.
- DAISY and braille workflows, validated with users who rely on them.
- Optional notifications.
- Recommendations with clear privacy controls.

## 8. Non-negotiable questions before a public launch

The project should not launch publicly until qualified people have reviewed and addressed the following:

### Copyright and legal
- What jurisdictions will the service operate in?
- What terms govern user-submitted works and the platform's hosting licence?
- What process handles copyright complaints, counter-notices or appeals where applicable, and repeat infringement?
- What rules apply to minors and personal-data processing in each target jurisdiction?
- What obligations apply to the service under relevant laws, including the GDPR and, where applicable, the EU Digital Services Act and US DMCA?
- Who is legally responsible for operating the service?

This is a list of issues requiring qualified legal advice, not legal advice or a claim of compliance.

### Security and privacy
- What personal data is collected and why?
- What is the retention period for account data, logs, reports, and backups?
- How are secrets, encryption keys, and administrator accounts managed?
- How are private works and user-specific data kept out of public caches and search indexes?
- How are backups restored and tested?
- How are vulnerabilities reported and handled?

### Operations and sustainability
- Who hosts and maintains the service?
- What is the expected monthly operating cost at small, medium, and larger usage levels?
- Who handles moderation, support, abuse reports, and incidents?
- What happens if the project loses its maintainers or funding?
- How can users export their works if the service closes?

## 9. Questions for developers

The project is specifically seeking reality checks on:
1. What is the smallest sensible architecture for the MVP?
2. Which requirements are unnecessarily complex or contradictory?
3. Which features should be removed or postponed?
4. What are the largest security and operational risks?
5. What would be a reasonable first prototype?
6. Which decisions should remain open until user research is complete?

No framework, database, hosting provider, or search engine is selected by this proposal.

## 10. Questions for fanfiction communities

1. Would a story-first platform with this editorial focus interest you?
2. Which existing platform features do you consider essential?
3. Which parts of this proposal misunderstand how fanfiction communities work?
4. What would make you trust—or distrust—a new archive?
5. What accessibility or privacy improvements would matter most to you?
6. Which rules would be unacceptable or need much clearer wording?

## 11. What success looks like at this stage

The immediate goal is not to recruit a team or promise a launch date. It is to find out whether the problem is real, whether the proposed direction is welcome, and whether a small, responsible prototype is feasible.

A useful outcome could be:
- A list of assumptions disproved by users.
- A smaller and clearer MVP.
- A technical review from experienced developers.
- A legal and moderation risk checklist.
- A decision to proceed, revise, or stop.

All three outcomes—proceed, revise, or stop—are legitimate.
