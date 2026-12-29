# Yggdrasil-Archive
A community-driven proposal for a story-first fanfiction archive.

> Status: concept / community feedback stage. This repository is a proposal, not a working website or an active software product.

## Why this proposal exists

Fanfiction communities already have platforms that matter deeply to their users. They also have different strengths, limitations, cultures, and technical constraints. Yggdrasil Archive starts from a simple question:

**Could another kind of fanfiction platform serve readers and writers whose main interest is plot-driven storytelling, worldbuilding, alternate universes, crossovers, and complex fictional systems—while taking accessibility, privacy, and thoughtful discovery seriously from the beginning?**

This is not a claim that existing platforms are bad, nor a promise to replace them. It is an invitation to examine a set of ideas and decide, together, whether any of them are useful, feasible, or worth building.

## Important: who is behind this?

I am not a programmer, software architect, company, or established development team. I am a fanfiction reader / geek with a set of ideas, who used AI assistance to help turn those ideas into a structured proposal.

I cannot claim that the technical choices are correct or that the project is currently buildable as written. I am publishing the proposal openly so that experienced developers, fanfiction readers and writers, accessibility specialists, and community moderators can challenge it, improve it, or tell me honestly where it falls short.

There is no expectation that anyone will volunteer to build the entire platform.

## The ideas worth discussing

- **Story-first positioning:** a platform whose editorial focus is plot, character development, worldbuilding, alternate universes, crossovers, and speculative ideas. Romance would not be prohibited as such; the proposed distinction is whether romance is the central purpose of a story or a subplot. This policy needs community discussion before it could become a rule.
- **More useful fandom organization:** clearer relationships between major fandoms, sub-fandoms, adaptations, and crossovers, with predictable search behaviour.
- **Accessibility from the start:** readable layouts, keyboard navigation, screen-reader support, reduced-motion options, and a commitment not to make essential features depend on colour alone.
- **Reader-controlled privacy:** local reading progress by default, with optional synchronization where technically and legally appropriate.
- **Better reading and discovery tools:** shelves, saved searches, reading progress, spoiler-aware interfaces, and accessible exports as possible later features.
- **Human-centred moderation:** clear rules, transparent decisions, reporting tools, and an appeal process.
- **A sustainable approach:** essential reading, writing, accessibility, and safety features should not be locked behind a paid subscription. Any future paid option would need careful discussion and should never buy visibility or moderation priority.

These are product goals, not promises that every feature will be implemented.

## What is needed first

The proposal is too broad to build all at once. The first useful step would be a feasibility review and a much smaller MVP (minimum viable product).

A possible first milestone might include:
1. Account creation and basic profile controls.
2. Creating, editing, and publishing a story with chapters.
3. A comfortable, mobile-friendly reading experience.
4. Basic fandom and tag metadata.
5. Search and essential filters.
6. Comments, reporting, and a workable moderation process.
7. Backups, account recovery, and baseline security.
8. Accessibility testing of the main user journeys.

This list is a discussion starting point, not a final technical specification. Privacy, security, copyright handling, and accessibility must be considered from the beginning rather than postponed until after launch.

## What this repository is—and is not

This repository currently contains:
- A non-technical product proposal.
- An initial list of priorities and open questions.
- A bilingual project overview and an initial product proposal.

It does **not** contain:
- A functioning application.
- A validated architecture.
- A complete legal analysis.
- A funded roadmap or delivery schedule.
- A claim that contributors are already assembled.

No technology stack should be treated as final until qualified contributors have reviewed the requirements.

## How to contribute

You do not need to agree with the proposal to contribute. Useful feedback includes:
- Which user problem is real, and which is based on a mistaken assumption?
- Which feature would genuinely make you use such a platform?
- Which proposed rule would alienate or unfairly exclude users?
- What should be removed from the first version?
- What are the biggest legal, security, moderation, accessibility, or operational risks?
- If you are a developer, what is the smallest credible prototype you would recommend?

Please be constructive and specific. Criticism is welcome; personal attacks and harassment are not.

See [English proposal](PROJECT_PROPOSAL.md)
and [French proposal](PROJECT_PROPOSAL.fr.md).

## Current status

**Seeking feedback, collaborators for review, and reality checks—not announcing a launch.**

If the idea proves unworkable, that is still a useful outcome. If parts of it are valuable, they may be worth developing independently.

For transparency, the repository also retains the original AI-assisted technical drafts. These are historical documents, not validated specifications, and some of their assumptions have since changed.
You can find the drafts of the specifications—initially developed using Claude—in the `initial-drafts` folder in the appendices:
    - [in French](CLAUDE.fr.md)
    - [in English](CLAUDE.en.md)
--------------------------------------------------------------------------------------------------------------------------
# Yggdrasil Archive

**Une proposition de plateforme de fanfiction axée sur les histoires, le worldbuilding, l'accessibilité et la liberté de lecture.**

> État du projet : concept en recherche de retours. Ce dépôt présente une proposition ; il ne s'agit pas d'un site fonctionnel ni d'un produit déjà développé.

## Pourquoi cette proposition existe

Les communautés de fanfiction disposent déjà de plateformes importantes pour leurs utilisateurs. Elles ont chacune leurs qualités, leurs limites, leur culture et leurs contraintes techniques. Yggdrasil Archive part d'une question simple :

**Une autre plateforme pourrait-elle répondre aux attentes des lecteurs et auteurs qui privilégient les intrigues, le développement des personnages, le worldbuilding, les univers alternatifs, les crossovers et les systèmes imaginaires complexes, tout en prenant au sérieux l'accessibilité, la confidentialité et la découverte des œuvres ?**

Il ne s'agit pas d'affirmer que les plateformes existantes sont mauvaises, ni de prétendre les remplacer. Il s'agit de soumettre un ensemble d'idées à la discussion afin de déterminer ce qui est pertinent, réalisable ou mérite d'être abandonné.

## Qui est à l'origine de cette proposition ?

Je ne suis pas programmeur, architecte logiciel, entreprise ou membre d'une équipe de développement. Je suis simplement un geek et lecteur de fanfiction qui a accumulé des idées et utilisé une assistance IA pour les organiser en proposition structurée.

Je ne prétends pas que les choix techniques sont corrects ni que le projet est réalisable tel quel. Je publie ces idées pour que des développeurs expérimentés, des lecteurs et auteurs, des spécialistes de l'accessibilité et des personnes connaissant la modération communautaire puissent les critiquer, les améliorer ou m'expliquer franchement ce qui ne fonctionne pas.

Je ne demande à personne de développer seul une plateforme entière.

## Les idées à discuter

- **Une identité centrée sur les histoires :** intrigues, personnages, construction d'univers, univers alternatifs, crossovers et idées spéculatives. La romance ne serait pas interdite en tant que telle ; la distinction envisagée concerne sa place dans l'intrigue. Cette politique doit être discutée avec les communautés avant de devenir une règle.
- **Une organisation plus utile des fandoms :** relations plus claires entre fandoms principaux, sous-fandoms, adaptations et crossovers, avec un comportement de recherche prévisible.
- **L'accessibilité dès la conception :** lecture confortable, navigation au clavier, compatibilité avec les lecteurs d'écran, réduction des animations et informations qui ne reposent pas uniquement sur la couleur.
- **La confidentialité sous le contrôle du lecteur :** progression de lecture conservée localement par défaut, synchronisation facultative si elle est techniquement et juridiquement appropriée.
- **Des outils de lecture et de découverte :** étagères, recherches sauvegardées, progression, interfaces attentives aux spoilers et exports accessibles, éventuellement dans des versions ultérieures.
- **Une modération humaine et compréhensible :** règles claires, décisions explicables, signalements et possibilité de recours.
- **Un modèle durable :** les fonctions essentielles de lecture, d'écriture, d'accessibilité et de sécurité ne devraient pas être réservées aux abonnés. Une éventuelle offre payante ne devrait jamais acheter de visibilité ou de priorité de modération.

Ce sont des objectifs à discuter, pas des promesses de réalisation.

## La première étape réaliste

Le projet est trop vaste pour être développé d'un seul bloc. La première étape utile serait une revue de faisabilité et la définition d'un MVP beaucoup plus limité.

Un premier jalon pourrait inclure :
1. Création de compte et réglages essentiels du profil.
2. Création, modification et publication d'une histoire avec chapitres.
3. Une lecture confortable sur mobile et ordinateur.
4. Des métadonnées simples pour les fandoms et les tags.
5. Une recherche et des filtres essentiels.
6. Des commentaires, signalements et un processus de modération viable.
7. Des sauvegardes, une récupération de compte et une sécurité de base.
8. Des tests d'accessibilité sur les parcours principaux.

Cette liste est une base de discussion, pas une spécification technique définitive. La confidentialité, la sécurité, les droits d'auteur et l'accessibilité doivent être étudiés dès le départ.

## Ce dépôt contient — et ne contient pas

Il contient une proposition produit non technique, des priorités initiales, des questions ouvertes et des textes destinés à recueillir des avis.

Il ne contient pas d'application fonctionnelle, d'architecture validée, d'analyse juridique exhaustive, de calendrier financé ni d'équipe déjà constituée.

Aucune technologie ne doit être considérée comme définitivement choisie avant une revue par des personnes qualifiées.

## Comment participer

Il n'est pas nécessaire d'être d'accord avec la proposition. Les retours les plus utiles sont notamment :
- Quel problème utilisateur est réel, et lequel repose sur une mauvaise hypothèse ?
- Quelle fonctionnalité vous donnerait réellement envie d'utiliser une telle plateforme ?
- Quelle règle risquerait d'exclure injustement des personnes ?
- Que faudrait-il supprimer de la première version ?
- Quels sont les principaux risques juridiques, techniques, humains ou économiques ?
- Si vous êtes développeur, quel serait le plus petit prototype crédible ?

Les critiques précises sont les bienvenues. Les attaques personnelles et le harcèlement ne le sont pas.

Consultez la [proposition en anglais](PROJECT_PROPOSAL.md)
et la [proposition en français](PROJECT_PROPOSAL.fr.md).

## État actuel

**Recherche de retours, de relectures et de regards critiques — pas d'annonce de lancement.**

Si le projet est irréaliste, le découvrir sera déjà utile. Si certaines idées sont pertinentes, elles pourront peut-être être développées séparément.

Par souci de transparence, le dépôt conserve également les premières ébauches techniques rédigées avec l'aide d'une IA. Il s'agit de documents historiques, et non de spécifications validées ; certaines de leurs hypothèses ont depuis évolué.

Vous pouvez trouver en annexes les ébauches de cahier des charges initialement élaboré sur Claude dans le dossier initial-drafts:
    - [en français](CLAUDE.fr.md)
    - [en anglais](CLAUDE.en.md)
